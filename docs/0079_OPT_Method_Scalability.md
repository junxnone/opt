---
Title | OPT Method Scalability
-- | --
Created @ | `2026-11-30T10:08:47Z`
Updated @| `2026-11-30T10:08:47Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/79)

---
# Scalability

**可扩展性（Scalability）** 描述"增加资源（核数、机器数、数据量）时，性能能否按比例提升"。写出能在 1 个核上跑得快的代码不难，难的是**增加到 16、64、256 个核时依然高效**。本文说明可扩展性的度量（加速比、并行效率）、限制扩展的因素，以及如何定位扩展瓶颈。强弱扩展的区别见《[强扩展与弱扩展](/0142_PARA_Theory_Scaling)》，理论模型见《[并行计算理论](/0012_PARA_Theory)》。

## 度量

设用 $p$ 个处理单元完成固定任务的时间为 $T(p)$，则：

$$
S(p) = \frac{T(1)}{T(p)}, \qquad E(p) = \frac{S(p)}{p}
$$

其中：

- $S(p)$：**加速比**，理想情况为 $p$（线性加速）；
- $E(p)$：**并行效率**，理想为 1（100%）；效率下降说明有资源浪费在同步、通信、不均衡上；
- $T(1)$：单核（或最小规模）的运行时间，应使用**最优串行实现**作为基准，而不是并行代码的单线程版本，否则会虚高加速比。

```mermaid
flowchart LR
    A["加速比 S(p) 随 p 增加"] --> B["理想：直线 S=p"]
    A --> C["实际：逐渐偏离，变平甚至下降"]
```

图中：

- 理想的加速比是一条斜率为 1 的直线；
- 实际曲线会因为**串行部分、同步开销、通信、负载不均衡、共享资源（内存带宽、缓存）争用**而逐渐弯曲，甚至在核数过多时反而变慢。

## 限制可扩展性的因素

| 因素 | 表现 | 缓解方向 |
| -- | -- | -- |
| 串行部分（Amdahl） | 加速比有上限 $1/s$ | 减少串行比例、算法并行化 |
| 同步开销 | 锁、屏障随线程数增加而变贵 | 减少同步、无锁、局部归约，见《[锁竞争](/0158_PARA_Sync_LockContention)》 |
| 负载不均衡 | 部分线程空闲等待最慢者 | 动态调度、任务窃取，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》 |
| 内存带宽饱和 | 增加线程不再提速 | 提高算术强度、分块，见《[Mem Bandwidth](/0075_Mem_Bandwidth)》 |
| 缓存争用与伪共享 | 线程越多越慢 | 数据对齐与分离，见《[Cache Line](/0036_Mem_CacheLine)》 |
| NUMA 远端访问 | 跨插槽后效率骤降 | 绑核与 first-touch，见《[NUMA](/0072_Mem_NUMA)》 |
| 通信开销（分布式） | 节点数增加后通信占比上升 | 重叠计算与通信、减少通信量 |
| 频率与功耗 | 多核同时活跃时降频 | 评估时固定频率策略 |

表中三列：「因素」，在扩展曲线上的「表现」，「缓解方向」。

## 如何测量扩展性

```bash
# 逐步增加线程数，记录时间；绑核避免噪声
for t in 1 2 4 8 16 32; do
  OMP_NUM_THREADS=$t OMP_PROC_BIND=close OMP_PLACES=cores ./app
done
```

要点：

1. **固定问题规模**（强扩展）并记录 $T(p)$，计算 $S(p)$ 与 $E(p)$；
2. 线程数跨过**物理核数、超线程、NUMA 节点、插槽**边界时，曲线通常有拐点，要**分开解读**；
3. 多次重复，取中位数，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
4. 效率低于预期时用 VTune Threading / HPC 分析定位同步与不均衡，见《[Vtune Threading](/0065_Tools_Vtune_AT_Threading)》。

## 扩展到多机

跨节点扩展还要额外考虑：

- **通信模式**：点对点还是集合通信，见《[点对点通信](/0161_PARA_OpenMPI_PointToPoint)》；
- **网络带宽与延迟**：见硬件系列《[RDMA](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)》；
- **混合并行**：节点内用线程，节点间用 MPI，见《[MPI + OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)》。

## 小结

- 用**加速比与并行效率**度量扩展性，基准是最优串行实现；
- 限制来自**串行部分、同步、不均衡、带宽、缓存、NUMA、通信**；
- 测量时分段看曲线拐点，并用工具定位原因；
- 先在单节点内做到高效，再考虑多节点扩展。

## Reference

- [Amdahl's law - Wikipedia](https://en.wikipedia.org/wiki/Amdahl%27s_law)
- [Gustafson's law - Wikipedia](https://en.wikipedia.org/wiki/Gustafson%27s_law)

