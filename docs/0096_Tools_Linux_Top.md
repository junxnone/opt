---
Title | Tools Linux Top
-- | --
Created @ | `2026-11-30T10:15:26Z`
Updated @| `2026-11-30T10:15:26Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/96)

---
# top 与 htop

`top` 和 `htop` 是排查性能问题的**第一步工具**：几秒钟内就能看到**哪个进程/线程在用 CPU、内存是否紧张、系统负载如何**。在《[自顶向下排查](/0085_OPT_Method_TopDown)》里，它们对应"整机 → 进程"这两层。

## top 的输出

```
top - 10:21:05 up 12 days,  3:40,  2 users,  load average: 6.20, 5.10, 3.80
Tasks: 312 total,   4 running, 308 sleeping,   0 stopped,   0 zombie
%Cpu(s): 62.0 us,  8.0 sy,  0.0 ni, 25.0 id,  4.5 wa,  0.0 hi,  0.5 si,  0.0 st
MiB Mem :  64000.0 total,   2000.0 free,  40000.0 used,  22000.0 buff/cache
MiB Swap:   8192.0 total,   8000.0 free,    192.0 used.  21000.0 avail Mem

  PID USER   PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
 2412 app    20   0   12.3g   8.1g  120m R 380.0  12.7  10:20.15 server
```

### 头部各字段

| 字段 | 含义 | 解读 |
| -- | -- | -- |
| **load average** | 1/5/15 分钟平均**可运行 + 不可中断睡眠**的任务数 | 与核数比较：8 核机器 load 8 表示基本饱和；趋势（1 分钟高于 15 分钟）表示在恶化 |
| `us` | 用户态 CPU | 应用计算 |
| `sy` | 内核态 CPU | 系统调用、中断处理；过高说明系统调用/锁/网络栈开销大 |
| `ni` | 低优先级（nice）用户态 | |
| `id` | 空闲 | |
| `wa` | 等待 I/O | 高说明磁盘/网络 I/O 瓶颈，见《[I/O 与同步等待](/0092_OPT_TMA_IOWait)》 |
| `hi`/`si` | 硬/软中断 | 网络密集时 `si` 高 |
| `st` | 被虚拟化宿主偷走的时间（steal） | 虚拟机上 `st` 高说明宿主过载 |
| `avail Mem` | 估算的可用内存 | 比 `free` 更有意义（`buff/cache` 可回收） |

表中三列：「字段」，「含义」，「解读」。

### 进程列表字段

| 字段 | 含义 |
| -- | -- |
| `VIRT` / `RES` / `SHR` | 虚拟内存 / 常驻物理内存 / 共享内存；**关注 RES** |
| `S` | 状态：`R` 运行、`S` 睡眠、`D` 不可中断睡眠（通常 I/O）、`Z` 僵尸 |
| `%CPU` | 进程 CPU 使用率，**多线程可超过 100%**（380% 表示约用了 3.8 个核） |
| `TIME+` | 累计 CPU 时间 |

## 常用交互按键与参数

| 操作 | 作用 |
| -- | -- |
| `1` | 展开显示**每个核**的利用率（发现单核打满、核间不均衡） |
| `H` 或 `top -H` | 显示**线程**而不是进程（找出具体忙的线程） |
| `P` / `M` / `T` | 按 CPU / 内存 / 累计时间排序 |
| `c` | 显示完整命令行 |
| `f` | 选择显示的列（如 `P` 列显示线程最后运行在哪个核） |
| `top -p PID` | 只看指定进程；`top -b -n 1` 批处理输出便于脚本 |
| `k` / `r` | 杀进程 / 调整 nice |

表中两列：「操作」，「作用」。

## htop

`htop` 是 `top` 的增强版，界面更直观：

- 顶部为**彩色的每核条形图**（颜色区分用户/内核/低优先级/IO 等待）；
- 支持**鼠标和滚动**、**树形视图**（`F5`）、**搜索与过滤**（`F3`/`F4`）、直接选择信号杀进程；
- `F2` 设置里可以显示线程、自定义列，**调度/亲和性**（`a` 设置 CPU 亲和）；
- 同类工具 `btop`、`glances` 界面更丰富。

## 排查示例

| 现象 | 可能含义 | 下一步 |
| -- | -- | -- |
| 某进程 `%CPU` 约 100% 且是单线程 | 单线程瓶颈 | 用 perf/VTune 找热点，见《[火焰图](/0099_Tools_Linux_FlameGraph)》 |
| `sy` 很高 | 系统调用/中断/锁 | `strace -c`（《[strace](/0098_Tools_Linux_Strace)》）、`perf top` |
| `wa` 高、进程状态 `D` | 等待 I/O | `iostat -x 1`、`iotop`（《[vmstat mpstat pidstat](/0097_Tools_Linux_Vmstat)》） |
| load 很高但 CPU 不满 | 大量线程阻塞在 I/O 或锁（load 包含不可中断睡眠） | off-CPU 分析，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》 |
| 多线程程序只用了几个核 | 并行度不足或线程绑核 | `1` 看每核、检查亲和性与线程数，见《[Scalability](/0079_OPT_Method_Scalability)》 |
| `st` 高 | 虚拟机被抢占 | 联系宿主管理员 |
| `RES` 持续增长 | 可能内存泄漏 | `smem`、valgrind、`/proc/PID/smaps` |

表中三列：「现象」，「可能含义」，「下一步」。

## 小结

- `top`/`htop` 给出**整机与进程级**概览：负载、CPU 各类时间占比、内存、进程资源；
- 关键：**load average 与核数比较、`wa`、`sy`、`st`、每核分布（`1`）、线程视图（`H`）**；
- 它们只告诉你"**谁在忙**"，不告诉你**为什么**，需要接着用剖析工具深入。

## Reference

- `man top`、`man htop`
- [Linux Load Averages: Solving the Mystery](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)

