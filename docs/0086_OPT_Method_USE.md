---
Title | OPT Method USE
-- | --
Created @ | `2026-11-30T10:09:11Z`
Updated @| `2026-11-30T10:09:11Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/86)

---
# USE 方法

**USE 方法**由 Brendan Gregg 提出，是一种**系统级性能排查的快速清单**：对系统中**每一个资源**，依次检查三个指标——**Utilization（利用率）、Saturation（饱和度）、Errors（错误）**。它的目标是在**几分钟内**判断出系统层面的瓶颈资源，避免漫无目的地翻看各种指标。

## 三个指标

| 指标 | 含义 | 例子（CPU） |
| -- | -- | -- |
| **U**tilization 利用率 | 资源在多大比例的时间里是**忙碌**的（或容量被用掉多少） | CPU 使用率 |
| **S**aturation 饱和度 | 资源**有多少额外工作排着队**得不到服务 | 运行队列长度、等待调度的线程数 |
| **E**rrors 错误 | 资源报告的**错误事件数** | 机器检查异常（MCE）、可纠正的 ECC 错误 |

表中三列：「指标」，「含义」，「例子（CPU）」。

要点：

- **利用率高不等于有问题**，**饱和度大于 0** 才说明工作在排队、被延迟；
- 利用率 100% 通常意味着饱和，但**短时间的突发饱和可能被平均利用率掩盖**；
- 错误往往最容易被忽略，却可能直接解释性能抖动。

## 对各类资源套用 USE

| 资源 | 利用率 | 饱和度 | 错误 |
| -- | -- | -- | -- |
| **CPU** | `mpstat`/`top` 的 CPU% | 运行队列长度（`vmstat` 的 `r` 超过核数）、`schedstat` 调度延迟 | `perf`/`dmesg` 中 MCE |
| **内存容量** | `free`（used/available） | 换页与交换（`vmstat` 的 `si/so`）、OOM kill | `dmesg` 中 OOM、ECC 错误 |
| **存储 I/O** | `iostat -x` 的 `%util` | `aqu-sz`（平均队列长度）、等待时间 `await` | `dmesg` 的 I/O error、SMART |
| **网络** | 带宽占用 / 线速 | 丢包、`ss -s` 重传、队列溢出（`netstat -s`） | `ip -s link` 的 errors/dropped |
| **存储/文件系统容量** | `df` | 磁盘满 | 文件系统错误 |
| **内存带宽** | 硬件计数器（见《[Mem Bandwidth](/0075_Mem_Bandwidth)》） | 难直接测，常用推断 | — |
| **互连/PCIe** | 链路带宽占比 | — | AER 错误，见硬件系列《[硬件问题排查](https://junxnone.github.io/xwiki/#/0423_Hardware_Practice_Troubleshooting)》 |
| **锁、线程池等软件资源** | 持有时间占比 | 等待队列长度 | 超时数 |

表中四列：「资源」，以及对应的「利用率」「饱和度」「错误」检查手段。**软件资源**（线程池、连接池、锁）也可以用 USE：利用率是繁忙比例，饱和度是排队长度。

## 使用步骤

```mermaid
flowchart TB
    A["列出所有资源<br/>(CPU、内存、磁盘、网卡、总线、软件资源…)"] --> B["逐个检查 U / S / E"]
    B --> C{"发现 利用率高 / 饱和 / 错误？"}
    C -->|是| D["定位为瓶颈候选<br/>→ 进一步深入分析"]
    C -->|否| E["排除该资源，检查下一个"]
```

图中：

- 先**画出资源清单**（可以参照系统功能框图，包括 CPU、内存、网络、存储、互连和软件资源）；
- 对每个资源检查三项，**命中任何一项**就记为瓶颈候选；
- 快速排除无问题的资源，把深入分析集中到候选上，之后进入《[自顶向下排查](/0085_OPT_Method_TopDown)》的下一层。

## 常用命令

```bash
mpstat -P ALL 1     # 每核利用率
vmstat 1            # r 运行队列、si/so 换页、us/sy/wa
iostat -xz 1        # 磁盘利用率与队列
sar -n DEV 1        # 网络吞吐
pidstat 1           # 每进程 CPU
dmesg -T | tail     # 内核报错
```

各命令详解见《[vmstat mpstat pidstat](/0097_Tools_Linux_Vmstat)》和《[top 与 htop](/0096_Tools_Linux_Top)》。

## 与 RED 方法的关系

- **USE** 面向**资源**（基础设施视角）：利用率、饱和度、错误；
- **RED** 面向**服务请求**：Rate（请求速率）、Errors（错误率）、Duration（耗时）；
- 排查时两者配合：RED 发现服务变慢，USE 找出哪个资源造成。

## 小结

- USE = 对每个资源查 **利用率、饱和度、错误**；
- **饱和度**比利用率更能说明"有没有被拖慢"；
- 软件资源（锁、线程池）同样适用；
- 它是**系统层的快速初筛**，定位到资源后再用剖析工具深入。

## Reference

- [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html)
- Brendan Gregg, *Systems Performance*, 2nd Edition

