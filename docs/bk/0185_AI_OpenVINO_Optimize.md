-----

| Title     | AI OpenVINO Optimize                               |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:51:58Z`                             |
| Updated @ | `2026-11-30T10:51:58Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/185) |

-----

# OpenVINO 优化

**OpenVINO** 是 Intel 的**推理优化与部署工具包**，把训练好的模型（PyTorch、ONNX、TensorFlow
等）转换成可在 **CPU、集成/独立 GPU、NPU**
上高效运行的形式。本文概述**从模型转换到运行时调优的优化链条**：图优化与融合、精度（FP16/INT8/权重压缩）、设备与调度、运行时配置（线程、流、批大小、延迟/吞吐模式），以及如何用
`benchmark_app` 与剖析工具验证。更深入的 OpenVINO 专题见 AI Wiki：[OpenVINO
总览](https://junxnone.github.io/aiwiki/#/0185_Tools_OV)、[OpenVINO
优化](https://junxnone.github.io/aiwiki/#/0509_Tools_OV_Optimizations)、[算子融合](https://junxnone.github.io/aiwiki/#/0563_Tools_OV_MO_Fusion)、[NNCF](https://junxnone.github.io/aiwiki/#/0451_Tools_OV_NNCF)。

## 优化链条

``` mermaid
flowchart LR
    A["训练框架模型<br/>PyTorch / ONNX / TF"] --> B["转换 ov.convert_model<br/>→ OpenVINO IR / ov.Model"]
    B --> C["图优化（编译期）<br/>常量折叠 · BN 折叠 · 算子融合 · 布局变换"]
    C --> D["精度优化<br/>FP16 / BF16 / INT8 PTQ·QAT / 权重压缩 (NNCF)"]
    D --> E["编译到设备 core.compile_model<br/>CPU / GPU / NPU / AUTO / HETERO"]
    E --> F["运行时配置<br/>线程 · 流 · 批 · 性能提示 · 缓存"]
    F --> G["benchmark_app / 剖析 → 调优"]
```

图中：优化分布在\*\*离线（转换、量化）**与**在线（编译、运行时配置）\*\*两个阶段，每一步都可能影响性能与精度，需要用基准验证。

## 1\. 模型转换与图优化

``` python
import openvino as ov
core = ov.Core()
model = ov.convert_model("model.onnx")                # 或 ov.convert_model(torch_model, example_input=...)
ov.save_model(model, "model.xml", compress_to_fp16=True)   # 保存 IR（默认权重压缩为 FP16，减小体积/带宽）
```

转换与加载时自动做的图优化：

| 优化                           | 说明                                                                                            | 文章                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **常量折叠 / 死节点消除**             | 编译期计算常量子图、删除无用节点                                                                              |                                                                              |
| **BN 折叠（BatchNorm Folding）** | 推理时把 BN 合并进前面的卷积/全连接                                                                          | [BN Folding](https://junxnone.github.io/aiwiki/#/0564_Tools_OV_MO_BNFolding) |
| **算子融合**                     | 如 Conv+Add+ReLU、MatMul+Bias+激活、注意力融合（SDPA）等                                                   | 《[算子融合](/0183_AI_OperatorFusion)》                                            |
| **布局重排**                     | 转为设备友好的内存布局（如 CPU 的块布局 nChw16c）                                                               | [布局重排](https://junxnone.github.io/aiwiki/#/0565_Tools_OV_MO_Layout)          |
| **低精度转换（LPT）**               | 为 INT8 模型做精度/缩放的变换                                                                            | [LPT](https://junxnone.github.io/aiwiki/#/0579_Tools_OV_LPT)                 |
| **静态化形状**                    | 固定输入形状使优化更激进，见 [静态 vs 动态 Shape](https://junxnone.github.io/aiwiki/#/0581_Tools_OV_InputShape) |                                                                              |

表中三列：「优化」，「说明」，「文章」。**优先使用静态形状**（`model.reshape(...)`）可以让图优化与内存规划更充分。

## 2\. 精度：FP16/BF16、INT8、权重压缩

| 手段                           | 说明                                                                                                                                                                                                                                                    | 适合                                                                                                      |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **FP16 / BF16**              | GPU 上 FP16 默认；支持 AMX/AVX512-BF16 的 CPU 上可用 BF16（`INFERENCE_PRECISION_HINT`）；**减半带宽、提升算力**，见硬件系列《[FP16 与 BF16](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)》《[AMX](https://junxnone.github.io/xwiki/#/0384_Hardware_SIMD_AMX)》 | 通用，精度损失小                                                                                                |
| **INT8 训练后量化（PTQ）**          | 用少量校准数据把权重与激活量化为 INT8（NNCF `nncf.quantize`）；利用 **VNNI/AMX** INT8 指令，**速度约 2–4 倍**，见硬件系列《[VNNI](https://junxnone.github.io/xwiki/#/0385_Hardware_SIMD_VNNI)》《[INT8 与量化](https://junxnone.github.io/xwiki/#/0353_Hardware_Precision_INT8)》              | CNN、视觉、部分 NLP                                                                                           |
| **量化感知训练（QAT）**              | 训练中模拟量化，精度恢复更好                                                                                                                                                                                                                                        | PTQ 精度不够时                                                                                               |
| **权重压缩（Weight Compression）** | 仅把**权重**压缩成 INT8/INT4/NF4（`nncf.compress_weights`），激活保持 FP16/BF16，**显著降低 LLM 的内存与带宽**                                                                                                                                                                 | **LLM**（Decode 受带宽限制），见硬件系列《[LLM 推理基准](https://junxnone.github.io/xwiki/#/0449_Hardware_Perf_LLMBench)》 |
| **KV Cache 量化**              | 降低长上下文显存                                                                                                                                                                                                                                              | LLM 长序列                                                                                                 |

表中三列：「手段」，「说明」，「适合」。工具见
[NNCF](https://junxnone.github.io/aiwiki/#/0451_Tools_OV_NNCF)、[NNCF
PTQ](https://junxnone.github.io/aiwiki/#/0561_Tools_OV_NNCF_PTQ)、[NNCF
权重压缩](https://junxnone.github.io/aiwiki/#/0560_Tools_OV_NNCF_WC)。

``` python
import nncf
calib = nncf.Dataset(data_loader, transform_fn)
q_model = nncf.quantize(model, calib)                          # INT8 PTQ
c_model = nncf.compress_weights(llm_model, mode=nncf.CompressWeightsMode.INT4_SYM)   # LLM 权重压缩
```

量化后**必须验证精度**（任务指标）并对比性能。

## 3\. 编译到设备与调度

``` python
compiled = core.compile_model(model, "CPU")                    # 或 "GPU"、"NPU"、"AUTO"、"HETERO:GPU,CPU"
compiled = core.compile_model(model, "AUTO", {"PERFORMANCE_HINT": "LATENCY"})
print(core.available_devices)
```

| 设备/插件          | 说明                                                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **CPU**        | 基于 oneDNN，使用 AVX2/AVX-512/AMX；支持 FP32/BF16/INT8，见《[oneDNN](https://junxnone.github.io/xwiki/#/0404_Programing_Library_oneDNN)》 |
| **GPU（集成/独立）** | 基于 oneDNN + OpenCL/Level Zero，内核自动融合；见硬件系列《[Intel Xe](https://junxnone.github.io/xwiki/#/0394_Hardware_GPU_iGPU_Xe)》           |
| **NPU**        | 低功耗 AI 加速器，适合持续性推理，见硬件系列《[NPU](https://junxnone.github.io/xwiki/#/0367_Hardware_CPU_Intel_NPU)》                                |
| **AUTO**       | 自动选择设备；先在 CPU 上启动再无缝切换到 GPU（缩短首次推理延迟）                                                                                          |
| **HETERO**     | 把模型不同部分分到不同设备（不支持的算子回退到 CPU）                                                                                                   |

表中两列：「设备/插件」，「说明」。调度细节见 [AUTO HETERO
MULTI](https://junxnone.github.io/aiwiki/#/0578_Tools_OV_OPs_PluginScheduling)。

## 4\. 运行时配置（最常调的参数）

| 配置                                    | 作用                                                                                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`PERFORMANCE_HINT`**                | `LATENCY`（单请求最低延迟：少线程/少流）或 `THROUGHPUT`（最大吞吐：多流并行）；**首选方式**，由运行时选择合适的内部参数，见《[Latency 与 Throughput](/0078_OPT_Method_LatencyThroughput)》            |
| **`NUM_STREAMS`**                     | 并行推理流数（每流一个独立的执行上下文）；吞吐模式下多流可占满多核                                                                                                                  |
| **`INFERENCE_NUM_THREADS`**           | 推理线程数；与其他并行库/进程叠加时要限制，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》                                                                                |
| **`AFFINITY` / `ENABLE_CPU_PINNING`** | 线程绑核，混合架构 CPU 可只用 P 核（`SCHEDULING_CORE_TYPE`），见硬件系列《[Thread Director](https://junxnone.github.io/xwiki/#/0364_Hardware_CPU_Hybrid_ThreadDirector)》 |
| **`INFERENCE_PRECISION_HINT`**        | 推理精度（`f32`/`bf16`/`f16`）                                                                                                                           |
| **`CACHE_DIR`**                       | **模型编译缓存**，显著缩短后续启动时间（尤其 GPU）                                                                                                                      |
| **批大小（batch）**                        | 增大批提高吞吐（但延迟上升）；动态批/自动批（`AUTO_BATCH`）                                                                                                               |
| **异步推理**                              | `compiled.create_infer_request()`、`start_async()` / `AsyncInferQueue`：多个请求重叠（输入准备、推理、后处理），见《[Pipeline](/0146_PARA_Patterns_Pipeline)》              |
| **零拷贝/远程张量**                          | 与 GPU 缓冲区、`dma-buf`、`VAAPI` 共享，避免拷贝，见硬件系列《[媒体引擎](https://junxnone.github.io/xwiki/#/0440_Hardware_GPU_MediaEngine)》                                |

表中两列：「配置」，「作用」。

### 延迟 vs 吞吐的典型配置

``` python
# 延迟优先（单路实时）：
cfg = {"PERFORMANCE_HINT": "LATENCY"}
# 吞吐优先（离线批处理、多路并发）：
cfg = {"PERFORMANCE_HINT": "THROUGHPUT", "PERFORMANCE_HINT_NUM_REQUESTS": 4}
compiled = core.compile_model(model, "CPU", cfg)
```

吞吐模式下配合**异步多请求**（`AsyncInferQueue`）才能把多个流填满。

## 5\. 度量与剖析

``` bash
benchmark_app -m model.xml -d CPU -hint latency            # 延迟模式
benchmark_app -m model.xml -d GPU -hint throughput -t 30   # 吞吐模式，运行 30 秒
benchmark_app -m model.xml -d CPU -pc                      # 输出每层性能计数（定位耗时层）
benchmark_app -m model.xml -d CPU -shape [1,3,224,224] -niter 200
```

  - `benchmark_app` 输出**吞吐（FPS）、延迟（中位/平均/P90…）**；`-pc`（per-layer
    performance counters）显示**每个算子（含融合后的）耗时与使用的实现**（如
    `jit_avx512`、`brgconv`），用于找热点；
  - 更细：VTune（CPU）、`intel_gpu_top`/Level Zero 工具（GPU），见《[Vtune
    Microarchitecture](/0058_Tools_Vtune_AT_Microarchitecture)》、硬件系列《[intel-gpu-tools](https://junxnone.github.io/xwiki/#/0169_Hardware_GPU_iGPU_Tools_intelgputools)》；
  - 对比**精度**（任务指标）、**延迟/吞吐**、**内存占用**；见 [OpenVINO
    性能分析](https://junxnone.github.io/aiwiki/#/0580_Tools_OV_Profiling)。

## 6\. 常见优化清单

| 优化项  | 做法                                                                                                                                  |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 模型层面 | 用静态形状；导出时选用推理友好算子；避免推理期不必要的 `Transpose/Reshape`                                                                                     |
| 精度   | FP16/BF16 → INT8 PTQ → INT4 权重压缩（LLM），逐级验证精度                                                                                        |
| 设备   | CPU 用 AMX/VNNI 机型；GPU 用 FP16；NPU 用于低功耗常驻任务                                                                                          |
| 配置   | `PERFORMANCE_HINT`、`CACHE_DIR`；吞吐场景多流 + 异步；限制线程防超额订阅                                                                                |
| 流水线  | 输入预处理（解码/缩放）用硬件媒体引擎或与推理重叠；批处理                                                                                                       |
| 内存   | 复用缓冲、避免拷贝，见《[内存复用](/0184_AI_MemoryReuse)》                                                                                           |
| LLM  | OpenVINO GenAI / Optimum-Intel，权重压缩 + KV Cache 优化，见硬件系列《[LLM 推理基准](https://junxnone.github.io/xwiki/#/0449_Hardware_Perf_LLMBench)》 |
| 验证   | `benchmark_app`，多次取中位数，见《[基线](/0084_OPT_Method_Baseline)》                                                                           |

表中两列：「优化项」，「做法」。

## 小结

  - OpenVINO 优化链条：**转换 → 图优化/融合 → 精度（FP16/INT8/权重压缩）→ 设备选择与调度 → 运行时配置**；
  - 运行时首选 **`PERFORMANCE_HINT`**，吞吐场景用**多流 + 异步**，用 **`CACHE_DIR`**
    缩短启动；
  - 用 **`benchmark_app`（`-pc` 看层耗时）** 度量，量化后**验证精度**；
  - 与线程/绑核/内存复用配合，避免超额订阅。

## Reference

  - [OpenVINO 文档](https://docs.openvino.ai/)
  - [Intel NNCF](https://github.com/openvinotoolkit/nncf)
