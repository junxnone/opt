-----

| Title     | PARA OpenMPI PointToPoint                          |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:40:07Z`                             |
| Updated @ | `2026-11-30T10:40:07Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/161) |

-----

# 点对点通信

**点对点通信（Point-to-Point Communication）** 是 MPI
中**一个进程向另一个特定进程发送消息**的基本通信方式，由**发送（Send）**
与**接收（Recv）** 配对完成。它是所有分布式内存并行程序的基础，**集合通信（Allreduce、Bcast 等）**
也是用点对点实现的。理解它的**阻塞与非阻塞、通信模式、协议、性能模型**，是写出高效 MPI
程序的关键。MPI 总览见《[OpenMPI](/0035_PARA_OpenMPI)》。

## 基本调用

``` c
#include <mpi.h>
int rank, size; MPI_Comm_rank(MPI_COMM_WORLD, &rank); MPI_Comm_size(MPI_COMM_WORLD, &size);
double buf[1000];

if (rank == 0)      MPI_Send(buf, 1000, MPI_DOUBLE, /*dest=*/1, /*tag=*/7, MPI_COMM_WORLD);
else if (rank == 1) MPI_Recv(buf, 1000, MPI_DOUBLE, /*source=*/0, /*tag=*/7, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

消息由**通信子（communicator）、源/目的进程、tag、数据类型与数量**共同标识匹配；接收可用
`MPI_ANY_SOURCE`/`MPI_ANY_TAG` 通配。

## 阻塞与非阻塞

| 类型                    | API                       | 返回时机                                  | 特点                                                  |
| --------------------- | ------------------------- | ------------------------------------- | --------------------------------------------------- |
| **阻塞（Blocking）**      | `MPI_Send` / `MPI_Recv`   | 调用返回时**缓冲区可以安全重用**（发送）/ **数据已到达**（接收） | 简单；**不重叠计算与通信**；写法不当可能**死锁**                        |
| **非阻塞（Non-blocking）** | `MPI_Isend` / `MPI_Irecv` | **立即返回**一个 `MPI_Request`，通信在后台进行      | 可以**重叠计算与通信**；需要用 `MPI_Wait/Test` 完成；完成前**不能修改缓冲区** |

表中三列：「类型」，「API」，「返回时机」与特点。

``` c
MPI_Request reqs[2];
MPI_Irecv(rbuf, n, MPI_DOUBLE, left,  0, comm, &reqs[0]);   // 先发起接收
MPI_Isend(sbuf, n, MPI_DOUBLE, right, 0, comm, &reqs[1]);   // 再发起发送
compute_interior();                                          // 与通信重叠：计算不依赖于边界数据的部分
MPI_Waitall(2, reqs, MPI_STATUSES_IGNORE);                   // 等待通信完成
compute_boundary();                                          // 再处理依赖边界的部分
```

这是**区域分解（halo exchange）** 的经典写法：内部计算与边界通信重叠，**隐藏通信延迟**。

## 死锁

``` c
// 两个进程互相先 Send 再 Recv：可能死锁
if (rank == 0) { MPI_Send(a, n, ..., 1, ...); MPI_Recv(b, n, ..., 1, ...); }
if (rank == 1) { MPI_Send(a, n, ..., 0, ...); MPI_Recv(b, n, ..., 0, ...); }
```

`MPI_Send` 对**小消息**通常会被 MPI 内部缓冲而"看似正常"，但对**大消息**会等待对方的 `Recv` 才完成 →
两边都在 `Send` 里等 → **死锁**（取决于实现与消息大小，所以是"不安全的"代码）。

| 解决办法                              | 说明                        |
| --------------------------------- | ------------------------- |
| **`MPI_Sendrecv`**                | 同时发送与接收，由 MPI 保证不死锁       |
| **非阻塞 `Isend/Irecv` + `Waitall`** | 先发起所有接收，再发送               |
| **调整顺序**                          | 偶数 rank 先发后收，奇数 rank 先收后发 |
| **`MPI_Bsend`（缓冲发送）**             | 用户提供缓冲，但要管理缓冲大小           |

表中两列：「解决办法」，「说明」。

## 发送模式

| 模式     | 调用          | 语义                                               |
| ------ | ----------- | ------------------------------------------------ |
| **标准** | `MPI_Send`  | MPI 自行决定是否缓冲；小消息常立即返回，大消息等对方接收                   |
| **同步** | `MPI_Ssend` | **必须等到对方开始接收**才返回；用于**验证程序没有隐含的缓冲依赖**（不会靠缓冲侥幸通过） |
| **缓冲** | `MPI_Bsend` | 拷贝到用户提供的缓冲后立即返回                                  |
| **就绪** | `MPI_Rsend` | 假设接收**已经发起**，可省略握手，但若未发起则出错                      |

表中三列：「模式」，「调用」，「语义」。非阻塞对应 `Isend/Issend/Ibsend/Irsend`。

## 协议：eager 与 rendezvous

MPI 实现通常根据消息大小选择协议：

``` mermaid
flowchart LR
    subgraph E["Eager（小消息）"]
        e1["发送方直接把数据发出<br/>接收方若尚未 Recv，先放入内部缓冲"] --> e2["Recv 时从缓冲拷贝"]
    end
    subgraph R["Rendezvous（大消息）"]
        r1["发送方发 请求(RTS)"] --> r2["接收方就绪后回复(CTS)"] --> r3["数据直接传输（可 RDMA 零拷贝）"]
    end
```

图中：

  - **Eager**：延迟低（一次传输），但要拷贝到内部缓冲、占内存，用于小消息（阈值通常几 KB 到几十 KB，可配置）；
  - **Rendezvous**：先握手，保证接收方已准备好，再直接传输（可零拷贝，配合
    RDMA，见硬件系列《[RDMA](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)》），**带宽高，但多一次往返延迟**。

## 性能模型

经典的 **Hockney 模型**：发送 $m$ 字节的消息耗时

$$ T(m) = \\alpha + \\beta, m $$

其中：

  - $\\alpha$：**延迟**（启动开销），与消息大小无关，包含软件栈和网络往返，同节点共享内存约 0.3–1
    μs，InfiniBand 约 1–2 μs，以太网/TCP 约十几到几十 μs；
  - $\\beta$：**每字节传输时间**（带宽的倒数，$\\beta=1/B$）；
  - $m$：消息字节数。

由此可知：

  - **小消息**时延迟 $\\alpha$ 占主导 → **合并小消息**（聚合成大消息一次发送）；
  - **大消息**时带宽 $\\beta m$ 占主导 → 关注网络带宽、避免多余拷贝；
  - 半带宽消息长度 $m\_{1/2}=\\alpha/\\beta$：达到峰值带宽一半所需的消息大小（例：$\\alpha=2,\\mu
    s$、$B=12.5$ GB/s，$m\_{1/2}\\approx 25$ KB）。

用 OSU Micro-Benchmarks（`osu_latency`、`osu_bw`）测量 $\\alpha$ 与带宽，见 [OSU
Micro-Benchmarks](https://mvapich.cse.ohio-state.edu/benchmarks/)。

## 优化要点

| 要点                      | 说明                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| **重叠计算与通信**             | 非阻塞 + 先计算不依赖通信的部分；注意 MPI 的**进度（progress）** 问题：很多实现只在进入 MPI 调用时才推进通信，可能需要周期性 `MPI_Test` 或使用异步进度线程 |
| **聚合小消息**               | 减少消息数，降低 $\\alpha$ 总开销                                                                           |
| **避免不必要的同步**            | 用非阻塞、`nowait` 风格，减少全局屏障                                                                          |
| **使用派生数据类型**            | `MPI_Type_vector` 等直接发送不连续数据，避免手工打包（但性能依赖实现，有时手工打包更快）                                            |
| **预先发起接收**              | 提前 `Irecv`，避免走"意外消息队列"（unexpected queue）的额外拷贝                                                    |
| **拓扑感知**                | 邻居进程尽量放在同一节点/同一交换机，见《[MPI + OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)》的进程放置                          |
| **持久通信**                | 重复相同模式用 `MPI_Send_init/Recv_init` + `MPI_Start`，省去重复建立开销                                         |
| **避免 `MPI_ANY_SOURCE`** | 通配接收需要额外匹配，可能影响性能与确定性                                                                            |
| **GPU 感知 MPI**          | 直接传递 GPU 缓冲区（CUDA-aware / GPUDirect RDMA），避免主机中转                                                 |

表中两列：「要点」，「说明」。

## 调试与剖析

  - **死锁/错误**：`MPI_Ssend` 验证；用 MUST、Intel MPI Correctness Checker 检查；
  - **性能**：Intel Trace Analyzer/mpiP/Score-P 查看通信模式、等待时间（`MPI_Wait`
    占比高说明在等对方，可能是负载不均衡，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》）；
  - 扩展性评估见《[强扩展与弱扩展](/0142_PARA_Theory_Scaling)》。

## 小结

  - 点对点通信 = **Send/Recv 配对**；分**阻塞/非阻塞**，有**标准/同步/缓冲/就绪**模式；
  - 注意**死锁**（用 `Sendrecv` 或非阻塞）、**eager/rendezvous** 协议；
  - 性能模型 $T=\\alpha+\\beta m$：**小消息聚合，大消息重叠与零拷贝**；
  - 用**非阻塞 + 计算通信重叠**隐藏延迟。

## Reference

  - [MPI Forum: MPI Standard](https://www.mpi-forum.org/docs/)
  - William Gropp et al., *Using MPI*, 3rd Edition
