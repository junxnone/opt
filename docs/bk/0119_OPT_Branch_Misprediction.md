-----

| Title     | OPT Branch Misprediction                           |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:59Z`                             |
| Updated @ | `2026-11-30T10:20:59Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/119) |

-----

# 分支预测失败代价

**分支**（`if`、循环条件、`switch`、虚函数调用、函数返回）是程序控制流的基础，但对现代**深流水线**处理器来说，分支是个麻烦：在分支结果出来之前，CPU
不知道下一条该取哪里的指令。为了不空等，CPU
会**预测**分支方向并推测执行；**预测错了就要付出代价**。本文说明代价从哪来、有多大、哪些分支难以预测。TMA
视角见《[Bad
Speculation](/0091_OPT_TMA_BadSpeculation)》，硬件结构见硬件系列《[分支预测](https://junxnone.github.io/xwiki/#/0219_Hardware_CPU_BP)》《[流水线](https://junxnone.github.io/xwiki/#/0359_Hardware_CPU_Pipeline)》。

## 代价从哪来

``` mermaid
flowchart LR
    F["取指"] --> D["译码"] --> R["重命名/发射"] --> E["执行（分支在此解析）"] --> W["退休"]
    E -. "预测错：冲刷 F/D/R 中的错误指令" .-> F
```

图中：

  - 分支在**执行阶段**才知道真实方向，而取指在流水线的最前面，**两者相隔十几个周期**；
  - 预测**错误**时，流水线里已经取指/译码/发射的**错路径指令全部作废**（冲刷），并从正确地址重新取指，期间后端几乎无事可做；
  - 代价约等于**流水线前端到分支执行的深度**，现代 x86 约 **15–20 个周期**（有 uop 缓存命中时略低），ARM
    小核较短。

用一个简单模型估算平均每条指令的额外周期：

$$ \\text{CPI}*{\\text{branch}} = f*{b} \\cdot m \\cdot C\_{\\text{pen}}
$$

其中：

  - $f\_b$：分支指令占全部指令的比例（典型整数程序 15%–25%）；
  - $m$：分支预测失败率（`branch-misses / branches`）；
  - $C\_{\\text{pen}}$：每次失败的惩罚周期数（约 15–20）；
  - 例：$f\_b=0.2$、$m=0.05$、$C\_{\\text{pen}}=17$，则
    $\\text{CPI}\_{\\text{branch}}=0.17$，在 IPC 接近
    3（CPI≈0.33）的程序里，**相当于损失约 1/3 的性能**。

失败率 $m$ 即使只有几个百分点也很可观，因为 $C\_{\\text{pen}}$ 很大。

## 哪些分支好预测，哪些难

| 类型                              | 预测难度  | 说明                                     |
| ------------------------------- | ----- | -------------------------------------- |
| **循环回边**（`for` 的条件）             | 易     | 绝大多数时候"继续循环"，仅退出时失败一次                  |
| **总是同一方向的分支**（错误检查、断言）          | 易     | 几乎总不触发                                 |
| **有固定模式的分支**（如每 4 次一次）          | 较易    | 现代预测器（TAGE 等）能学习历史模式                   |
| **依赖随机/不可预测数据的分支**              | **难** | 如 `if (data[i] > 128)` 对随机数据，失败率接近 50% |
| **间接跳转**（虚调用、`switch` 跳转表、函数指针） | 难     | 需要预测**目标地址**（BTB/间接预测器），目标多变时失败率高      |
| **函数返回**                        | 易     | 返回地址栈（RAS）预测，但**递归过深或栈不匹配**会失效         |

表中三列：「类型」，「预测难度」，「说明」。

## 测量

``` bash
perf stat -e branches,branch-misses ./app                    # 分支总数与预测失败数
perf stat -e br_misp_retired.all_branches,instructions ./app # Intel 精确事件（名称随型号）
perf record -e branch-misses:pp ./app && perf annotate      # 定位到最常失败的分支（需要 PEBS 精确事件）
```

经验阈值：`branch-misses/branches` 低于 1% 通常没问题，超过 5% 值得关注；还要结合分支占比与总时间，用 TMA
判断是否真是瓶颈，见《[toplev](/0104_OPT_TMA_Toplev)》。

## 经典例子：排序数据与随机数据

``` cpp
// data 是 [0,255] 的随机整数
long long sum = 0;
for (int i = 0; i < N; ++i)
    if (data[i] >= 128) sum += data[i];
```

  - `data` **随机**：分支近乎 50% 随机，预测失败率约 50%，速度很慢；
  - `data` **先排序**：前半不满足、后半满足，分支方向连续变化一次，预测几乎全对，常快 **3–6 倍**；
  - 改写成无分支形式后与数据是否有序无关，见《[Branchless 写法](/0120_OPT_Branch_Branchless)》。

（编译器有时自动把这类分支变成条件移动，实际结果要看汇编与 `-O`
级别，见《[编译优化选项](/0080_OPT_Compiler_Flags)》。）

## 降低分支预测失败代价的手段

| 手段              | 说明                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------ |
| **消除分支**        | 无分支算术/条件移动/SIMD 掩码，见《[Branchless 写法](/0120_OPT_Branch_Branchless)》                         |
| **改变数据，使分支可预测** | 排序、分区（先把满足条件的元素聚在一起再处理）                                                                    |
| **查表替代分支**      | 用数组下标代替 `if/switch` 链，见《[查表替代分支](/0122_OPT_Branch_LookupTable)》                            |
| **改变代码结构**      | 把常见情况放在前面、减少嵌套，用 `likely/unlikely`，见《[likely 与 unlikely](/0121_OPT_Branch_LikelyUnlikely)》 |
| **循环展开**        | 减少循环边分支次数，见《[Loop Unrolling](/0123_Loop_Unrolling)》                                        |
| **去虚化/减少间接跳转**  | 模板、CRTP、`final`、按类型分批处理                                                                    |
| **PGO**         | 依据实测概率布局与优化，见《[PGO](/0082_OPT_Compiler_PGO)》                                               |
| **减少数据依赖的分支数量** | 把多个条件合并成一次判断（位运算合并）                                                                        |

表中两列：「手段」，「说明」。

## 注意

  - **无分支并不总是更快**：把分支变成无分支算术，会让两条路径都执行，引入**数据依赖**，如果分支本来就**高度可预测**，反而更慢；
  - 判断依据是**实测的预测失败率**，不是直觉；
  - 预测器很聪明，**重复输入会被"记住"**，微基准里反复使用同一数据会严重低估分支代价，见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》。

## 小结

  - 分支预测失败会**冲刷流水线**，惩罚约 **15–20 周期**；
  - 代价 $\\approx f\_b\\cdot m\\cdot C\_{\\text{pen}}$，**失败率小也很可观**；
  - **数据相关的随机分支、间接跳转**最难预测；
  - 手段：**消除分支、使数据可预测、查表、PGO**，并用 `branch-misses` 与 TMA 判断是否值得。

## Reference

  - Agner Fog, [The microarchitecture of Intel, AMD and VIA
    CPUs](https://www.agner.org/optimize/microarchitecture.pdf)
  - [Stack Overflow: Why is processing a sorted array faster than an
    unsorted array?](https://stackoverflow.com/questions/11227809)
