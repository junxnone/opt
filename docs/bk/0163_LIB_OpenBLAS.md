-----

| Title     | LIB OpenBLAS                                       |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:38Z`                             |
| Updated @ | `2026-11-30T10:43:38Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/163) |

-----

# OpenBLAS

**OpenBLAS** 是开源的高性能 **BLAS（基础线性代数子程序）** 与部分 **LAPACK** 实现，源自
GotoBLAS2。它为每种 CPU 微架构提供**手写汇编优化的内核**（GEMM、GEMV 等），运行时**自动检测 CPU
并派发**最合适的内核。NumPy、SciPy、R、Julia、PyTorch（部分构建）等常把它作为默认线性代数后端。它是
Intel oneMKL
的主要开源替代，见《[oneMKL](https://junxnone.github.io/xwiki/#/0403_X_BLAS_oneMKL)》《[BLAS](https://junxnone.github.io/xwiki/#/0179_X_BLAS)》。

## BLAS 的三个级别

| 级别          | 操作    | 例子                                                     | 计算量 / 数据量           | 特点                    |
| ----------- | ----- | ------------------------------------------------------ | ------------------- | --------------------- |
| **Level 1** | 向量-向量 | `axpy`（$y\\leftarrow \\alpha x+y$）、`dot`、`nrm2`、`scal` | $O(n)$ / $O(n)$     | **算术强度低，带宽受限**        |
| **Level 2** | 矩阵-向量 | `gemv`、`ger`、`trsv`                                    | $O(n^2)$ / $O(n^2)$ | 带宽受限                  |
| **Level 3** | 矩阵-矩阵 | **`gemm`**、`syrk`、`trsm`                               | $O(n^3)$ / $O(n^2)$ | **算术强度高，算力受限，优化空间最大** |

表中四列：「级别」，「操作」，「计算量/数据量」，「特点」。**Level 3（尤其 GEMM）**
是性能的核心：数据复用度高，通过分块、向量化与多线程可以逼近硬件峰值，见《[Loop
Tiling](/0125_Loop_Tiling)》与硬件系列《[GEMM
优化演进](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)》。

GEMM 计算：

$$ C \\leftarrow \\alpha, \\mathrm{op}(A),\\mathrm{op}(B) + \\beta, C $$

其中：

  - $A$（$M\\times K$）、$B$（$K\\times N$）、$C$（$M\\times N$）：输入与输出矩阵；
  - $\\mathrm{op}(\\cdot)$：可选的转置；
  - $\\alpha,\\beta$：标量系数；
  - 浮点运算量 $2MNK$，数据量约 $MK+KN+MN$，算术强度随矩阵变大而提高。

## 实现思路

OpenBLAS 采用 **GotoBLAS 的分层分块策略**：

``` mermaid
flowchart TB
    A["外层：按缓存分块<br/>(把 A、B 切成适合 L2/L3 的面板 panel)"] --> B["打包 (Packing)：<br/>把面板重排成连续、对齐的缓冲区"]
    B --> C["内核 (micro-kernel)：<br/>寄存器块 + SIMD FMA 汇编，<br/>针对具体微架构手写"]
    C --> D["多线程：沿 M/N 维度切分到线程"]
```

图中：

  - **分块**使数据驻留在各级缓存；
  - **打包**把不连续的子矩阵拷贝成**连续、对齐**的布局，使微内核以单位步长访问，消除缓存冲突与 TLB 问题；
  - **微内核**用汇编/内联手写，充分利用 FMA、寄存器；
  - 多线程按维度切分（OpenMP 或 pthread）。

## 安装与使用

``` bash
# 安装（Ubuntu）
sudo apt install libopenblas-dev
# 源码编译（可选：指定目标架构、线程模型）
make TARGET=SKYLAKEX USE_OPENMP=1 NUM_THREADS=64 && make install PREFIX=/opt/openblas
```

``` c
// C 接口（CBLAS）
#include <cblas.h>
cblas_dgemm(CblasRowMajor, CblasNoTrans, CblasNoTrans, M, N, K, 1.0, A, K, B, N, 0.0, C, N);
// 链接：gcc app.c -lopenblas
```

``` python
import numpy as np
np.show_config()       # 查看 NumPy 链接的 BLAS（OpenBLAS / MKL）
```

### 关键环境变量

| 变量                             | 作用                                                     |
| ------------------------------ | ------------------------------------------------------ |
| `OPENBLAS_NUM_THREADS`         | 设置 OpenBLAS 线程数（也可用 `OMP_NUM_THREADS`，若用 OpenMP 构建）    |
| `OPENBLAS_CORETYPE`            | **强制指定内核类型**（如 `HASWELL`、`SKYLAKEX`、`ZEN`），用于测试或绕过检测问题 |
| `OPENBLAS_VERBOSE`             | 打印选用的内核信息                                              |
| `OMP_PROC_BIND` / `OMP_PLACES` | 绑核（OpenMP 构建）                                          |

表中两列：「变量」，「作用」。

## 性能与线程注意

1.  **线程数**：小矩阵多线程反而慢（同步开销）；OpenBLAS
    对很小的矩阵会自动用单线程。**与上层的并行（OpenMP、MPI、多进程）叠加会超额订阅**，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》《[嵌套并行](/0153_PARA_OpenMP_Nested)》：外层并行时设
    `OPENBLAS_NUM_THREADS=1`；
2.  **线程模型**：编译选项 `USE_THREAD`、`USE_OPENMP`；pthread 版本与应用的 OpenMP
    混用可能有冲突，推荐与应用一致；
3.  **CPU 检测**：动态架构（`DYNAMIC_ARCH=1`）构建的发行版会在运行时选择内核，带来好的可移植性；新 CPU
    若不被识别会回退到较慢内核，需要升级版本或设置 `OPENBLAS_CORETYPE`；
4.  **数据对齐与布局**：行主序/列主序、`lda` 对齐会影响性能；**`lda` 为 2 的幂**时偶尔有缓存冲突，见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
5.  **精度与数据类型**：支持 `s/d/c/z`，较新版本含 `bfloat16`（`sbgemm`）等；低精度/INT8
    支持有限，AI 推理应使用 oneDNN
    等，见《[oneDNN](https://junxnone.github.io/xwiki/#/0404_Programing_Library_oneDNN)》；
6.  **可复现性**：多线程下归约顺序不同，结果可能有微小差异，见《[Reduction](/0144_PARA_Patterns_Reduction)》。

## 与 MKL 对比

| 对比               | OpenBLAS         | oneMKL                                |
| ---------------- | ---------------- | ------------------------------------- |
| 许可               | BSD，开源           | 免费但闭源（oneAPI 许可）                      |
| Intel CPU 性能     | 很好               | **通常最优**（Intel 内部调优，AMX/AVX-512 支持最快） |
| AMD CPU          | 很好（有 Zen 内核）     | 较新版本不再对 AMD 做特殊降级，但实际仍取决于版本           |
| ARM/POWER/RISC-V | **支持广泛**         | 仅 x86（+Intel GPU）                     |
| 功能范围             | BLAS + 部分 LAPACK | BLAS/LAPACK/FFT/稀疏/VM/随机数/统计          |
| 可移植/可审计          | 高                | 低                                     |

表中三列：「对比」，「OpenBLAS」，「oneMKL」。其他可选：**BLIS**（框架化、易移植）、**Apple
Accelerate**、**ArmPL**、**cuBLAS**（GPU）。

## 如何评估

1.  用 `dgemm` 基准测算 GFLOPS，对比**理论峰值**（核数 × 频率 × 每周期 FLOP），见硬件系列《[Roofline
    模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)》；
2.  看 `OPENBLAS_VERBOSE=2` 确认选用的内核；
3.  比较 MKL/OpenBLAS 在目标形状下的耗时（小矩阵、瘦高矩阵差异大）；
4.  见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - OpenBLAS = **开源高性能 BLAS/部分 LAPACK**，**手写汇编微内核 + 运行时 CPU 派发 + 多线程**；
  - GEMM 用 **GotoBLAS 分块 + 打包 + 微内核**；
  - 注意 **线程数设置与超额订阅、CPU 检测、`lda` 对齐**；
  - 与 MKL 各有优劣，**以目标硬件和形状的实测为准**。

## Reference

  - [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)
  - Goto & van de Geijn, *Anatomy of High-Performance Matrix
    Multiplication*, ACM TOMS 2008
