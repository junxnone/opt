-----

| Title     | OPT TMA BadSpeculation                            |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:37Z`                            |
| Updated @ | `2026-11-30T10:09:37Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/91) |

-----

# Bad Speculation

在 **TMA** 中，**Bad Speculation（错误推测）** 指处理器**推测执行了本不该执行的指令**而浪费的发射槽位：这些
uop
要么被发射后最终**被丢弃**，要么在**流水线被冲刷（flush）后恢复**期间白白空转。最主要的来源是**分支预测失败**。整体框架见《[TMA](/0047_OPT_TMA)》。

## 推测执行与代价

现代 CPU 为了不让流水线等待分支结果，会**预测分支方向并提前执行**。预测正确则几乎没有代价；预测错误时：

``` mermaid
flowchart LR
    A["遇到分支<br/>预测为 '跳'"] --> B["推测执行 '跳' 路径的指令"]
    B --> C{"分支结果出来：<br/>预测对了吗？"}
    C -->|对| D["结果提交，无损失"]
    C -->|错| E["丢弃推测结果 · 冲刷流水线<br/>从正确地址重新取指"]
```

图中：

  - 分支结果在流水线较深处才能确定，之前**按预测路径继续取指、执行**；
  - 预测对：这些工作都有效；
  - 预测错：已经执行的推测指令作废，**冲刷流水线**并从正确路径重新开始，**代价约 15–20
    个周期**（取决于微架构，等于流水线深度）。

## TMA 中的分解

| 子类                     | 含义                                                                            |
| ---------------------- | ----------------------------------------------------------------------------- |
| **Branch Mispredicts** | 因分支（条件跳转、间接跳转、返回）预测失败造成的损失，**最常见**                                            |
| **Machine Clears**     | 因**机器清除**事件冲刷流水线：自修改代码、**内存序违例**（如 memory ordering nuke）、4K aliasing 误判、浮点辅助等 |

表中两列：子类，含义。

## 代价估算

$$ \\text{损失周期} \\approx N\_{\\text{mis}} \\times C\_{\\text{pen}} $$

其中：

  - $N\_{\\text{mis}}$：分支预测失败次数（`branch-misses` 计数器）；
  - $C\_{\\text{pen}}$：每次失败的平均惩罚，约 15–20 个周期；
  - 例：每秒 $10^8$ 次预测失败，惩罚 17 周期，在 3 GHz 下占用 $1.7\\times10^9$ 周期，**约 57%
    的时间白白浪费**，说明分支误判是主瓶颈。

更详细的代价分析见《[分支预测失败代价](/0119_OPT_Branch_Misprediction)》。

## 如何诊断

``` bash
perf stat -e branches,branch-misses ./app            # 预测失败率
perf stat --topdown -a -- sleep 10                   # TMA 顶层：Bad Speculation 占比
perf record -e branch-misses:pp ./app && perf report # 哪些分支预测失败最多（PEBS 精确采样）
```

判断：

  - **分支预测失败率**（`branch-misses / branches`）通常应低于
    1%–2%；排序后数据依赖的分支（如对随机数据的 `if
    (x > threshold)`）会达到 20%–50%；
  - TMA 中 **Bad Speculation 占比高**（\>10%）才值得处理；
  - 配合 VTune Microarchitecture 分析定位到源码行，见《[Vtune
    Microarchitecture](/0058_Tools_Vtune_AT_Microarchitecture)》。

## 典型成因与优化

| 成因                         | 优化                                                                                                                |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **数据依赖、难以预测的分支**（如对随机数据比较） | **无分支写法**：条件移动 `cmov`、算术掩码、SIMD 掩码选择，见《[Branchless 写法](/0120_OPT_Branch_Branchless)》                              |
| **有规律但预测器学不会的模式**          | 先对数据排序/分区，使分支方向连续                                                                                                 |
| **多路分支（switch）与间接跳转**      | 查表替代分支，见《[查表替代分支](/0122_OPT_Branch_LookupTable)》；减少虚调用                                                            |
| **循环出口**                   | 固定次数循环展开，见《[Loop Unrolling](/0123_Loop_Unrolling)》                                                                |
| **冷分支污染预测器**               | `likely/unlikely` 与 PGO 布局，见《[likely 与 unlikely](/0121_OPT_Branch_LikelyUnlikely)》《[PGO](/0082_OPT_Compiler_PGO)》 |
| **机器清除：自修改代码、内存序违例**       | 避免 JIT 重写正在执行的页；减少线程间对相邻数据的争用（伪共享可诱发内存序清除，见《[Cache Line](/0036_Mem_CacheLine)》）                                   |

表中两列：「成因」，「优化」。

## 经典实验

对一个数组求和其中大于 128 的元素：

``` cpp
for (int i = 0; i < N; ++i) if (a[i] >= 128) sum += a[i];
```

  - 数据**随机**时，分支预测失败率约 50%，耗时较长；
  - 先对 `a` **排序**后，分支方向连续，预测几乎全对，常常快数倍；
  - 改写成无分支形式 `sum += (a[i] >= 128) * a[i]` 后，两种数据速度相同。

（注意：编译器可能自动把简单分支转成 `cmov`，需看汇编确认，见《[编译优化选项](/0080_OPT_Compiler_Flags)》。）

## 小结

  - Bad Speculation = **推测执行的工作被丢弃**，主要来自**分支预测失败**，次要是**机器清除**；
  - 每次失败约损失 **15–20 周期**；
  - 用 `branch-misses` 与 **TMA** 诊断；
  - 手段：**无分支化、数据排序、查表、减少间接跳转、PGO**。

## Reference

  - [Intel 64 and IA-32 Architectures Optimization Reference
    Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
  - Agner Fog, *The microarchitecture of Intel, AMD and VIA CPUs*
