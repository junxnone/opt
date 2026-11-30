-----

| Title     | Tools Advisor Vectorization                        |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:16:03Z`                             |
| Updated @ | `2026-11-30T10:16:03Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/108) |

-----

# Advisor Vectorization 分析

**Intel Advisor** 的 **Vectorization Advisor**
专门分析**循环的向量化**：哪些循环**已向量化、效果如何**，哪些**没有向量化、为什么**，以及**怎样改才能向量化**。它把编译器的向量化报告、运行时的耗时与访存模式结合起来，给出带优先级的建议。基础概念见《[SIMD](/0013_PARA_SIMD)》和硬件系列《[SIMD
原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)》，总览见《[Advisor](/0008_Tools_Advisor)》。

## 工作流程

``` mermaid
flowchart LR
    A["Survey<br/>找出耗时循环 + 向量化状态<br/>(编译器诊断)"] --> B["Trip Counts + FLOP<br/>循环迭代数与浮点运算量"]
    B --> C["Dependencies<br/>检查依赖是否阻碍向量化"]
    B --> D["Memory Access Patterns (MAP)<br/>访存步长与模式"]
    C --> E["给出建议"]
    D --> E
```

图中：

  - **Survey**：低开销采样，列出**按耗时排序的循环**，并标出每个循环是否向量化、使用的指令集和向量宽度、编译器给出的**未向量化原因**；
  - **Trip Counts + FLOP**：统计循环**迭代次数**（小迭代数不值得向量化或需要处理尾部）和**浮点运算量**；
  - **Dependencies**：对"编译器因**怀疑依赖**而不敢向量化"的循环，**运行时检查是否真有依赖**；若没有，可以用
    `#pragma omp simd`/`ivdep` 强制向量化；
  - **MAP（Memory Access
    Patterns）**：分析访存的**步长**：单位步长（连续）、固定步长（跨步）、不规则（gather/scatter）；
  - 最终为每个循环给出**建议**。

## 使用

``` bash
source /opt/intel/oneapi/setvars.sh
icpx -O2 -g -xHost -qopt-report=5 main.cpp -o app     # 编译器报告（ICX），或 GCC 的 -fopt-info-vec

advisor --collect=survey --project-dir=./adv -- ./app
advisor --collect=tripcounts --flop --project-dir=./adv -- ./app
advisor --collect=dependencies --project-dir=./adv --mark-up-list=main.cpp:42 -- ./app   # 对选中的循环
advisor --collect=map --project-dir=./adv --mark-up-list=main.cpp:42 -- ./app
advisor-gui ./adv
```

Dependencies 与 MAP 是**重量级**插桩分析，只对少数关键循环运行。

## Survey 结果解读

| 列/标记                                | 含义                                                                         |
| ----------------------------------- | -------------------------------------------------------------------------- |
| **Self Time / Total Time**          | 循环自身与含子调用的耗时，找 **Top 热点**                                                  |
| **Vectorized Loops**                | 已向量化的循环及**向量宽度（VL）**、使用的 ISA（SSE/AVX2/AVX-512）                             |
| **Efficiency（向量化效率）**               | 相对于理想加速（VL 倍）实际达到的比例；低说明有尾部、掩码、gather、对齐等损失                                |
| **Gain Estimate**                   | 估计的向量化加速比                                                                  |
| **Why No Vectorization?**           | 未向量化的原因（见下表）                                                               |
| **Traits**                          | 循环特征：Divisions、Type Conversions、Shuffles、Gathers、Masked、Peeled/Remainder 等 |
| **Vector Issues / Recommendations** | 具体的问题与建议                                                                   |

表中两列：「列/标记」，「含义」。

### 未向量化的常见原因与对策

| 原因                             | 说明                    | 对策                                                                                                                      |
| ------------------------------ | --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Assumed dependence（假定存在依赖）** | 编译器无法证明指针不重叠          | 用 **Dependencies 分析**确认，再加 `restrict`/`#pragma omp simd`/`ivdep`，见《[指针别名与 restrict](/0132_Loop_Vectorization_Restrict)》 |
| **真实的循环携带依赖**                  | 如 `a[i] = a[i-1] + x` | 改算法（如前缀和的并行化，见《[Scan](/0145_PARA_Patterns_Scan)》）、循环分裂                                                                  |
| **函数调用**                       | 循环体里调用不可内联的函数         | 内联、使用 SIMD 版本函数（`#pragma omp declare simd`），见《[内联](/0081_OPT_Compiler_Inline)》                                          |
| **控制流复杂**                      | 多分支、提前 `break`        | 改写成无分支/掩码形式，见《[Branchless 写法](/0120_OPT_Branch_Branchless)》《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》                            |
| **非单位步长/间接访问**                 | 访存跨步或 `a[idx[i]]`     | 改数据布局（AoS→SoA，见《[AoS 与 SoA](/0111_Mem_Layout_AoSSoA)》），或使用 gather，见《[Gather 与 Scatter](/0134_PARA_SIMD_GatherScatter)》  |
| **迭代数太少/不确定**                  | 迭代次数小于向量宽度            | 外层循环向量化或合并循环                                                                                                            |
| **混合数据类型**                     | 类型转换开销                | 统一数据类型                                                                                                                  |
| **未对齐**                        | 对齐假设失败                | 对齐数据，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》                                     |
| **编译器认为无收益**                   | 成本模型判断向量化更慢           | 用 `#pragma omp simd` 强制并实测                                                                                              |

表中三列：「原因」，「说明」，「对策」。

## 向量化效率

理想情况下，向量宽度为 $VL$ 的循环加速 $VL$ 倍。实际加速比通常更低：

$$ \\text{Efficiency} = \\frac{\\text{实际加速比}}{VL} $$

其中：

  - $VL$：向量通道数（FP32 在 AVX2 上为 8，AVX-512 上为 16，见硬件系列《[SIMD
    原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)》）；
  - 实际加速比：向量化版本相对标量版本的速度提升。

效率低的常见原因：**循环有尾部/剩余迭代（remainder）**、**使用掩码**、**gather/scatter**、**数据未对齐**、**内存带宽受限**（此时向量化再宽也没用，应结合《[Roofline
分析](/0107_Tools_Advisor_Roofline)》）。

## 小结

  - Vectorization Advisor 综合**编译器诊断 + 运行时数据**，指出**哪些热点循环没向量化、为什么、怎么改**；
  - 工具链：**Survey → Trip Counts + FLOP → Dependencies → MAP**；
  - 重点关注**假定依赖、非单位步长、控制流、函数调用**；
  - 向量化后要看**效率**，并用 Roofline 判断是否已被带宽限制。

## Reference

  - [Intel Advisor: Vectorization
    Advisor](https://www.intel.com/content/www/us/en/developer/tools/oneapi/advisor.html)
  - [OpenMP: SIMD Directives](https://www.openmp.org/specifications/)
