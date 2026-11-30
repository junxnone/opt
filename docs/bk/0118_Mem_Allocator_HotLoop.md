-----

| Title     | Mem Allocator HotLoop                              |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:55Z`                             |
| Updated @ | `2026-11-30T10:20:55Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/118) |

-----

# 避免热循环内分配

**最便宜的分配就是不做分配。** 在**热循环**（被反复执行的内层代码）里调用 `new`/`malloc`、构造
`std::vector`/`std::string`、`push_back`
触发扩容，都会带来**分配开销、潜在的系统调用、锁竞争、缓存污染和延迟抖动**。在使用更快的分配器之前，应先**消除不必要的分配**，这通常比换分配器收益更大。分配器与池见《[jemalloc
与
tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》《[内存池](/0116_Mem_Allocator_Pool)》《[std::pmr](/0117_Mem_Allocator_PMR)》。

## 分配的成本

一次堆分配（`malloc` + `free`）的成本包含：

| 成本          | 说明                                                                             |
| ----------- | ------------------------------------------------------------------------------ |
| **查找/管理开销** | 在空闲结构中找合适块、更新元数据，几十到几百 ns                                                      |
| **锁与同步**    | 多线程下可能竞争 arena 锁                                                               |
| **系统调用/缺页** | 向 OS 要新页（`brk`/`mmap`）、首次触摸触发缺页，成本以 μs 计                                       |
| **缓存污染**    | 新块与元数据占用缓存，旧数据被挤出                                                              |
| **构造/析构**   | 对象构造、析构函数调用（容器还要对每个元素构造/析构）                                                    |
| **延迟抖动**    | 偶发的大分配、内存整理造成尾延迟，见《[Latency 与 Throughput](/0078_OPT_Method_LatencyThroughput)》 |

表中两列：「成本」，「说明」。如果循环每次迭代做一次分配，**分配成本可能超过实际计算**。

## 识别热循环里的分配

``` bash
# 火焰图/perf 中看 malloc/free/new/operator new 的占比
perf record -g ./app && perf report --no-children | grep -E 'malloc|free|operator new|operator delete'
# 统计分配次数与大小分布
ltrace -c -e malloc+free ./app        # 开销大
# eBPF：按调用栈统计 malloc 次数
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @[ustack] = count(); }'
# heaptrack / valgrind --tool=dhat 精确定位分配热点
heaptrack ./app && heaptrack_gui heaptrack.app.*.gz
```

工具见《[火焰图](/0099_Tools_Linux_FlameGraph)》《[eBPF 与
bpftrace](/0103_Tools_Linux_eBPF)》《[valgrind
cachegrind](/0102_Tools_Valgrind)》（DHAT 工具）。

## 消除分配的手法

| 手法                          | 做法                                                             | 示例                                                                |
| --------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------- |
| **把分配移出循环（hoist）**          | 在循环外构造缓冲区，循环内复用                                                | 循环外 `std::vector<float> tmp(n);`，循环内只是写入                          |
| **`reserve` 预留容量**          | 已知大小时先 `reserve`，避免 `push_back` 反复扩容（每次扩容都要分配、拷贝、释放）           | `v.reserve(n);`                                                   |
| **`clear()` 而不是重新构造**       | `clear()` 保留容量，下次复用                                            | 循环内 `buf.clear(); fill(buf);`                                     |
| **使用栈上固定缓冲区**               | 小而大小有界的数据放栈上（`std::array`、`alloca`、小缓冲区优化）                     | `std::array<char, 256>`；`boost::small_vector`、`llvm::SmallVector` |
| **避免临时对象**                  | 传 `const&`/`string_view`/`span`，移动语义，避免拷贝；用 `emplace_back`     | `std::string_view` 代替 `const std::string&` 参数时的隐式构造               |
| **字符串拼接**                   | 预估长度 `reserve`，用 `append`/格式化到缓冲区，避免多次 `+`                     | `s.reserve(n); s += a; s += b;`                                   |
| **对象复用/对象池**                | 保留已构造对象重复使用，见《[内存池](/0116_Mem_Allocator_Pool)》                 | 连接池、缓冲区池                                                          |
| **Arena/monotonic**         | 临时数据使用 arena，一次性释放，见《[std::pmr](/0117_Mem_Allocator_PMR)》      | 每个请求一个 arena                                                      |
| **减少间接/节点式容器**              | `std::list`、`std::map` 每个元素一次分配，改用 `vector`、扁平 map（`flat_map`） | 排序 vector + 二分查找                                                  |
| **避免类型擦除的分配**               | `std::function` 捕获过大会堆分配；用模板、lambda、函数指针                       |                                                                   |
| **避免异常/RTTI 带来的分配**         | 热路径不要抛异常                                                       |                                                                   |
| **线程内本地缓冲（`thread_local`）** | 每线程一份可复用工作区                                                    |                                                                   |

表中三列：「手法」，「做法」，「示例」。

### 示例：移出循环

``` cpp
// 差：每次迭代都分配并释放一个向量
for (int i = 0; i < N; ++i) {
    std::vector<float> tmp(M);
    compute(input[i], tmp);
    consume(tmp);
}

// 好：分配一次，循环内复用
std::vector<float> tmp(M);
for (int i = 0; i < N; ++i) {
    compute(input[i], tmp);
    consume(tmp);
}
```

### 示例：reserve 与 emplace

``` cpp
std::vector<Item> v;
v.reserve(n);                       // 避免 log(n) 次扩容与拷贝
for (...) v.emplace_back(a, b);     // 原地构造，避免临时对象
```

## 容器扩容的代价

`std::vector::push_back` 在容量不足时会以倍数（常见 1.5 或
2）扩容，分配新内存、移动全部元素、释放旧内存。摊销下每个元素仍是
$O(1)$，但：

$$ \\text{总拷贝元素数} \\approx n \\cdot \\frac{r}{r-1} $$

其中：

  - $n$：最终元素个数；
  - $r$：扩容倍数（如 2 时约拷贝 $2n$ 次；1.5 时约拷贝 $3n$ 次）；
  - 扩容时还会让**指针、引用、迭代器失效**，并造成延迟尖峰。

所以**已知大小就 `reserve`**；未知大小则预估上界或分段处理。

## 如何验证

1.  对比优化前后 **`malloc/free` 调用次数**（`ltrace -c`、heaptrack、bpftrace）；
2.  对比**耗时与尾延迟**，见《[Google
    Benchmark](/0094_OPT_Bench_GoogleBenchmark)》《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
3.  对比 **缺页数与 RSS**；
4.  注意**微基准偏差**：重复分配相同大小的块会让分配器非常快（命中线程缓存），真实场景更慢，见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》。

## 小结

  - 热循环里的分配有**管理、同步、缺页、缓存污染、抖动**多重成本；
  - 先用 profiler/ heaptrack **找出**分配热点；
  - 手法：**移出循环、reserve、clear 复用、栈缓冲、避免临时对象、arena/池、减少节点式容器**；
  - **先减少分配，再优化分配器**。

## Reference

  - [heaptrack](https://github.com/KDE/heaptrack)
  - Chandler Carruth, *Efficiency with Algorithms, Performance with Data
    Structures*, CppCon 2014
