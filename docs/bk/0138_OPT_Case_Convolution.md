-----

| Title     | OPT Case Convolution                               |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:58Z`                             |
| Updated @ | `2026-11-30T10:28:58Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/138) |

-----

# 卷积优化

**卷积（Convolution）**
是图像处理和深度学习里最核心的计算之一，计算量大、数据复用度高，所以是**优化的经典案例**：同一个朴素的多重循环，经过**数据布局、循环分块、向量化、多线程、算法变换**，可以快几十倍到几百倍。本文以
2D 卷积（CNN 中的卷积层）为例，梳理优化思路。卷积的数学含义见 AI 系列的卷积文章，Stencil 类似结构见《[Stencil
优化](/0139_OPT_Case_Stencil)》。

## 计算与计算量

对输入 $I$（$C\_{in}\\times H\\times W$）与卷积核 $K$（$C\_{out}\\times
C\_{in}\\times K\_h\\times K\_w$），步长 1 且输出大小为 $H\_o\\times W\_o$：

$$ O\[n\]\[c\_o\]\[y\]\[x\] =
\\sum\_{c\_i=0}^{C\_{in}-1}\\sum\_{r=0}^{K\_h-1}\\sum\_{s=0}^{K\_w-1}
I\[n\]\[c\_i\]\[y+r\]\[x+s\]\\cdot K\[c\_o\]\[c\_i\]\[r\]\[s\] $$

其中：

  - $O$：输出特征图；$n$ 是批内样本索引，$c\_o$ 输出通道，$(y,x)$ 输出位置；
  - $c\_i$：输入通道，$(r,s)$：卷积核内的位置；
  - 求和对输入通道与核窗口内所有元素进行；

乘加运算次数：

$$ \\text{MACs} = N \\cdot C\_{out}\\cdot H\_o\\cdot W\_o\\cdot
C\_{in}\\cdot K\_h\\cdot K\_w $$

其中 $N$ 是批大小。例：$N=1, C\_{in}=C\_{out}=64, H\_o=W\_o=56,
K=3\\times3$：$\\text{MACs}=64\\cdot64\\cdot56\\cdot56\\cdot9\\approx
1.16\\times10^{8}$（约 1.2 亿次乘加，约 0.23 GFLOP）。每个输入元素被约 $C\_{out}\\cdot
K\_h K\_w$ 次使用，**复用度很高**，所以**可以通过分块变成算力受限**，见《[Roofline
分析](/0107_Tools_Advisor_Roofline)》。

## 朴素实现

``` cpp
for (n) for (co) for (y) for (x) {
    float acc = 0;
    for (ci) for (r) for (s)
        acc += I[n][ci][y+r][x+s] * K[co][ci][r][s];
    O[n][co][y][x] = acc;
}
```

问题：内层归约是**短循环、访问跨步、没有向量化、数据复用没利用缓存**。

## 优化路线

``` mermaid
flowchart TB
    A["朴素 7 层循环"] --> B["1 选好数据布局<br/>(NCHW → NHWC / 通道分块 nChw16c)"]
    B --> C["2 向量化<br/>(沿输出通道或宽度做 SIMD)"]
    C --> D["3 循环分块 / 寄存器分块<br/>(提高复用、适配缓存)"]
    D --> E["4 多线程并行<br/>(按 batch/通道/空间切分)"]
    E --> F["5 算法变换<br/>(im2col+GEMM、Winograd、FFT)"]
    F --> G["6 融合与低精度<br/>(Conv+BN+ReLU、INT8/BF16)"]
```

图中：每一步都建立在前一步之上，**数据布局**是基础，其次**向量化与分块**，然后**并行**，最后是**算法变换与融合**。生产环境直接使用
**oneDNN**
等库（见《[oneDNN](https://junxnone.github.io/xwiki/#/0404_Programing_Library_oneDNN)》），它已完成这些优化。

### 1\. 数据布局

| 布局                        | 说明                        | 适合                                                     |
| ------------------------- | ------------------------- | ------------------------------------------------------ |
| **NCHW**                  | 通道在批之后、空间之前，同一通道的像素连续     | GPU（部分）、传统框架                                           |
| **NHWC**                  | 通道在最内层，同一像素的所有通道连续        | CPU 上沿**通道**做 SIMD 很自然，TensorFlow Lite 默认              |
| **nChw16c / nChw8c**（块布局） | 把通道分成 16/8 一组，最内层是 16 个通道 | **CPU 最优**：一个向量寄存器正好装 16 个通道（AVX-512 FP32），oneDNN 默认使用 |

表中三列：「布局」，「说明」，「适合」。布局转换（reorder）本身有成本，所以**让整个网络尽量保持同一布局**，把转换放在两端或融合进算子，见《[AoS
与 SoA](/0111_Mem_Layout_AoSSoA)》的思想。

### 2\. 向量化

沿**输出通道**方向做 SIMD：一个向量寄存器装 16 个输出通道的累加值，每次**广播**一个输入标量，与 16
个权重相乘累加（FMA）：

``` cpp
// 概念：对一个输出像素的 16 个输出通道（AVX-512）
__m512 acc = _mm512_setzero_ps();
for (ci) for (r) for (s) {
    __m512 w = _mm512_loadu_ps(&K_blocked[ci][r][s][0]);   // 16 个输出通道的权重（块布局下连续）
    __m512 x = _mm512_set1_ps(I[ci][y+r][x+s]);            // 广播一个输入值
    acc = _mm512_fmadd_ps(w, x, acc);
}
_mm512_storeu_ps(&O[...], acc);
```

向量化后 FMA 吞吐成为上限，见《[AVX-512 实战](/0133_PARA_SIMD_AVX512)》。

### 3\. 分块（寄存器块 + 缓存块）

  - **寄存器分块**：一次计算 **若干输出像素 × 若干输出通道**的小块，累加器全部驻留寄存器（如 6 个像素 × 4 个向量 =
    24 个累加器），每加载一次权重/输入，复用多次，提高**算术强度**；
  - **缓存分块**：把输入通道、输出通道、空间维度切块，使一个块的输入、权重、输出放入 L1/L2，见《[Loop
    Tiling](/0125_Loop_Tiling)》；
  - 寄存器块大小受**寄存器总数**限制（AVX-512 有 32 个向量寄存器，需留出权重和输入的寄存器）。

### 4\. 多线程

按**批、输出通道块、空间行**划分任务，注意**负载均衡**和
**NUMA**，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》《[NUMA](/0072_Mem_NUMA)》。小图像/小批量时需要组合多个维度并行。

### 5\. 算法变换

| 算法                | 思路                                        | 优缺点                                                                                                                            |
| ----------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **直接卷积**（上述）      | 直接计算                                      | 内存占用小，适合 1×1、小通道、与块布局结合；优化到位时对大多数情形接近最优                                                                                        |
| **im2col + GEMM** | 把输入展开成矩阵（每个窗口一列），卷积变成矩阵乘，借助高度优化的 GEMM     | 实现简单、可复用 BLAS；**内存膨胀**（约 $K\_hK\_w$ 倍）、额外拷贝，见硬件系列《[GEMM 优化演进](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)》 |
| **Winograd**      | 小核（3×3）用变换减少乘法次数（F(2×2,3×3) 乘法减少约 2.25 倍） | 精度略降（低精度时敏感）、变换开销、内存与数值稳定性限制，适合 3×3 步长 1                                                                                       |
| **FFT 卷积**        | 变换到频域做逐点乘                                 | 大核（≥7×7）有优势，小核不划算，见硬件系列《[FFT 库](https://junxnone.github.io/xwiki/#/0447_Hardware_Lib_FFT)》                                     |
| **1×1 卷积**        | 等价于矩阵乘（无需 im2col）                         | 直接用 GEMM                                                                                                                       |
| **深度可分离卷积**       | 分解成逐通道卷积 + 1×1                            | 计算量小但**访存受限**，优化重点在带宽与融合                                                                                                       |

表中三列：「算法」，「思路」，「优缺点」。

### 6\. 融合与低精度

  - **算子融合**：Conv + BatchNorm（推理时可折叠进权重）+ ReLU
    在一个核里完成，避免把中间结果写回内存，见《[循环合并](/0063_Loop_Fusion)》《[算子融合](/0183_AI_OperatorFusion)》；
  - **低精度**：INT8/BF16 用 VNNI/AMX
    指令提高算力、减少带宽，见硬件系列《[VNNI](https://junxnone.github.io/xwiki/#/0385_Hardware_SIMD_VNNI)》《[AMX](https://junxnone.github.io/xwiki/#/0384_Hardware_SIMD_AMX)》《[INT8
    与量化](https://junxnone.github.io/xwiki/#/0353_Hardware_Precision_INT8)》。

## 图像处理中的小卷积（滤波）

对 3×3、5×5 的固定核（如高斯、Sobel）：

  - **可分离核**（如高斯）：二维卷积拆成两次一维（先行后列），乘法次数从 $K^2$ 降到 $2K$；
  - 使用**滑动窗口/行缓冲**复用相邻像素；
  - OpenCV 提供高度优化的实现（`filter2D`、`GaussianBlur`），见《[OpenCV
    优化](/0165_LIB_OpenCV)》。

## 评估

1.  与库对比：oneDNN/MKL-DNN 的 benchmark（`benchdnn`）作为性能上限参考；
2.  Roofline：看是否接近算力屋顶，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》；
3.  常见指标：**GFLOPS 占峰值比例**；
4.  用代表性的层形状（不同通道数/尺寸）测试，不同形状最优策略不同，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 卷积**复用度高**，优化目标是把它从带宽受限变为**算力受限**；
  - 路线：**布局（块布局）→ 向量化 → 寄存器/缓存分块 → 多线程 → 算法变换（im2col/Winograd/FFT）→
    融合/低精度**；
  - 生产环境优先使用 **oneDNN** 等库；
  - 小核可分离、大核用 FFT，注意精度与内存开销。

## Reference

  - Lavin & Gray, *Fast Algorithms for Convolutional Neural Networks*,
    CVPR 2016
  - [oneDNN](https://github.com/oneapi-src/oneDNN)
