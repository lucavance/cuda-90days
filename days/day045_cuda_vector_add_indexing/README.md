# Day 045 · GPU Parallelism Through Vector Addition / 从向量加法理解 GPU 并行

Date / 日期: 2026-12-10

## Topic / 主题

**English:** Add two arrays element by element in a one-dimensional CUDA grid. Each thread handles at most one output element.

**中文：** 在一维 CUDA 网格中将两个数组逐元素相加，每个线程最多处理一个输出元素。

## Goal / 目标

**English:** Given an array length and a block size, choose the smallest grid that covers the array. Trace which element each thread writes, including in a partially filled final block.

**中文：** 给定数组长度和每块线程数，选出能覆盖整个数组的最少块数。即使最后一个块只用到部分线程，也能判断每个线程会写入哪个元素或跳过计算。

## 10 Concept Questions / 10 个概念问题

### 1. Independent sums / 彼此独立的加法

**Question (English):** Take the arrays `A = [1, 2, 3]` and `B = [10, 20, 30]`. Can the addition at the second position begin while the first position is still being computed? Why?

**问题（中文）：** 给定数组 `A = [1, 2, 3]` 和 `B = [10, 20, 30]`。第一个位置还在做加法时，第二个位置能同时开始算吗？为什么？

**Explanation (English):** The first addition reads 1 and 10 and writes to `C[0]`. The second reads 2 and 20 and writes to `C[1]`. Both pairs of inputs are already available.

**解说（中文）：** 第一次加法读取 1 和 10，写入 `C[0]`。第二次读取 2 和 20，写入 `C[1]`。两组输入都已就绪。

**Correct Answer (English):** Yes. Each addition can proceed independently because it has its own inputs and output position.

**正确答案（中文）：** 可以。每个位置的加法都有各自的输入和输出位置，因此两次计算可以独立进行。

### 2. Indexing within one block / 单个块内的下标

**Question (English):** Use the same arrays and one block. Each thread handles the array index equal to its zero-based `threadIdx.x`. Which sum does thread 2 compute, and where does it write it?

**问题（中文）：** 沿用这两个数组，只启动一个块。令每个线程负责与其 `threadIdx.x` 相同的数组下标，编号从 0 开始。线程 2 会算哪两个数的和，写到哪里？

**Explanation (English):** Index 2 selects the third element of each array.

**解说（中文）：** 下标 2 取到的是每个数组的第 3 个元素。

**Correct Answer (English):** Thread 2 adds 3 and 30 and writes 33 to `C[2]`.

**正确答案（中文）：** 线程 2 将 3 和 30 相加，把结果 33 写入 `C[2]`。

### 3. The offset of the second block / 第 2 个块的起始偏移

**Question (English):** Two blocks cover eight elements. Block 0 handles indices 0–3 and block 1 handles 4–7. Which array element does local thread 2 of block 1 write?

**问题（中文）：** 两个块处理 8 个元素。块 0 负责下标 0 到 3，块 1 负责下标 4 到 7。块 1 中的块内线程 2 应该写入哪个数组元素？

**Explanation (English):** Thread numbering starts at zero in each block. The first four positions belong to block 0, so the starting index of block 1 is 4.

**解说（中文）：** 每个块的线程编号都从 0 开始。前四个位置由块 0 处理，所以块 1 的起始下标是 4。

**Correct Answer (English):** Adding the local offset of 2 to the starting index of 4 gives global index 6. The thread writes to `C[6]`.

**正确答案（中文）：** 起始下标 4 加上块内偏移 2，得到全局下标 6。该线程写入 `C[6]`。

### 4. The global index formula / 全局下标公式

**Question (English):** Express the index calculation from question 3 using `blockIdx.x`, `blockDim.x`, and `threadIdx.x`.

**问题（中文）：** 用 `blockIdx.x`、`blockDim.x` 和 `threadIdx.x` 写出第 3 题计算数组下标的公式。

**Explanation (English):** With equally sized one-dimensional blocks, the block number tells us how many blocks precede this one. Multiplying it by the number of threads per block gives this block's starting index.

**解说（中文）：** 一维网格中各块大小相同。块编号表示前面有几个块，把它乘以每块线程数，就得到当前块的起始下标。

**Correct Answer (English):** Add the local thread index to the block's starting index.

**正确答案（中文）：** 将块内线程编号加到块的起始下标上。

```cpp
int i = blockIdx.x * blockDim.x + threadIdx.x;
```

### 5. Counting blocks when elements are left over / 有剩余元素时计算块数

**Question (English):** What is the minimum number of blocks needed for ten elements, with four threads per block and at most one element per thread?

**问题（中文）：** 数组有 10 个元素，每块有 4 个线程，每个线程最多处理一个元素。至少需要几个块？

**Explanation (English):** Integer division gives two full blocks. The remainder counts the two elements left over. Both fit in one more block.

**解说（中文）：** 整数除法的商表示能填满 2 个块。余数表示还剩 2 个元素，这两个元素可以放进同一个额外的块。

**Correct Answer (English):** Three blocks. For a positive element count `N` and a positive block size `B`, take the integer quotient and add one if the remainder is nonzero.

**正确答案（中文）：** 共需 3 个块。对正整数元素数 `N` 和每块线程数 `B`，先取整数商，有余数时再加一个块。

```cpp
int blocks = N / B + (N % B != 0);
```

### 6. An exact multiple of the block size / 元素数恰好是每块线程数的整数倍

**Question (English):** With sixteen elements and four threads per block, how many blocks are needed? Explain using the quotient and remainder.

**问题（中文）：** 若有 16 个元素，每块仍有 4 个线程，最少需要几个块？用商和余数说明。

**Explanation (English):** Four successive blocks cover indices 0–3, 4–7, 8–11, and 12–15.

**解说（中文）：** 连续四个块依次覆盖下标 0 到 3、4 到 7、8 到 11 和 12 到 15。

**Correct Answer (English):** The quotient is 4 and the remainder is 0. Exactly four blocks cover the array.

**正确答案（中文）：** 商为 4，余数为 0，4 个块恰好覆盖整个数组。

### 7. Threads beyond the end / 超出数组范围的线程

**Question (English):** For ten elements, a launch of three blocks with four threads each produces global indices 0–11. Which threads should skip the addition?

**问题（中文）：** 数组有 10 个元素，启动 3 个块，每块 4 个线程，得到全局下标 0 到 11。哪些线程应该跳过加法？

**Explanation (English):** The array starts at index 0, so its tenth and final element is at index 9.

**解说（中文）：** 数组从下标 0 开始，第 10 个元素也是最后一个元素，其下标为 9。

**Correct Answer (English):** Threads with global indices 10 and 11 skip both input reads and the output write.

**正确答案（中文）：** 全局下标为 10 和 11 的线程应跳过两个输入数组的读取以及对输出数组的写入。

### 8. The bounds check / 下标边界判断

**Question (English):** For arrays of length `N` and a nonnegative global index `i`, what condition belongs in the guard?

**问题（中文）：** 三个数组的长度都是 `N`，全局下标 `i` 从 0 开始。括号里应填什么条件？

```cpp
if (____) {
    C[i] = A[i] + B[i];
}
```

**Explanation (English):** The last valid index is one less than the length. An index equal to the length is already past that element.

**解说（中文）：** 最后一个有效下标等于长度减一。下标一旦等于长度，就已经越过了最后一个元素。

**Correct Answer (English):** Require the index to be strictly less than the length.

**正确答案（中文）：** 要求下标严格小于数组长度。

```cpp
i < N
```

### 9. Writing a kernel launch / 填写核函数启动配置

**Question (English):** For eighteen elements and four threads per block, fill in the launch configuration that covers the array with the fewest blocks.

**问题（中文）：** 有 18 个元素，每块固定 4 个线程。怎样填写下面的启动配置，才能用最少的块覆盖整个数组？

```cpp
vector_add<<<____, ____>>>(A, B, C, N);
```

**Explanation (English):** Four complete blocks cover sixteen elements. Two elements remain. The launch lists the number of blocks first and the number of threads per block second.

**解说（中文）：** 4 个满块覆盖 16 个元素，还剩 2 个元素。启动配置的第一个参数是块数，第二个是每块线程数。

**Correct Answer (English):** Launch five blocks of four threads each.

**正确答案（中文）：** 启动 5 个块，每块 4 个线程。

```cpp
vector_add<<<5, 4>>>(A, B, C, N);
```

### 10. Tracing the final block / 逐线程推演最后一个块

**Question (English):** For the launch in question 9, trace block 4. For local threads 0, 1, 2, and 3 in order, give the output index each writes or indicate that it skips the addition.

**问题（中文）：** 沿用第 9 题的启动配置，考虑块 4。依次写出块内线程 0、1、2、3 的输出下标，跳过加法的线程请标为“跳过”。

```cpp
int i = blockIdx.x * blockDim.x + threadIdx.x;
if (i < N) {
    C[i] = A[i] + B[i];
}
```

**Explanation (English):** Block 4 starts at global index 16. Adding the four local offsets gives indices 16, 17, 18, and 19. The guard admits only indices below 18.

**解说（中文）：** 块 4 的全局起点是 16，加上四个块内偏移，依次得到 16、17、18、19。只有小于 18 的下标才能通过边界判断。

**Correct Answer (English):** Local thread 0 writes `C[16]` and local thread 1 writes `C[17]`. Local threads 2 and 3 skip the addition.

**正确答案（中文）：** 块内线程 0 写入 `C[16]`，线程 1 写入 `C[17]`，线程 2 和 3 跳过加法。

## Summary / 总结

**English:** The session connected independent sums to one output per active thread. The examples covered global index calculation, choosing the grid size for exact and partial blocks, and protecting the final array access with a bounds check.

**中文：** 本次从彼此独立的加法出发，让每个有效线程负责一个输出元素。练习涵盖全局下标的计算、整除和有余数时的网格大小选择，以及用边界条件保护尾块的数组访问。

## Common Mistakes / 常见错误

**English:** The remainder counts leftover elements. To count full blocks, use the integer quotient. For example, seventeen elements at four threads per block fill four blocks and leave one element for a fifth block.

**中文：** 余数表示剩余的元素数，满块的数量要用整数商计算。例如，17 个元素按每块 4 个线程分配，可以填满 4 个块，剩下的 1 个元素需要第 5 个块。

**English:** Local thread numbers repeat in every block. When tracing the final block, write down its global starting index before adding the local offset and checking the bound.

**中文：** 每个块都会重复使用相同的块内编号。推演尾块时，先写下该块的全局起始下标，再加上块内偏移并检查边界。

## Next Steps / 下一步建议

**English:** Read the indexing and guard in the repository's vector-add kernel. For seventeen elements and four threads per block, predict the last block's writes on paper, then compare the output with a CPU sum.

**中文：** 阅读仓库向量加法核函数中的下标计算和边界判断。以 17 个元素、每块 4 个线程为例，先在纸上推演最后一个块的写入位置，再与 CPU 逐项相加的结果核对。[Vector-add kernel / 向量加法核函数](../../kernels/cuda_cpp/vector_add_benchmark/vector_add_bench.cu)

## Validation / 验证

**English:** A temporary CUDA program ran the block-count expression from question 5 and the kernel body from question 10 on a GeForce RTX 4060 with CUDA 13.3. It tested lengths 3, 8, 10, 16, and 18 with four threads per block. The first array held consecutive integers starting at 1, and the second held ten times those values. Every valid output matched the CPU sum. For length 18, slots 16 and 17 held 187 and 198 respectively, and both padding slots kept their initial value of −1.

**中文：** 在 GeForce RTX 4060 上使用 CUDA 13.3，通过临时程序运行第 5 题的块数计算式和第 10 题的核函数体。每块使用 4 个线程，分别测试长度为 3、8、10、16 和 18 的数组。第一个数组由从 1 开始的连续整数组成，第二个数组的每项是对应值的 10 倍。每个有效输出都与 CPU 的逐项求和结果一致。长度为 18 时，下标 16 和 17 分别写入 187 和 198，末尾两个用于检查越界写入的填充位置均保留初始值 −1。
