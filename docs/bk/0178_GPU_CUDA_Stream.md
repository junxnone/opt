-----

| Title     | GPU CUDA Stream                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:54Z`                             |
| Updated @ | `2026-11-30T10:48:54Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/178) |

-----

# CUDA Stream 与异步

**Stream（流）** 是 CUDA 里**一条按顺序执行的命令序列**（内核启动、内存拷贝、事件等）。**同一个 stream
内的命令严格按顺序执行；不同 stream 之间的命令可以并发执行**。配合**异步 API**，它让
**主机计算、数据传输、内核执行三者重叠**，提高 GPU 利用率与吞吐。这与 SYCL 的 queue
对应，见《[Queue 与 Event](/0174_PARA_SYCL_Queue)》；传输瓶颈的背景见《[USM 与
Buffer](/0173_PARA_SYCL_Memory)》。

## 默认流与异步

``` cuda
cudaMemcpy(d_in, h_in, bytes, cudaMemcpyHostToDevice);   // 同步：主机阻塞到拷贝完成
kernel<<<grid, block>>>(d_in, d_out);                    // 内核启动本身是异步的：主机立即返回
cudaMemcpy(h_out, d_out, bytes, cudaMemcpyDeviceToHost); // 默认流中等待前面的内核完成后拷贝；同步
```

  - **内核启动**对主机是**异步**的（提交后立即返回），但**默认流（流 0）** 中的操作按顺序执行；
  - 传统的**默认流（legacy default stream）**
    与其他阻塞流**隐式同步**（会等待并阻塞它们），容易无意破坏并发；可用编译选项
    `--default-stream per-thread` 让每个主机线程有独立默认流；
  - **`cudaMemcpy`（无 Async）对主机是同步的**，不利于重叠。

## 创建与使用多个 stream

``` cuda
cudaStream_t s[2];
for (int i = 0; i < 2; ++i) cudaStreamCreate(&s[i]);

for (int k = 0; k < chunks; ++k) {
    int i = k % 2;
    cudaMemcpyAsync(d_in[i], h_in + k * N, bytes, cudaMemcpyHostToDevice, s[i]);   // 异步拷贝（需要 pinned 内存）
    kernel<<<grid, block, 0, s[i]>>>(d_in[i], d_out[i]);                           // 在 stream i 中启动内核
    cudaMemcpyAsync(h_out + k * N, d_out[i], bytes, cudaMemcpyDeviceToHost, s[i]); // 异步拷回
}
cudaDeviceSynchronize();                                                            // 等待全部完成
for (auto& st : s) cudaStreamDestroy(st);
```

``` mermaid
flowchart LR
    subgraph S0["stream 0"]
        a1["H2D 块0"] --> a2["内核 块0"] --> a3["D2H 块0"] --> a4["H2D 块2"] --> a5["内核 块2"]
    end
    subgraph S1["stream 1"]
        b1["H2D 块1"] --> b2["内核 块1"] --> b3["D2H 块1"] --> b4["H2D 块3"]
    end
```

图中：两个 stream 交替处理数据块——stream 1 的拷贝与 stream 0 的内核**并发执行**，GPU
的**拷贝引擎与计算引擎同时忙碌**，隐藏了传输时间。

重叠后的总时间（粗略，$k$ 个块、三阶段时间 $t\_{H2D}, t\_{K}, t\_{D2H}$）：

$$ T\_{\\text{串行}} = k,(t\_{H2D}+t\_K+t\_{D2H}),\\qquad T\_{\\text{流水}}
\\approx (t\_{H2D}+t\_K+t\_{D2H}) + (k-1)\\max(t\_{H2D}, t\_K, t\_{D2H})
$$

其中最大项决定稳态吞吐；若三阶段均衡，加速接近 3
倍（再多受带宽/引擎数限制）。见《[Pipeline](/0146_PARA_Patterns_Pipeline)》。

## 重叠的前提条件

| 条件                                     | 说明                                                                                                         |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **使用 pinned（页锁定）主机内存**                 | `cudaMallocHost`/`cudaHostAlloc`/`cudaHostRegister`。**可分页内存**的异步拷贝会退化为同步（需先拷到临时固定缓冲）。固定内存也让 H2D/D2H 带宽达到最高 |
| **使用 `cudaMemcpyAsync` 并指定非默认 stream** | 默认流可能造成隐式同步                                                                                                |
| **硬件支持并发**                             | GPU 有独立的拷贝引擎（多数现代 GPU 有 1–2 个，支持同时 H2D 与 D2H）与足够的计算资源                                                      |
| **内核本身没占满 GPU**                        | 若一个内核已占满所有 SM，其他 stream 的内核无法并发（但与拷贝仍可重叠）                                                                  |
| **没有隐式同步**                             | `cudaMalloc/cudaFree`、`cudaMemcpy`（同步版）、默认流操作、某些 API 会隐式同步整个设备，要避免出现在热路径中                                  |
| **数据块大小适中**                            | 太小则启动开销占比大，太大则流水线填充时间长                                                                                     |

表中两列：「条件」，「说明」。

## Event：计时与依赖

``` cuda
cudaEvent_t start, stop;
cudaEventCreate(&start); cudaEventCreate(&stop);
cudaEventRecord(start, stream);
kernel<<<grid, block, 0, stream>>>(...);
cudaEventRecord(stop, stream);
cudaEventSynchronize(stop);                       // 主机等待事件
float ms; cudaEventElapsedTime(&ms, start, stop); // GPU 端计时（比 CPU 计时准确，不含主机开销）
```

| API                             | 用途                                                                                      |
| ------------------------------- | --------------------------------------------------------------------------------------- |
| `cudaEventRecord(e, s)`         | 在 stream 中插入事件                                                                          |
| `cudaEventSynchronize(e)`       | 主机阻塞到事件完成                                                                               |
| `cudaEventQuery(e)`             | 非阻塞查询                                                                                   |
| **`cudaStreamWaitEvent(s, e)`** | **让 stream s 等待另一个 stream 中的事件**：**跨 stream 依赖**（不阻塞主机），如"stream B 等 stream A 的拷贝完成再开始" |
| `cudaStreamSynchronize(s)`      | 主机等待某个 stream 的所有命令                                                                     |
| `cudaDeviceSynchronize()`       | 主机等待整个设备（慎用，成为全局屏障）                                                                     |

表中两列：「API」，「用途」。

## CUDA Graph

对于**重复执行的固定任务图**（许多小内核），启动开销（每个内核几 μs）可能成为瓶颈。**CUDA Graph**
把一系列命令**录制成图**，之后**一次提交整个图执行**：

``` cuda
cudaGraph_t graph; cudaGraphExec_t exec;
cudaStreamBeginCapture(s, cudaStreamCaptureModeGlobal);
kernelA<<<g, b, 0, s>>>(...);  kernelB<<<g, b, 0, s>>>(...);          // 录制
cudaStreamEndCapture(s, &graph);
cudaGraphInstantiate(&exec, graph, nullptr, nullptr, 0);
for (int i = 0; i < 1000; ++i) cudaGraphLaunch(exec, s);               // 重复执行，启动开销很低
```

适合推理循环、迭代算法（小内核多、CPU 启动成为瓶颈）。见《[Queue 与
Event](/0174_PARA_SYCL_Queue)》的"批量提交"思想。

## 多 GPU 与统一内存

  - 每个 GPU 有独立的 stream；用 `cudaSetDevice` 切换；P2P 拷贝
    `cudaMemcpyPeerAsync`（NVLink/PCIe），见硬件系列《[GPU
    互连](https://junxnone.github.io/xwiki/#/0421_Hardware_GPU_Interconnect)》；
  - **统一内存（`cudaMallocManaged`）** 自动迁移，使用 `cudaMemPrefetchAsync`
    提前迁移到目标设备，避免缺页，见《[USM 与
    Buffer](/0173_PARA_SYCL_Memory)》；
  - **流有序内存分配** `cudaMallocAsync/cudaFreeAsync`（CUDA 11.2+）避免同步式
    `cudaMalloc` 的开销。

## 常见问题

| 问题        | 原因                                                                                                | 解决                                   |
| --------- | ------------------------------------------------------------------------------------------------- | ------------------------------------ |
| 没有重叠      | 用了可分页内存、默认流、同步 API                                                                                | pinned 内存 + 非默认流 + `cudaMemcpyAsync` |
| 结果错误      | 跨 stream 访问同一数据缺少依赖                                                                               | `cudaStreamWaitEvent` 建立依赖           |
| 内核无法并发    | 单个内核占满 GPU（block 数很多）                                                                             | 这是正常的；重叠主要靠拷贝-计算                     |
| 主机成为瓶颈    | 每个内核后都同步、启动小内核太多                                                                                  | 去掉不必要的同步，用 CUDA Graph                |
| Python 框架 | PyTorch 的 `torch.cuda.Stream`、`non_blocking=True` 与 pinned memory（`pin_memory=True` 的 DataLoader） | 同样原则                                 |

表中三列：「问题」，「原因」，「解决」。

## 用 Nsight Systems 验证

重叠是否真正发生，要看**时间线**：H2D、内核、D2H 是否在不同 stream 上并发，GPU 是否有空洞。见《[Nsight
Systems](/0179_GPU_Nsight_Systems)》。

## 小结

  - **Stream** = 顺序命令队列，**同 stream 顺序、不同 stream 可并发**；
  - 重叠传输与计算：**pinned 内存 + `cudaMemcpyAsync` + 多个非默认 stream**，避免隐式同步；
  - **Event** 用于计时与跨 stream 依赖；**CUDA Graph** 降低重复小内核的启动开销；
  - 用 Nsight Systems 检查时间线。

## Reference

  - [CUDA C++ Programming Guide: Asynchronous Concurrent
    Execution](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - [CUDA C++ Best Practices
    Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
