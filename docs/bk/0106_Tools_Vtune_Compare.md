-----

| Title     | Tools Vtune Compare                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:58Z`                             |
| Updated @ | `2026-11-30T10:15:58Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/106) |

-----

# VTune 结果对比 Compare

优化的闭环是"**改动 → 复测 → 对比**"。VTune
提供了**结果对比（Compare）**功能：把**两次分析结果**（如优化前后、两个版本、两台机器）并排或做差，**直接显示每个函数、每个指标的变化**，免去人工对表的麻烦。使用前请确认两次采集的**分析类型、环境与输入一致**，见《[基线](/0084_OPT_Method_Baseline)》。

## 什么时候用

| 场景             | 说明                          |
| -------------- | --------------------------- |
| **优化前后**       | 验证某个改动是否降低了热点函数的耗时、改善了微架构指标 |
| **版本回归**       | 新版本变慢了，对比新旧版本找出变慢的函数        |
| **不同输入/规模**    | 小输入与大输入下热点的变化               |
| **不同机器/配置**    | 两种 CPU、线程数、编译选项下的差异         |
| **一次运行中的不同阶段** | 在同一结果中比较时间区间（用时间线筛选）也有类似用途  |

表中两列：「场景」，「说明」。

## 前提：保证可比

对比要有意义，两次采集必须：

1.  **相同的分析类型**（都是 Hotspots，或都是 Microarchitecture
    Exploration），见《[分析类型总览](/0062_Tools_Vtune_AT)》；
2.  **相同的工作负载与输入**，运行时长相近（否则按样本数的绝对值对比没有意义，应使用**占比**或**每次迭代**归一化）；
3.  **相同的运行环境**：频率策略、线程数/绑核、编译选项（`-g` 一致）；
4.  **符号可用**，两次结果中函数名才能对应，见《[符号与源码关联](/0105_Tools_Vtune_Source)》；
5.  关键指标（如 CPU
    Time）有**重复多次的噪声基线**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》。

## 图形界面中的 Compare

1.  打开其中一个结果，点击工具栏的 **Compare Results**（或在结果导航里选择 **Compare**）；
2.  选择 **Result 1（基准）** 和 **Result 2（对比）**；
3.  视图会在每个函数/模块旁列出两个结果的指标以及 **Difference（差值）**：
      - 例如函数 `compute` 在 Result 1 为 12.3 s，Result 2 为 8.1 s，Difference 为
        −4.2 s；
4.  可以按差值排序，**快速找到变化最大的函数**；
5.  其他视图（Bottom-up、Caller/Callee、Top-down Tree、Source）都支持对比显示。

## 命令行对比

``` bash
# 采集两次结果
vtune -collect hotspots -result-dir r_old -- ./app_old
vtune -collect hotspots -result-dir r_new -- ./app_new

# 生成对比报告
vtune -report hotspots -r r_new -r2 r_old -group-by function      # 以 r_new 对比 r_old
vtune -report hotspots -result-dir r_new -r2 r_old -format csv -report-output diff.csv
```

（命令行选项在不同版本略有差异，`vtune -help report` 可查看。）命令行适合集成到脚本与 CI，见《[Vtune
CommandLine Mode](/0007_Tools_Vtune_CommandLine)》。

## 解读对比结果

| 变化                           | 可能含义                      |
| ---------------------------- | ------------------------- |
| 目标函数耗时下降、总时间下降               | 优化有效                      |
| 目标函数耗时下降，**另一个函数上升**         | 瓶颈转移，或开销被转移到别处（如把计算挪到调用者） |
| 函数耗时不变，**CPI 下降**或**缓存缺失下降** | 微架构层面改善（如数据布局优化）          |
| 总时间下降但**样本数相近**              | 运行时长不同，需要归一化比较            |
| 出现**新函数**                    | 内联策略改变、新增调用、模板实例化不同       |
| 函数名对不上                       | 符号不一致或重命名，需要对齐符号          |

表中两列：「变化」，「可能含义」。重点关注**总体耗时**（用户关心的指标）与**主要热点的变化**，不要只盯某个局部指标。

## 与其他对比方式配合

  - **差分火焰图**：对 perf 数据做差，红蓝着色，见《[火焰图](/0099_Tools_Linux_FlameGraph)》；
  - **Advisor 的版本对比**：Roofline 在优化前后位置的移动，见《[Roofline
    分析](/0107_Tools_Advisor_Roofline)》；
  - **基准测试框架的对比**：Google Benchmark 的 `compare.py`，见《[Google
    Benchmark](/0094_OPT_Bench_GoogleBenchmark)》。

## 小结

  - VTune Compare 把**两次结果逐函数、逐指标作差**，快速验证优化与定位回归；
  - 前提是**相同分析类型、负载、环境与符号**；
  - 同时看**总体耗时、热点转移与微架构指标**；
  - 可通过命令行（`-r2`）自动化，纳入回归流程。

## Reference

  - [Intel VTune Profiler User
    Guide](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/current/overview.html)
