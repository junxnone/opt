-----

| Title     | OPT Compiler Flags                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:08:51Z`                            |
| Updated @ | `2026-11-30T10:08:51Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/80) |

-----

# 编译优化选项 -O 与 -march

同一份源码，用不同的编译选项，性能可以相差数倍。最常用的两类选项是 **优化级别（`-O0/-O1/-O2/-O3/-Ofast`）** 和
**目标架构（`-march`/`-mtune`）**。本文说明各级别做了什么、`-march` 与 `-mtune`
的区别，以及怎样安全地选用。GCC 的更多选项见 [GCC
常用选项](https://junxnone.github.io/xwiki/#/0155_Programing_Compiler_GCC_UseCase)，Intel
编译器见
[ICX](https://junxnone.github.io/xwiki/#/0013_Programing_Compiler_ICX)。

## 优化级别

| 选项       | 含义      | 特点                                                                           |
| -------- | ------- | ---------------------------------------------------------------------------- |
| `-O0`    | 不优化（默认） | 编译最快，便于调试，性能最差                                                               |
| `-Og`    | 适合调试的优化 | 保留较好的调试体验                                                                    |
| `-O1`    | 基本优化    | 常量折叠、死代码删除、简单寄存器分配                                                           |
| `-O2`    | 推荐的发布级别 | 在 O1 基础上加入内联（有限）、指令调度、公共子表达式消除等，不显著增加代码体积                                    |
| `-O3`    | 激进优化    | 在 O2 基础上加入更激进的内联、循环展开、**自动向量化**（GCC 12 起 `-O2` 也启用了低成本向量化）                   |
| `-Os`    | 优化体积    | 在 O2 基础上避免增大代码的优化                                                            |
| `-Ofast` | 最激进     | 在 O3 基础上加入 `-ffast-math`，**违反 IEEE 浮点语义**，见《[快速数学](/0136_OPT_Math_FastMath)》 |

表中三列：「选项」，「含义」，「特点」。要点：

  - **`-O2` 是最稳妥的默认**，`-O3` 不一定比 `-O2` 快（可能因代码膨胀降低指令缓存命中），**必须实测**；
  - `-Ofast` 会改变浮点结果，只在可以接受误差的场景使用；
  - **调试发布版崩溃**：先怀疑未定义行为（UB），优化级别越高暴露越多，可以用 `-fsanitize=undefined` 检查。

## \-march 与 -mtune

``` bash
g++ -O2 -march=native    main.cpp   # 针对本机 CPU 生成指令（可能无法在其他机器运行）
g++ -O2 -march=x86-64-v3 main.cpp   # 面向 AVX2 级别的通用基线
g++ -O2 -mtune=generic   main.cpp   # 保持指令兼容，只调整调度偏好
```

| 选项              | 作用                                           | 影响                                         |
| --------------- | -------------------------------------------- | ------------------------------------------ |
| `-march=X`      | 允许使用 CPU X 支持的**全部指令集**（SSE4/AVX2/AVX-512 等） | 影响**能不能运行**：在不支持这些指令的 CPU 上会出现非法指令（SIGILL） |
| `-mtune=X`      | 针对 CPU X 的**微架构特性调度指令**（指令选择、对齐、展开）          | 只影响**性能**，不改变可运行范围                         |
| `-march=native` | 自动探测本机，等价于 `-march=<本机型号>` 且 `-mtune=native` | 方便，但产物**不可移植**                             |

表中三列：「选项」，「作用」，「影响」。`-march=X` 隐含 `-mtune=X`；常见做法是 `-march=x86-64-v2`
之类的**通用基线 + `-mtune=generic`/`native`**。

### x86-64 微架构级别

| 级别          | 主要增加的指令集         | 典型 CPU           |
| ----------- | ---------------- | ---------------- |
| `x86-64`    | SSE2             | 所有 64 位 x86      |
| `x86-64-v2` | SSE4.2、POPCNT    | 约 2009 年后        |
| `x86-64-v3` | AVX、AVX2、BMI、FMA | 约 2013（Haswell）后 |
| `x86-64-v4` | AVX-512          | 部分服务器与新款桌面 CPU   |

表中三列：「级别」，「主要增加的指令集」，「典型 CPU」。用这些级别发布**一个二进制覆盖一批机器**，比 `-march=native`
更安全。

## 如何发布面向多种 CPU 的程序

1.  **多版本分发**：为不同级别各编译一份，启动时用 `cpuid` 检测，见《[CPU
    特性检测](https://junxnone.github.io/xwiki/#/0388_Hardware_SIMD_CPUID)》；
2.  **函数多版本（Function Multiversioning）**：GCC 的
    `__attribute__((target_clones("default","avx2","avx512f")))`
    为同一函数生成多版本，运行时自动派发；
3.  **库内部派发**：MKL、oneDNN、Highway 等库自带运行时派发，无需手动处理。

## 其他常用相关选项

| 选项                        | 作用                                                        |
| ------------------------- | --------------------------------------------------------- |
| `-funroll-loops`          | 展开循环（见《[Loop Unrolling](/0123_Loop_Unrolling)》）           |
| `-fno-omit-frame-pointer` | 保留帧指针，便于性能分析（火焰图）栈回溯，开销很小                                 |
| `-g`                      | 生成调试符号，不影响性能，剖析时需要，见《[符号与源码关联](/0105_Tools_Vtune_Source)》 |
| `-fopt-info-vec`          | 输出向量化报告，见《[向量化报告](/0131_Loop_Vectorization_Report)》       |
| `-flto`                   | 链接时优化，见《[LTO](/0083_OPT_Compiler_LTO)》                    |
| `-fprofile-use`           | 配置文件引导优化，见《[PGO](/0082_OPT_Compiler_PGO)》                 |

## 小结

  - 发布默认用 **`-O2`**，`-O3` 需实测，`-Ofast` 会放宽浮点语义；
  - **`-march` 决定可用指令集（影响可移植性）**，`-mtune` 只调整调度；
  - 发布到多种机器时使用**微架构级别、函数多版本或库内派发**，不要直接用 `-march=native`；
  - 配合 `-g`、`-fno-omit-frame-pointer` 方便剖析。

## Reference

  - [GCC: Optimize
    Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
  - [GCC: x86
    Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)
