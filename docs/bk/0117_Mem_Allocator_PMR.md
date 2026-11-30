-----

| Title     | Mem Allocator PMR                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:52Z`                             |
| Updated @ | `2026-11-30T10:20:52Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/117) |

-----

# std::pmr

**`std::pmr`（Polymorphic Memory Resource，多态内存资源，C++17）**
让**容器的分配策略在运行时可替换，而不改变容器的类型**。过去想让
`std::vector` 使用内存池，要把分配器作为**模板参数**（`std::vector<T,
MyAlloc<T>>`），这会改变类型、让不同分配器的容器无法互相赋值。`pmr` 用一个**虚基类
`memory_resource`** 把分配行为抽象出来，`std::pmr::vector<T>` 的类型固定，传入不同的 resource
即可。内存池原理见《[内存池](/0116_Mem_Allocator_Pool)》。

## 基本组成

``` mermaid
flowchart LR
    C["std::pmr::vector / string / map…<br/>(polymorphic_allocator)"] --> R["std::pmr::memory_resource*<br/>(抽象接口)"]
    R --> N["new_delete_resource<br/>(默认：全局 new/delete)"]
    R --> M["monotonic_buffer_resource<br/>(只增长，整体释放)"]
    R --> P["unsynchronized_pool_resource /<br/>synchronized_pool_resource<br/>(分大小类的池)"]
    R --> U["自定义资源<br/>(继承 memory_resource)"]
```

图中：

  - 容器内部使用 **`polymorphic_allocator`**，每次分配都通过 `memory_resource` 指针调用虚函数
    `do_allocate`；
  - 标准提供几种现成资源：**`new_delete_resource`**（默认）、**`monotonic_buffer_resource`**、**`unsynchronized_pool_resource`**、**`synchronized_pool_resource`**；
  - 你也可以继承 `memory_resource`，实现自己的策略（调试统计、共享内存、NUMA 本地分配等）。

## 常用资源

| 资源                             | 行为                                                       | 适用                              |
| ------------------------------ | -------------------------------------------------------- | ------------------------------- |
| `new_delete_resource()`        | 转发给 `operator new/delete`                                | 默认                              |
| `null_memory_resource()`       | 任何分配都抛 `bad_alloc`                                       | 作为"上游"禁止回退，用于确保完全在缓冲区内          |
| `monotonic_buffer_resource`    | **只向前（bump）分配，`deallocate` 什么都不做**，销毁/`release()` 时一次性归还 | **生命周期一致的大量临时对象**（一次请求、一帧、一次解析） |
| `unsynchronized_pool_resource` | 按大小类的池，**非线程安全**                                         | 单线程下大量小对象分配/释放                  |
| `synchronized_pool_resource`   | 带锁的线程安全池                                                 | 多线程共享（有锁开销，更优方案是每线程一个非同步池）      |

表中三列：「资源」，「行为」，「适用」。

## 使用示例

### 栈上缓冲区 + monotonic：零 malloc 的临时容器

``` cpp
#include <memory_resource>
#include <vector>
#include <string>

void handle_request() {
    alignas(std::max_align_t) std::byte buf[16 * 1024];          // 栈上 16 KB 缓冲区
    std::pmr::monotonic_buffer_resource arena{buf, sizeof(buf),
                                              std::pmr::new_delete_resource()};  // 用完再回退到堆
    std::pmr::vector<std::pmr::string> words{&arena};             // 容器和元素都用 arena
    for (int i = 0; i < 100; ++i) words.emplace_back("hello-" + std::to_string(i));
    // …处理…
}   // arena 销毁，一次性释放，无需逐个释放
```

要点：`pmr::string` 作为 `pmr::vector` 的元素时，会**自动继承容器的
resource**（"uses-allocator construction"），整个数据结构都落在同一个 arena 里。

### 池资源

``` cpp
std::pmr::unsynchronized_pool_resource pool;
std::pmr::unordered_map<int, std::pmr::string> m{&pool};     // map 节点从池里分配
```

大量节点型容器（`map`、`list`、`unordered_map`）频繁插入删除时，节点分配集中、局部性更好，对比通用 `malloc`
常有明显提速。

### 设置全局默认资源

``` cpp
std::pmr::set_default_resource(&my_resource);   // 影响之后默认构造的 pmr 容器
```

## 优势与代价

| 优势                                        | 代价                                                         |
| ----------------------------------------- | ---------------------------------------------------------- |
| **类型固定**：`pmr::vector<int>` 与是否用池无关，接口更简单 | 每次分配多一次**虚函数调用**（比直接 `malloc` 的开销小，但比无状态模板分配器略大）           |
| 运行时选择策略                                   | 容器多存一个 resource 指针（占 8 字节）                                 |
| 栈缓冲 + monotonic，**零堆分配**，极快               | 要保证 **resource 的生命周期长于使用它的容器**                             |
| 一次性释放，省去逐个析构后的 free                       | monotonic 不回收中间释放的内存，长期运行内存只增不减                            |
| 方便做调试/统计资源包装                              | 嵌套容器要使用 `pmr::` 版本（`pmr::vector<pmr::string>`），否则内层仍用全局分配器 |

表中两列：「优势」，「代价」。

## 注意事项

1.  **生命周期**：容器析构时需要 resource 仍有效，所以**声明顺序要让 resource 先构造、后销毁**；
2.  **容器拷贝/移动**：拷贝构造默认使用**目标类型的默认 resource**，不会沿用源的
    resource（`select_on_container_copy_construction`）；赋值与移动要注意两个容器
    resource 是否相等（不相等会退化为逐元素拷贝）；
3.  **线程安全**：`monotonic_buffer_resource` 与
    `unsynchronized_pool_resource` **不是线程安全的**；多线程用每线程独立实例；
4.  **对齐**：缓冲区要满足对象对齐；
5.  **与第三方库**：库的接口若固定使用 `std::allocator`，无法直接使用 pmr；
6.  在**热循环内**反复创建/销毁容器时，配合 monotonic + `release()`
    复用缓冲，见《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》；
7.  **编译器与标准库支持**：GCC 9+、Clang（libc++ 较新版本）、MSVC 对 `<memory_resource>`
    支持程度不同，需要确认。

## 小结

  - `std::pmr` 用**运行时多态的内存资源**替换模板分配器，**容器类型不变**；
  - `monotonic_buffer_resource` + 栈缓冲适合**同生命周期临时数据**，`pool_resource`
    适合**节点型容器**；
  - 注意**生命周期、线程安全、拷贝语义、嵌套容器**；
  - 与内存池、减少热循环分配配合使用，收益以基准验证。

## Reference

  - [C++ reference:
    std::pmr::memory\_resource](https://en.cppreference.com/w/cpp/memory/memory_resource)
  - Pablo Halpern, *Allocators: The Good Parts*, CppCon 2017
