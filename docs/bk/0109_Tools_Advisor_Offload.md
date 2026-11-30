-----

| Title     | Tools Advisor Offload                              |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:16:06Z`                             |
| Updated @ | `2026-11-30T10:16:06Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/109) |

-----

# Advisor Offload Modeling

**Offload Modeling（卸载建模）** 是 Intel Advisor 的一项分析：在**还没有改写代码**的情况下，**预测把
CPU 上的哪些循环/函数卸载（offload）到 GPU 会获益、能快多少**。它用 CPU 上采集的数据，结合目标 GPU
的性能模型，估算**计算时间、访存时间、数据传输时间**，帮你**先决策再动手**，避免花大力气移植到 GPU
却发现没有收益。总览见《[Advisor](/0008_Tools_Advisor)》，SYCL/OpenMP
卸载编程见《[SYCL](/0031_PARA_SYCL)》《[OpenMP
Offload](/0024_PARA_OpenMP_Offload)》。

## 为什么需要

把计算移到 GPU 并不总是更快：

  - 需要通过 PCIe（独显）**传输数据**，传输时间可能超过计算节省的时间；
  - 循环**并行度不足**或**迭代太少**，喂不满 GPU 的数千个执行单元；
  - 程序**受内存带宽或控制流限制**，GPU 优势不明显；
  - 移植工作量大，要先知道值不值得。

## 分析流程

``` mermaid
flowchart LR
    A["在 CPU 上运行程序<br/>采集 热点、耗时、FLOP、访存、迭代数"] --> B["构建 GPU 性能模型<br/>目标 GPU 参数 (EU 数、频率、带宽、PCIe)"]
    B --> C["对每个候选区域估算<br/>GPU 计算时间 + 内存时间 + 传输时间"]
    C --> D["输出<br/>整体加速比预测 + 值得卸载的区域 + 瓶颈"]
```

图中：

  - 在 **CPU** 上用 Survey、Trip Counts + FLOP 等采集耗时与计算/访存特征；
  - 用**目标 GPU 的参数**（执行单元、带宽、缓存、PCIe 带宽）建立模型；
  - 对每个循环估算在 GPU 上的耗时，并判断它是**受计算、内存、传输还是调度开销**限制；
  - 汇总得到**整个应用预期加速比**。

## 使用

``` bash
source /opt/intel/oneapi/setvars.sh
# 一键运行（采集 + 建模），指定目标 GPU
advisor --collect=offload --config=gen12_dg1 --project-dir=./adv -- ./app
# 或分步：采集性能数据，再建模
advisor --collect=survey --project-dir=./adv -- ./app
advisor --collect=tripcounts --flop --stacks --project-dir=./adv -- ./app
advisor --collect=projection --config=gen12_dg1 --project-dir=./adv
advisor --report=offload --project-dir=./adv
```

`--config` 选择目标 GPU 的模型（如 `gen9_gt2`、`gen12_dg1` 等，具体可选项以 `advisor
--help` 或文档为准）。结果可以在 GUI 或 HTML 报告中查看。

## 结果解读

| 输出                                      | 含义                                                                                                        |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Offload Speedup / Estimated Speedup** | 整个程序预期加速比（Amdahl 效应：未卸载部分限制总加速）                                                                           |
| **Offloads（候选区域）**                      | 值得卸载的循环/函数及各自的预估耗时                                                                                        |
| **Not Offloaded（不推荐）**                  | 不值得卸载及原因                                                                                                  |
| **Bounded By**                          | 每个区域的限制因素：**Compute（计算）**、**L3/Memory 带宽**、**Data Transfer（数据传输）**、**Latency（延迟）**、**Dependencies（依赖）** 等 |
| **Data Transfer**                       | 主机与设备之间要搬运的数据量（Host→Device / Device→Host）                                                                 |
| **Throughput / Latency / Parallelism**  | 并行度、迭代数是否足以占满 GPU                                                                                         |

表中两列：「输出」，「含义」。

### 常见"不推荐"的原因

| 原因             | 对策                                                                               |
| -------------- | -------------------------------------------------------------------------------- |
| **数据传输占主导**    | 合并多个小内核，**让数据驻留设备**，使用共享内存/USM，计算与传输重叠，见《[USM 与 Buffer](/0173_PARA_SYCL_Memory)》 |
| **并行度太低**      | 合并循环、改变并行层次，增大问题规模                                                               |
| **依赖/串行**      | 改写算法，见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》                                  |
| **受内存带宽限制**    | 优化数据布局，GPU 带宽通常更高，结果也可能显示可行                                                      |
| **调用开销（内核启动）** | 小内核启动延迟占比大，合并内核                                                                  |

表中两列：「原因」，「对策」。

## 加速比估算的逻辑

设一个区域在 CPU 上耗时 $T\_{\\text{cpu}}$，卸载后：

$$ T\_{\\text{gpu}} \\approx \\max\\left(T\_{\\text{compute}},,
T\_{\\text{memory}}\\right) + T\_{\\text{transfer}} +
T\_{\\text{launch}} $$

其中：

  - $T\_{\\text{compute}}$：GPU 上计算时间（受算力与并行度限制）；
  - $T\_{\\text{memory}}$：GPU 内存/缓存访问时间（受带宽限制，参见《[Roofline
    分析](/0107_Tools_Advisor_Roofline)》，取与计算时间的较大者，因为两者可重叠）；
  - $T\_{\\text{transfer}}$：主机与设备之间数据传输时间，约为数据量除以 PCIe
    带宽，见硬件系列《[板级互连](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)》；
  - $T\_{\\text{launch}}$：内核启动与同步开销；
  - 当 $T\_{\\text{gpu}} \< T\_{\\text{cpu}}$ 时才值得卸载；各区域加速后，用 Amdahl
    定律汇总整体加速。

这是**模型预测**，实际结果受驱动、编译器、内存布局影响，**应视为决策参考而非保证**，移植后用 VTune GPU
分析验证，见《[Vtune GPU
Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)》。

## 小结

  - Offload Modeling 在**不改代码**的情况下，预测**哪些热点值得卸载到 GPU 以及能快多少**；
  - 输入是 CPU 上采集的耗时/FLOP/访存特征，加上**目标 GPU 模型**；
  - 重点看**加速比、Bounded By、数据传输量**；
  - 结论是**估计**，移植后要用 GPU 分析工具验证。

## Reference

  - [Intel Advisor: Offload
    Modeling](https://www.intel.com/content/www/us/en/developer/tools/oneapi/advisor.html)
