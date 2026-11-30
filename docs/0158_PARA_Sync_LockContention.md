---
Title | PARA Sync LockContention
-- | --
Created @ | `2026-11-30T10:39:57Z`
Updated @| `2026-11-30T10:39:57Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/158)

---
# 锁竞争

**锁（Lock / Mutex）** 保证同一时刻只有一个线程进入**临界区**（访问共享数据）。锁本身并不慢，**慢的是竞争**：当多个线程**同时想要同一把锁**时，只有一个能进，其余要**等待**——自旋浪费 CPU，或睡眠并引起上下文切换。**锁竞争（Lock Contention）** 是多线程程序**扩展性差的最常见原因**。本文说明竞争的代价、如何发现，以及减少竞争的手段。线程基础见《[std::thread](/0148_PARA_Thread_StdThread)》《[pthread](/0149_PARA_Thread_Pthread)》。

## 竞争的代价

```mermaid
flowchart TB
    A["多个线程同时到达 lock()"] --> B["一个获得锁，进入临界区"]
    A --> C["其他线程：自旋 或 睡眠（futex）"]
    C --> D["持有者 unlock → 唤醒一个等待者<br/>（内核调度 μs 级延迟）"]
    B --> D
```

图中：竞争时，等待者要么**忙等（占用 CPU）**，要么**睡眠后被唤醒（系统调用 + 调度延迟）**，临界区本身成了**串行点**，由 **Amdahl 定律**限制整体加速，见《[Scalability](/0079_OPT_Method_Scalability)》。

| 代价 | 说明 |
| -- | -- |
| **串行化** | 临界区内只有一个线程在工作，若占总时间比例为 $s$，则加速比上限为 $1/s$ |
| **等待开销** | 睡眠/唤醒需要系统调用与上下文切换（μs），自旋则浪费 CPU |
| **缓存行乒乓** | 锁变量本身在多核间来回传递（缓存一致性流量，见硬件系列《[缓存一致性](https://junxnone.github.io/xwiki/#/0370_Hardware_CPU_Cache_Coherence)》），**即使临界区很短**也很贵 |
| **锁持有者被抢占** | 持锁线程被调度出去，所有等待者白等，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》 |
| **优先级反转/护航效应（convoy）** | 低优先级线程持锁阻塞高优先级线程；线程排成队列依次通过 |
| **公平性问题** | 非公平锁可能导致某些线程饥饿 |

表中两列：「代价」，「说明」。

锁的无竞争开销很小（用户态原子操作，约 20 ns），**竞争时开销可上升 100–1000 倍**。

## 发现锁竞争

| 方法 | 做法 |
| -- | -- |
| **扩展性测试** | 增加线程数，吞吐不升反降，或 CPU 利用率远低于 100%（线程在睡眠等锁），见《[Scalability](/0079_OPT_Method_Scalability)》 |
| **off-CPU 分析** | 看线程阻塞在 `futex_wait`/`pthread_mutex_lock` 的栈与累计时长，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》 |
| **strace** | `strace -f -c -e trace=futex` 统计 futex 次数，见《[strace](/0098_Tools_Linux_Strace)》 |
| **perf lock** | `perf lock record` / `perf lock report`（需要内核支持 lockdep 事件） |
| **VTune Threading** | 显示**同步对象、等待时间、争用度**，见《[Vtune Threading](/0065_Tools_Vtune_AT_Threading)》 |
| **eBPF** | `bpftrace` 追踪 `pthread_mutex_lock` 的 uprobe 与耗时，见《[eBPF 与 bpftrace](/0103_Tools_Linux_eBPF)》 |
| **perf c2c** | 发现缓存行争用（包括锁变量与伪共享） |
| **应用层统计** | 在锁包装里记录等待时间与持有时间 |

表中两列：「方法」，「做法」。

## 减少竞争

### 1. 缩短临界区

锁里**只放必须保护的最少代码**；把计算、I/O、内存分配、日志移到锁外：

```cpp
// 差：在锁内做耗时操作
{ std::lock_guard<std::mutex> g(m); auto r = heavy(shared); log(r); queue.push(r); }
// 好：锁外计算，锁内只做必须的修改
auto r = heavy(snapshot);              // 对副本/只读数据计算
{ std::lock_guard<std::mutex> g(m); queue.push(std::move(r)); }
```

估算：若线程每次迭代花 $t_{\text{work}}$ 在锁外、$t_{\text{cs}}$ 在锁内，则多少线程就会饱和：

$$
p_{\text{sat}} \approx \frac{t_{\text{work}} + t_{\text{cs}}}{t_{\text{cs}}}
$$

其中：

- $t_{\text{cs}}$：临界区耗时；$t_{\text{work}}$：锁外耗时；
- 超过约 $p_{\text{sat}}$ 个线程后，锁成为瓶颈，**增加线程不再提高吞吐**；
- 例：锁外 90 μs、锁内 10 μs，约 10 个线程饱和。**缩短临界区**直接抬高这个上限。

### 2. 降低锁粒度（拆分锁）

| 做法 | 说明 |
| -- | -- |
| **细粒度锁** | 每个对象/桶/节点一把锁，而不是一把全局锁（如哈希表每个桶一把） |
| **分片（Sharding/Striping）** | 把数据按键分成 N 份，每份一把锁，冲突概率降低约 N 倍；注意各分片锁放在不同 Cache Line |
| **读写锁** | 读多写少：`shared_mutex`；读者之间不互斥（注意写者饥饿、读者计数本身的缓存乒乓） |
| **锁分层与锁顺序** | 多把锁时规定固定的获取顺序，避免死锁 |

表中两列：「做法」，「说明」。代价是实现复杂度与死锁风险提高。

### 3. 避免共享（最根本）

| 做法 | 说明 |
| -- | -- |
| **线程局部数据 + 归约/合并** | 每个线程用自己的副本，最后合并，见《[Reduction](/0144_PARA_Patterns_Reduction)》 |
| **线程局部缓存/分配器** | 对象池、每线程内存池，见《[内存池](/0116_Mem_Allocator_Pool)》《[jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》 |
| **批处理** | 攒一批再加锁一次处理，摊薄锁开销 |
| **复制/不可变数据（RCU、写时复制）** | 读者无锁读取不可变快照，写者复制修改后原子替换 |
| **消息传递/单线程所有权** | 数据归属一个线程，其他线程通过队列发请求 |

表中两列：「做法」，「说明」。

### 4. 用无锁/原子操作替代

简单的计数器、标志、指针替换可用原子变量；复杂结构的无锁实现很难，见《[无锁数据结构](/0159_PARA_Sync_LockFree)》。注意**原子操作竞争**同样会造成缓存行乒乓（多个线程对同一个原子变量 `fetch_add` 也不可扩展），应先**局部累加**。

### 5. 选对锁的类型

| 锁 | 特点 | 适合 |
| -- | -- | -- |
| **互斥锁（futex）** | 竞争时睡眠 | 一般情形 |
| **自旋锁** | 忙等，不睡眠 | 临界区极短（几十 ns）且线程数 ≤ 核数；否则浪费 CPU，见《[pthread](/0149_PARA_Thread_Pthread)》 |
| **自适应锁** | 先自旋一小段再睡眠 | 临界区较短 |
| **票据锁/MCS/CLH 队列锁** | 公平、每个等待者在**自己的**缓存行上自旋，**减少缓存行乒乓** | 高核数大竞争 |
| **读写锁 / seqlock** | 读多写少 | 统计、配置、时间戳 |
| **`try_lock` + 回退** | 拿不到就做别的事 | 有其他有用工作可做时 |

表中三列：「锁」，「特点」，「适合」。

### 6. 并行区域结构

把同步从热循环中提出：对共享结果，每个线程累积局部结果，**每个并行区域只合并一次**。

## 验证

1. 对比改动前后在各线程数下的吞吐曲线，见《[Scalability](/0079_OPT_Method_Scalability)》；
2. 再次 off-CPU/VTune 分析，等待时间应下降；
3. 注意**正确性**（用 ThreadSanitizer 检查数据竞争、死锁），基准要多次重复，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》。

## 小结

- 锁慢在**竞争**：串行化、睡眠唤醒、缓存行乒乓、持有者被抢占；
- 用**扩展性曲线、off-CPU、VTune、perf lock** 发现；
- 手段：**缩短临界区、拆分/分片、读写锁、避免共享（线程局部+归约、批处理、RCU）、合适的锁类型**；
- 最好的锁是**不需要的锁**。

## Reference

- Paul McKenney, *Is Parallel Programming Hard, And, If So, What Can You Do About It?*
- Mellor-Crummey & Scott, *Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors*, 1991

