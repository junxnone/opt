-----

| Title     | OPT Compiler LTO                                  |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:01Z`                            |
| Updated @ | `2026-11-30T10:09:01Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/83) |

-----

# LTO 链接时优化

传统编译中，每个 `.cpp`
文件被**独立编译**成目标文件，编译器看不到其他文件里的函数定义，所以**无法跨文件内联、无法跨文件做常量传播和死代码消除**。**LTO（Link-Time
Optimization，链接时优化）** 把优化推迟到链接阶段，此时整个程序（或库）的中间表示都在，编译器可以做真正的**全程序优化**。

## 原理

``` mermaid
flowchart LR
    subgraph NO["无 LTO"]
        a1["a.cpp → a.o<br/>(机器码)"] --> L1["链接"]
        b1["b.cpp → b.o<br/>(机器码)"] --> L1
    end
    subgraph YES["LTO"]
        a2["a.cpp → a.o<br/>(含 IR 中间表示)"] --> L2["链接时：合并 IR<br/>全程序优化 → 生成机器码"]
        b2["b.cpp → b.o<br/>(含 IR 中间表示)"] --> L2
    end
```

图中：

  - 无 LTO 时目标文件里已经是机器码，链接器只做地址重定位，**优化机会在编译单元内部**；
  - 开启 LTO 后目标文件里保存的是**编译器中间表示（GCC 的 GIMPLE、LLVM 的
    bitcode）**，链接时再统一优化并生成机器码，所以可以**跨文件内联、跨文件去除未用函数、跨文件做过程间分析**。

## 使用方法

``` bash
# GCC：编译与链接都要加 -flto，并用同样的优化选项
g++ -O2 -flto -c a.cpp b.cpp
g++ -O2 -flto a.o b.o -o app -flto=auto        # 并行链接

# Clang：全量 LTO 与 ThinLTO
clang++ -O2 -flto=full a.cpp b.cpp -o app
clang++ -O2 -flto=thin a.cpp b.cpp -o app

# CMake
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
```

| 模式                                         | 特点                                             |
| ------------------------------------------ | ---------------------------------------------- |
| **全量 LTO**（GCC `-flto`、Clang `-flto=full`） | 合并整个程序的 IR 做优化，**优化最彻底，但链接慢、内存占用大，难以并行**       |
| **ThinLTO**（Clang `-flto=thin`）            | 只导入需要跨模块内联的函数摘要，**可并行、增量**，链接速度接近普通链接，优化效果接近全量 |
| **GCC `-flto=auto`/`-flto=N`**             | 把链接阶段分区并行处理                                    |

表中两列：「模式」，「特点」。大型项目首选 **ThinLTO**。

## 收益来源

| 优化            | 说明                                                       |
| ------------- | -------------------------------------------------------- |
| 跨文件**内联**     | 小函数定义在另一个 `.cpp`，也能内联，见《[内联](/0081_OPT_Compiler_Inline)》 |
| **去虚化**       | 全程序已知类层次，可把虚调用变成直接调用                                     |
| **死代码/死数据消除** | 删除整个程序都没用到的函数与全局变量，缩小体积                                  |
| **过程间常量传播**   | 函数参数在所有调用点都是同一常量时，在函数内折叠                                 |
| **全局变量与别名分析** | 更精确的别名信息，帮助向量化                                           |
| 与 **PGO** 协同  | 跨模块依据热度布局，见《[PGO](/0082_OPT_Compiler_PGO)》               |

表中两列：「优化」，「说明」。典型收益 2%–10%，在存在大量小函数分散在不同文件的 C++ 代码中更明显。

## 代价与注意事项

1.  **链接时间和内存**：全量 LTO 在大型项目上可能需要几十 GB 内存与较长时间，ThinLTO 可缓解；
2.  **调试**：函数被跨文件内联后，调用栈与断点位置与源码差异更大；
3.  **静态库**：需要用支持 LTO 的 `ar`/`gcc-ar`（GCC 的 `gcc-ar`、`gcc-ranlib`），否则 IR
    不会被保留；
4.  **编译器版本一致**：LTO 目标文件包含编译器特定的 IR，**不同版本不能混用**；
5.  **符号可见性**：默认可见的符号会被保留；使用 `-fvisibility=hidden` 并只导出需要的接口，LTO
    才能更激进地删除/内联；
6.  **未定义行为**：全程序优化会放大潜在的 UB，导致原来"碰巧能工作"的代码出错。

## 与相关优化的关系

  - LTO 解决"**看不见**"的问题（跨文件可见性），内联决策仍受成本模型影响；
  - 若性能热点集中在少数几个函数，**手动把热函数放在同一个文件或头文件里**也能达到类似效果；
  - 优化级别和架构选项见《[编译优化选项](/0080_OPT_Compiler_Flags)》。

## 如何验证

``` bash
g++ -O2 -flto -fopt-info-inline-optimized a.cpp b.cpp -o app   # 看是否有跨文件内联
size app_nolto app_lto                                          # 对比体积
```

并用同一负载对比运行时间（多次取中位数），见《[基线 Baseline](/0084_OPT_Method_Baseline)》。

## 小结

  - LTO 让编译器在**链接时看到整个程序**，做跨文件内联、去虚化、死代码消除；
  - 大型项目用 **ThinLTO**，编译与链接选项需一致；
  - 注意**链接耗时、静态库、编译器版本、UB 暴露**；
  - 与 **PGO** 搭配使用收益最大。

## Reference

  - [GCC: Link Time
    Optimization](https://gcc.gnu.org/onlinedocs/gccint/LTO.html)
  - [Clang: ThinLTO](https://clang.llvm.org/docs/ThinLTO.html)
