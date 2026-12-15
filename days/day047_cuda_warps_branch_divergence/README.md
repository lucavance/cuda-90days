# Day 047 · CUDA Warps and Branch Divergence / CUDA Warp 与分支发散

Date / 日期: 2026-12-15

## Topic / 主题

**English:** Warp formation within a CUDA thread block, branch divergence within a warp, and the memory access patterns that result from grouping work by branch outcome.

**中文：** CUDA 如何在线程块内划分 Warp，如何判断同一个 Warp 内的分支发散，以及按分支结果重新分配任务会怎样改变访存模式。

## Goal / 目标

**English:** Given a one-dimensional launch and a branch condition, count the warps, identify the threads in each warp that take each path, and explain how a change to thread-to-element mapping can affect both branching and global memory access.

**中文：** 给定一维启动配置和分支条件，能算出 Warp 数，判断每个 Warp 的哪些线程走哪条路径，并解释线程与元素的映射变化会如何影响分支和全局内存访问。

## 10 Concept Questions / 10 个概念问题

### 1. Warps belong to blocks / Warp 在线程块内划分

**Question (English):** Both launch configurations start 20 threads. How many warps does each launch form, and why?

**问题（中文）：** 下面两种启动配置都启动 20 个线程。它们各形成多少个 Warp？为什么？

```cpp
vector_add<<<5, 4>>>(A, B, C, N);
vector_add<<<1, 20>>>(A, B, C, N);
```

**Explanation (English):** The first launch parameter gives the number of blocks, and the second gives the number of threads per block. CUDA groups the threads of each block into warps of up to 32 threads.

**解说（中文）：** 启动配置的第一个参数是块数，第二个是每块线程数。CUDA 在每个块内独立划分 Warp，每个 Warp 最多容纳 32 个线程。

**Correct Answer (English):** The first launch forms 5 warps, one in each four-thread block. The second forms 1 warp in its single 20-thread block.

**正确答案（中文）：** 第一种配置形成 5 个 Warp，每个四线程块形成 1 个。第二种配置只有一个含 20 个线程的块，形成 1 个 Warp。

### 2. A block with 33 threads / 33 个线程的块

**Question (English):** How many warps are formed by a launch of two blocks with 33 threads per block?

**问题（中文）：** 启动两个块，每块有 33 个线程。整个网格形成多少个 Warp？

```cpp
kernel<<<2, 33>>>();
```

**Explanation (English):** In each block, threads 0–31 fill the first warp and thread 32 occupies the second. In the formula below, `blocks` is the block count and `threads_per_block` is the number of threads per block. The division uses integer arithmetic.

**解说（中文）：** 每个块的线程 0–31 填满第一个 Warp，线程 32 单独占用第二个。下式中，`blocks` 是块数，`threads_per_block` 是每块线程数，除法采用整数除法。

```cpp
int warps = blocks * (threads_per_block / 32 + (threads_per_block % 32 != 0));
```

**Correct Answer (English):** There are 2 warps per block, for a total of 4.

**正确答案（中文）：** 每块形成 2 个 Warp，总共 4 个。

### 3. A branch at a warp boundary / 分支条件落在 Warp 边界

**Question (English):** With one block of 64 threads, will either warp diverge at the following condition?

**问题（中文）：** 使用一个含 64 个线程的块时，下面的条件会使任意一个 Warp 发生分支发散吗？

```cpp
if (threadIdx.x < 32) {
    // Add
} else {
    // Multiply
}
```

**Explanation (English):** Warp 0 contains threads 0–31 and warp 1 contains threads 32–63. Divergence depends on whether threads within a single warp choose different paths.

**解说（中文）：** Warp 0 包含线程 0–31，Warp 1 包含线程 32–63。判断分支发散时，要看同一个 Warp 内的线程是否选择不同路径。

**Correct Answer (English):** Both warps have a uniform branch outcome. Every thread in warp 0 takes the addition path, and every thread in warp 1 takes the multiplication path.

**正确答案（中文）：** 两个 Warp 内的分支结果都一致。Warp 0 的所有线程走加法路径，Warp 1 的所有线程走乘法路径。

### 4. A branch inside a warp / 分支条件落在 Warp 内部

**Question (English):** Keep the same launch and change the threshold to 40. Which warp diverges? How many of its threads take each path?

**问题（中文）：** 启动配置保持为一个含 64 个线程的块，将阈值改为 40。哪个 Warp 会发散？其中各有多少个线程走两条路径？

```cpp
if (threadIdx.x < 40) {
    // Add
} else {
    // Multiply
}
```

**Explanation (English):** The threshold splits warp 1 between threads 39 and 40. Threads 32–39 take the addition path and threads 40–63 take the multiplication path.

**解说（中文）：** 阈值在 Warp 1 的线程 39 和 40 之间。线程 32–39 走加法路径，线程 40–63 走乘法路径。

**Correct Answer (English):** Warp 1 diverges. It has 8 threads taking the addition path and 24 taking the multiplication path. All 32 threads in warp 0 take the addition path.

**正确答案（中文）：** Warp 1 发生发散，其中 8 个线程走加法路径、24 个走乘法路径。Warp 0 的 32 个线程都走加法路径。

### 5. Alternating branch outcomes / 分支结果交替出现

**Question (English):** In the same 64-thread block, even-numbered threads add and odd-numbered threads multiply. How many warps diverge, and how many threads in each warp take each path?

**问题（中文）：** 在同一个 64 线程块中，偶数编号线程走加法路径，奇数编号线程走乘法路径。几个 Warp 会发散？每个 Warp 内各有多少个线程走两条路径？

```cpp
if (threadIdx.x % 2 == 0) {
    // Add
} else {
    // Multiply
}
```

**Explanation (English):** Each group of 32 consecutive thread indices contains 16 even indices and 16 odd indices.

**解说（中文）：** 每组连续的 32 个线程编号里，偶数和奇数各有 16 个。

**Correct Answer (English):** Both warps diverge. Each has 16 threads taking the addition path and 16 taking the multiplication path.

**正确答案（中文）：** 两个 Warp 都发生发散，每个 Warp 中各有 16 个线程走加法路径、16 个走乘法路径。

### 6. A bounds check in the last warp / 最后一个 Warp 的边界检查

**Question (English):** Vector addition uses a single 64-thread block for arrays of length 50. Which warp has threads on both sides of the bounds check? How many of its threads add and how many skip the addition?

**问题（中文）：** 用一个 64 线程块计算长度为 50 的向量加法。哪个 Warp 里的线程对边界条件会有不同判断？其中有多少个线程执行加法，有多少个跳过？

```cpp
int i = threadIdx.x;
if (i < 50) {
    C[i] = A[i] + B[i];
}
```

**Explanation (English):** Warp 1 covers indices 32–63. The valid interval 32–49 has 18 indices, and the remaining interval 50–63 has 14.

**解说（中文）：** Warp 1 覆盖下标 32–63。有效区间 32–49 有 18 个下标，剩余区间 50–63 有 14 个。

**Correct Answer (English):** Warp 1 has 18 threads that add and 14 that skip the addition. Together these account for its 32 threads.

**正确答案（中文）：** Warp 1 有 18 个线程执行加法、14 个线程跳过，合计 32 个线程。

### 7. A bounds check in the first warp / 第一个 Warp 的边界检查

**Question (English):** For the same 64-thread block and the same condition, does warp 0 diverge? Why?

**问题（中文）：** 沿用同一个 64 线程块和相同条件，Warp 0 会发生分支发散吗？为什么？

**Explanation (English):** Warp 0 covers indices 0–31, all within the array of length 50.

**解说（中文）：** Warp 0 覆盖下标 0–31，都在长度为 50 的数组范围内。

**Correct Answer (English):** Warp 0 takes a uniform path because all 32 threads pass the bounds check and execute the addition.

**正确答案（中文）：** Warp 0 的 32 个线程都通过边界检查并执行加法，走的是同一条路径。

### 8. Partially filled warps / 未满的 Warp

**Question (English):** Keep the array length at 50 and launch two blocks of 25 threads each. What global index range does each block cover? Does either warp diverge at the bounds check?

**问题（中文）：** 数组长度仍为 50，改为启动两个 25 线程块。每个块覆盖哪些全局下标？这两个 Warp 会因边界检查而发散吗？

```cpp
int i = blockIdx.x * blockDim.x + threadIdx.x;
if (i < 50) {
    C[i] = A[i] + B[i];
}
```

**Explanation (English):** Block 0 covers 0–24 and block 1 covers 25–49. Each warp has 25 launched threads and seven unused lanes.

**解说（中文）：** 块 0 覆盖下标 0–24，块 1 覆盖下标 25–49。每个 Warp 有 25 个实际启动的线程和 7 个空位。

**Correct Answer (English):** Both warps take a uniform path. All 25 threads in each warp pass the check and execute the addition.

**正确答案（中文）：** 两个 Warp 内的路径都一致。每个 Warp 的 25 个线程都通过检查并执行加法。

### 9. Grouping elements by operation / 按运算类型分配元素

**Question (English):** Even array indices require addition and odd indices require multiplication. If warp 0 processes indices 0, 2, …, 62 and warp 1 processes 1, 3, …, 63, how many warps diverge?

**问题（中文）：** 偶数下标的元素做加法，奇数下标的元素做乘法。如果 Warp 0 负责下标 0、2、…、62，Warp 1 负责下标 1、3、…、63，有几个 Warp 会发生分支发散？

**Explanation (English):** Grouping by index parity makes the operation uniform within each warp.

**解说（中文）：** 按数组下标的奇偶分组后，同一个 Warp 内的运算类型一致。

**Correct Answer (English):** Zero warps diverge. All 32 threads in warp 0 add, and all 32 threads in warp 1 multiply.

**正确答案（中文）：** 发生分支发散的 Warp 数为 0。Warp 0 的 32 个线程都做加法，Warp 1 的 32 个线程都做乘法。

### 10. Divergence and global memory access / 分支发散与全局内存访问

**Question (English):** For the same array and the same operations, compare mapping the first warp to consecutive indices 0–31 with mapping it to even indices 0, 2, …, 62. Is grouping by parity guaranteed to make the kernel faster?

**问题（中文）：** 对同一个数组执行相同运算，比较 Warp 0 读连续下标 0–31 和读偶数下标 0、2、…、62 的两种方案。按奇偶分组一定会让核函数更快吗？

**Explanation (English):** For a single global load by all 32 threads from a 32-byte-aligned float array, consecutive indices touch four 32-byte sectors and stride-two indices touch eight. The cost of the actual accesses also depends on which threads participate in each instruction and what data the cache can reuse.

**解说（中文）：** 对于首地址按 32 字节对齐的浮点数组，如果 32 个线程都执行同一条全局内存加载指令，连续下标涉及 4 个 32 字节区段，步幅为 2 的下标涉及 8 个。实际开销还取决于哪些线程参与每条指令，以及缓存能复用哪些数据。

**Correct Answer (English):** The faster mapping depends on the workload and the GPU. Grouping by parity gives each warp a uniform operation and makes each warp's element indices farther apart. Compare the two kernels by timing both with the same inputs and GPU.

**正确答案（中文）：** 哪种分配更快取决于工作负载和 GPU。按奇偶分组后，每个 Warp 内的运算一致，同时它负责的元素下标间距增大。要判断哪种核函数更快，应在同一块 GPU 上用相同输入对两种实现计时。

## Summary / 总结

**English:** Count warps per block, then identify the paths taken by the threads in each warp. A partially filled warp can have a uniform branch outcome. Reassigning work can change both branch outcomes and memory coalescing.

**中文：** 先按块计算 Warp 数，再判断各 Warp 内的线程走哪条路径。未满的 Warp 也可以走一致的路径。重新分配任务会同时改变分支结果和访存合并情况。

**English:** The path counts in this lesson describe how threads evaluate the conditions in the source code. The compiler can translate a short conditional into predicated instructions that each thread executes according to its predicate.

**中文：** 本课的路径计数依据线程对源码条件的判断。编译器可能把短条件分支转换成谓词指令，每个线程根据自己的谓词决定是否执行该指令。

## Common Mistakes / 常见错误

**English:** For a partial block, round up the warp count within that block before adding counts across blocks. In a bounds check, count both endpoints of each inclusive interval and reconcile the subtotal with the launched threads in that warp.

**中文：** 每个线程块的 Warp 数先独立向上取整，再将各块的 Warp 数相加。分析边界检查时，区间两端都要计入，并核对各路径的线程数之和是否等于该 Warp 实际启动的线程数。

## Next Steps / 下一步建议

**English:** Day 048 returns to global memory coalescing. For a full warp and a 32-byte-aligned float array, count the sectors touched by `A[i]` and `A[2 * i]`, where `i` is the lane index.

**中文：** Day 048 继续学习全局内存合并访问。对一个满 Warp 和首地址按 32 字节对齐的浮点数组，数出 `A[i]` 和 `A[2 * i]` 分别访问几个区段，其中 `i` 是 Warp 内的线程编号。

## Validation / 验证

**English:** A temporary CUDA 13.3 program ran on a GeForce RTX 4060. It used `__ballot_sync` to verify the per-warp thread counts and condition outcomes in questions 1–9. For question 10, enumerating the byte offsets of 32 four-byte loads gave 4 sectors at stride one and 8 at stride two. These sector counts describe one aligned load instruction.

**中文：** 使用 CUDA 13.3 编译临时程序，并在 GeForce RTX 4060 上运行。程序用 `__ballot_sync` 验证了第 1–9 题中各 Warp 的线程数和条件判断结果。第 10 题通过枚举 32 次四字节加载的字节偏移，得到步幅为 1 时访问 4 个区段、步幅为 2 时访问 8 个区段。这里统计的是一条对齐的加载指令所涉及的区段。

## References / 参考资料

- [CUDA Programming Guide, Programming Model / CUDA 编程指南，编程模型](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)
- [CUDA C++ Best Practices Guide, Coalesced Access to Global Memory / CUDA C++ 最佳实践指南，合并访问全局内存](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)
- [CUDA C++ Best Practices Guide, Branching and Divergence / CUDA C++ 最佳实践指南，分支与发散](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#branching-and-divergence)
