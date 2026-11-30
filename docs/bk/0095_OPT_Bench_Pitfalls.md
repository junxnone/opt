-----

| Title     | OPT Bench Pitfalls                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:50Z`                            |
| Updated @ | `2026-11-30T10:09:50Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/95) |

-----

# Microbenchmark 陷阱

**微基准（Microbenchmark）**
测量一小段代码（一个函数、一个循环）的性能。它方便、可重复，但也**极容易测出错误的结论**：编译器可能把你要测的代码整个删掉，缓存状态让结果过于乐观，频率变化让数字漂移。本文总结最常见的陷阱及对应的规避方法。工具使用见《[Google
Benchmark](/0094_OPT_Bench_GoogleBenchmark)》，统计方法见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》。

## 陷阱一览

| \# | 陷阱              | 后果                               | 规避                                                                                              |
| -- | --------------- | -------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1  | **死代码消除**       | 结果没被使用，编译器把被测代码整个删掉，测出 0 ns      | `DoNotOptimize`、把结果写入 `volatile`/输出                                                             |
| 2  | **常量折叠**        | 输入是编译期常量，被测函数在编译期算完              | 输入来自运行时（随机数、命令行参数、`DoNotOptimize` 包住的变量）                                                        |
| 3  | **循环外提（LICM）**  | 被测表达式与循环无关，被移到循环外只算一次            | 让输入依赖循环变量，见《[Loop Invariant Code Motion](/0127_Loop_InvariantMotion)》                           |
| 4  | **计时开销**        | 被测操作只有几 ns，计时调用本身就几十 ns          | 对**多次迭代整体计时**再除以次数                                                                              |
| 5  | **冷启动**         | 首次运行含缺页、缓存缺失、JIT、动态链接            | **预热**并丢弃首批结果                                                                                   |
| 6  | **缓存过于乐观**      | 小输入反复使用，永远命中 L1，高估真实性能           | 使用接近真实的**工作集大小**，扫描多种规模，见《[工作集](/0110_Mem_Locality)》                                            |
| 7  | **分支预测过于乐观**    | 重复相同输入，预测器完全记住模式                 | 用随机/真实分布的输入，见《[Bad Speculation](/0091_OPT_TMA_BadSpeculation)》                                  |
| 8  | **频率漂移**        | Turbo/降频/温度造成时间随运行时间漂移           | 固定性能调节器，交替运行 A/B，见《[Turbo 与功耗](https://junxnone.github.io/xwiki/#/0358_Hardware_CPU_Frequency)》 |
| 9  | **噪声**          | 后台进程、中断、迁移                       | 绑核、关闭无关负载，多次重复取中位数                                                                              |
| 10 | **内存对齐与地址偶然性**  | 数据对齐、4K aliasing、栈地址不同导致 ±10% 波动 | 多次运行、变化布局测试，见《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》          |
| 11 | **测错了东西**       | 把数据准备、内存分配时间也算进去                 | 准备放在计时外                                                                                         |
| 12 | **单一输入**        | 只在一个规模测，看不出缩放行为                  | 参数化多组输入                                                                                         |
| 13 | **多线程测试忽略同步开销** | 线程创建/启动/屏障被混入                    | 线程池复用，测稳态                                                                                       |
| 14 | **编译选项不同**      | Debug 与 Release、`-march` 不一致     | 用与生产相同的选项，见《[编译优化选项](/0080_OPT_Compiler_Flags)》                                                 |

表中四列：序号，「陷阱」，「后果」，「规避」。

## 示例：被优化掉的基准

``` cpp
// 错误：result 没有被使用，整个循环可能被删除
for (int i = 0; i < N; ++i) { int r = compute(i); }

// 正确：用 DoNotOptimize 使结果"被使用"
for (int i = 0; i < N; ++i) { int r = compute(i); benchmark::DoNotOptimize(r); }
```

怀疑被优化时，**看汇编**（[Compiler
Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)）确认计算还在；或者测得的**每次迭代耗时远小于
1 ns**（低于几个周期）就应当怀疑。

## 示例：缓存过于乐观

``` cpp
// 反复访问同一个 4 KB 数组，永远在 L1，速度惊人
for (auto _ : state) sum(arr_4KB);
// 真实应用的数据是 1 GB，需要从 DRAM 取
```

扫描输入规模 `->Range(1<<10, 1<<28)` 并观察**性能随工作集的"台阶"**：台阶位置对应 L1/L2/L3/DRAM
容量，见《[Mem
Locality](/0110_Mem_Locality)》《[内存带宽](/0075_Mem_Bandwidth)》。

## 示例：测量单次的阈值

高精度计时器（`std::chrono::steady_clock`）调用本身约 20–30 ns，`rdtsc` 约 20 个周期，且
`rdtsc`
可能被乱序执行"提前"或"滞后"，需要配合序列化指令（`lfence`/`rdtscp`）。**对于小于微秒的操作，应整体计时再平均**，而不是对单次计时，见硬件系列《[定时器与
TSC](https://junxnone.github.io/xwiki/#/0427_Hardware_CPU_Timer)》。

## 检查清单

在相信一个微基准的结果之前：

1.  汇编里被测代码还在吗？
2.  每次迭代耗时是否合理（不低于几个周期）？
3.  输入规模与分布是否接近真实？
4.  是否预热、多次重复，中位数与波动是多少？
5.  编译选项、频率策略、绑核是否固定并记录？
6.  是否和真实应用的剖析结果一致（微基准的收益在真实程序里能否体现）？

最后一点最重要：**微基准提升 30% 不等于应用提升
30%**，应以真实负载的端到端结果为准，并回到《[基线](/0084_OPT_Method_Baseline)》验证。

## 小结

  - 微基准常见陷阱：**死代码消除、常量折叠、循环外提、计时开销、冷启动**；
  - 以及**缓存/分支预测过于乐观、频率漂移、噪声、对齐偶然性**；
  - 用 `DoNotOptimize`、参数化规模、预热、重复、固定环境来规避；
  - 看汇编、与真实负载对照，不要孤立地相信微基准。

## Reference

  - Chandler Carruth, *Benchmarking Software and CPU Microarchitectural
    Analysis* (CppCon 2015)
  - [Google Benchmark: Preventing
    Optimization](https://github.com/google/benchmark/blob/main/docs/user_guide.md#preventing-optimization)
