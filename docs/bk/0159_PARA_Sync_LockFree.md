-----

| Title     | PARA Sync LockFree                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:40:00Z`                             |
| Updated @ | `2026-11-30T10:40:00Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/159) |

-----

# 无锁数据结构

**无锁（Lock-Free）数据结构**使用**原子操作（CAS 等）**
而不是互斥锁来协调线程，保证**至少有一个线程总能取得进展**，即使别的线程被抢占、暂停甚至崩溃。它避免了**锁持有者被抢占**、**死锁**、**优先级反转**，在高并发与实时场景有优势。但**无锁不等于更快**：实现复杂、容易出错，竞争激烈时
CAS
重试也有成本。本文介绍基础概念、典型结构和使用建议。锁的代价见《[锁竞争](/0158_PARA_Sync_LockContention)》，硬件原子操作见硬件系列《[原子操作](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)》《[内存模型](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)》。

## 进展保证的层次

| 级别                        | 含义                              | 例子                         |
| ------------------------- | ------------------------------- | -------------------------- |
| **阻塞（Blocking，基于锁）**      | 一个线程暂停可能阻塞所有其他线程                | 互斥锁保护的结构                   |
| **无障碍（Obstruction-free）** | 线程**单独运行**时能在有限步内完成             | 一些事务内存方案                   |
| **无锁（Lock-free）**         | **系统整体**总有线程在有限步内完成操作（个别线程可能饥饿） | CAS 重试循环的栈/队列              |
| **无等待（Wait-free）**        | **每个线程**都在有限步内完成，与其他线程无关        | 原子计数器（`fetch_add`）、专门设计的算法 |

表中三列：「级别」，「含义」，「例子」。无等待最强也最难实现；多数实用的"无锁"结构是 lock-free。

## 基本构件：CAS

**CAS（Compare-And-Swap）**：原子地"如果当前值等于期望值，就替换为新值，并告知是否成功"：

``` cpp
std::atomic<int> x{0};
int expected = x.load();
while (!x.compare_exchange_weak(expected, expected + 1)) { /* expected 被更新为最新值，重试 */ }
```

典型的无锁更新模式是**读-改-CAS 重试循环**：读当前状态 → 计算新状态 → CAS 提交，失败（别的线程已修改）就**重试**。

## 例子：无锁栈（Treiber stack）

``` cpp
struct Node { int value; Node* next; };
std::atomic<Node*> head{nullptr};

void push(int v) {
    Node* n = new Node{v, head.load(std::memory_order_relaxed)};
    while (!head.compare_exchange_weak(n->next, n, std::memory_order_release, std::memory_order_relaxed)) {}
    // 失败时 n->next 被更新为当前 head，继续重试
}

bool pop(int& out) {
    Node* h = head.load(std::memory_order_acquire);
    while (h && !head.compare_exchange_weak(h, h->next, std::memory_order_acquire, std::memory_order_acquire)) {}
    if (!h) return false;
    out = h->value;
    // delete h; ← 这里不能直接释放！可能有其他线程还在读 h->next（内存回收问题，见下）
    return true;
}
```

``` mermaid
flowchart LR
    H["head"] --> A["节点 A"] --> B["节点 B"] --> C["节点 C"]
    P["push(X)：新节点 X.next = head<br/>CAS(head: A → X)"] -.-> H
```

图中：`push` 读取当前 `head`（A），把新节点 X 的 `next` 指向 A，然后用 CAS 把 `head` 从 A 改成
X；若期间别的线程改了 `head`，CAS 失败、读取新值并重试。

## 三大难题

### 1\. ABA 问题

线程 1 读到 `head = A`，被抢占；线程 2 弹出 A、弹出 B、再压入**同一个地址的 A'（节点被复用）**。线程 1 恢复后
CAS 发现 `head` 仍是 A（地址相同）而**成功**，但此时 A 的 `next` 已不是原来的 B，**结构被破坏**。

| 对策                          | 说明                                                     |
| --------------------------- | ------------------------------------------------------ |
| **带版本号的指针（tagged pointer）** | 指针与递增计数器一起做 CAS（128 位 `cmpxchg16b` 或指针高位），地址相同但版本不同则失败 |
| **危险指针（Hazard Pointers）**   | 线程声明"我正在使用这个节点"，其他线程不得回收它，同时避免 ABA                     |
| **不复用地址/延迟回收**              | 通过 RCU/epoch 保证回收的内存不会被立即复用                            |
| **LL/SC**（ARM、PowerPC）      | 加载-链接/条件存储，任何中间写入都会使条件存储失败，天然避免 ABA                    |

表中两列：「对策」，「说明」。

### 2\. 内存回收（Safe Memory Reclamation）

无锁结构里，一个线程**删除**节点后，别的线程可能**仍持有该节点指针**在读。直接 `delete` 会产生悬空指针。常用方案：

| 方案                                  | 说明                                                 | 特点                  |
| ----------------------------------- | -------------------------------------------------- | ------------------- |
| **Hazard Pointers**                 | 每线程发布正在访问的指针；回收前检查                                 | 精确，读者成本略高（需发布+验证）   |
| **Epoch-Based Reclamation（EBR）**    | 线程进入/退出"epoch"；一个 epoch 内删除的对象，等所有线程离开该 epoch 后才回收 | 读者开销小；一个线程停滞会阻碍回收   |
| **RCU（Read-Copy-Update）**           | 读者几乎无开销，写者复制-修改-原子替换，等"宽限期"后回收旧版本                  | Linux 内核大量使用，读多写少最优 |
| **引用计数（`std::atomic<shared_ptr>`）** | 每次访问增减计数                                           | 简单，但计数本身是争用热点       |
| **垃圾回收语言**                          | JVM/Go 自动处理                                        | 无此问题                |

表中三列：「方案」，「说明」，「特点」。C++26 计划标准化 hazard pointer 与 RCU。

### 3\. 内存序

用 `std::atomic` 时要选择正确的
`memory_order`：`relaxed`（只保证原子性）、`acquire/release`（建立
happens-before）、`seq_cst`（全局顺序，默认，最安全最慢）。弱序错误**在 x86 上常常"碰巧"正常，在 ARM
上出错**。见硬件系列《[内存模型](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)》。

## 常见无锁结构

| 结构                    | 说明                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **原子计数器/标志**          | `fetch_add`、`exchange`，无等待，最实用                                                               |
| **SPSC 队列（单生产者单消费者）** | 环形缓冲 + 头尾原子索引，**无需 CAS**，非常简单高效（`boost::lockfree::spsc_queue`、folly `ProducerConsumerQueue`） |
| **MPMC 队列**           | 多生产者多消费者，如 Michael-Scott 队列、`moodycamel::ConcurrentQueue`、`boost::lockfree::queue`           |
| **无锁栈**               | Treiber 栈（上例）                                                                                |
| **无锁链表/跳表**           | Harris 链表、跳表（`std::map` 的并发替代，`tbb::concurrent_map` 基于跳表）                                    |
| **无锁哈希表**             | 分裂有序链表、开放寻址 + CAS（复杂）                                                                        |
| **seqlock**           | 读者检查序列号重试，写者独占；适合小块、读多写少数据（如时间戳）                                                             |

表中两列：「结构」，「说明」。TBB 已提供若干成熟结构，见《[并发容器](/0156_PARA_TBB_Containers)》。

## 性能：无锁并不总是更快

| 事实                 | 说明                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| **竞争激烈时 CAS 反复失败** | 多线程争同一个原子变量，大量重试，**缓存行乒乓**，吞吐不随线程增加，甚至下降                                                        |
| **单线程更慢**          | 原子操作（带 `lock` 前缀）比普通操作贵（约 10–20 周期，且是全内存屏障），见《[Non-temporal Store](/0114_Mem_NonTemporal)》的对比思路 |
| **缓存行争用**          | 头尾指针放同一 Cache Line 导致伪共享，需对齐填充，见《[Memory Cacheline](/0036_Mem_CacheLine)》                       |
| **内存回收成本**         | hazard pointer/引用计数增加读者成本                                                                       |
| **优势场景**           | 锁持有者可能被抢占（超额订阅/实时）、避免死锁、临界区极短、读多写少                                                              |

表中两列：「事实」，「说明」。

## 实践建议

1.  **先尝试不共享**：线程局部 + 合并，见《[Reduction](/0144_PARA_Patterns_Reduction)》；
2.  **优先使用现成库**：TBB 并发容器、`boost::lockfree`、folly、moodycamel 队列，而不是自己写；
3.  **能用 SPSC 就不用 MPMC**；
4.  **先写正确，再优化**：用 **ThreadSanitizer**、模型检查（CDSChecker、Relacy）、压力测试验证；
5.  **避免 ABA 与回收问题**，明确选择方案；
6.  **对齐** 头/尾指针与计数器到不同 Cache Line；
7.  对比**锁版本**：读多写少时，读写锁/RCU 可能已足够；
8.  注意**平台差异**（x86 强内存序 vs ARM 弱内存序）。

## 小结

  - 无锁 = **用 CAS 等原子操作协调**，保证系统整体总有进展，避免死锁与持锁者被抢占；
  - 三大难题：**ABA、内存回收、内存序**；
  - 常见：**原子计数器、SPSC/MPMC 队列、Treiber 栈、跳表、seqlock、RCU**；
  - 竞争激烈时**不一定更快**；优先用**成熟库**与**减少共享**。

## Reference

  - Maurice Herlihy & Nir Shavit, *The Art of Multiprocessor
    Programming*
