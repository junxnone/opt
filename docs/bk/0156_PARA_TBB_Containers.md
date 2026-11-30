-----

| Title     | PARA TBB Containers                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:39:51Z`                             |
| Updated @ | `2026-11-30T10:39:51Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/156) |

-----

# 并发容器

标准库容器（`std::vector`、`std::map`、`std::unordered_map`…）**不是线程安全的**：多个线程同时修改同一个容器是数据竞争。最简单的办法是**外面套一把互斥锁**，但这把锁会成为**所有线程的瓶颈**。**并发容器（Concurrent
Containers）** 在容器内部做了线程安全设计（细粒度锁、无锁、分段），**允许多个线程同时访问/修改**，更好地扩展。oneTBB
提供了一组常用的并发容器。总览见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》。

## 为什么不能简单加锁

``` mermaid
flowchart LR
    A["线程 1"] --> L["一把全局 mutex"]
    B["线程 2"] --> L
    C["线程 3"] --> L
    L --> D["std::unordered_map"]
```

图中：所有线程争用一把锁，**同一时刻只有一个线程在访问容器**，线程越多，等待越多，反而比单线程更慢，见《[锁竞争](/0158_PARA_Sync_LockContention)》。并发容器的目标是**降低锁的粒度**，让不冲突的操作并行。

## oneTBB 的并发容器

| 容器                                                   | 对应标准容器                     | 并发特性                                                                         |
| ---------------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------- |
| **`concurrent_vector<T>`**                           | `std::vector`              | 支持**并发 `push_back`/`grow_by`**，不会因扩容而使已有元素的**引用失效**（分段存储）；**不支持并发删除**；元素地址稳定 |
| **`concurrent_queue<T>`**                            | `std::queue`               | 多生产者多消费者 **MPMC** 队列；`push` 与 `try_pop` 非阻塞                                  |
| **`concurrent_bounded_queue<T>`**                    |                            | **有界**队列，满时 `push` 阻塞、空时 `pop` 阻塞，提供**反压**                                   |
| **`concurrent_priority_queue<T>`**                   | `std::priority_queue`      | 并发的优先级队列                                                                     |
| **`concurrent_hash_map<K,V>`**                       | `std::unordered_map`（接口不同） | 通过**访问器（accessor）** 对元素加**细粒度锁**（桶级读写锁），线程安全地插入/查找/更新/删除                     |
| **`concurrent_unordered_map/set/multimap/multiset`** | `std::unordered_*`         | 接口接近标准；支持**并发插入与遍历**，**不支持并发删除**（`unsafe_erase` 非线程安全）                       |
| **`concurrent_map/set/multimap/multiset`**（有序）       | `std::map/set`             | 基于跳表的并发有序容器                                                                  |

表中三列：「容器」，「对应标准容器」，「并发特性」。

## 使用示例

### concurrent\_vector：并发收集结果

``` cpp
tbb::concurrent_vector<int> results;
tbb::parallel_for(size_t(0), n, [&](size_t i) {
    if (is_interesting(i)) results.push_back(i);        // 多线程同时 push_back
});
// 注意：元素顺序不确定；遍历前要保证并发写已结束
```

### concurrent\_queue：生产者-消费者

``` cpp
tbb::concurrent_bounded_queue<Task> q; q.set_capacity(1024);   // 有界：自然反压
// 生产者线程：q.push(task);            // 满则阻塞
// 消费者线程：Task t; q.pop(t);        // 空则阻塞；或 q.try_pop(t)
```

### concurrent\_hash\_map：线程安全的计数

``` cpp
tbb::concurrent_hash_map<std::string, int> counts;
{
    tbb::concurrent_hash_map<std::string, int>::accessor acc;   // 写访问器：持有该元素的写锁
    counts.insert(acc, word);                                    // 不存在则插入（值初始化为 0）
    acc->second += 1;                                            // 安全地更新
}                                                                // acc 析构，释放锁
// 读：const_accessor；注意持有 accessor 期间不要做耗时操作
```

## 设计权衡

| 方面           | 说明                                                                   |
| ------------ | -------------------------------------------------------------------- |
| **单线程更慢**    | 并发容器的内部结构（分段、原子操作、额外间接）使**单线程性能低于标准容器**；只有在**真的有并发访问**时才使用           |
| **接口受限**     | 去掉了不能并发安全实现的操作（如 `concurrent_vector` 的中间插入/删除）；**迭代器/引用的保证**不同       |
| **遍历不是快照**   | 并发修改时遍历得到的内容**不保证一致**，应在并发阶段结束后再遍历                                   |
| **内存开销**     | 分段/桶锁/节点分配带来更多内存                                                     |
| **元素操作的原子性** | 容器保证**自身结构**线程安全，**元素内部**的数据仍需自己保护（如用 accessor 或 atomic）             |
| **缓存与伪共享**   | 多个线程更新相邻元素可能共享 Cache Line，见《[Memory Cacheline](/0036_Mem_CacheLine)》 |

表中两列：「方面」，「说明」。

## 更好的替代：减少共享

并发容器依然有同步成本。**往往更好的做法是避免共享**：

| 方案                | 说明                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **线程局部容器 + 最后合并** | 每个线程写自己的 `std::vector`/`unordered_map`，结束后合并；用 `tbb::enumerable_thread_specific<T>` 管理每线程副本                                             |
| **归约**            | 计数、求和类用 `parallel_reduce`，见《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》《[Reduction](/0144_PARA_Patterns_Reduction)》 |
| **分片（Sharding）**  | 把一个大哈希表按键哈希分成 N 个子表，每个子表一把锁，冲突概率降低 N 倍                                                                                                  |
| **先收集再批量处理**      | 并发阶段只收集（`concurrent_vector`），后续阶段串行/并行处理                                                                                                |
| **无锁结构**          | 见《[无锁数据结构](/0159_PARA_Sync_LockFree)》                                                                                                   |

表中两列：「方案」，「说明」。

``` cpp
tbb::enumerable_thread_specific<std::vector<int>> local;       // 每个线程一个 vector
tbb::parallel_for(range, [&](auto& r) { auto& v = local.local(); for (...) v.push_back(...); });
std::vector<int> all;
for (auto& v : local) all.insert(all.end(), v.begin(), v.end());   // 合并（串行或再并行）
```

## 如何评估

1.  与"标准容器 + 单锁"、"线程局部 +
    合并"**对比基准**，在**目标线程数与访问比例**（读写比、冲突率）下测量，见《[基线](/0084_OPT_Method_Baseline)》；
2.  看**锁/原子争用**：VTune Threading 的等待时间，`perf c2c` 看缓存行争用，见《[Vtune
    Threading](/0065_Tools_Vtune_AT_Threading)》；
3.  扩展曲线是否随线程数改善，见《[Scalability](/0079_OPT_Method_Scalability)》。

## 小结

  - 标准容器不线程安全；全局加锁会成为瓶颈；
  - **并发容器**用细粒度锁/无锁/分段实现多线程同时访问：`concurrent_vector`、`concurrent_queue`、`concurrent_hash_map`、`concurrent_unordered_*`
    等；
  - 代价：**单线程更慢、接口受限、遍历非快照**；
  - 能**避免共享**（线程局部 + 归约/合并、分片）就不要共享。

## Reference

  - [oneTBB 文档: Concurrent
    Containers](https://oneapi-src.github.io/oneTBB/)
  - Michael Voss, Rafael Asenjo, James Reinders, *Pro TBB*
