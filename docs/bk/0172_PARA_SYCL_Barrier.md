-----

| Title     | PARA SYCL Barrier                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:36Z`                             |
| Updated @ | `2026-11-30T10:48:36Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/172) |

-----

# Barrier

**Barrier（屏障）** 是 GPU 内核里**同一个 work-group 内的同步点**：所有 work-item
必须都到达屏障，才能继续执行之后的代码；同时它提供**内存栅栏**，保证屏障前的写入对组内其他
work-item 在屏障后可见。它是使用**局部内存（共享内存）** 协作的前提。但屏障**只能同步 work-group 内部**，不同
work-group 之间不能用它同步。层次结构见《[Work-Group 与
Sub-Group](/0171_PARA_SYCL_WorkGroup)》。

## 为什么需要

``` mermaid
flowchart LR
    A["阶段 1：每个 work-item 把一部分数据<br/>从全局内存加载到局部内存"] --> B["barrier：等待所有 work-item 完成加载"] --> C["阶段 2：每个 work-item 读取<br/>其他 work-item 加载的数据做计算"]
```

图中：如果没有屏障，某个 work-item 可能在**别的 work-item
还没写完**局部内存时就去读，读到旧数据（数据竞争）；屏障保证**所有写完成后才开始读**。

典型场景：**分块矩阵乘、卷积/Stencil 的瓦片、归约、前缀和、转置**——先协作地把一块数据搬到局部内存，再基于它计算，见《[Loop
Tiling](/0125_Loop_Tiling)》《[Shared
Memory](/0177_GPU_CUDA_SharedMemory)》。

## SYCL 用法

``` cpp
q.submit([&](sycl::handler& h) {
    sycl::local_accessor<float, 1> tile(sycl::range<1>(256), h);       // 局部内存（SYCL 2020）
    h.parallel_for(sycl::nd_range<1>(N, 256), [=](sycl::nd_item<1> it) {
        size_t l = it.get_local_id(0), g = it.get_global_id(0);
        tile[l] = in[g];                                                // 1) 每个 work-item 写一个元素到局部内存
        sycl::group_barrier(it.get_group());                            // 2) 屏障（SYCL 2020）；等价旧写法 it.barrier(sycl::access::fence_space::local_space)
        float left = tile[(l + 255) % 256];                             // 3) 读取邻居（其他 work-item 写入的）
        out[g] = tile[l] + left;
    });
});
```

| API                                | 说明                                                              |
| ---------------------------------- | --------------------------------------------------------------- |
| `sycl::group_barrier(group)`       | SYCL 2020：对 work-group（或 sub-group）的屏障，默认带 fence                |
| `it.barrier(fence_space)`          | 旧 API：`local_space`、`global_space`、`global_and_local` 指定栅栏的内存空间 |
| `sycl::atomic_fence(order, scope)` | 单独的内存栅栏（不带同步）                                                   |
| `sycl::group_barrier(sub_group)`   | **sub-group 屏障**，通常是空操作（sub-group 内锁步），但保证内存顺序                  |

表中两列：「API」，「说明」。

## 屏障规则（非常重要）

1.  **所有 work-item 必须到达同一个屏障**：若屏障位于**分支内**，而 work-group 内**有的 work-item
    走了分支、有的没走**，会**死锁或产生未定义行为**：
    
    ``` cpp
    if (l < 128) {
        sycl::group_barrier(it.get_group());      // 错误！只有一半 work-item 到达，其余永不到达 → 死锁/UB
    }
    ```
    
    正确做法：**让所有 work-item 都执行屏障**，只在屏障前后用条件限制读写。循环中的屏障也要保证**所有 work-item
    循环次数一致**；

2.  **只同步 work-group 内**：跨 work-group 无法用屏障同步（需要拆成多个内核、原子操作 +
    全局栅栏要非常小心，或使用协作 groups/设备级同步这类特殊功能）；

3.  **屏障 ≠ 原子**：屏障保证"屏障前的写在屏障后可见"，但不提供互斥；

4.  **屏障位置影响性能**：屏障让所有 work-item 等待最慢者，**过多/过宽的屏障会降低占用率**与吞吐。

## 性能影响与优化

| 影响                     | 说明                                                           | 优化                                                                             |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **等待最慢的 work-item**    | 组内负载不均时，快的空等                                                 | 均衡组内工作；把耗时不均的部分放在屏障之外                                                          |
| **阻止指令重排与延迟隐藏**        | 屏障两侧的访存/计算不能跨越                                               | **双缓冲**：用两块局部内存，在计算当前块时预加载下一块，减少屏障后的空等                                         |
| **占用率**                | 每个 work-group 使用的局部内存越多，驻留的 work-group 越少，屏障等待更难被其他 group 掩盖 | 控制局部内存大小与 work-group 大小，见《[Work-Group 与 Sub-Group](/0171_PARA_SYCL_WorkGroup)》 |
| **用 sub-group 通信替代屏障** | 只在 sub-group 内交换数据（shuffle/reduce）时，**不需要 work-group 屏障**    | 见《[Sub-Group 函数](/0175_PARA_SYCL_SubGroup)》                                    |
| **减少屏障次数**             | 合并多次加载，一次屏障完成                                                | 一次性协作加载整块数据                                                                    |

表中三列：「影响」，「说明」，「优化」。

### 归约中的屏障

``` cpp
// 树形归约：每一轮折半，轮间必须有屏障
for (size_t stride = wg_size / 2; stride > 0; stride >>= 1) {
    if (l < stride) tile[l] += tile[l + stride];
    sycl::group_barrier(it.get_group());           // 所有 work-item 都执行；条件只包住读写
}
```

最后一个 sub-group 内（`stride ≤ sub_group_size`）可以改用 **sub-group
归约**，省去屏障。见《[Reduction](/0144_PARA_Patterns_Reduction)》。

## 与其他系统的对应

| 系统         | 对应                                                                                      |
| ---------- | --------------------------------------------------------------------------------------- |
| **CUDA**   | `__syncthreads()`（block 内）、`__syncwarp()`、**cooperative groups** 的 `grid.sync()`（需特殊启动） |
| **OpenCL** | `barrier(CLK_LOCAL_MEM_FENCE)`、`work_group_barrier`                                     |
| **OpenMP** | `#pragma omp barrier`（线程团队内）                                                            |
| **MPI**    | `MPI_Barrier`                                                                           |
| **CPU 线程** | `std::barrier`（C++20）、`pthread_barrier_wait`                                            |

表中两列：「系统」，「对应」。同样的"所有参与者必须到达"规则适用，见《[OpenMP
Directives](/0020_PARA_OpenMP_Directives)》。

## 调试

  - **死锁/挂起**：多半是屏障在非统一分支里；检查所有路径；
  - **数据竞争**：缺少屏障导致读到旧数据，结果不稳定；用 Intel Inspector/调试器、将 work-group 缩小到 1
    对比；
  - 使用 SYCL 的 `-fsanitize` 或设备端检查工具，见《[DPC++
    Debug](/0016_PARA_DPCPP_DEBUG)》。

## 小结

  - Barrier = **work-group 内的同步 + 内存栅栏**，使协作式的"先写局部内存、后读"成为可能；
  - **所有 work-item 必须到达同一屏障**，不要放在不统一的分支里；
  - 屏障让组内等待最慢者，**减少次数、双缓冲、用 sub-group 通信替代**；
  - 不能跨 work-group 同步。

## Reference

  - [SYCL 2020 Specification:
    group\_barrier](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html)
