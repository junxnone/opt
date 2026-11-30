-----

| Title     | Tools Linux eBPF                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:48Z`                             |
| Updated @ | `2026-11-30T10:15:48Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/103) |

-----

# eBPF 与 bpftrace

**eBPF** 允许把经过**安全验证**的小程序加载到 Linux
内核中，在**内核事件**（系统调用、函数入口、调度、网络包、硬件事件）发生时执行，并**在内核内部聚合数据**，只把汇总结果交给用户态。这使得它能以**很低的开销**做过去只有
`strace`、`perf` 才能做、而且开销大得多的**动态追踪**。**bpftrace** 是 eBPF 的高级脚本语言，类似
awk，一行命令即可写出追踪程序。

## 工作方式

``` mermaid
flowchart LR
    S["bpftrace 脚本 / bcc 工具"] --> C["编译成 eBPF 字节码"] --> V["内核验证器<br/>保证安全、必终止"] --> J["JIT 编译 + 挂载到探针"]
    J --> E["事件发生时执行<br/>在内核内聚合 (map)"] --> U["用户态读取汇总结果"]
```

图中：

  - 脚本被编译为 eBPF 字节码，**验证器**检查它不会死循环、不会越界访问，确保不会搞崩内核；
  - 通过 JIT 变成本机码后，挂到指定**探针**上，事件触发时运行；
  - 数据在内核中的 **map（哈希表/直方图）** 里聚合，用户态只定期读取汇总，因此**开销远低于逐事件上报**。

## 探针类型

| 探针                      | 语法示例                                   | 说明                                                                                       |
| ----------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------- |
| `tracepoint`            | `tracepoint:syscalls:sys_enter_openat` | 内核预置的**稳定**静态点，首选                                                                        |
| `kprobe/kretprobe`      | `kprobe:vfs_read`                      | 动态挂在任意**内核函数**入口/返回                                                                      |
| `uprobe/uretprobe`      | `uprobe:/bin/bash:readline`            | 动态挂在**用户态函数**入口/返回                                                                       |
| `usdt`                  | `usdt:/lib/libc.so.6:...`              | 应用中预置的静态探针                                                                               |
| `profile` / `interval`  | `profile:hz:99`                        | 定时采样，用于 CPU 剖析                                                                           |
| `software` / `hardware` | `hardware:cache-misses:1000000`        | **PMU 事件**采样，见《[PMU 与 perf](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)》 |

表中三列：「探针」，「语法示例」，「说明」。

## bpftrace 一行命令示例

``` bash
# 统计各进程的系统调用次数
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# 按文件名统计 openat 调用
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'

# read 的返回大小分布（直方图）
sudo bpftrace -e 'tracepoint:syscalls:sys_exit_read /args->ret > 0/ { @bytes = hist(args->ret); }'

# 磁盘 I/O 延迟分布（块层）
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @s[args->dev, args->sector] = nsecs; }
                  tracepoint:block:block_rq_complete /@s[args->dev, args->sector]/ {
                    @us = hist((nsecs - @s[args->dev, args->sector]) / 1000); delete(@s[args->dev, args->sector]); }'

# 99 Hz CPU 采样，统计内核+用户调用栈（可生成火焰图）
sudo bpftrace -e 'profile:hz:99 /pid == 1234/ { @[ustack, kstack] = count(); }'
```

语言要素：`@名字` 表示 map（全局聚合变量），`count()`、`sum()`、`avg()`、`hist()`（2
的幂直方图）、`lhist()` 是聚合函数；`/过滤条件/`
是谓词；`comm`、`pid`、`nsecs`、`args->`、`ustack/kstack` 是内置变量。

## bcc 工具集

**bcc**（BPF Compiler Collection）提供了大量现成的工具，名称常带 `-bpfcc` 后缀（Ubuntu）：

| 工具                                      | 用途                                                         |
| --------------------------------------- | ---------------------------------------------------------- |
| `execsnoop`                             | 追踪新进程的 `exec`，找短命进程风暴                                      |
| `opensnoop`                             | 追踪文件打开                                                     |
| `biolatency` / `biosnoop`               | 块设备 I/O 延迟分布与逐个 I/O                                        |
| `runqlat` / `runqlen`                   | 调度延迟（运行队列排队时间）与队列长度，见《[I/O 与同步等待](/0092_OPT_TMA_IOWait)》   |
| `offcputime`                            | Off-CPU 时间按调用栈汇总，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》 |
| `profile`                               | CPU 采样的调用栈，生成《[火焰图](/0099_Tools_Linux_FlameGraph)》         |
| `cachestat` / `cachetop`                | 页缓存命中率                                                     |
| `tcplife` / `tcpretrans` / `tcpconnlat` | TCP 连接生命周期、重传、连接延迟                                         |
| `funccount` / `funclatency`             | 函数调用次数 / 延迟分布                                              |
| `llcstat`                               | 基于 PMU 的 LLC 命中统计                                          |
| `memleak`                               | 内存泄漏追踪                                                     |

表中两列：「工具」，「用途」。与《[strace](/0098_Tools_Linux_Strace)》相比，这些工具在内核内聚合，开销小得多。

## 使用条件与注意

1.  **内核版本**：多数功能需要 Linux 4.9+（较新特性如 BTF/CO-RE 要 5.x）；
2.  **权限**：需要 root 或 `CAP_BPF`/`CAP_PERFMON`；
3.  **开销**：虽低，但**高频事件**（如每个网络包、每次调度）上挂载仍有可观开销，先在测试环境评估；
4.  **稳定性**：优先使用 `tracepoint`（接口稳定）；`kprobe` 依赖内核内部函数名，跨版本可能失效；
5.  **调用栈**：用户态栈需要帧指针或 DWARF 信息；
6.  数据量：避免用 `printf` 输出每个事件，**优先聚合**。

## 小结

  - eBPF 在内核内**安全地执行追踪程序并聚合数据**，开销低；
  - **bpftrace** 适合写一行命令的即席分析，**bcc** 提供大量现成工具；
  - 可用于**系统调用、调度、I/O 延迟、网络、CPU 采样、PMU 事件**；
  - 优先 tracepoint，**在内核内聚合**，注意权限与版本。

## Reference

  - [bpftrace](https://github.com/bpftrace/bpftrace)
  - [iovisor/bcc](https://github.com/iovisor/bcc)
  - Brendan Gregg, *BPF Performance Tools*, 2019
