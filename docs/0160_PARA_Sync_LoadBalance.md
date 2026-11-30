---
Title | PARA Sync LoadBalance
-- | --
Created @ | `2026-11-30T10:40:03Z`
Updated @| `2026-11-30T10:52:36Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/160)

---
# 负载均衡

并行程序的**完成时间由最慢的那个线程（或进程）决定**：所有线程在并行区域末尾的**屏障**处等待最慢者。如果各线程分到的工作量不同，先完成的线程就**白白空闲**，核数再多也无法转化为加速。**负载均衡（Load Balancing）** 就是让各个处理单元的工作量尽量相等，使它们**同时完成**。相关调度见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》《[Work Stealing](/0157_PARA_TBB_WorkStealing)》。

## 为什么重要

```mermaid
flowchart LR
    subgraph U["不均衡"]
        u1["线程 1：████████ 8"] 
        u2["线程 2：███ 3 （空闲等待 5）"]
        u3["线程 3：█████ 5 （空闲等待 3）"]
        u4["线程 4：██ 2 （空闲等待 6）"]
    end
    U --> T["总时间 = 8（最慢）"]
```

图中：四个线程总工作量 18，理想均衡每个 4.5，总时间应为 4.5；实际不均衡时总时间是 **8**，并行效率只有 $18/(4\times 8)=56\%$。

用**不均衡度**量化：

$$
\text{Imbalance} = \frac{\max_i t_i}{\bar t} - 1,\qquad
E = \frac{\bar t}{\max_i t_i}
$$

其中：

- $t_i$：第 $i$ 个线程的忙碌（计算）时间；
- $\bar t$：所有线程的平均忙碌时间；
- $\max_i t_i$：最忙线程的时间，决定并行区域的实际耗时；
- $E$：由负载不均衡造成的**并行效率上限**，$E=1$ 表示完全均衡；$\text{Imbalance}=0$ 同理。

例：平均 4.5、最大 8，$E = 56\%$，不均衡度 78%。

## 负载不均的来源

| 来源 | 说明 |
| -- | -- |
| **工作量本身不均匀** | 稀疏数据、不规则网格、图的度分布、树的深浅不一、条件分支不同（每个元素处理时间不同） |
| **静态划分不匹配** | 简单按下标均分，但前部的迭代更重（如三角形循环） |
| **数据依赖的计算量** | 迭代求解的收敛步数、搜索剪枝，在运行前不可预知 |
| **异构资源** | 大小核（P/E 核）、不同频率、CPU 与 GPU 混合，见硬件系列《[Thread Director](https://junxnone.github.io/xwiki/#/0364_Hardware_CPU_Hybrid_ThreadDirector)》 |
| **系统干扰** | 其他进程、中断、降频、热节流，使某些核变慢 |
| **NUMA/缓存差异** | 有的线程访问远端内存，更慢 |
| **通信/同步等待** | 分布式里等待邻居消息 |

表中两列：「来源」，「说明」。

## 发现

| 方法 | 做法 |
| -- | -- |
| **每线程计时** | 在并行区域里记录每个线程的起止时间或忙碌时间，计算 $\max/\bar t$ |
| **VTune Threading / HPC** | 直接显示**线程忙碌/空闲时间、自旋与等待**，见《[Vtune Threading](/0065_Tools_Vtune_AT_Threading)》《[Vtune HPC](/0066_Tools_Vtune_AT_HPC)》 |
| **CPU 利用率** | `mpstat -P ALL 1`：并行区域后半段只剩少数核忙，见《[vmstat mpstat pidstat](/0097_Tools_Linux_Vmstat)》 |
| **OpenMP 工具/OMPT**、`OMP_DISPLAY_*` | 屏障等待时间 |
| **MPI 剖析**（Intel Trace Analyzer、mpiP） | 各进程在 MPI_Wait/Barrier 的时间，等待时间长的是"等别人"的进程 |
| **扩展性测试** | 线程增加时效率下降，见《[Scalability](/0079_OPT_Method_Scalability)》 |

表中两列：「方法」，「做法」。

## 解决办法

### 1. 更细粒度的任务划分

任务数 **远多于** 线程数（如 10–100 倍），各任务大小有差异时，快的线程多领几个任务，慢的少领，**自然平衡**。粒度不能太细（调度开销），见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》的 parallel slackness。

### 2. 动态调度

| 方法 | 说明 |
| -- | -- |
| **OpenMP `schedule(dynamic/guided)`** | 运行时按需领取迭代块，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》 |
| **任务（`omp task`）、TBB** | **工作窃取**：空闲线程自动偷任务，见《[Work Stealing](/0157_PARA_TBB_WorkStealing)》《[parallel_for 与 parallel_reduce](/0154_PARA_TBB_ParallelFor)》 |
| **线程池 + 共享队列** | 生产者-消费者 |

表中两列：「方法」，「说明」。

### 3. 更合理的静态划分

当**工作量可预估**（如已知每行非零元个数）时，按**代价而不是数量**划分：

```text
前缀和 cost[i] = 前 i 个元素的总代价
把 [0, n) 切成 p 段，使每段代价 ≈ cost[n]/p   （用二分查找在前缀和上找切点）
```

典型应用：稀疏矩阵向量乘（按非零元个数而非行数均分）、图算法（按边数均分）。可以用《[Scan](/0145_PARA_Patterns_Scan)》计算前缀和。

### 4. 重新划分与迁移（分布式）

分布式程序可以周期性**测量每个进程的负载并迁移数据/任务**：

- **空间填充曲线**（Hilbert/Morton）划分、**图划分库**（METIS、Zoltan）；
- **自适应网格细化（AMR）** 后重新均衡；
- **任务迁移/动态负载均衡框架**（Charm++、HPX）；
- 代价：迁移本身有通信开销，要权衡频率。

### 5. 异构均衡

- 大小核：按核性能**加权**分配工作，或使用动态调度；
- CPU+GPU：按两者吞吐比例切分数据，或用任务队列让二者各取所需，见《[OpenMP Offload](/0024_PARA_OpenMP_Offload)》；
- 固定频率或隔离核，减少外部干扰，见《[OpenMP 绑核](/0027_PARA_OpenMP_BindCore)》。

### 6. 减少屏障

用 `nowait`、任务依赖替代全局屏障，让先完成的线程**继续执行后续独立工作**，而不是原地等待。

### 7. 合并/细分瓶颈任务

如果某个**单个任务**特别大（长尾任务），无论多好的动态调度也救不了：把它**拆成更小的子任务**（如递归切分），或**优先调度最大的任务**（LPT：最长处理时间优先）。

## 调度的权衡

| 方面 | 偏向均衡（动态/细粒度） | 偏向低开销与局部性（静态/粗粒度） |
| -- | -- | -- |
| 负载均衡 | **好** | 差 |
| 调度开销 | 高 | **低** |
| 缓存/NUMA 局部性 | 差（任务在核间迁移） | **好** |
| 适合 | 工作量不均、不可预测 | 工作量均匀 |

表中三列：「方面」，两种倾向。**先测量不均衡度**，只有确实不均衡时才付出动态调度的代价。

## 小结

- 并行时间由**最慢线程**决定，不均衡让 $E=\bar t/\max t$ 下降；
- 来源：**不均匀工作量、静态划分不当、异构、系统干扰、NUMA**；
- 发现：每线程计时、**VTune Threading**、MPI 剖析；
- 解决：**细粒度任务、动态调度/工作窃取、按代价静态划分、分布式重划分、异构加权、减少屏障、拆分长尾任务**，并平衡调度开销与局部性。

## Reference



- [OpenMP Specification: schedule clause](https://www.openmp.org/specifications/)
- [oneTBB 文档](https://oneapi-src.github.io/oneTBB/)

