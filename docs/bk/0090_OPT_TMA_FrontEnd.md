-----

| Title     | OPT TMA FrontEnd                                  |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:34Z`                            |
| Updated @ | `2026-11-30T10:09:34Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/90) |

-----

# Front-End Bound

在 **TMA（自顶向下微架构分析）** 中，**Front-End Bound（前端受限）**
指处理器的**后端有空闲能力，却因为前端供不上指令**而浪费的发射槽位占比。前端负责**取指、译码、把微操作（uop）送入后端**；前端供应不足时，再强的后端也只能等待。整体框架见《[TMA](/0047_OPT_TMA)》和《[自顶向下排查](/0085_OPT_Method_TopDown)》。

## 前端结构

``` mermaid
flowchart LR
    BP["分支预测器 BPU<br/>决定下一取指地址"] --> IC["指令缓存 L1I / iTLB<br/>取指令字节"]
    IC --> DEC["译码器<br/>x86 指令 → uop"]
    DEC --> UOP["uop 缓存 (DSB)<br/>循环流检测器 (LSD)"]
    UOP --> Q["uop 队列"] --> BE["后端：重命名 / 调度 / 执行"]
    BP --> UOP
```

图中：

  - **分支预测器**决定下一步从哪取指；预测错了要冲刷流水线，见《[Bad
    Speculation](/0091_OPT_TMA_BadSpeculation)》；
  - 指令从 **L1 指令缓存（L1I）** 取出，依赖 **iTLB** 做地址翻译；
  - **译码器**把复杂的 x86 指令拆成 uop，**译码带宽有限且代价高**；
  - **uop 缓存（DSB，Decoded Stream Buffer）** 保存已译码的
    uop，命中时可以绕过译码器，带宽更高；**LSD**
    可以在很小的循环里直接重放 uop；
  - 前端每个周期向后端送的 uop 数有上限（如 6–8 个）。

硬件细节见《[前端与后端](https://junxnone.github.io/xwiki/#/0361_Hardware_CPU_FrontBack)》。

## TMA 中的分解

Front-End Bound 再分为：

| 子类                        | 含义                      | 常见原因                                                      |
| ------------------------- | ----------------------- | --------------------------------------------------------- |
| **Fetch Latency Bound**   | 前端**一个 uop 也没送出来**（停顿）  | I-Cache 缺失、iTLB 缺失、分支预测后重定向（BTB 缺失）、MS-ROM 切换、DSB/MITE 切换 |
| **Fetch Bandwidth Bound** | 前端送了 uop，但**不足以填满发射宽度** | 译码带宽受限（DSB 未命中走传统译码 MITE）、指令太复杂（微码）、取指对齐/分支过密             |

表中三列：子类、含义、常见原因。

## 如何诊断

``` bash
# Intel：perf 的 topdown 视图
perf stat --topdown -a -- sleep 10
# 更详细的层次（需要 pmu-tools）
./toplev.py -l2 --no-desc -- ./app
```

关注：

  - **Frontend Bound 占比高**（如超过 20%–30%）才值得继续；
  - 再看 **Fetch Latency**（是否 I-Cache/iTLB 缺失）与 **Fetch Bandwidth**（是否 DSB
    命中低）；
  - 辅助计数器：`L1-icache-load-misses`、`iTLB-load-misses`、`idq.dsb_uops` 与
    `idq.mite_uops` 的比例。

工具使用见《[toplev](/0104_OPT_TMA_Toplev)》和《[Vtune
Microarchitecture](/0058_Tools_Vtune_AT_Microarchitecture)》。

## 典型成因与优化

| 成因            | 现象                       | 优化                                                                                                         |
| ------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **代码体积过大**    | 热代码超出 L1I（通常 32 KB）与 DSB | 减小热路径代码；避免过度内联与展开，见《[内联](/0081_OPT_Compiler_Inline)》；`-Os` 编译冷函数                                           |
| **热冷代码混杂**    | 冷分支占用取指带宽                | PGO 与热冷分区，见《[PGO](/0082_OPT_Compiler_PGO)》；`__builtin_expect`，见《[likely](/0121_OPT_Branch_LikelyUnlikely)》 |
| **iTLB 缺失**   | 代码分散在很大地址范围              | 代码大页、函数排序（`-ffunction-sections` + 链接顺序）、BOLT/PGO 布局                                                        |
| **间接跳转/虚调用多** | BTB 缺失，预测慢               | 减少虚调用，去虚化，见《[LTO](/0083_OPT_Compiler_LTO)》                                                                 |
| **复杂指令/微码**   | 译码带宽不足                   | 避免使用微码指令（如某些字符串指令），改用简单指令序列                                                                                |
| **分支密度过高**    | 取指每周期受分支数限制              | 减少分支，见《[Branchless](/0120_OPT_Branch_Branchless)》                                                          |
| **JIT/解释器**   | 代码缓存抖动                   | 提高代码局部性，使用超级指令                                                                                             |

表中三列：「成因」，「现象」，「优化」。

## 一个思路

1.  先确认 Front-End Bound 确实是**主要瓶颈**（不是 Backend Bound）；
2.  判断是**延迟**（缺失）还是**带宽**；
3.  若是代码体积相关：用 `size`、`perf` 看热点函数大小，缩小热代码或使用 PGO/BOLT 重排布局；
4.  改动后重新测量 TMA 与时间，对比基线，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - Front-End Bound = **指令供应跟不上后端**，分为 **Fetch Latency**（缺失停顿）与 **Fetch
    Bandwidth**（译码/uop 带宽）；
  - 常见于**大代码体积、热冷混杂、虚调用、分支过密**的程序（编译器、数据库、解释器）；
  - 用 **TMA/toplev + I-Cache、iTLB、DSB 计数器**诊断；
  - 手段：**PGO、代码布局、缩小热代码、减少间接调用**。

## Reference

  - [Intel 64 and IA-32 Architectures Optimization Reference
    Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
  - Ahmad Yasin, *A Top-Down Method for Performance Analysis and
    Counters Architecture*, ISPASS 2014
