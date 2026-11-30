-----

| Title     | PARA SYCL Memory                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:39Z`                             |
| Updated @ | `2026-11-30T10:48:39Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/173) |

-----

# USM 与 Buffer

SYCL 提供两种**管理主机与设备之间数据**的方式：**Buffer/Accessor 模型**（运行时自动管理数据依赖与传输）和
**USM（Unified Shared Memory，统一共享内存）模型**（用**指针**，更像
C/C++，由程序员管理依赖）。理解两者的差异，是写出**高效且正确**的
SYCL 程序的基础。队列与事件见《[Queue 与 Event](/0174_PARA_SYCL_Queue)》，SYCL 概念见《[SYCL
Concepts](/0029_PARA_SYCL_Concepts)》。

## Buffer / Accessor 模型

**Buffer** 是对一块数据的抽象，**不直接暴露地址**；内核通过 **Accessor**
声明访问意图（读/写/读写），**运行时据此自动推导任务依赖、安排数据拷贝**。

``` cpp
std::vector<float> a(N), b(N), c(N);
{
    sycl::buffer<float> A(a), B(b), C(c);                    // 包装主机数据（可零拷贝使用）
    q.submit([&](sycl::handler& h) {
        sycl::accessor ra(A, h, sycl::read_only);
        sycl::accessor rb(B, h, sycl::read_only);
        sycl::accessor wc(C, h, sycl::write_only, sycl::no_init);   // no_init：不需要保留旧内容，避免无用拷贝
        h.parallel_for(N, [=](sycl::id<1> i) { wc[i] = ra[i] + rb[i]; });
    });
}   // buffer 析构：等待内核完成，并把结果写回主机数据 c
```

特点：

  - **依赖自动推导**：两个内核访问同一 buffer，运行时按读/写模式建立**依赖图（DAG）**，保证顺序；
  - **数据移动自动**：运行时在需要时把数据拷贝到设备，在 buffer 销毁（或 `host_accessor`）时同步回主机；
  - **所有权**：buffer 活着期间，主机不应直接访问其底层数据；
  - 适合**初学、依赖关系复杂**、不想手动管理拷贝的场景。

## USM 模型

**USM** 用**指针**访问设备可见的内存，与 CUDA 的 `cudaMalloc/cudaMallocManaged`
相似。三种分配类型：

``` cpp
float* d = sycl::malloc_device<float>(N, q);     // 设备内存：只有设备能访问，最快
float* h = sycl::malloc_host<float>(N, q);       // 主机内存：设备可通过 PCIe 访问（零拷贝，带宽低）
float* s = sycl::malloc_shared<float>(N, q);     // 共享内存：自动在主机与设备间迁移（页级）
// ... 使用 ...
sycl::free(d, q);
```

| 类型         | 位置   | 谁能访问                | 特点                                                             |
| ---------- | ---- | ------------------- | -------------------------------------------------------------- |
| **device** | 设备显存 | 仅设备（主机需显式 `memcpy`） | **性能最好**，需要显式拷贝                                                |
| **host**   | 主机内存 | 主机与设备（设备经总线远程访问）    | 无需拷贝，但**设备访问慢**（PCIe 带宽/延迟），适合小量或一次性访问                         |
| **shared** | 自动迁移 | 主机与设备               | 编程最简单；运行时**按需迁移页面**，首次访问有缺页/迁移开销，可用 `prefetch`/`mem_advise` 优化 |

表中四列：「类型」，「位置」，「谁能访问」，「特点」。

### USM 的数据传输与依赖

``` cpp
q.memcpy(d, host_src, N * sizeof(float));                 // 主机 → 设备（异步）
auto e = q.parallel_for(N, [=](sycl::id<1> i) { d[i] *= 2.0f; });   // 返回事件 e
q.memcpy(host_dst, d, N * sizeof(float), e);              // 依赖事件 e：等内核完成后再拷回
q.wait();                                                 // 等待全部完成
```

**与 buffer 不同，USM 不自动推导依赖**：

  - 使用**顺序队列**（`sycl::property::queue::in_order()`）：命令按提交顺序执行，最简单；
  - 使用**乱序队列（默认）**时要**用事件 `depends_on(e)`** 或 `q.wait()`
    显式表达依赖，否则两个命令可能并发执行产生错误；
  - 见《[Queue 与 Event](/0174_PARA_SYCL_Queue)》。

## 两种模型对比

| 对比               | Buffer/Accessor              | USM                               |
| ---------------- | ---------------------------- | --------------------------------- |
| 编程风格             | 声明式，**依赖自动**                 | 指针式，类似 C/CUDA，**依赖手动**            |
| 数据传输             | 运行时自动                        | 显式 `memcpy`（device），或自动迁移（shared） |
| 指针算术、链表、复杂数据结构   | **不方便**（没有地址，指针不能在设备端传递）     | **自然**（指针即可，可包含指针的结构）             |
| 与已有 C/C++ 库/代码对接 | 不便                           | **方便**（直接传指针）                     |
| 性能控制             | 运行时决定传输时机，**不易调优**（可能产生冗余拷贝） | **精细控制**，更易达到最优                   |
| 开销               | 依赖图管理有运行时开销（小）               | 极小                                |
| 适合               | 简单程序、依赖复杂、快速原型               | 性能关键、已有指针代码、需要复杂数据结构、多 GPU        |

表中三列：「对比」，「Buffer/Accessor」，「USM」。实践中**性能关键代码首选 USM（device 内存 + 显式拷贝 +
顺序/事件管理）**，也可以混用。

## 性能要点

1.  **减少主机↔设备传输**：PCIe 带宽（几十 GB/s）远低于显存带宽（数百
    GB\~TB/s），应**让数据驻留设备**，合并多个小内核，见《[Advisor
    Offload Modeling](/0109_Tools_Advisor_Offload)》；
2.  **计算与传输重叠**：用多个队列/流，异步 `memcpy` + 内核并发，需要\*\*固定内存（pinned/host
    USM）\*\*以达到最高带宽；
3.  **集成 GPU（iGPU）**：主机与设备共享物理内存，**`malloc_shared`/`malloc_host` 与
    buffer 的"零拷贝"** 可避免拷贝，见硬件系列《[Intel
    iGPU](https://junxnone.github.io/xwiki/#/0317_Hardware_GPU_iGPU_iGPU)》；
4.  **shared 内存的迁移开销**：首次访问迁移页面，**应预取**（`q.prefetch(ptr,
    bytes)`）、`mem_advise` 指定偏好，避免在热循环中触发缺页；
5.  **对齐**：分配对齐到 64
    字节/页，便于合并访问与传输，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》；
6.  **buffer 的 `no_init`、`sycl::property::buffer::use_host_ptr`**
    控制拷贝行为；
7.  **`host_accessor`**：主机访问 buffer 会阻塞到相关内核完成，避免在热路径中频繁使用；
8.  **多设备**：USM 指针属于创建它的**上下文**，跨设备共享需要同一上下文与设备支持（P2P/共享）。

## 常见错误

| 错误                               | 说明                                            |
| -------------------------------- | --------------------------------------------- |
| USM 异步命令之间**缺少依赖**               | 乱序队列下 `memcpy`、内核并发执行，结果错误；加 `in_order` 或事件依赖 |
| 在设备内核中访问 **host/shared 以外的主机指针** | 非法，崩溃或错误                                      |
| 忘记 `free`                        | USM 分配需手动释放（可用 RAII 封装）                       |
| 访问 `device` USM 内存的主机代码          | 非法，必须 `memcpy`                                |
| 使用 buffer 期间主机直接读写底层数据           | 数据竞争                                          |
| 内核捕获了 `std::vector` 等主机对象        | 内核只能捕获**可拷贝到设备的平凡类型**与指针/accessor             |

表中两列：「错误」，「说明」。

## 小结

  - **Buffer/Accessor**：声明访问意图，**运行时自动管理依赖与传输**，简单；
  - **USM**：用指针（device/host/shared），**依赖与拷贝自己管**，灵活、性能可控、便于复杂结构；
  - 性能关键：**减少传输、重叠传输与计算、用 device 内存、shared 预取、对齐**；
  - 乱序队列下 USM 必须**显式依赖**。

## Reference

  - [SYCL 2020 Specification:
    USM](https://registry.khronos.org/SYCL/specs/sycl-2020/html/sycl-2020.html)
