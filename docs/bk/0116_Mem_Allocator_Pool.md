-----

| Title     | Mem Allocator Pool                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:49Z`                             |
| Updated @ | `2026-11-30T10:20:49Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/116) |

-----

# 内存池

**内存池（Memory Pool）**
预先申请一大块内存，之后**由自己切分、分配与回收**，而不是每次都向系统分配器（`malloc`/`new`）要。它特别适合**大量相同大小的小对象**、**频繁创建销毁**的场景：分配与释放都变成**几条指令**的指针操作，没有系统调用，没有锁（或锁很轻），而且对象在内存里**紧挨着**，局部性更好。分配器总览见《[Mem
Allocator](/0074_Mem_Allocator)》。

## 为什么比通用分配器快

| 通用 `malloc`              | 内存池                |
| ------------------------ | ------------------ |
| 要处理任意大小，需要查找合适空闲块（搜索/合并） | 块大小固定，**O(1)** 取一个 |
| 每个块带有元数据（头部、边界标记）        | 可以无元数据或极少          |
| 多线程需要同步                  | 线程本地池无需同步          |
| 对象散落在堆各处，局部性差            | 同类对象连续，**缓存友好**    |
| 释放时可能合并、返还系统             | 释放只是放回空闲链表         |
| 碎片                       | 固定大小块几乎无外部碎片       |

表中两列：「通用 `malloc`」与「内存池」的对比。

## 基本结构：固定大小块的空闲链表池

``` mermaid
flowchart LR
    subgraph Pool["预先分配的大块内存 (Chunk)"]
        b0["块 0"] --> b1["块 1"] --> b2["块 2"] --> b3["块 3"] --> b4["…"]
    end
    F["空闲链表头 free_list"] --> b1
    b1 -. "next" .-> b3
    b3 -. "next" .-> b4
```

图中：

  - 一次性向系统申请一个大 **Chunk**，切成许多**等大小的块**；
  - 未使用的块通过**空闲链表**串起来：块自身的头几个字节存放"下一个空闲块"的指针（**侵入式空闲链表**，不需要额外元数据）；
  - **分配** = 取链表头；**释放** = 把块放回链表头，两者都是 O(1) 的指针操作。

## 简单实现

``` cpp
template <typename T, size_t BlockCount = 1024>
class Pool {
    union Slot { Slot* next; alignas(T) unsigned char storage[sizeof(T)]; };
    Slot* free_ = nullptr;
    std::vector<std::unique_ptr<Slot[]>> chunks_;
    void grow() {
        auto chunk = std::make_unique<Slot[]>(BlockCount);
        for (size_t i = 0; i + 1 < BlockCount; ++i) chunk[i].next = &chunk[i + 1];
        chunk[BlockCount - 1].next = free_;
        free_ = &chunk[0];
        chunks_.push_back(std::move(chunk));
    }
public:
    template <class... A> T* create(A&&... a) {
        if (!free_) grow();
        Slot* s = free_; free_ = s->next;
        return new (s) T(std::forward<A>(a)...);       // placement new
    }
    void destroy(T* p) {
        p->~T();
        Slot* s = reinterpret_cast<Slot*>(p);
        s->next = free_; free_ = s;
    }
};
```

这个版本**非线程安全**，每个线程用自己的池。多线程共享需要加锁，或每线程一个池、跨线程释放时回送到所属池（复杂）。

## 其他池的形态

| 类型                                | 说明                              | 适用                                                                                               |
| --------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------ |
| **固定大小块池**                        | 上面所示                            | 大量同类小对象（节点、连接、请求对象）                                                                              |
| **多级大小类池**                        | 为不同大小建多个池（8、16、32、…），按请求大小选择    | 通用小对象分配器（jemalloc/tcmalloc 的内部思路，见《[jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》） |
| **Arena / 线性分配器（bump allocator）** | 只向前移动指针分配，**不能单独释放**，整体一次性释放/重置 | 一次请求/一帧内的临时数据，生命周期相同；见《[std::pmr](/0117_Mem_Allocator_PMR)》的 monotonic\_buffer\_resource         |
| **栈分配器**                          | 后进先出，只能按反序释放                    | 作用域内临时数据                                                                                         |
| **对象池（Object Pool）**              | 池中对象**保持已构造状态**重复使用，避免构造/析构开销   | 构造昂贵的对象（连接、缓冲区、线程）                                                                               |
| **Slab 分配器**                      | Linux 内核使用，按对象类型缓存，保留已初始化对象     | 内核对象                                                                                             |

表中三列：「类型」，「说明」，「适用」。

## 使用要点

1.  **选对粒度**：每个池服务**生命周期相近、大小相同**的对象；
2.  **预估容量**：初始块数合适，减少 `grow`；也可以限制上限以便失败时优雅降级；
3.  **对齐**：块起始地址满足对象对齐要求（`alignas`），必要时按 Cache Line 对齐以避免伪共享，见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
4.  **多线程**：每线程私有池 + 批量回收，或使用无锁空闲链表（注意 **ABA
    问题**，见《[无锁数据结构](/0159_PARA_Sync_LockFree)》）；
5.  **内存不归还**：池通常不会把空闲块还给 OS，长期运行要考虑峰值占用；
6.  **调试困难**：池内的越界、重复释放不易被 ASan/Valgrind 发现，需用调试模式（填充、毒化、哨兵）；
7.  **接口**：通过自定义 `operator new/delete`、`std::allocator` 兼容的分配器，或
    `std::pmr` 接入容器，减少侵入。

## 何时值得用

``` text
先剖析：分配/释放（malloc/free/new/delete）在火焰图里占比高吗？
  ├─ 占比很低（<3%）→ 不必引入内存池
  └─ 占比高、且是大量小对象 → 内存池/对象池 或 替换为 jemalloc/tcmalloc
```

收益的大小以**分配占比**与**局部性改善**为准，用基准验证，见《[基线](/0084_OPT_Method_Baseline)》。注意**先减少分配**往往更有效，见《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》。

## 小结

  - 内存池**预先申请、自行切分**，分配/释放变成 **O(1) 的指针操作**，且对象局部性好；
  - 形态：**固定块池、Arena、对象池、Slab**；
  - 注意**对齐、线程安全、不归还内存、调试困难**；
  - 以剖析数据决定是否引入。

## Reference

  - [Wikipedia: Memory pool](https://en.wikipedia.org/wiki/Memory_pool)
  - [Linux kernel: Slab
    allocator](https://www.kernel.org/doc/html/latest/mm/slab.html)
