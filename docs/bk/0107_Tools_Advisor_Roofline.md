-----

| Title     | Tools Advisor Roofline                             |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:16:01Z`                             |
| Updated @ | `2026-11-30T10:16:01Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/107) |

-----

# Advisor Roofline 分析

**Intel Advisor** 的 **Roofline 分析**把程序中每个**循环和函数**画到 Roofline
图上：横轴是**算术强度**（每字节访存对应多少浮点运算），纵轴是**实际性能**（GFLOPS）。它直观告诉你：**每个热点离硬件上限还有多远、受限于算力还是带宽、优化该往哪个方向使劲**。Roofline
的理论见硬件系列《[Roofline
模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)》，Advisor
总览见《[Advisor](/0008_Tools_Advisor)》。

## Roofline 回顾

$$ P \\le \\min\\left(P\_{\\text{peak}},\\ I \\cdot
B\_{\\text{mem}}\\right) $$

其中：

  - $P$：可达性能，单位 GFLOPS；
  - $P\_{\\text{peak}}$：峰值算力（由核数、频率、向量宽度、FMA 决定）；
  - $I$：**算术强度**，单位 FLOP/Byte，等于运算次数除以访存字节数；
  - $B\_{\\text{mem}}$：内存带宽，单位 GB/s；
  - 两者相交处是**屏脊点** $I^\* = P\_{\\text{peak}}/B\_{\\text{mem}}$：$I \< I^*$
    时受**带宽**限制（斜线区），$I \> I^*$ 时受**算力**限制（平顶区）。

<!-- end list -->

``` mermaid
flowchart LR
    A["圆点：一个循环<br/>位置 = (算术强度, 实测 GFLOPS)"] --> B["离哪条'屋顶'近？"]
    B --> C["靠近斜线 → 带宽受限<br/>(优化数据局部性/减少访存)"]
    B --> D["靠近水平线 → 算力受限<br/>(向量化/FMA/并行)"]
    B --> E["离所有屋顶都远 → 其他瓶颈<br/>(依赖/分支/未向量化)"]
```

图中：每个循环是一个点，**点下方的空间**就是优化潜力；越靠近某条屋顶线，说明**已经接近该资源的上限**，再优化收益有限，要换方向（提高算术强度）。

## Advisor 的 Roofline 屋顶

Advisor 会**实测**机器的上限，画出多条屋顶线：

| 屋顶                         | 含义                            |
| -------------------------- | ----------------------------- |
| **L1 / L2 / L3 / DRAM 带宽** | 各级存储的带宽斜线；点落在哪条线附近，说明瓶颈在哪一级存储 |
| **Scalar Add Peak**        | 标量加法的峰值                       |
| **Vector Add Peak**        | 向量加法的峰值（SSE/AVX 等）            |
| **DP/SP Vector FMA Peak**  | 双/单精度向量 FMA 的峰值（最高的屋顶）        |
| **INT 屋顶**（部分版本）           | 整数运算峰值                        |

表中两列：「屋顶」，「含义」。点**低于 Scalar Add Peak** 通常说明**没有向量化**；介于 Vector Add Peak
与 FMA Peak 之间，说明未充分利用 FMA。

点的**大小与颜色**表示该循环占总时间的比例：**大而红的点是最值得优化的热点**。

## 使用方法

``` bash
source /opt/intel/oneapi/setvars.sh
# 一键流程：先做 Survey（找循环与耗时），再做 Trip Counts + FLOP（测浮点量与访存）
advisor --collect=roofline --project-dir=./adv -- ./app
# 或分步
advisor --collect=survey --project-dir=./adv -- ./app
advisor --collect=tripcounts --flop --project-dir=./adv -- ./app
# 生成报告 / 在 GUI 查看
advisor --report=roofline --project-dir=./adv
advisor-gui ./adv
```

注意：

  - 编译时加 `-g` 并使用与生产相同的优化选项（`-O2/-O3
    -march=...`），见《[编译优化选项](/0080_OPT_Compiler_Flags)》；
  - **Trip Counts + FLOP 阶段通过插桩统计浮点运算量与访存量，运行会明显变慢**（可能数倍到数十倍），所以建议先
    Survey 找到热点，再对**少量循环**做深入分析（用 `--mark-up-list` 或 `-loop-filter` 限定）；
  - 两阶段的结果合并才得到 Roofline 图，所以**输入与运行时长应保持一致**；
  - 也支持 **GPU Roofline**（`--profile-gpu`），分析 SYCL/OpenCL 内核，见《[Offload
    Modeling](/0109_Tools_Advisor_Offload)》。

## 解读与优化建议

| 点的位置                            | 诊断                   | 优化方向                                                                                                                                   |
| ------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 贴近 DRAM 斜线                      | **DRAM 带宽受限**        | 提高数据复用：分块（见《[Loop Tiling](/0125_Loop_Tiling)》）、融合（《[循环合并](/0063_Loop_Fusion)》）、压缩数据类型（《[紧凑数据类型](/0113_Mem_Layout_CompactTypes)》）、非临时存储 |
| 贴近 L2/L3 斜线                     | 缓存带宽/访问模式受限          | 改善局部性、减少冲突缺失、预取，见《[Mem Locality](/0110_Mem_Locality)》                                                                                  |
| 在 L1 斜线附近                       | 靠近 L1 带宽             | 减少 load/store，提高寄存器复用                                                                                                                  |
| 低于 Vector Add Peak，靠近 Scalar    | **未向量化**             | 见《[向量化报告](/0131_Loop_Vectorization_Report)》《[Vectorization 分析](/0108_Tools_Advisor_Vectorization)》                                     |
| 在 Vector Add Peak 与 FMA Peak 之间 | 未充分使用 FMA/满向量宽度      | 重写以产生 FMA，加宽向量，减少掩码/尾部                                                                                                                 |
| 离所有屋顶都远                         | 受**依赖链、分支、同步、对齐**等限制 | 用 VTune 微架构分析，见《[自顶向下排查](/0085_OPT_Method_TopDown)》                                                                                    |

表中三列：「点的位置」，「诊断」，「优化方向」。

## 注意

1.  屋顶是**机器上限**，实际程序达到上限的 50%–80% 就已经很好；
2.  **算术强度由算法与数据复用决定**：一个点沿水平方向右移 = 提高复用；
3.  多线程程序的屋顶与线程数相关，需要在分析时选对线程数；
4.  数据来自实测，**单精度与双精度**分别评估；
5.  屋顶只考虑浮点（或整数）运算，不适用于以控制流、指针追逐为主的程序。

## 小结

  - Advisor Roofline 把**每个循环**画到图上，对比**算力与各级带宽屋顶**；
  - 点的位置直接指出瓶颈类型与**优化潜力**；
  - 流程：**Survey → Trip Counts + FLOP → 看图 → 针对性优化 → 复测**；
  - 插桩分析较慢，先选热点再分析。

## Reference

  - [Intel
    Advisor](https://www.intel.com/content/www/us/en/developer/tools/oneapi/advisor.html)
  - Williams, Waterman, Patterson, *Roofline: An Insightful Visual
    Performance Model for Multicore Architectures*, CACM 2009
