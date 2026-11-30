-----

| Title     | AI OperatorFusion                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:51:52Z`                             |
| Updated @ | `2026-11-30T10:51:52Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/183) |

-----

# 算子融合

**算子融合（Operator Fusion）**
把**多个相邻的算子合并成一个内核**执行：中间结果留在**寄存器/共享内存/缓存**里，**不写回显存（全局内存）再读出来**。深度学习里大量算子（激活、归一化、逐元素加乘、偏置）**算术强度极低、受内存带宽限制**，融合后**访存量显著减少**，速度提升可达数倍；同时减少内核启动次数。它是推理优化与
`torch.compile` 的**核心手段**，思想与《[循环合并](/0063_Loop_Fusion)》一致。

## 为什么有效

以 `y = relu(x * a + b)` 为例（`x` 为 $N$ 个 FP32 元素）：

``` mermaid
flowchart LR
    subgraph U["未融合：3 个内核"]
        u1["k1: t1 = x*a<br/>读 x，写 t1"] --> u2["k2: t2 = t1+b<br/>读 t1，写 t2"] --> u3["k3: y = relu(t2)<br/>读 t2，写 y"]
    end
    subgraph F["融合：1 个内核"]
        f1["读 x，一次算完 relu(x*a+b)，写 y"]
    end
```

图中：未融合时中间结果 `t1`、`t2` 都要**写入显存再读回**；融合后只需**读一次输入、写一次输出**。

访存量（字节）与加速：

$$ M\_{\\text{未融合}} = 6N s,\\qquad M\_{\\text{融合}} = 2N s,\\qquad
\\text{加速} \\approx \\frac{M\_{\\text{未融合}}}{M\_{\\text{融合}}} = 3 $$

其中：

  - $N$：元素个数；$s$：每个元素字节数（FP32 为 4）；
  - 未融合：3 个内核各读 1 次、写 1 次，共 $6Ns$ 字节；融合：读 $x$、写 $y$，共 $2Ns$；
  - 这类逐元素算子**带宽受限**，运行时间正比于访存量，所以融合带来约 **3 倍**加速；另外还省了 2 次内核启动（每次约 5–10
    μs），小张量时启动开销占主导。

## 常见融合模式

| 模式                                    | 说明                                                                                       | 场景                                                                                               |
| ------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **逐元素链融合**                            | 加、乘、激活（ReLU/GELU/SiLU）、dropout、类型转换连成一个内核                                                | Transformer 的 MLP、残差连接                                                                           |
| **Conv + BN + ReLU**                  | 推理时 **BN 可折叠进卷积权重**（算术变换，零开销），再把 ReLU 融合进卷积内核的**epilogue（尾处理）**                          | CNN 推理，见《[卷积优化](/0138_OPT_Case_Convolution)》                                                     |
| **MatMul/Linear + Bias + Activation** | 偏置与激活融合进 GEMM 的 epilogue（cuBLASLt、oneDNN post-ops、CUTLASS epilogue）                      | 全连接、注意力投影，见《[oneDNN Post-ops](https://junxnone.github.io/aiwiki/#/0577_Tools_OV_OneDNN_PostOps)》 |
| **LayerNorm / RMSNorm / Softmax 融合**  | 归约 + 逐元素在一个内核里完成（一次读入完成统计与归一化）                                                           | Transformer                                                                                      |
| **FlashAttention**                    | 把 `QK^T → softmax → ×V` **融合成一个分块内核**，**不物化 $N\\times N$ 的注意力矩阵**，访存从 $O(N^2)$ 降到 $O(N)$ | 长序列注意力，见《[Stencil 优化](/0139_OPT_Case_Stencil)》的分块思想                                              |
| **Embedding + 其他**                    | 查表后立即做逐元素运算                                                                              | 推荐模型                                                                                             |
| **优化器融合**                             | Adam 的多步更新融合成一个内核（`fused=True`）                                                          | 训练                                                                                               |
| **量化/反量化融合**                          | 把量化-反量化 (Q/DQ) 节点融合进算子，直接用 INT8 内核，见 AI 系列量化文章                                           | INT8 推理                                                                                          |

表中三列：「模式」，「说明」，「场景」。

### 为什么 BN 可以折叠

推理时 BatchNorm 是线性变换
$y=\\gamma\\frac{x-\\mu}{\\sqrt{\\sigma^2+\\epsilon}}+\\beta$，与前面的卷积（线性）合并为新的卷积权重与偏置：

$$ W' = \\frac{\\gamma}{\\sqrt{\\sigma^2+\\epsilon}},W,\\qquad b' =
\\frac{\\gamma,(b-\\mu)}{\\sqrt{\\sigma^2+\\epsilon}}+\\beta $$

其中：

  - $W,b$：原卷积的权重与偏置；$\\mu,\\sigma^2$：BN 的运行均值与方差，$\\gamma,\\beta$：BN
    的缩放与平移，$\\epsilon$：数值稳定小量；
  - $W',b'$：折叠后的权重与偏置；折叠后**BN 层完全消失**，不产生任何额外运算，见 [BN
    Folding](https://junxnone.github.io/aiwiki/#/0564_Tools_OV_MO_BNFolding)。

## 谁来做融合

| 层次                | 方式                                                                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **框架编译器**         | **`torch.compile`（Inductor）** 自动融合逐元素/归约，见《[torch.compile](/0182_AI_TorchCompile)》；TensorFlow XLA、JAX/XLA、TVM、MLIR                                                                        |
| **推理引擎**          | **OpenVINO**（Model Optimizer/运行时图优化，见 [算子融合](https://junxnone.github.io/aiwiki/#/0563_Tools_OV_MO_Fusion)、《[OpenVINO 优化](/0185_AI_OpenVINO_Optimize)》）、TensorRT、ONNX Runtime、oneDNN graph |
| **库内核的 epilogue** | cuBLASLt/CUTLASS/oneDNN post-ops：在 GEMM/卷积内核末尾融合偏置、激活、缩放                                                                                                                                  |
| **手写内核**          | Triton、CUDA、SYCL（FlashAttention、自定义融合）                                                                                                                                                    |
| **模型改写**          | 手动合并算子（如把 `q,k,v` 三个线性层合成一个大 GEMM）                                                                                                                                                        |

表中两列：「层次」，「方式」。

## 融合的限制与代价

| 限制               | 说明                                                                                |
| ---------------- | --------------------------------------------------------------------------------- |
| **算子之间的依赖/形状变化** | 需要全局同步的算子（如全局归约）难以与其他融合；转置/重排会改变访问模式                                              |
| **寄存器/共享内存压力**   | 融合的算子越多，单个内核资源用量越大，**占用率下降**，可能适得其反，见《[Nsight Compute](/0180_GPU_Nsight_Compute)》 |
| **数值差异**         | 改变运算顺序或中间精度（融合内核常在 FP32 累加而中间不落回低精度）→ 与未融合的结果有**微小差异**，需要验证精度                     |
| **动态形状**         | 融合内核常针对形状特化，形状变化导致重编译或回退                                                          |
| **不能跨越库算子边界**    | 例如 cuDNN 卷积是黑盒，只能融合其支持的 epilogue                                                  |
| **调试困难**         | 融合后的图与原模型的算子对应关系不直观                                                               |
| **收益取决于是否带宽受限**  | 大 GEMM/卷积本身算力受限，融合其周围的逐元素算子才有价值，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》    |

表中两列：「限制」，「说明」。

## 如何发现融合机会与验证

1.  **Profiler**：看时间线中**连续的大量小内核**（`aten::add`、`mul`、`relu`、`layer_norm`
    各一个），见《[PyTorch Profiler](/0181_AI_PyTorch_Profiler)》《[Nsight
    Systems](/0179_GPU_Nsight_Systems)》；
2.  **Roofline/访存分析**：小内核的 DRAM 吞吐接近峰值且算力利用很低 → 带宽受限，融合收益大；
3.  **启用/对比**：`torch.compile` 前后内核数量与耗时；OpenVINO 查看融合后的图（`benchmark_app
    -pc`、`ov::Model` 序列化），见《[OpenVINO 优化](/0185_AI_OpenVINO_Optimize)》；
4.  **精度回归**：对比融合前后输出，检查误差在容许范围；
5.  评估端到端吞吐/延迟，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 算子融合 = **把多个算子合成一个内核，中间结果不落全局内存**，减少**访存与启动开销**；
  - 对**带宽受限**的逐元素/归一化/激活链收益最大；**Conv+BN+ReLU、GEMM+bias+act、FlashAttention**
    是经典例子；
  - 由 **`torch.compile`、推理引擎、库 epilogue、手写内核**实现；
  - 注意**资源压力、数值差异、动态形状**，用 Profiler 与精度对比验证。

## Reference

  - Dao et al., *FlashAttention: Fast and Memory-Efficient Exact
    Attention with IO-Awareness*, NeurIPS 2022
