-----

| Title     | OPT Method TopDown                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:07Z`                            |
| Updated @ | `2026-11-30T10:09:07Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/85) |

-----

# 自顶向下排查

性能问题千头万绪，**盲目地看各种指标很容易迷失**。**自顶向下（Top-Down）排查**的思路是：**从最粗的层面开始，逐级缩小范围**，每一层只回答一个问题——"时间主要花在哪个大类？"——然后只深入占比最大的那一类。这样每一步都有明确的方向，不会陷入无关细节。

## 层层缩小

``` mermaid
flowchart TB
    A["1 整机层<br/>CPU / 内存 / 磁盘 / 网络 哪个资源饱和？"] --> B["2 进程层<br/>哪个进程/线程占用？"]
    B --> C["3 函数层<br/>哪些函数是热点？(采样剖析)"]
    C --> D["4 微架构层<br/>前端 / 后端 / 分支 / 退休？(TMA)"]
    D --> E["5 具体原因<br/>缓存缺失 / 访存带宽 / 分支预测 / 向量化不足"]
```

图中：

  - **整机层**：用 `top`、`vmstat`、`iostat` 判断瓶颈资源（见《[USE
    方法](/0086_OPT_Method_USE)》）；
  - **进程/线程层**：找出具体进程和忙碌线程（见《[top 与 htop](/0096_Tools_Linux_Top)》）；
  - **函数层**：用采样工具找出热点函数（见《[火焰图](/0099_Tools_Linux_FlameGraph)》）；
  - **微架构层**：对热点用 **TMA 自顶向下微架构分析**判断是哪一类瓶颈（见《[TMA](/0047_OPT_TMA)》）；
  - **具体原因层**：映射到具体优化手段。

每层向下之前先问"这一层是不是主要瓶颈"，**不是就不往下钻**。

## TMA 的自顶向下

TMA（Top-down Microarchitecture Analysis）把流水线的每个发射槽位分为四类：

$$ \\text{Frontend Bound} + \\text{Bad Speculation} + \\text{Retiring} +
\\text{Backend Bound} = 100% $$

其中：

  - **Frontend Bound**：前端无法供给足够的指令（取指、译码问题），见《[Front-End
    Bound](/0090_OPT_TMA_FrontEnd)》；
  - **Bad Speculation**：推测执行做了无用功（分支预测失败），见《[Bad
    Speculation](/0091_OPT_TMA_BadSpeculation)》；
  - **Retiring**：有效退休的指令，越高越好；
  - **Backend Bound**：后端资源受限，进一步分为 **Memory Bound**（访存）与 **Core
    Bound**（执行单元/依赖）。

先看四类哪类占比大，再沿该分支继续展开（如 Backend Bound → Memory Bound → L3/DRAM
Bound）。工具见《[toplev](/0104_OPT_TMA_Toplev)》。

## 每一层用什么工具

| 层       | 问题         | 工具                                                                                               |
| ------- | ---------- | ------------------------------------------------------------------------------------------------ |
| 整机      | 哪个资源饱和     | `top`、`vmstat`、`mpstat`、`iostat`、`sar`，见《[vmstat mpstat pidstat](/0097_Tools_Linux_Vmstat)》      |
| 进程/线程   | 谁在用        | `top -H`、`pidstat -t`                                                                            |
| 系统调用/阻塞 | 是否在等 I/O、锁 | `strace`（《[strace](/0098_Tools_Linux_Strace)》）、off-CPU 分析（《[off-CPU](/0100_Tools_Linux_OffCPU)》） |
| 函数热点    | 时间在哪       | `perf record`、VTune Hotspots、火焰图                                                                 |
| 微架构     | 为什么慢       | VTune Microarchitecture、`perf stat --topdown`、`toplev`                                           |
| 访存细节    | 哪个数据结构     | VTune Memory Access、`perf mem`、cachegrind                                                        |

表中三列：「层」，要回答的「问题」，「工具」。

## 一个示例流程

1.  现象：服务吞吐只有预期一半；
2.  `top`：CPU 利用率仅 40%，说明**不是 CPU 饱和**；
3.  `vmstat`/`iostat`：磁盘等待高 → 等 I/O；或 `off-CPU` 发现大量时间在锁上；
4.  若 CPU 利用率 100%：火焰图找到热点函数；
5.  热点函数用 TMA 分析：Backend Bound → Memory Bound → DRAM Bound，说明被内存带宽/延迟拖累；
6.  对应优化：改善数据布局、提高局部性、预取，见《[Mem Locality](/0110_Mem_Locality)》。

## 原则

  - **先宽后窄**：先排除大类，再深入；
  - **用数据而非直觉**：每一步有指标支撑；
  - **只关注主要占比**：优化占 5% 的部分最多提升 5%，参考 Amdahl 定律；
  - **验证假设**：改动后重新测量，回到《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 自顶向下 = **整机 → 进程 → 函数 → 微架构 → 具体原因**，每层只回答一个问题；
  - **TMA** 是微架构层的标准方法；
  - 每层有对应工具，**不是瓶颈的层不往下钻**；
  - 结论要靠数据，修复后复测。

## Reference

  - Ahmad Yasin, *A Top-Down Method for Performance Analysis and
    Counters Architecture*, ISPASS 2014
  - [Brendan Gregg: The USE
    Method](https://www.brendangregg.com/usemethod.html)
