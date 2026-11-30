-----

| Title     | Loop Vectorization Report                          |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:35Z`                             |
| Updated @ | `2026-11-30T10:28:35Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/131) |

-----

# 向量化报告 -fopt-info-vec

编译器能**自动向量化**循环（把标量循环变成 SIMD
指令），但它**不是总能成功**。关键是：**你要知道哪些循环被向量化了，哪些没有，原因是什么**。各编译器都提供**向量化报告**，是优化向量化的第一个工具。原理见《[SIMD](/0013_PARA_SIMD)》和硬件系列《[自动向量化](https://junxnone.github.io/xwiki/#/0387_Hardware_SIMD_AutoVec)》。

## 各编译器的报告选项

| 编译器               | 选项                                      | 说明                               |
| ----------------- | --------------------------------------- | -------------------------------- |
| **GCC**           | `-fopt-info-vec-optimized`              | 打印**成功**向量化的循环                   |
|                   | `-fopt-info-vec-missed`                 | 打印**未能**向量化的循环及原因                |
|                   | `-fopt-info-vec-all`                    | 两者都打印，含详细信息                      |
|                   | `-fopt-info-vec=file.txt`               | 输出到文件                            |
| **Clang**         | `-Rpass=loop-vectorize`                 | 报告成功                             |
|                   | `-Rpass-missed=loop-vectorize`          | 报告失败                             |
|                   | `-Rpass-analysis=loop-vectorize`        | 报告失败的**原因分析**                    |
| **Intel ICX/ICC** | `-qopt-report=5 -qopt-report-phase=vec` | 在 `.optrpt` 文件中输出详细向量化报告（级别 1–5） |
| **MSVC**          | `/Qvec-report:2`                        | 报告向量化（已成功与失败）                    |

表中三列：「编译器」，「选项」，「说明」。

``` bash
g++ -O3 -march=native -fopt-info-vec-optimized -fopt-info-vec-missed main.cpp -c
# main.cpp:12:23: optimized: loop vectorized using 32 byte vectors
# main.cpp:20:5:  missed: couldn't vectorize loop
# main.cpp:21:12: missed: not vectorized: possible dependence between data-refs a[i_5] and a[_7]

clang++ -O3 -march=native -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize main.cpp -c
```

注意：**必须开启足够的优化级别**（`-O3`，或 GCC 12+ 的 `-O2`、Clang
`-O2`），否则不会尝试向量化；并且指定目标指令集（`-march=native`
或 `-mavx2`），否则只会用 SSE2。优化选项见《[编译优化选项](/0080_OPT_Compiler_Flags)》。

## 解读：成功的循环

    main.cpp:12:23: optimized: loop vectorized using 32 byte vectors

  - "32 byte vectors" = 256 位 = AVX2（FP32 为 8 通道）；
  - 还要关心：**是否对齐、有无剩余循环（epilogue）、是否展开**，详细级别的报告会给出；
  - 注意"vectorized"不等于**快**：可能受带宽限制、有 gather、尾部占比大，需要实测，见《[Advisor
    Vectorization 分析](/0108_Tools_Advisor_Vectorization)》。

## 解读：失败原因

| 报告信息（GCC 风格）                                                                   | 含义                       | 对策                                                                                                            |
| ------------------------------------------------------------------------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `possible dependence between data-refs` / `unsafe dependent memory operations` | **指针别名**：编译器无法证明读写的数组不重叠 | `__restrict`，`#pragma omp simd`/`GCC ivdep`，见《[指针别名与 restrict](/0132_Loop_Vectorization_Restrict)》            |
| `loop contains function calls or data references that cannot be analyzed`      | 循环里有不可分析的函数调用            | 内联、`pure`、SIMD 版本函数，见《[内联](/0081_OPT_Compiler_Inline)》                                                        |
| `control flow in loop` / `complicated access pattern`                          | 条件复杂、非单位步长               | 改成无分支，见《[Branchless 写法](/0120_OPT_Branch_Branchless)》；改数据布局                                                   |
| `number of iterations cannot be computed`                                      | 循环次数不可知（有 `break`、条件复杂）  | 改成计数循环，把提前退出拆出                                                                                                |
| `not vectorized: unsupported use in stmt` / `unsupported data-type`            | 使用了不支持的类型/操作             | 改类型，拆分                                                                                                        |
| `not vectorized: iteration count too small` / `cost model`                     | 成本模型判断无收益                | 用 `#pragma omp simd` 强制并实测                                                                                    |
| `reduction` 相关：`unsafe math optimization`                                      | **浮点归约**会改变加法顺序，默认不允许    | `-ffast-math` 或 `-fassociative-math` 或 `#pragma omp simd reduction(+:sum)`，见《[快速数学](/0136_OPT_Math_FastMath)》 |
| `statement clobbers memory`                                                    | 循环里有会修改任意内存的语句           | 去掉或隔离                                                                                                         |
| `data ref not aligned` / `peeling for alignment`                               | 对齐问题                     | 对齐数据，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》                           |
| `loop has multiple exits`                                                      | 多个出口                     | 重写，拆分查找与计算                                                                                                    |

表中三列：「报告信息」，「含义」，「对策」。

## 典型的改写

``` cpp
// 之前：编译器不确定 a 和 b 是否重叠，不敢向量化
void add(float* a, const float* b, int n) {
    for (int i = 0; i < n; ++i) a[i] += b[i];
}
// 之后：用 restrict 承诺不重叠
void add(float* __restrict a, const float* __restrict b, int n) {
    for (int i = 0; i < n; ++i) a[i] += b[i];
}
// 或：用 OpenMP SIMD 明确要求向量化（承诺无依赖）
#pragma omp simd
for (int i = 0; i < n; ++i) a[i] += b[i];
```

OpenMP SIMD 见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》。注意
**`restrict`/`omp simd` 是你对编译器的承诺**，如果实际有重叠/依赖，结果会出错。

## 看汇编确认

``` bash
objdump -d --no-show-raw-insn main.o | grep -E 'vaddps|vmulps|vfmadd|ymm|zmm' | head
```

出现 `ymm`/`zmm` 寄存器与 `vaddps` 等 packed 指令说明向量化生效，出现
`vaddss`（scalar）说明仍是标量。也可以用 Compiler Explorer 的颜色对应，见
[Compiler
Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)。

## 工作流程

``` mermaid
flowchart LR
    A["用 -O3 -march=... 编译<br/>打开向量化报告"] --> B["找出热点循环<br/>(perf / VTune)"]
    B --> C{"该循环已向量化？"}
    C -->|否| D["读失败原因<br/>→ 改写/加 restrict/omp simd"]
    C -->|是| E["检查效率：向量宽度、尾部、gather<br/>→ Advisor / 汇编"]
    D --> A
    E --> F["实测加速比，对比基线"]
```

图中：先开报告并定位**热点**循环，没向量化的看原因修改，已向量化的再看**效率**；每次改动后**实测**，见《[基线](/0084_OPT_Method_Baseline)》。**不要对非热点的循环费力气。**

## 小结

  - 各编译器有**向量化报告**：GCC `-fopt-info-vec-*`、Clang `-Rpass*`、ICX
    `-qopt-report`；
  - 先确保 `-O3` 与目标指令集，再读**成功与失败原因**；
  - 常见阻碍：**别名、函数调用、复杂控制流、非单位步长、浮点归约**；
  - 用 `restrict`、`omp simd`、改写和汇编确认，并**实测**。

## Reference

  - [GCC: Developer Options
    (-fopt-info)](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)
  - [LLVM: Auto-Vectorization in
    LLVM](https://llvm.org/docs/Vectorizers.html)
