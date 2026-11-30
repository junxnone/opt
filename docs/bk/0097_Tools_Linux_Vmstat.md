-----

| Title     | Tools Linux Vmstat                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:15:30Z`                            |
| Updated @ | `2026-11-30T10:15:30Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/97) |

-----

# vmstat mpstat pidstat

`vmstat`、`mpstat`、`pidstat`（以及 `iostat`、`sar`）是 `sysstat` 与 `procps`
套件里的**系统统计命令**，用固定间隔输出时间序列，适合观察负载**随时间的变化**。它们覆盖了《[USE
方法](/0086_OPT_Method_USE)》里 CPU、内存、磁盘的利用率与饱和度。

``` bash
sudo apt install sysstat      # 提供 mpstat / pidstat / iostat / sar
```

## vmstat：系统整体

``` bash
vmstat 1          # 每秒一行；第一行是自开机以来的平均，应忽略
```

    procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
     r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
     4  1      0 800000 120000 9000000    0    0   120   450 5000 9000 60  8 25  7  0

| 列                      | 含义           | 解读                                             |
| ---------------------- | ------------ | ---------------------------------------------- |
| `r`                    | 可运行进程数（运行队列） | **持续大于核数**表示 CPU 饱和                            |
| `b`                    | 不可中断睡眠进程数    | 大说明在等 I/O                                      |
| `swpd/free/buff/cache` | 内存各类（KB）     |                                                |
| `si/so`                | 每秒换入/换出      | **持续非零**表示内存不足，在换页                             |
| `bi/bo`                | 块设备读/写（块/秒）  | 磁盘吞吐                                           |
| `in`                   | 每秒中断数        |                                                |
| `cs`                   | 每秒上下文切换      | 过高可能是线程过多或锁竞争                                  |
| `us/sy/id/wa/st`       | CPU 时间占比     | 同 `top`，见《[top 与 htop](/0096_Tools_Linux_Top)》 |

表中三列：「列」，「含义」，「解读」。`vmstat -s` 汇总计数，`vmstat -d` 看磁盘，`vmstat -a`
看活跃/不活跃内存。

## mpstat：每个 CPU 核

``` bash
mpstat -P ALL 1      # 所有核，每秒
mpstat -I SUM 1      # 中断汇总
```

    CPU    %usr  %nice   %sys %iowait  %irq  %soft %steal %guest  %idle
    all   60.00   0.00   8.00    7.00  0.00   0.50   0.00   0.00  24.50
      3  100.00   0.00   0.00    0.00  0.00   0.00   0.00   0.00   0.00

作用：

  - **发现核间不均衡**：整体 CPU 只有 20%，但某一个核
    100%，说明程序是**单线程瓶颈**或线程被绑在了单核（见《[Scalability](/0079_OPT_Method_Scalability)》）；
  - **发现中断集中**：`%irq/%soft` 集中在个别核（网卡中断没有分散），见硬件系列《[网卡
    NIC](https://junxnone.github.io/xwiki/#/0442_Hardware_Network_NIC)》；
  - 判断**NUMA 与超线程对**的使用情况：配合 `lscpu -e` 查看核与线程映射。

## pidstat：每个进程/线程

``` bash
pidstat 1                 # CPU，按进程
pidstat -t -p PID 1       # 指定进程的每个线程
pidstat -d 1              # 磁盘 I/O
pidstat -r 1              # 内存（缺页）
pidstat -w 1              # 上下文切换
pidstat -u -I 1           # 按核数归一化的 CPU
```

| 选项       | 输出                          | 用途                                  |
| -------- | --------------------------- | ----------------------------------- |
| `-u`（默认） | `%usr %system %wait %CPU`   | 哪个进程/线程耗 CPU；`%wait` 是等待运行的时间（调度延迟） |
| `-r`     | `minflt/s majflt/s VSZ RSS` | 缺页（`majflt` 为磁盘缺页，很慢）               |
| `-d`     | `kB_rd/s kB_wr/s`           | 每进程磁盘读写                             |
| `-w`     | `cswch/s nvcswch/s`         | 自愿（等待资源）/非自愿（被抢占）上下文切换              |
| `-t`     | 展开到线程                       | 找出具体忙的线程                            |

表中三列：「选项」，「输出」，「用途」。**非自愿上下文切换多**说明 CPU 不够用、线程在抢核；**自愿切换多**说明频繁等锁/I/O。

## iostat 与 sar（补充）

``` bash
iostat -xz 1       # 磁盘：%util 利用率、aqu-sz 队列长度、await 平均等待、r/s w/s
sar -n DEV 1       # 网卡吞吐 rxkB/s txkB/s
sar -n TCP,ETCP 1  # TCP 连接与重传
sar -q 1           # 运行队列与负载
sar -B 1           # 换页统计
```

`iostat` 的 `%util` 对于 SSD/NVMe 并行设备不能简单理解为"饱和"，应结合 `aqu-sz` 和 `await`
判断，见硬件系列《[存储 I/O
栈](https://junxnone.github.io/xwiki/#/0419_Hardware_Storage_IOStack)》。

## 用法示例

1.  `vmstat 1`：发现 `r` 持续为 16（核数 8）→ **CPU 饱和**；
2.  `mpstat -P ALL 1`：确认所有核都满载，`%sys` 占比高；
3.  `pidstat -t 1`：找到几个占用高的线程；
4.  `pidstat -w 1`：非自愿切换很高 →
    线程数过多（超额订阅，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》）。

## 小结

  - **vmstat** 看整体（运行队列、换页、I/O、上下文切换、CPU），**mpstat** 看每核，**pidstat**
    看每进程/线程；
  - 关注：`r` 与核数、`si/so`、`wa`、`cs`、每核不均衡、非自愿切换；
  - 第一行是开机以来的平均，应忽略；
  - 它们给出时间序列和方向，具体原因需配合剖析工具。

## Reference

  - [sysstat](https://github.com/sysstat/sysstat)
  - [Brendan Gregg: Linux
    Performance](https://www.brendangregg.com/linuxperf.html)
