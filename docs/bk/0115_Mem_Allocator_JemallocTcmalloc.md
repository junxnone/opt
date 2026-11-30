-----

| Title     | Mem Allocator JemallocTcmalloc                     |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:46Z`                             |
| Updated @ | `2026-11-30T10:20:46Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/115) |

-----

# jemalloc 与 tcmalloc

默认的 `malloc`（glibc
ptmalloc）是通用的，但在**多线程、高频小对象分配**的场景下常常成为瓶颈：锁竞争、内存碎片、缓存不友好。**jemalloc**（Facebook/Meta、FreeBSD）和
**tcmalloc**（Google）是两个主流的替代分配器，核心思路都是**线程本地缓存 +
按大小分级**，通常**不改代码**就能提升多线程吞吐并降低碎片。分配器总览见《[Mem
Allocator](/0074_Mem_Allocator)》。

## 为什么默认分配器可能慢

| 问题               | 说明                                           |
| ---------------- | -------------------------------------------- |
| **全局锁/Arena 竞争** | 多个线程争用同一个 arena 的锁（ptmalloc 有多个 arena，但仍有竞争） |
| **内存碎片**         | 不同大小对象混合分配与释放，产生许多无法复用的小空洞，RSS 长期增长          |
| **缓存不友好**        | 对象在内存中布局随机，元数据与数据混杂，缓存局部性差                   |
| **释放内存给 OS 的策略** | 过于保守（占用不降）或过于激进（频繁 `madvise`/`munmap` 带来开销）  |
| **多线程跨线程释放**     | 线程 A 分配的对象由线程 B 释放，需要同步                      |

表中两列：「问题」，「说明」。

## 共同的设计

``` mermaid
flowchart TB
    T1["线程 1<br/>线程本地缓存 (tcache)"] --> C["中央缓存 / 共享池<br/>(按大小类，少量加锁)"]
    T2["线程 2<br/>线程本地缓存"] --> C
    C --> P["页堆 / extent / span<br/>向 OS mmap 申请页，再切成小块"]
```

图中：

  - 每个线程有**本地缓存**：小对象的分配与释放**优先在本地完成，不加锁**（最快路径只是几条指令）；
  - 本地缓存不足/过多时，与**中央缓存**批量交换（摊薄锁开销）；
  - 中央层再从**页堆**管理大块内存，向操作系统按页（或大页）申请；
  - 对象按**大小类（size class）** 分组，同类对象放在一起，减少碎片、提高局部性。

## jemalloc 与 tcmalloc 对比

| 维度    | jemalloc                                      | tcmalloc                                                  |
| ----- | --------------------------------------------- | --------------------------------------------------------- |
| 来源    | Jason Evans；FreeBSD 默认；Meta、Redis、Firefox 等使用 | Google；gperftools 中的旧 tcmalloc 与新版（abseil/tcmalloc）       |
| 并发模型  | 多 **arena**（默认按 CPU 数倍数），线程绑定到 arena + tcache | 线程缓存 + 中央缓存；新版使用 **per-CPU 缓存**（利用 rseq），更好地适应线程数远多于核数的情形 |
| 碎片控制  | 擅长**降低碎片**、长期运行 RSS 稳定                        | 较好，新版有 span 优先级与大页感知                                      |
| 大页支持  | 支持（`thp` 选项）                                  | 新版对**透明大页**有专门优化（降低 TLB 缺失）                               |
| 剖析与内省 | `mallctl` 丰富的统计、**堆剖析（prof）**                 | 堆剖析（pprof）、统计接口                                           |
| 可调参数  | 多（`MALLOC_CONF`）                              | 相对少                                                       |
| 典型收益  | 多线程分配密集的服务、长期运行减少碎片                           | 高并发服务，延迟更稳定                                               |

表中三列：「维度」，两者特点。两者没有绝对胜负，**要在自己的负载上实测**，见《[基线](/0084_OPT_Method_Baseline)》。

## 使用方式：无需改代码

``` bash
# 1) 动态替换：运行时预加载
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2 ./app
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libtcmalloc.so.4 ./app
# 2) 链接时替换
g++ app.cpp -ljemalloc        # 或 -ltcmalloc，注意链接顺序要放最后
# 3) 查看是否生效
ldd ./app | grep -E 'jemalloc|tcmalloc'
```

调优与统计示例：

``` bash
# jemalloc：启用后台线程回收内存，设置 arena 数，开启统计
MALLOC_CONF="background_thread:true,narenas:8,dirty_decay_ms:5000" ./app
MALLOC_CONF="stats_print:true" ./app          # 退出时打印统计
# jemalloc 堆剖析（需编译时启用 --enable-prof）
MALLOC_CONF="prof:true,lg_prof_sample:19,prof_prefix:jeprof.out" ./app && jeprof --svg ./app jeprof.out.*.heap > heap.svg
# tcmalloc（gperftools）堆剖析
HEAPPROFILE=/tmp/heap ./app && pprof --svg ./app /tmp/heap.0001.heap > heap.svg
```

## 效果评估

| 指标          | 看什么                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------- |
| **吞吐/延迟**   | 端到端与分位数延迟，见《[Latency 与 Throughput](/0078_OPT_Method_LatencyThroughput)》                  |
| **内存占用**    | RSS 随时间变化（`/proc/PID/status` 的 `VmRSS`、`smem`）；碎片是否降低                                    |
| **分配器自身耗时** | `perf top`/火焰图里 `malloc`/`free`、`_int_malloc` 的占比，见《[火焰图](/0099_Tools_Linux_FlameGraph)》 |
| **缺页与 TLB** | `page-faults`、`dTLB-load-misses`，见《[Mem TLB](/0073_Mem_TLB)》                             |

表中两列：「指标」，「看什么」。如果 `malloc`
在火焰图里占比本来就很低（\<2%），换分配器收益有限；此时更应该**减少分配次数**，见《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》《[内存池](/0116_Mem_Allocator_Pool)》。

## 注意事项

1.  **兼容性**：确保替换后与第三方库（如已用自己分配器的库）、`LD_PRELOAD` 在容器中的路径一致；
2.  **RSS 的变化**：线程缓存与保留策略可能使 RSS 看起来更高（保留未归还给 OS 的内存），可调衰减参数；
3.  **内存泄漏检查工具**：Valgrind/ASan 会替换分配器，与之一起使用时要禁用 jemalloc/tcmalloc；
4.  **版本与参数**：参数含义随版本变化，以对应版本文档为准；
5.  **大页**：与 THP
    的交互需要测试，见硬件系列《[大页](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)》。

## 小结

  - jemalloc、tcmalloc 通过**线程本地缓存 + 大小分级**降低锁竞争与碎片；
  - **LD\_PRELOAD 或链接**即可替换，无需改代码；
  - 用**吞吐/延迟、RSS、分配占比**评估；两者各有优势，**以实测为准**；
  - 分配器优化是最后一步，**先减少分配**往往更有效。

## Reference

  - [jemalloc](https://github.com/jemalloc/jemalloc)
  - [google/tcmalloc](https://github.com/google/tcmalloc)
  - [gperftools](https://github.com/gperftools/gperftools)
