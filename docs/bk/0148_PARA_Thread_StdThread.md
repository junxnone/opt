-----

| Title     | PARA Thread StdThread                              |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:24Z`                             |
| Updated @ | `2026-11-30T10:34:24Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/148) |

-----

# std::thread

`std::thread`（C++11）是标准库提供的**线程**抽象：用一个函数（或可调用对象）创建一个操作系统线程并发执行。它是多线程编程的最基础构件，跨平台，底层通常是
`pthread`（Linux）或 Windows
线程。本文介绍它的使用、生命周期规则、与性能相关的注意点；更高层的抽象见《[线程池](/0150_PARA_Thread_ThreadPool)》。pthread
见《[pthread](/0149_PARA_Thread_Pthread)》。

## 基本用法

``` cpp
#include <thread>
#include <vector>
#include <iostream>

void work(int id, const std::vector<int>& data, long long& out) {
    long long s = 0;
    for (int x : data) s += x;
    out = s;
}

int main() {
    std::vector<int> data(1'000'000, 1);
    long long r1 = 0, r2 = 0;
    std::thread t1(work, 1, std::cref(data), std::ref(r1));   // 创建线程立即开始执行
    std::thread t2(work, 2, std::cref(data), std::ref(r2));
    t1.join();      // 等待线程结束（必须在析构前 join 或 detach）
    t2.join();
    std::cout << r1 + r2 << "\n";
}
```

编译：`g++ -O2 -std=c++17 -pthread main.cpp`（Linux 需要 `-pthread`）。

## 关键规则

| 规则                           | 说明                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| **必须 `join()` 或 `detach()`** | `std::thread` 对象析构时若仍是 joinable，会调用 `std::terminate` 终止程序                            |
| **`join()`**                 | 阻塞等待线程结束，回收资源                                                                        |
| **`detach()`**               | 让线程在后台独立运行；需要保证它使用的资源（引用、指针）**在其结束前一直有效**，否则悬空引用                                     |
| **参数默认按值复制**                 | 要传引用必须用 `std::ref/std::cref`；传移动类型用 `std::move`                                      |
| **不可拷贝，可移动**                 | `std::thread t2 = std::move(t1)`                                                     |
| **异常**                       | 线程函数里抛出的异常**不会**传到创建者，会 `terminate`；需要自己捕获并传递（`std::promise` / `std::exception_ptr`） |
| **C++20 `std::jthread`**     | 析构时**自动 join**，并支持**协作式取消**（`std::stop_token`），更安全，推荐                                |

表中两列：「规则」，「说明」。

## 同步与数据竞争

线程共享地址空间，**同时访问同一内存且至少一个写、没有同步 = 数据竞争（未定义行为）**。

``` cpp
#include <mutex>
#include <atomic>
std::mutex m;            long long total = 0;
std::atomic<long long> atotal{0};

void f() {
    { std::lock_guard<std::mutex> g(m); total += 1; }     // 互斥锁保护
    atotal.fetch_add(1, std::memory_order_relaxed);       // 原子操作
}
```

常用工具：`std::mutex`、`std::lock_guard/unique_lock/scoped_lock`、`std::condition_variable`、`std::atomic`、`std::future/promise`、`std::latch/barrier`（C++20）。性能影响见《[锁竞争](/0158_PARA_Sync_LockContention)》《[无锁数据结构](/0159_PARA_Sync_LockFree)》，内存序见硬件系列《[内存模型](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)》《[原子操作](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)》。

## 性能相关要点

### 1\. 线程创建销毁有成本

创建一个线程大约 **几十微秒**（分配栈、内核调度对象、可能的 `clone`
系统调用），销毁也有开销。**不要为很小的任务临时创建线程**；应使用**线程池**复用，见《[线程池](/0150_PARA_Thread_ThreadPool)》。

### 2\. 线程数

  - CPU 密集型任务：线程数约等于**核数**（`std::thread::hardware_concurrency()`
    返回逻辑核数，可能含超线程）；
  - I/O 密集型：可更多；
  - **超额订阅**（线程数 ≫
    核数）带来频繁上下文切换，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》。

### 3\. 绑核与亲和性

标准库**没有**设置亲和性的接口，需要用平台 API：

``` cpp
#include <pthread.h>
cpu_set_t set; CPU_ZERO(&set); CPU_SET(core_id, &set);
pthread_setaffinity_np(t.native_handle(), sizeof(set), &set);
```

或命令行 `taskset -c 0-7 ./app`、`numactl`，见《[NUMA](/0072_Mem_NUMA)》《[OpenMP
绑核](/0027_PARA_OpenMP_BindCore)》。

### 4\. 伪共享

不同线程频繁写**位于同一 Cache Line 的不同变量**会引发缓存行来回传递：

``` cpp
struct Counters { long a; long b; };                     // a、b 同一 Cache Line → 伪共享
struct alignas(64) Padded { long v; };                   // 每个计数器独占一条 Cache Line
Padded counters[NTHREADS];
```

见《[Memory Cacheline](/0036_Mem_CacheLine)》。

### 5\. 线程局部存储

`thread_local`
变量每个线程一份，**免同步**，常用于每线程缓冲、随机数生成器、局部归约，见《[Reduction](/0144_PARA_Patterns_Reduction)》。

### 6\. 栈大小与线程创建失败

默认栈约 8
MB（Linux），虚拟地址空间占用大；线程过多会创建失败（`std::system_error`）。大量并发请优先用事件驱动/协程。

## 手动切分示例

``` cpp
unsigned T = std::max(1u, std::thread::hardware_concurrency());
std::vector<std::thread> ts; std::vector<long long> partial(T);     // 注意 partial 的伪共享，可填充
size_t chunk = (n + T - 1) / T;
for (unsigned t = 0; t < T; ++t)
    ts.emplace_back([&, t] {
        size_t b = t * chunk, e = std::min(n, b + chunk);
        long long s = 0; for (size_t i = b; i < e; ++i) s += a[i];
        partial[t] = s;
    });
for (auto& th : ts) th.join();
long long total = std::accumulate(partial.begin(), partial.end(), 0LL);
```

对规则的数据并行，用 OpenMP/TBB/并行 STL
更简洁、调度更好，见《[OpenMP](/0032_PARA_OpenMP)》《[C++17
并行 STL](/0167_LIB_ParallelSTL)》。

## 小结

  - `std::thread` 创建 OS 线程；析构前必须 **`join`/`detach`**，推荐
    **`std::jthread`**；
  - 参数按值复制，引用用 `std::ref`；异常不会跨线程传播；
  - 共享数据需要**同步**，否则是数据竞争；
  - 性能：**避免频繁创建线程（用线程池）、控制线程数、绑核、避免伪共享、用 `thread_local`**。

## Reference

  - [C++ reference:
    std::thread](https://en.cppreference.com/w/cpp/thread/thread)
  - Anthony Williams, *C++ Concurrency in Action*, 2nd Edition
