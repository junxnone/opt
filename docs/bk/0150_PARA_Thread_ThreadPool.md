-----

| Title     | PARA Thread ThreadPool                             |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:30Z`                             |
| Updated @ | `2026-11-30T10:34:30Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/150) |

-----

# 线程池

**线程池（Thread Pool）**
预先创建一组**长期存活的工作线程**，用**任务队列**接收任务，空闲线程取任务执行。这样**避免为每个任务创建/销毁线程的开销**，也**限制并发线程数**（防止超额订阅）。几乎所有并行运行时（OpenMP、TBB、Java
`ExecutorService`、`asio`）内部都有线程池。线程基础见《[std::thread](/0148_PARA_Thread_StdThread)》《[pthread](/0149_PARA_Thread_Pthread)》。

## 结构

``` mermaid
flowchart LR
    P1["生产者 / 调用者<br/>提交任务"] --> Q["任务队列<br/>(线程安全)"]
    P2["生产者"] --> Q
    Q --> W1["工作线程 1"]
    Q --> W2["工作线程 2"]
    Q --> W3["工作线程 N"]
    W1 --> R["结果 / future / 回调"]
    W2 --> R
    W3 --> R
```

图中：

  - 若干**工作线程**循环地从队列取任务并执行；队列空则**阻塞等待**（条件变量）；
  - 调用者把任务（函数对象）**提交**到队列，可得到 `future` 以获取结果；
  - 线程数固定（常为核数），**线程在整个程序期间复用**。

## 为什么需要

| 问题（不用线程池）                        | 线程池的解决            |
| -------------------------------- | ----------------- |
| 每个任务创建线程：创建/销毁 约几十 μs，任务很小时开销占主导 | **线程复用**，提交任务只是入队 |
| 线程数不受控（每个请求一个线程）→ 超额订阅、内存耗尽      | **限制线程数**，多余任务排队  |
| 栈空间占用大                           | 只有 N 个线程的栈        |
| 无法统一管理优先级、取消、关闭                  | 集中管理              |

表中两列：「问题（不用线程池）」，「线程池的解决」。

## 一个简单实现

``` cpp
class ThreadPool {
    std::vector<std::thread> workers_;
    std::queue<std::function<void()>> tasks_;
    std::mutex m_; std::condition_variable cv_; bool stop_ = false;
public:
    explicit ThreadPool(size_t n) {
        for (size_t i = 0; i < n; ++i)
            workers_.emplace_back([this] {
                for (;;) {
                    std::function<void()> task;
                    {
                        std::unique_lock<std::mutex> lk(m_);
                        cv_.wait(lk, [this]{ return stop_ || !tasks_.empty(); });
                        if (stop_ && tasks_.empty()) return;
                        task = std::move(tasks_.front()); tasks_.pop();
                    }
                    task();                                   // 在锁外执行任务
                }
            });
    }
    template <class F, class... A>
    auto submit(F&& f, A&&... a) -> std::future<std::invoke_result_t<F, A...>> {
        using R = std::invoke_result_t<F, A...>;
        auto t = std::make_shared<std::packaged_task<R()>>(std::bind(std::forward<F>(f), std::forward<A>(a)...));
        auto fut = t->get_future();
        { std::lock_guard<std::mutex> lk(m_); tasks_.emplace([t]{ (*t)(); }); }
        cv_.notify_one();
        return fut;
    }
    ~ThreadPool() { { std::lock_guard<std::mutex> lk(m_); stop_ = true; } cv_.notify_all(); for (auto& w : workers_) w.join(); }
};
```

这个版本**所有线程共享一个队列和一把锁**，在任务很短、线程很多时，队列锁会成为瓶颈。

## 性能优化：从单队列到工作窃取

| 设计               | 说明                                                                                            | 适合                                          |
| ---------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **单共享队列**        | 简单，所有线程争用一把锁                                                                                  | 任务较大、线程数少                                   |
| **每线程队列 + 工作窃取** | 每个线程有自己的队列（deque），本线程取队尾（局部性好、无竞争），空闲线程从别处偷队首；见《[Work Stealing](/0157_PARA_TBB_WorkStealing)》 | 大量小任务、递归任务（fork-join），TBB/Cilk/Rust rayon 用 |
| **无锁队列**         | 用原子操作实现的 MPMC 队列，见《[无锁数据结构](/0159_PARA_Sync_LockFree)》                                        | 超高提交速率                                      |
| **任务批量提交/批量取**   | 一次取多个任务，摊薄锁开销                                                                                 | 小任务                                         |
| **按线程分片提交**      | 提交者轮询把任务放入不同线程的队列                                                                             | 均衡简单场景                                      |

表中三列：「设计」，「说明」，「适合」。

## 设计要点

### 线程数

  - **CPU 密集型**：线程数 ≈ 核数；
  - **I/O 密集型**：可更多，经验公式（Brian Goetz）：

$$ N\_{\\text{threads}} \\approx N\_{\\text{cores}} \\cdot \\left(1 +
\\frac{W}{C}\\right) $$

其中：

  - $N\_{\\text{cores}}$：可用核数；
  - $W$：任务中**等待**（I/O、阻塞）的时间；
  - $C$：任务中**计算**的时间；$W/C$ 越大，需要的线程越多；也可以参考《[Little's
    Law](/0088_OPT_Model_LittleLaw)》估算所需并发度；
  - 实际要**测量**，并避免超额订阅，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》。

### 任务粒度

任务应**远大于一次入队/出队/上下文的开销**（约 μs），常见经验是**每个任务至少几十 μs
的计算**；太小的任务应**成批**处理（一个任务处理一段数据）。

### 阻塞任务

线程池里的任务如果**长时间阻塞**（I/O、等待另一任务的结果），会占用工作线程，可能导致：

  - **死锁**：任务 A 等待任务 B 的结果，但 B 在队列中等线程，而所有线程都被 A 类任务占满；
  - 吞吐下降。

解决：把阻塞型任务放在**单独的线程池**；用异步
I/O；让任务**不阻塞地等待**（续延/回调）；让等待的线程帮忙执行其他任务（`task_arena`、"helping"）。

### 其他

| 问题            | 建议                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| **异常**        | 任务内异常要捕获，通过 `future` 传回，避免杀死工作线程                                                                                    |
| **优雅关闭**      | 停止接收新任务、等待队列清空、`join` 线程                                                                                            |
| **优先级与取消**    | 需要优先级队列/取消令牌（`std::stop_token`）                                                                                     |
| **亲和性与 NUMA** | 工作线程绑核，任务数据与线程同 NUMA 节点，见《[NUMA](/0072_Mem_NUMA)》                                                                   |
| **伪共享**       | 队列头尾、统计计数器等要对齐到 Cache Line，见《[Memory Cacheline](/0036_Mem_CacheLine)》                                               |
| **线程局部缓存**    | 每线程分配缓冲，减少共享分配器竞争，见《[jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》                                    |
| **多个线程池并存**   | 各库各自创建线程池会造成**总线程数过多**，应共享或限制（`OMP_NUM_THREADS`、TBB `global_control`），见《[超额订阅](/0151_PARA_Thread_Oversubscription)》 |

表中两列：「问题」，「建议」。

## 现成实现

| 库                                                                   | 说明                                                        |
| ------------------------------------------------------------------- | --------------------------------------------------------- |
| **oneTBB** `task_arena` / `parallel_for`                            | 工作窃取任务调度，推荐用于计算密集的并行，见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》 |
| **OpenMP**                                                          | 运行时自带线程池（线程复用），`#pragma omp parallel` 不重复创建线程             |
| **C++17 并行 STL**                                                    | 底层通常基于 TBB，见《[C++17 并行 STL](/0167_LIB_ParallelSTL)》       |
| **BS::thread\_pool、taskflow、cpp-taskflow、folly、asio::thread\_pool** | 第三方库                                                      |
| **Java `ExecutorService` / Python `concurrent.futures`**            | 其他语言的等价物                                                  |

表中两列：「库」，「说明」。**除非有特殊需求，优先使用成熟库，而不是手写线程池。**

## 小结

  - 线程池 = **预创建的工作线程 + 任务队列**，避免创建开销、限制并发；
  - 单队列简单但有锁竞争，**每线程队列 + 工作窃取**可扩展性更好；
  - 线程数按 **CPU/I-O 密集度**选择；**任务不能太小**，**阻塞任务要隔离**；
  - 注意异常、关闭、亲和性、伪共享与多个池共存导致的超额订阅。

## Reference

  - Anthony Williams, *C++ Concurrency in Action*, Chapter 9 Advanced
    thread management
  - Brian Goetz, *Java Concurrency in Practice*, Chapter 8
