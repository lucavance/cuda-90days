# Day 043: Rust Channels, Ownership, and Backpressure / Rust 通道、所有权与背压

Date / 日期: 2026-09-21

## Topic / 主题

**English:** Passing tasks and results through std::sync::mpsc channels: ownership transfer, receiving owned values, blocking, sender lifetimes, bounded capacity, and backpressure.

**中文：** 使用 std::sync::mpsc 通道传递任务与结果：所有权转移、接收拥有所有权的值、阻塞、发送端生命周期、有界容量与背压。

## Goal / 目标

**English:** Track who owns a batch before sending, while it is in a channel, and after receiving. Distinguish successful submission from completed processing, explain when send or recv waits, and connect these rules to a small inference-worker workflow.

**中文：** 追踪 batch 在发送前、位于通道中及接收后的所有者。区分提交成功与处理完成，解释 send 或 recv 何时等待，并把这些规则联系到小型推理 worker 工作流。

## 10 Concept Questions / 10 个概念问题

### 1. Sending a vector moves ownership / 发送 vector 会移动所有权

**Question (English):** Does this code compile? Explain how tx.send(batch) affects ownership and the following print.

**问题（中文）：** 这段代码能通过编译吗？请解释 tx.send(batch) 对所有权及后续打印的影响。

```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();
    let batch = vec![10, 20, 30];

    tx.send(batch).unwrap();

    println!("{batch:?}");
    println!("{:?}", rx.recv().unwrap());
}
```

**Explanation (English):** send takes its message by value. Vec does not implement Copy, so this call moves batch rather than borrowing it. The later println attempts to borrow a value that has already moved. Moving the vector does not automatically clone its elements.

**解说（中文）：** send 按值接收消息。Vec 没有实现 Copy，因此这次调用会移动 batch，而不是借用它。后面的 println 尝试借用已经移动的值。移动 vector 不会自动 clone 其中的元素。

**Correct Answer (English):** It does not compile: the print of batch produces E0382, a borrow of a moved value. After sending successfully, the original batch binding cannot be used to access that vector; a successful recv transfers the queued value to the receiver.

**正确答案（中文）：** 不能编译：打印 batch 会产生 E0382，即借用已移动的值。发送成功后，原来的 batch 绑定不能再用于访问这个 vector；成功的 recv 会把通道中的值转交给接收方。

### 2. Receiving an owned value / 接收拥有所有权的值

**Question (English):** Is received.push(40) legal? Who owns the vector after recv succeeds?

**问题（中文）：** received.push(40) 合法吗？recv 成功后，这个 vector 的所有权属于谁？

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let batch = vec![10, 20, 30];
        tx.send(batch).unwrap();
    });

    let mut received = rx.recv().unwrap();
    received.push(40);

    println!("{received:?}");
}
```

**Explanation (English):** recv returns Result<T, RecvError>; on success, unwrap extracts the owned T. Here T is Vec<i32>, so received owns the vector rather than borrowing it. The new mutable binding permits mutation even though the sender's batch binding was not mutable.

**解说（中文）：** recv 返回 Result<T, RecvError>；成功时，unwrap 取出拥有所有权的 T。这里 T 是 Vec<i32>，因此 received 拥有这个 vector，而不是借用它。新的可变绑定允许修改数据，即使发送方的 batch 绑定没有声明为可变。

**Correct Answer (English):** It is legal. The main thread's received binding owns the vector, and the program prints [10, 20, 30, 40]. Ownership passes from the worker's batch through the channel to received, without automatically deep-copying the elements.

**正确答案（中文）：** 合法。主线程中的 received 绑定拥有这个 vector，程序输出 [10, 20, 30, 40]。所有权从 worker 的 batch 经由通道转移到 received，没有自动深拷贝元素。

### 3. Receiving before a message arrives / 消息到达前接收

**Question (English):** A worker is still computing and will send a result later. Its sender is still alive, but the channel is empty. Does the following recv wait, return an empty vector, or immediately return an error?

**问题（中文）：** worker 还在计算，稍后才会发送结果。发送端仍然存在，但通道为空。下面的 recv 会等待、返回空 vector，还是立即返回错误？

```rust
let received = rx.recv().unwrap();
```

**Explanation (English):** recv blocks the calling thread when the queue is empty and at least one sender remains. It resumes with a message when one becomes available, or with an error if all senders disappear and no queued messages remain. This fragment assumes an existing receiver.

**解说（中文）：** 队列为空且至少还有一个发送端时，recv 会阻塞调用它的线程。消息可用后，它会返回消息；如果所有发送端都消失且没有剩余消息，则返回错误。这个片段假设接收端已经存在。

**Correct Answer (English):** It waits. An empty queue alone is not a disconnection and does not create an empty vector. If recv eventually returns an error, the unwrap in this fragment will panic.

**正确答案（中文）：** 会等待。队列暂时为空并不等于通道断开，也不会凭空产生空 vector。如果 recv 最终返回错误，这个片段中的 unwrap 会 panic。

### 4. Draining messages after the sender closes / 发送端关闭后取完已有消息

**Question (English):** What do the two recv calls return after the only sender is dropped? Choose A: Ok(42), then an error; B: two errors; or C: Ok(42), then waiting forever.

**问题（中文）：** 唯一的发送端被销毁后，两次 recv 分别返回什么？选择 A：先得到 Ok(42)，再返回错误；B：两次都返回错误；或 C：先得到 Ok(42)，再一直等待。

```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel();

    tx.send(42).unwrap();
    drop(tx); // Drop the only sender / 销毁唯一的发送端

    println!("{:?}", rx.recv());
    println!("{:?}", rx.recv());
}
```

**Explanation (English):** Dropping every sender prevents future messages but does not discard values already queued. The receiver can drain those values. Once the queue is empty and no sender remains, recv returns an error instead of waiting for an impossible future send.

**解说（中文）：** 销毁所有发送端会阻止后续消息到来，但不会丢弃已经入队的值。接收方仍能取完这些值。队列为空且没有发送端后，recv 会返回错误，而不是等待已经不可能发生的发送。

**Correct Answer (English):** A. The first call takes 42 from the queue; the second finds an empty, disconnected channel. The output is:

**正确答案（中文）：** A。第一次从队列取出 42；第二次发现通道已断开且队列为空。输出如下：

```text
Ok(42)
Err(RecvError)
```

### 5. Keeping a cloned sender alive / 保留克隆的发送端

**Question (English):** Does this program immediately print an error, or block at recv? Notice that drop(tx2) is after the receive operation.

**问题（中文）：** 这段程序会立即打印错误，还是卡在 recv？注意 drop(tx2) 位于接收操作之后。

```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::channel::<i32>();
    let tx2 = tx.clone();

    drop(tx);

    println!("{:?}", rx.recv());

    drop(tx2);
}
```

**Explanation (English):** tx.clone() creates another sender for the same channel. Dropping tx alone leaves tx2 alive. With no messages and a live sender, recv waits; the calling thread cannot advance to the later drop while it is blocked.

**解说（中文）：** tx.clone() 为同一个通道创建另一个发送端。只销毁 tx 后，tx2 仍然存在。没有消息但还有发送端时，recv 会等待；调用线程被阻塞期间，无法继续执行后面的 drop。

**Correct Answer (English):** It blocks indefinitely at recv and prints nothing. No other thread can send a message or drop tx2 in this program. Moving drop(tx2) before recv would instead allow recv to return Err(RecvError).

**正确答案（中文）：** 它会一直阻塞在 recv，且没有输出。这个程序没有其他线程可以发送消息或销毁 tx2。把 drop(tx2) 移到 recv 前面，就会使 recv 返回 Err(RecvError)。

### 6. Submission is not processing completion / 提交成功不代表处理完成

**Question (English):** A worker receives batches through mpsc::channel() and processes them. Is the following log justified merely because send returned successfully? Does success mean the worker has received the batch and completed its computation?

**问题（中文）：** worker 通过 mpsc::channel() 接收并处理 batch。仅凭 send 成功返回，下面的日志结论可靠吗？发送成功是否意味着 worker 已收到 batch 并完成计算？

```rust
tx.send(batch).unwrap();
println!("worker 已处理完 batch");
```

**Explanation (English):** Sending through this unbounded channel does not wait for worker processing. A successful send does not even guarantee eventual receipt: the receiver may disconnect before consuming the message. The example is a fragment with an existing sender and batch. See the [Sender::send contract / Sender::send 约定](https://doc.rust-lang.org/std/sync/mpsc/struct.Sender.html#method.send).

**解说（中文）：** 通过这个无界通道发送消息不会等待 worker 处理完成。发送成功甚至不保证消息最终一定被接收：接收端可能在取走消息前断开。这个例子是已有发送端和 batch 的代码片段。详见 [Sender::send contract / Sender::send 约定](https://doc.rust-lang.org/std/sync/mpsc/struct.Sender.html#method.send)。

**Correct Answer (English):** The log is not justified. To confirm this computation finished, receive a result or acknowledgment that the worker sends after processing. For a one-task worker that processes the batch before returning, a successful join also confirms that the worker finished; join alone does not prove arbitrary application work succeeded.

**正确答案（中文）：** 这句日志的结论不可靠。要确认这次计算完成，应接收 worker 在处理后发回的结果或确认消息。对于返回前会处理完该 batch 的单任务 worker，成功的 join 也能确认 worker 已结束；但仅凭 join，不能证明任意应用任务都处理成功。

### 7. Sending into a full bounded channel / 向已满的有界通道发送

**Question (English):** sync_channel(1) can buffer at most one message. At which line does this program block? Can it reach the later recv?

**问题（中文）：** sync_channel(1) 最多缓存一条消息。这段程序会在哪一行阻塞？能执行到后面的 recv 吗？

```rust
use std::sync::mpsc;

fn main() {
    let (tx, rx) = mpsc::sync_channel(1);

    tx.send(10).unwrap();
    tx.send(20).unwrap();

    println!("{:?}", rx.recv());
}
```

**Explanation (English):** The first send fills the only buffer slot. The second send needs the receiver to remove a message and free space. Both sending and receiving are on the same thread here, so blocking at the second send prevents the later receive from running.

**解说（中文）：** 第一次发送占满唯一的缓存位置。第二次发送需要接收方取走一条消息、腾出空间。这里发送和接收都位于同一线程，因此在第二次发送处阻塞后，后面的接收无法执行。

**Correct Answer (English):** It blocks indefinitely at tx.send(20), before reaching println or recv. Nothing consumes the queued 10, so no buffer slot becomes available. Waiting longer cannot fix this dependency.

**正确答案（中文）：** 程序会一直阻塞在 tx.send(20)，执行不到 println 或 recv。没有操作会取走队列中的 10，因此不会出现空闲位置。延长等待时间无法解决这种依赖关系。

### 8. A receiver on another thread enables progress / 另一线程接收使程序继续推进

**Question (English):** Will capacity one still make this program wait forever? If the second send waits temporarily, which worker operation lets it continue?

**问题（中文）：** 容量为一还会让这段程序一直等待吗？如果第二次 send 暂时等待，worker 的哪个操作能让它继续？

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::sync_channel(1);

    let worker = thread::spawn(move || {
        let a = rx.recv().unwrap();
        let b = rx.recv().unwrap();
        println!("{a}, {b}");
    });

    tx.send(10).unwrap();
    tx.send(20).unwrap();

    worker.join().unwrap();
}
```

**Explanation (English):** The worker can run while the main thread waits. Its first recv removes 10 from the channel and frees capacity for 20. Removing the message frees the slot; assigning the returned value to a does not. Depending on scheduling, the second send may find the space already available.

**解说（中文）：** 主线程等待时，worker 仍可以运行。它的第一次 recv 从通道中取走 10，为 20 腾出容量。腾出位置的是取走消息的操作，而不是把返回值绑定到 a。根据调度顺序，第二次发送也可能到达时就已有空位。

**Correct Answer (English):** No. With normal thread execution, it prints 10, 20 and finishes. The first recv permits the second send to proceed, and the worker's second recv obtains 20. join waits for the worker to finish.

**正确答案（中文）：** 不会。在正常线程执行下，它输出 10, 20 并结束。第一次 recv 使第二次 send 可以继续，worker 的第二次 recv 得到 20。join 等待 worker 结束。

### 9. Backpressure when workers are slow / worker 较慢时的背压

**Question (English):** The main thread submits batches faster than a worker processes them. Which choice limits the number of batches queued in the channel: A, mpsc::channel(), or B, mpsc::sync_channel(8)? What happens to the sending thread when the bounded channel is full?

**问题（中文）：** 主线程提交 batch 的速度高于 worker 的处理速度。哪一种选择能限制通道中积压的 batch 数量：A，mpsc::channel()；还是 B，mpsc::sync_channel(8)？有界通道满时，发送线程会怎样？

**Explanation (English):** An unbounded channel has no configured queue-capacity limit. A bounded channel makes producers wait for space when consumers fall behind. This feedback is called backpressure. A capacity of eight limits queued messages, not bytes or every batch held elsewhere in the application.

**解说（中文）：** 无界通道没有配置队列容量上限。有界通道在消费者跟不上时，让生产者等待空间，这种反馈称为背压。容量为八限制的是队列中的消息数，不是字节数，也不是应用其他位置持有的全部 batch 数。

**Correct Answer (English):** B. sync_channel(8) buffers at most eight messages. If it is full and the receiver remains connected, send blocks until space is available; if the receiver disconnects, the send returns an error instead.

**正确答案（中文）：** B。sync_channel(8) 最多缓存八条消息。如果通道已满且接收端仍连接，send 会阻塞到有空位；如果接收端断开，发送操作则返回错误。

### 10. Returning a processed batch / 返回处理后的 batch

**Question (English):** One channel carries tasks and another carries results. After A or after B can the main thread guarantee that push(40) has finished? Which binding owns the returned vector then?

**问题（中文）：** 一个通道传入任务，另一个传回结果。主线程在 A 还是 B 执行完后，才能保证 push(40) 已完成？此时哪个绑定拥有返回的 vector？

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (task_tx, task_rx) = mpsc::channel::<Vec<i32>>();
    let (result_tx, result_rx) = mpsc::channel();

    let worker = thread::spawn(move || {
        let mut batch = task_rx.recv().unwrap();
        batch.push(40);
        result_tx.send(batch).unwrap();
    });

    let batch = vec![10, 20, 30];

    task_tx.send(batch).unwrap();             // A
    let result = result_rx.recv().unwrap();   // B

    worker.join().unwrap();
    println!("{result:?}");
}
```

**Explanation (English):** The worker modifies its owned batch before sending it through the result channel. Receiving that result confirms this earlier modification happened and transfers ownership back to the main thread. A only confirms task submission. Receiving the result and waiting for thread termination are separate operations.

**解说（中文）：** worker 先修改自己拥有的 batch，再通过结果通道发送它。收到这个结果，既能确认此前的修改已发生，也会把所有权交回主线程。A 只确认任务提交。接收结果与等待线程结束是两个独立操作。

**Correct Answer (English):** After B, result owns the processed vector containing [10, 20, 30, 40]. The later successful join confirms worker termination. Ownership moves from the original batch through the task channel to the worker, then through the result channel to result; the original binding is not restored.

**正确答案（中文）：** B 执行完后，result 拥有包含 [10, 20, 30, 40] 的处理后 vector。之后成功的 join 确认 worker 线程结束。所有权从原来的 batch 经任务通道到 worker，再经结果通道到 result；原绑定的所有权不会被自动恢复。

## Additional Clarifications / 补充讲解

### The same vector data with a new owner / 同一份 vector 数据交给新所有者

**English:** tx sends and rx receives; the receiving method is rx.recv(), not tx.recv(). Sending and receiving a Vec transfers its owned value and ownership of its heap allocation without automatically deep-copying its elements. The sender's batch and the receiver's received are different variable bindings. This does not imply identical stack addresses for those bindings. A later mutation such as push can separately reallocate the element buffer if it needs more capacity.

**中文：** tx 用于发送，rx 用于接收；接收方法是 rx.recv()，不是 tx.recv()。发送和接收 Vec 会转移这个值及其堆分配的所有权，不会自动深拷贝元素。发送方的 batch 与接收方的 received 是不同的变量绑定，这并不意味着这些绑定的栈地址相同。之后的 push 等修改如果需要更大容量，可能另行重新分配元素缓冲区。

## Summary / 总结

**English:** The session connected task submission, ownership transfer, message receipt, computation completion, and thread termination. An owned Vec can pass to a worker and return through a result channel. The receiver can mutate an owned value through a mutable binding; send success alone does not prove the worker processed it.

**中文：** 本次学习把任务提交、所有权转移、消息接收、计算完成与线程结束联系起来。拥有所有权的 Vec 可以传给 worker，再通过结果通道返回。接收方可以通过可变绑定修改自己拥有的值；仅凭 send 成功不能证明 worker 已处理它。

**English:** Queue state and endpoint lifetimes determine waiting. An empty queue with a live sender makes recv wait; after all senders disappear, remaining messages can still be drained before an error is returned. A full bounded channel makes send wait for receiver progress, allowing backpressure but requiring a receiver that can actually run.

**中文：** 队列状态与通道端点的生命周期决定等待行为。空队列仍有发送端时，recv 会等待；所有发送端消失后，剩余消息仍可被取完，然后才返回错误。有界通道已满时，send 等待接收方推进，从而提供背压，但前提是接收方确实能够执行。

## Common Mistakes / 常见错误

**English:** Do not confuse an empty queue with a disconnected, drained channel. Dropping one sender is insufficient if clones remain, while dropping all senders does not erase queued messages. A drop placed after a blocking operation on the same thread cannot unblock that operation.

**中文：** 不要把暂时为空的队列与已断开且消息已取完的通道混为一谈。还有克隆发送端时，只销毁一个发送端不够；销毁所有发送端也不会清除已入队的消息。同一线程中位于阻塞操作之后的 drop，无法解除前面的阻塞。

**English:** In a full bounded channel, send may block before the code reaches any later recv. It is recv removing a message that frees capacity, not the subsequent variable binding. Keep successful send, received result, and successful join distinct, and remember that a message-count limit is not a total-memory limit.

**中文：** 在已满的有界通道中，send 可能在代码到达后续 recv 之前就阻塞。腾出容量的是 recv 取走消息，而不是后续的变量绑定。应区分发送成功、收到结果与 join 成功，并记住消息数量限制并非总内存限制。

## Next Steps / 下一步建议

**English:** Build a worker receive loop that handles several batches, then shuts down normally: drop all task senders, let the worker drain remaining tasks, and join it after it exits. Practice explaining why an extra sender clone prevents the loop from ending.

**中文：** 构建处理多个 batch 的 worker 接收循环，并让它正常退出：销毁所有任务发送端，让 worker 处理完剩余任务，再等待退出的线程完成 join。练习解释为什么额外保留一个发送端克隆会使循环无法结束。

**English:** Extend the two-channel example with task identifiers and explicit processing results. If task and result channels are both bounded, arrange submission and result collection so each side can keep making progress rather than waiting on the other side's full queue.

**中文：** 为双通道示例增加任务标识与明确的处理结果。如果任务通道和结果通道都有界，应安排好提交与结果收集，使双方都能继续推进，避免彼此等待对方已满的队列。

## Further Reading / 延伸阅读

- [std::sync::mpsc channel overview / std::sync::mpsc 通道概览](https://doc.rust-lang.org/std/sync/mpsc/)
- [Sender::send and sender clones / Sender::send 与发送端克隆](https://doc.rust-lang.org/std/sync/mpsc/struct.Sender.html)
- [Receiver::recv and disconnection / Receiver::recv 与通道断开](https://doc.rust-lang.org/std/sync/mpsc/struct.Receiver.html#method.recv)
- [sync_channel capacity and blocking / sync_channel 容量与阻塞](https://doc.rust-lang.org/std/sync/mpsc/fn.sync_channel.html)

## Validation / 验证

**English:** The seven complete programs in questions 1, 2, 4, 5, 7, 8, and 10 were checked with rustc 1.100.0-nightly (330d31712 2026-09-17), using --edition=2024. Question 1 failed with E0382 as intended. Questions 2 and 10 printed [10, 20, 30, 40]; question 4 printed Ok(42) followed by Err(RecvError); question 8 printed 10, 20. Questions 5 and 7 compiled and remained blocked through one-second subprocess timeouts, after which the validation harness killed and reaped both processes. Validation used temporary files outside the repository, which were then removed.

**中文：** 使用 rustc 1.100.0-nightly (330d31712 2026-09-17)，通过 --edition=2024 检查了第 1、2、4、5、7、8、10 题的七个完整程序。第 1 题按预期产生 E0382。第 2、10 题输出 [10, 20, 30, 40]；第 4 题依次输出 Ok(42) 和 Err(RecvError)；第 8 题输出 10, 20。第 5、7 题编译成功，并在一秒子进程超时前持续阻塞，之后由验证程序终止并回收两个进程。验证使用仓库外的临时文件，完成后已删除。

**English:** Questions 3 and 6 are context-dependent fragments, and question 9 is conceptual; these were not executed as standalone programs. The ownership, channel-disconnection, and blocking explanations were also reviewed against the Rust standard-library references above.

**中文：** 第 3、6 题是依赖上下文的片段，第 9 题是概念题，未作为独立程序执行。所有权、通道断开与阻塞的解说也参照上面的 Rust 标准库资料进行了核对。

**English:** The bilingual checker passed for all 78 Markdown files, and all seven checker unit tests passed. Review confirmed all ten paired questions, explanations, and answers, together with the topic, goal, summary, common mistakes, and next steps. Documentation validation commands:

**中文：** 全部 78 个 Markdown 文件通过双语检查，全部七项检查器单元测试通过。复核确认十道题的问题、解说、答案，以及主题、目标、总结、常见错误和下一步建议均已中英配对。文档验证命令：

```bash
python3 scripts/check_bilingual_docs.py
python3 -m unittest discover -s scripts/tests -p 'test_*.py'
git diff --check
```
