-----

| Title     | Tools Vtune Source                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:55Z`                             |
| Updated @ | `2026-11-30T10:15:55Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/105) |

-----

# 符号与源码关联

剖析工具给出的原始数据是**地址**（程序计数器 PC、调用栈上的返回地址）。要把它变成可读的"**函数名 + 源文件 +
行号**"，需要**符号信息**和**调试信息**。符号缺失时，你会看到一堆 `0x7f8a3c...` 或
`[unknown]`；信息不匹配时，可能把热点归到错误的行。本文说明符号与源码关联的原理，以及在 perf、VTune 中如何配置好。

## 地址如何变成源码行

``` mermaid
flowchart LR
    A["采样得到地址<br/>0x4012a8"] --> B["符号表 (.symtab / .dynsym)<br/>地址 → 函数名"]
    A --> C["调试信息 (DWARF, -g)<br/>地址 → 文件:行号、内联展开"]
    B --> D["函数 compute()"]
    C --> E["main.cpp:42<br/>(含被内联的调用链)"]
```

图中：

  - **符号表**把地址区间映射到**函数名**；`strip` 后会被删除；
  - **DWARF 调试信息**（编译加 `-g`）把地址映射到**源文件与行号**，并保存内联展开信息、变量与类型；
  - 共享库、内核、JIT 代码各自需要自己的符号来源。

## 编译时的准备

``` bash
g++ -O2 -g main.cpp -o app          # -g 生成 DWARF，不影响生成代码的优化与性能
g++ -O2 -g -fno-omit-frame-pointer main.cpp -o app   # 保留帧指针，便于栈回溯
```

要点：

  - **`-g` 与优化独立**：`-O2 -g` 的代码与 `-O2` 完全相同，只是多了调试段，**生产二进制也建议保留
    `-g`（或单独保存调试符号）**；
  - 优化后源码行与指令不是一一对应：一条源码行可能对应分散的指令，内联的函数会"消失"，所以**行号归因只是近似**，用
    `-g1`/`-g`/`-g3` 控制调试信息量；
  - **剥离的发布包**：用 `objcopy --only-keep-debug` 保存符号到单独文件，或使用
    **debuginfod** 按 build-id 自动获取，见下；
  - 不要用 `-s`（剥离全部符号）或 `strip` 后再剖析；
  - **PGO/LTO 之后**函数被重新排布、合并，符号与行号要用 `-g` 一起构建。

## Build-id 与调试符号分离

``` bash
readelf -n app | grep 'Build ID'                  # 每个二进制有唯一 build-id
objcopy --only-keep-debug app app.debug           # 导出调试信息
strip --strip-debug app                           # 发布版去掉
objcopy --add-gnu-debuglink=app.debug app         # 记录调试文件链接
```

  - 调试符号放到 `/usr/lib/debug/.build-id/xx/yyyy.debug`，perf/gdb 会按 build-id
    查找；
  - **debuginfod** 服务让工具**按需从网络下载**对应版本的符号：`export
    DEBUGINFOD_URLS="https://debuginfod.ubuntu.com"`；
  - **符号必须与被剖析的二进制严格匹配**（相同 build-id），否则行号会错位。

## perf 中的符号

``` bash
perf record -g ./app
perf report --no-children                        # 看符号
perf report --sort symbol,srcline                # 显示源码行
perf annotate --stdio -s compute                 # 对某函数逐指令/逐行标注（交错显示源码）
```

常见问题：

| 现象             | 原因                 | 解决                                                           |
| -------------- | ------------------ | ------------------------------------------------------------ |
| 大量 `[unknown]` | 二进制被 strip、没有符号    | 保留符号或安装 `-dbg`/`-dbgsym` 包                                   |
| 十六进制地址         | JIT 代码、没有符号的映射     | JIT 用 `perf-<pid>.map`（`perf-map-agent`、`--perf-basic-prof`） |
| 调用栈很短/不完整      | 没有帧指针              | 用 `-fno-omit-frame-pointer` 或 `--call-graph dwarf`           |
| 内核符号缺失         | `kptr_restrict`、权限 | `sudo`、`sysctl kernel.kptr_restrict=0`                       |
| 共享库符号缺失        | 库被剥离               | 安装库的调试包或配置 debuginfod                                        |
| 行号不对           | 二进制与符号版本不匹配、源码已修改  | 保证 build-id 一致，使用同一份源码                                       |

表中三列：「现象」，「原因」，「解决」。

## VTune 中的符号与源码

``` bash
vtune -collect hotspots -result-dir r1 -- ./app
vtune -report hotspots -result-dir r1 -group-by source-line
```

  - 在 GUI 的 **Bottom-up / Source** 视图可以看到**每行源码和对应汇编的耗时**；
  - **Search Directories**（搜索目录）：配置**源码路径**和**符号路径**，当源码不在编译时的路径时需要指定；
  - **路径映射**：编译机与分析机路径不同，用 `-search-dir src=...` 或 `-source-search-dir`；
  - Windows 使用 **PDB** 符号文件，并需要配置符号服务器；
  - 远程分析（见《[Vtune on Remote
    Linux](/0055_Tools_Vtune_Linux_Remote)》）时，把符号与源码同步到分析机。

## 内联函数

优化后，热点常显示在**被内联进去的小函数**所在的位置。DWARF 记录了内联链，perf（`--inline`）与 VTune
可以**把一个样本展开成"外层函数 →
内联函数"的链**，帮助找到真正的源头，见《[内联](/0081_OPT_Compiler_Inline)》。

## 小结

  - 地址到"函数 + 行号"依赖**符号表**与 **DWARF（`-g`）**；`-g` **不影响性能**，应保留；
  - 保证**符号与二进制 build-id 一致**，分离调试符号或使用 **debuginfod**；
  - 需要**帧指针**才能得到完整调用栈，**JIT** 需要符号映射文件；
  - 优化后行号归因是近似，注意内联展开。

## Reference

  - [DWARF Debugging Standard](https://dwarfstd.org/)
  - [debuginfod](https://sourceware.org/elfutils/Debuginfod.html)
