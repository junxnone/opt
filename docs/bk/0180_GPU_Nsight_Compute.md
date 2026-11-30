-----

| Title     | GPU Nsight Compute                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:49:01Z`                             |
| Updated @ | `2026-11-30T10:49:01Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/180) |

-----

# Nsight Compute

**NVIDIA Nsight Compute（`ncu`）** 是 **CUDA
内核级的性能剖析与分析工具**：对**单个内核**收集大量硬件计数器，给出**占用率、访存效率、指令吞吐、停顿原因、Roofline
位置**，并给出优化建议。它回答的是"**这个内核为什么慢、离硬件上限还有多远**"。通常在 **Nsight Systems**
找到耗时的内核后使用，见《[Nsight Systems](/0179_GPU_Nsight_Systems)》。

## 使用

``` bash
# 分析指定内核（会多次重放内核以收集计数器，所以只分析少量内核）
ncu --set full -o report --kernel-name myKernel --launch-count 1 ./app
ncu --set full -o report -k regex:gemm -c 3 ./app              # 按名称正则，分析前 3 次启动
ncu --metrics sm__throughput.avg.pct_of_peak_sustained_elapsed,dram__throughput.avg.pct_of_peak_sustained_elapsed ./app   # 只取指定指标
ncu-ui report.ncu-rep                                           # 图形界面查看
ncu --import report.ncu-rep --page details                      # 命令行输出
```

要点：

  - **`--set`**：`basic`、`detailed`、`full`（最详细，开销最大，会多次重放）、以及针对
    Roofline、内存的专用集；
  - **内核重放（replay）**：为了采集所有计数器，Nsight Compute
    会**多次运行同一个内核**（保存/恢复内存），因此**只对少量内核启动运行**，且内核应是**确定性、可重放**的；
  - **只分析目标内核**：`-k`（名称）、`-c`（启动次数）、`-s`（跳过前 N 次，跳过预热）；
  - 编译时加
    **`-lineinfo`**，才能把指标关联到**源码行**，见《[符号与源码关联](/0105_Tools_Vtune_Source)》。

## 主要分析区

``` mermaid
flowchart TB
    A["GPU Speed Of Light<br/>总览：计算与访存各用了峰值的百分之几"] --> B["Compute Workload Analysis<br/>指令发射/流水线利用率"]
    A --> C["Memory Workload Analysis<br/>L1/L2/DRAM 吞吐、命中率、合并、bank 冲突"]
    A --> D["Launch Statistics / Occupancy<br/>网格配置、占用率及限制因素"]
    A --> E["Scheduler / Warp State Statistics<br/>warp 停顿原因"]
    A --> F["Source Counters / Roofline<br/>源码级热点、Roofline 图"]
```

图中：**Speed Of Light（SOL）**
是入口，告诉你**计算**与**内存**哪个更接近峰值（受限于哪个）；再分别深入对应分析区。

### 1\. Speed Of Light（SOL）

| 指标                           | 含义                           | 解读                         |
| ---------------------------- | ---------------------------- | -------------------------- |
| **SM Throughput %**（计算吞吐占峰值） | 计算流水线利用率                     | 高（\>60–80%）而内存低 → **计算受限** |
| **Memory Throughput %**      | 内存系统（L1/L2/DRAM）利用率          | 高而计算低 → **访存受限**           |
| 两者都低                         | 内核**受延迟限制**（占用率低、依赖链、同步、小内核） | 看占用率与 warp 停顿              |

表中三列：「指标」，「含义」，「解读」。可对照《[Roofline
分析](/0107_Tools_Advisor_Roofline)》判断是带宽还是算力受限。

### 2\. Occupancy（占用率）

**占用率**＝每个 SM 上**活跃 warp 数 / 最大可驻留 warp 数**。受以下资源限制（取最小）：

$$ \\text{Occupancy} = \\frac{W\_{\\text{active}}}{W\_{\\max}},\\quad
W\_{\\text{active}}\\ \\text{受限于}\\ \\min\\left(\\text{寄存器},\\
\\text{共享内存},\\ \\text{block 数},\\ \\text{warp 数}\\right) $$

其中 $W\_{\\text{active}}$ 是实际驻留的 warp 数；每线程寄存器用量、每 block 共享内存用量、block
大小都会降低它。Nsight Compute 会显示**限制因素**（"Limited by registers/shared
memory/blocks"）及**理论 vs 实测占用率**。占用率**足够**才能用其他 warp
掩盖访存延迟，**但更高不一定更快**（寄存器/共享内存换取复用常常更重要）。见《[Shared
Memory](/0177_GPU_CUDA_SharedMemory)》。

### 3\. Memory Workload Analysis

| 看什么                                                     | 含义                                     | 问题与对策                                                                               |
| ------------------------------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------- |
| **Global load/store 效率（合并度）**：每次请求的扇区数（sectors/request） | 理想：一个 warp 的 32 个线程访问连续 128 字节 → 4 个扇区 | **不合并**（跨步/随机）导致大量扇区浪费 → 调整数据布局（SoA）、共享内存重排，见《[AoS 与 SoA](/0111_Mem_Layout_AoSSoA)》 |
| **L1/L2 命中率**                                           | 缓存复用情况                                 | 低 → 改善局部性、分块                                                                        |
| **DRAM 吞吐 %**                                           | 显存带宽利用                                 | 接近峰值 → 已**带宽受限**，要减少数据量/提高复用                                                        |
| **Shared memory bank 冲突**                               | `shared_ld/st_bank_conflicts`          | 见《[Shared Memory](/0177_GPU_CUDA_SharedMemory)》的填充/swizzle                          |
| **Local memory（寄存器溢出）**                                 | 寄存器不够，溢出到 local memory（显存）             | 减少寄存器使用、`__launch_bounds__`、`-maxrregcount`                                         |
| **L2 → DRAM 的读写量**                                      | 实际显存流量                                 | 与算法理论访存量对比，找冗余                                                                      |

表中三列：「看什么」，「含义」，「问题与对策」。

### 4\. Warp State Statistics（停顿原因）

每个周期调度器看每个 warp 是否能发射，**不能发射时给出原因**（stall reason）：

| 停顿原因                                         | 含义                   | 对策                                                     |
| -------------------------------------------- | -------------------- | ------------------------------------------------------ |
| **Long Scoreboard**                          | 等待**全局/本地内存**加载结果    | 访存受限：合并、复用、预取（`cp.async`）、提高占用率                        |
| **Short Scoreboard**                         | 等待共享内存/特殊函数等较快操作     | bank 冲突、减少共享内存访问                                       |
| **Barrier**                                  | 等待 `__syncthreads()` | block 内负载均衡、减少屏障，见《[Barrier](/0172_PARA_SYCL_Barrier)》 |
| **Math Pipe Throttle**                       | 计算流水线满（该类运算单元饱和）     | 已接近算力上限，换更高吞吐指令（如 Tensor Core、FMA）                     |
| **Not Selected**                             | 有多个 warp 就绪，调度器选了别的  | 说明发射带宽已充分利用（好事）                                        |
| **Wait / Dispatch Stall / Branch Resolving** | 固定延迟依赖、分支            | 指令级并行，展开，见《[Loop Unrolling](/0123_Loop_Unrolling)》     |
| **Memory Throttle / MIO Throttle**           | 内存请求队列满              | 减少访存指令，合并                                              |

表中三列：「停顿原因」，「含义」，「对策」。

### 5\. Roofline 与源码级分析

  - **Roofline 图**：内核点相对于**算力与带宽屋顶**的位置，见《[Advisor Roofline
    分析](/0107_Tools_Advisor_Roofline)》；
  - **Source/SASS 视图**：逐行源码与汇编（SASS）的**指令数、停顿、访存**；热点行颜色标注；
  - **指令统计**：Tensor Core 利用、FP32/FP16/INT 比例、分支发散（`branch
    efficiency`）、**warp 内线程有效比例（thread divergence）**。

## 典型优化流程

1.  **Nsight Systems** 找到 Top 内核；
2.  `ncu` 看 **SOL**：判断计算/访存/延迟受限；
3.  访存受限 → **Memory Workload**：合并度、命中率、冗余流量；
4.  延迟受限 → **Occupancy** 与 **Warp State**；
5.  计算受限 → **指令组合**（是否用了 Tensor Core、FMA、混合精度）；
6.  修改代码 → 重新采集 → **对比**（`--baseline` 在 GUI 中对比两次报告），见《[VTune
    结果对比](/0106_Tools_Vtune_Compare)》的思路与《[基线](/0084_OPT_Method_Baseline)》。

## 注意事项

1.  **时钟锁定**：`ncu` 默认锁定 GPU 时钟到基础频率以保证可重复，所以**绝对耗时低于实际 boost
    下的运行**，用于相对比较与指标分析，不要拿来当真实耗时（`--clock-control
    none` 可关闭）；
2.  **缓存控制**：`--cache-control all`（默认）每次重放前**刷新缓存**，反映冷缓存；真实热缓存行为不同；
3.  **开销大**：`full` 集会多次重放，仅分析关键内核；
4.  **多 GPU/多进程**要用 `--target-processes all`；
5.  **权限**：访问性能计数器可能需要管理员权限或设置 `NVreg_RestrictProfilingToAdminUsers=0`；
6.  对 **Hopper/Blackwell** 等新架构，指标名称与分析区有所不同，以所用版本文档为准。

## 小结

  - Nsight Compute = **单个 CUDA 内核**的深度分析：**SOL、占用率、访存、warp
    停顿、指令、Roofline、源码行**；
  - 流程：**SOL 判断瓶颈类型 → 对应分析区深入 → 改代码 → 对比**；
  - 关键概念：**合并度、bank 冲突、寄存器溢出、停顿原因、占用率限制因素**；
  - 注意 **时钟锁定与缓存刷新**对绝对耗时的影响；配合 Nsight Systems 使用。

## Reference

  - [NVIDIA Nsight Compute](https://developer.nvidia.com/nsight-compute)
  - [Nsight Compute
    Documentation](https://docs.nvidia.com/nsight-compute/)
