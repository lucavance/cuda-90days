# Day 044: Rust Worker Lifecycle and Graceful Shutdown / Rust 工作线程生命周期与正常退出

Date / 日期: 2026-09-23

## Topic / 主题

**English:** Completing a channel-based worker lifecycle: receiving multiple tasks, closing senders, draining queued work, collecting results, joining threads, and diagnosing circular waits across bounded channels.

**中文：** 完成基于通道的工作线程生命周期：接收多个任务、关闭发送端、处理队列中的剩余工作、收集结果、等待线程结束，以及排查有界通道之间的循环等待。

## Goal / 目标

**English:** Distinguish channel closure, task completion, result receipt, and thread termination. Explain why a normal thread return can contain a business error, why an early worker exit can discard work, and how concurrent submission and result collection keep a bounded pipeline progressing.

**中文：** 区分通道关闭、任务完成、结果接收与线程终止。解释为什么线程正常返回时仍可能包含业务错误、为什么 worker 提前退出会丢弃工作，以及如何通过并发提交任务与收集结果，让有界处理流程持续推进。

## 10 Concept Questions / 10 个概念问题

### 1. Ending a receive loop / 结束接收循环

**Question (English):** How many tasks does the worker process? Why can the receive loop eventually finish after the only sender is dropped?

**问题（中文）：** worker 会处理几个任务？销毁唯一的发送端之后，为什么接收循环最终能够结束？

```rust
use std::{sync::mpsc, thread};

fn main() {
    let (tx, rx) = mpsc::channel::<i32>();

    let worker = thread::spawn(move || {
        for task in rx {
            println!("处理任务：{task}");
        }
        println!("worker 退出");
    });

    tx.send(1).unwrap();
    tx.send(2).unwrap();
    tx.send(3).unwrap();

    drop(tx);
    worker.join().unwrap();
}
```

**Explanation (English):** Dropping a sender does not erase queued messages. The receiving iterator waits when the queue is empty but a sender is still alive. It finishes once all senders have been dropped and all queued messages have been received.

**解说（中文）：** 销毁发送端不会清除已经入队的消息。队列为空但仍有发送端存活时，接收迭代器会等待。所有发送端均已销毁，并且队列中的消息全部取完后，迭代才会结束。

**Correct Answer (English):** The worker processes tasks 1, 2, and 3, then exits its loop. Dropping the only sender prevents further messages while allowing the worker to drain existing ones. The join waits for the worker to finish.

**正确答案（中文）：** worker 会处理任务 1、2、3，然后退出循环。销毁唯一的发送端意味着不会再有新消息，但 worker 仍能处理已有消息。join 会等待 worker 结束。

### 2. Retaining a sender clone / 保留发送端克隆

**Question (English):** Add the following sender clone immediately after creating the channel in question 1, and replace the end of main as shown. Can the worker exit and join return?

**问题（中文）：** 在第 1 题创建通道后立即增加下面的发送端克隆，并按下面的代码替换 main 的结尾。worker 能退出并让 join 返回吗？

```rust
let tx_copy = tx.clone();
```

```rust
drop(tx);
worker.join().unwrap();
drop(tx_copy);
```

**Explanation (English):** The clone is another live sender. After processing the three messages, the worker waits for more input because tx_copy still exists. The main thread waits in join, so it never reaches the statement that would drop tx_copy.

**解说（中文）：** 克隆得到的是另一个仍然存活的发送端。处理完三条消息后，由于 tx_copy 仍然存在，worker 会继续等待输入。主线程则在 join 中等待，无法执行后面销毁 tx_copy 的语句。

**Correct Answer (English):** No. The main thread waits for worker termination while the worker waits for input or sender closure. Move drop(tx_copy) before join so that all task senders are gone before waiting for the receive loop to finish.

**正确答案（中文）：** 不能。主线程等待 worker 终止，worker 则等待输入或发送端关闭。应把 drop(tx_copy) 移到 join 之前，让所有任务发送端在等待接收循环结束之前都被销毁。

### 3. Closing a channel without joining / 关闭通道但不等待线程

**Question (English):** Return to question 1 with only one sender. After the three successful sends, replace the end of main with the following fragment. Is completion of all three tasks guaranteed? How do drop(tx) and join differ?

**问题（中文）：** 回到只有一个发送端的第 1 题。三次发送成功后，把 main 的结尾替换为下面的片段。还能保证三个任务全部完成吗？drop(tx) 与 join 有什么区别？

```rust
drop(tx);
println!("main 结束");
// 不调用 worker.join()
```

**Explanation (English):** Closing the sending side allows a receive loop to finish after draining the queue, but does not wait for that work. Returning from main terminates the process, including any worker threads still running. Dropping a JoinHandle detaches its thread rather than waiting for it.

**解说（中文）：** 关闭发送端允许接收循环在取完队列后结束，但不会等待这些工作完成。main 返回会结束进程，包括仍在运行的工作线程。销毁 JoinHandle 会分离线程，而不会等待线程结束。

**Correct Answer (English):** No completion guarantee remains. Depending on scheduling, the worker may finish some, all, or none of the tasks before process exit. drop(tx) closes the only sending endpoint; join waits for worker termination. A successful send alone does not establish processing completion.

**正确答案（中文）：** 无法保证全部完成。根据调度情况，worker 可能在进程退出前完成部分、全部或零个任务。drop(tx) 关闭唯一的发送端；join 等待 worker 终止。仅发送成功不能证明处理已经完成。

### 4. Normal thread termination with unfinished tasks / 线程正常结束但任务未全部完成

**Question (English):** The following fragment runs inside main with mpsc and thread imported. All three tasks are queued before the worker starts. Does a successful join prove that all tasks were processed? What happens to task 3?

**问题（中文）：** 下面的片段在 main 内执行，并已导入 mpsc 和 thread。三个任务在 worker 启动前全部入队。join 成功能证明全部任务都已处理吗？任务 3 会怎样？

```rust
let (tx, rx) = mpsc::channel::<i32>();

for id in 1..=3 {
    tx.send(id).unwrap();
}
drop(tx);

let worker = thread::spawn(move || {
    for task in rx {
        println!("处理任务：{task}");
        if task == 2 {
            break;
        }
    }
});

worker.join().unwrap();
```

**Explanation (English):** Breaking out of the owning receive iterator drops the receiver and its unread messages. A thread can return normally after deliberately processing only part of its work. Joining checks thread termination and returns the thread's value; it does not count completed tasks.

**解说（中文）：** 跳出拥有接收端的迭代器时，接收端及其未读取的消息会被销毁。线程可以只处理部分工作，然后正常返回。join 检查线程终止并返回线程的返回值，不会统计已完成的任务。

**Correct Answer (English):** No. Only tasks 1 and 2 are processed. Task 3 remains unread and is dropped when the receiver is destroyed. The successful join means this worker returned without panicking, not that its entire input was processed.

**正确答案（中文）：** 不能。只有任务 1 和 2 得到处理。任务 3 尚未被读取，会在接收端销毁时被丢弃。join 成功表示这个 worker 没有 panic 并正常返回，不能证明全部输入都已处理。

### 5. Returning a business error normally / 正常返回业务错误

**Question (English):** Which result does outcome contain: A, Ok(Ok(())); B, Ok(Err("任务处理失败")); or C, an outer Err indicating a worker panic? Explain why.

**问题（中文）：** outcome 是哪种结果：A，Ok(Ok(()))；B，Ok(Err("任务处理失败"))；还是 C，表示 worker panic 的外层 Err？请解释原因。

```rust
let worker = std::thread::spawn(|| -> Result<(), &'static str> {
    Err("任务处理失败")
});

let outcome = worker.join();
```

**Explanation (English):** Result is an ordinary enum value. Returning its Err variant does not itself panic. The worker returns a Result<(), &'static str>, and join wraps that returned value in its own Result describing whether the thread returned normally.

**解说（中文）：** Result 是普通的枚举值，返回它的 Err 变体本身不会触发 panic。worker 返回一个 Result<(), &'static str>，join 再用自己的 Result 包裹这个返回值，表示线程是否正常返回。

**Correct Answer (English):** B: Ok(Err("任务处理失败")). The outer Ok records a normal thread return; the inner Err records the business failure reported by that thread. The successful payload type is (), but this particular closure returns an error payload.

**正确答案（中文）：** B：Ok(Err("任务处理失败"))。外层 Ok 表示线程正常返回；内层 Err 表示线程报告了业务失败。成功值的类型是 ()，但这个闭包实际返回的是错误值。

### 6. Panicking by unwrapping an error / 对错误调用 unwrap 触发 panic

**Question (English):** Assume panic unwinding is enabled. Is the outer result of join now Ok or Err, and which line changes the behavior relative to question 5?

**问题（中文）：** 假设启用了 panic 展开行为，这次 join 的外层结果是 Ok 还是 Err？与第 5 题相比，哪一行改变了行为？

```rust
let worker = std::thread::spawn(|| {
    let result: Result<(), &'static str> = Err("任务处理失败");
    result.unwrap();
});

let outcome = worker.join();
```

**Explanation (English):** Calling unwrap on Err panics. With unwinding, that panic terminates the worker's execution and join reports it as an outer Err containing the panic payload. Under a panic-abort configuration, the process instead aborts, so this question's join result would not be available.

**解说（中文）：** 对 Err 调用 unwrap 会触发 panic。启用展开时，这个 panic 会终止 worker 的执行，join 以包含 panic 信息的外层 Err 报告它。如果配置为 panic-abort，进程会直接终止，因此无法取得本题所讨论的 join 结果。

**Correct Answer (English):** The outer result is Err. The triggering line is result.unwrap(). Constructing or normally returning Err would not by itself trigger this behavior.

**正确答案（中文）：** 外层结果是 Err。触发变化的是 result.unwrap() 这一行。仅构造或正常返回 Err，本身不会触发这种行为。

### 7. Receiving a result before thread termination / 在线程终止前收到结果

**Question (English):** When the main thread receives 42, can it conclude that the worker has finished its cleanup message and exited? What purpose does join still serve? This fragment runs inside main.

**问题（中文）：** 主线程收到 42 时，能断定 worker 已打印完收尾消息并退出吗？join 还有什么作用？下面的片段在 main 内执行。

```rust
use std::{sync::mpsc, thread};

let (result_tx, result_rx) = mpsc::channel();

let worker = thread::spawn(move || {
    result_tx.send(42).unwrap();
    println!("worker：收尾工作完成");
});

let value = result_rx.recv().unwrap();
println!("main：收到结果 {value}");

worker.join().unwrap();
```

**Explanation (English):** Receiving a message establishes that its send happened, but the sender may still have later code to execute. The main thread can receive the value before the worker prints its cleanup message. The relative order of the two print calls is not fixed by this program.

**解说（中文）：** 收到消息能证明对应的发送已经发生，但发送方可能还有后续代码需要执行。主线程可能在 worker 打印收尾消息之前收到值。这段程序没有固定两次打印之间的先后顺序。

**Correct Answer (English):** No. Result receipt and thread termination are distinct events. The worker may still be finishing, or may already have exited. join waits until termination and reports whether the worker returned normally.

**正确答案（中文）：** 不能。收到结果与线程终止是不同的事件。worker 可能仍在收尾，也可能已经退出。join 会等待线程终止，并报告 worker 是否正常返回。

### 8. Joining before draining a bounded result channel / 排空有界结果通道之前等待线程

**Question (English):** The result channel has capacity one. Can the main thread reach its first recv? What is each thread waiting for? This fragment runs inside main.

**问题（中文）：** 结果通道容量为 1。主线程能执行到第一次 recv 吗？两个线程分别在等待什么？下面的片段在 main 内执行。

```rust
use std::{sync::mpsc, thread};

let (tx, rx) = mpsc::sync_channel(1);

let worker = thread::spawn(move || {
    tx.send(10).unwrap();
    tx.send(20).unwrap();
});

worker.join().unwrap();

println!("{}", rx.recv().unwrap());
println!("{}", rx.recv().unwrap());
```

**Explanation (English):** The first message fills the channel. The worker's second send waits for a free slot, while the main thread waits for the worker to finish. Removing the first message through recv would free the slot, but that statement lies after the blocking join.

**解说（中文）：** 第一条消息填满通道。worker 的第二次 send 等待空位，而主线程等待 worker 结束。通过 recv 取走第一条消息就能腾出空位，但这条语句位于阻塞的 join 之后。

**Correct Answer (English):** No; the program deadlocks. The main thread waits for worker termination, and the worker waits for receiver progress. Receive the two results before joining, or otherwise arrange concurrent result collection.

**正确答案（中文）：** 不能，程序会死锁。主线程等待 worker 终止，worker 等待接收方推进。可以先接收两个结果再 join，或者以其他方式安排并发收集结果。

### 9. Circular waiting across two bounded channels / 两个有界通道之间的循环等待

**Question (English):** Both the task channel and result channel have capacity one. The main thread sends tasks 1 through 4 before closing the task sender, receiving all results, and joining. The worker repeatedly receives one task, computes, and sends one result before receiving another task. Can this flow finish? Identify the blocked operations.

**问题（中文）：** 任务通道与结果通道的容量都为 1。主线程先发送任务 1 到 4，然后关闭任务发送端、接收全部结果，最后 join。worker 每次接收一个任务、计算并发送一个结果，然后才接收下一个任务。这个流程能完成吗？请指出阻塞的操作。

```text
主线程：
依次发送任务 1、2、3、4
→ 关闭任务发送端
→ 接收全部结果
→ join()

worker：
接收一个任务 → 计算 → 发送一个结果
→ 再接收下一个任务
```

**Explanation (English):** Result 1 fills the result channel. After receiving task 2, the worker blocks while sending result 2. The main thread can place task 3 in the task channel, but blocks while sending task 4. It cannot start collecting results until all four submissions finish, so neither thread can release the capacity needed by the other.

**解说（中文）：** 结果 1 填满结果通道。接收任务 2 之后，worker 在发送结果 2 时阻塞。主线程可以把任务 3 放入任务通道，但发送任务 4 时会阻塞。它必须完成四次提交才开始收集结果，因此双方都无法释放对方需要的容量。

**Correct Answer (English):** The flow deadlocks before reaching join. The main thread's send of task 4 waits for the worker to receive task 3; the worker's send of result 2 waits for the main thread to receive result 1. Placing join last does not remove this earlier cycle.

**正确答案（中文）：** 流程在到达 join 之前就会死锁。主线程发送任务 4 时，等待 worker 接收任务 3；worker 发送结果 2 时，等待主线程接收结果 1。把 join 放在最后，不能消除前面已经形成的循环等待。

### 10. Separating submission from result collection / 分离任务提交与结果收集

**Question (English):** Task counts can be large and both channels must remain bounded. Which design removes the cycle in question 9, and why? Option A increases both capacities from one to two but still submits all tasks before collecting results. Option B uses a separate submitting thread while the main thread continuously collects results; submission releases all task senders when finished, the worker drains remaining tasks and exits, and the main thread joins after collecting the results.

**问题（中文）：** 任务数量可以很多，且两个通道都必须保持有界。哪种设计能消除第 9 题的循环等待，为什么？方案 A 把两个容量从 1 改成 2，但仍先提交全部任务再收集结果。方案 B 使用独立提交线程，同时由主线程持续收集结果；提交完成后释放所有任务发送端，worker 处理剩余任务并退出，主线程收完结果后再 join。

**Explanation (English):** Concurrent result collection frees output capacity, allowing the worker to send results and receive more tasks, which in turn frees input capacity for the submitting thread. Increasing capacity alone only postpones the same problem for a sufficiently large workload. This reasoning assumes each computation finishes, result collection keeps progressing, and no extra endpoint clones keep the channels open.

**解说（中文）：** 并发收集结果会释放输出容量，让 worker 能发送结果并接收更多任务，进而为提交线程释放输入容量。仅增加容量，只会让相同问题在任务量足够大时再次出现。这里的推理假设每次计算都会结束、结果收集持续推进，且没有额外端点克隆让通道一直保持打开。

**Correct Answer (English):** Choose B. After submission, dropping the last task sender lets the worker drain the input and exit. Dropping the worker's last result sender then lets the main thread's result loop finish after draining output. Joining both threads completes shutdown and checks their outcomes. This removes the demonstrated circular wait; a broader failure or cancellation policy remains a separate design task.

**正确答案（中文）：** 选择 B。提交完成后，销毁最后一个任务发送端，让 worker 处理完剩余输入并退出。随后 worker 的最后一个结果发送端被销毁，使主线程在取完输出后结束结果循环。对两个线程执行 join，完成退出流程并检查线程结果。这个设计消除了本题中的循环等待；更完整的失败处理或取消策略仍需单独设计。

## Additional Clarifications / 补充讲解

### Result payloads and thread handles / Result 中的值与线程句柄

**English:** Result<T, E> describes two possible variants: Ok(T) and Err(E). For Result<(), &'static str>, the successful payload is the unit value (), written as Ok(()); the error payload is a string slice with a static lifetime. This type declaration permits either variant and does not choose which one the function returns. Question 5 explicitly returns Err("任务处理失败").

**中文：** Result<T, E> 描述两种可能的变体：Ok(T) 和 Err(E)。对于 Result<(), &'static str>，成功值是单元值 ()，写作 Ok(())；错误值是具有静态生命周期的字符串切片。这个类型声明允许两种变体，但不会决定函数实际返回哪一种。第 5 题明确返回 Err("任务处理失败")。

**English:** In question 5, worker is a JoinHandle<Result<(), &'static str>>, not the task result itself. Calling join retrieves the thread outcome. A normal return wraps the inner task result in an outer Ok; a worker panic under unwinding produces an outer Err instead.

**中文：** 第 5 题中的 worker 是 JoinHandle<Result<(), &'static str>>，不是任务结果本身。调用 join 才会取得线程结果。正常返回时，任务的内层结果被包在外层 Ok 中；启用展开时，worker 的 panic 则产生外层 Err。

## Summary / 总结

**English:** The session established the conditions for a receive loop to finish, the effect of lingering sender clones, the need to wait for workers before main exits, and the possibility of discarding queued work through an early break. It also connected a full bounded channel to the receiver action needed to unblock its sender.

**中文：** 本次学习明确了接收循环的结束条件、残留发送端克隆的影响、main 退出前等待 worker 的必要性，以及提前 break 导致排队任务被丢弃的可能性。同时把有界通道已满的状态，与解除发送阻塞所需的接收操作联系起来。

**English:** Business success, normal thread return, result receipt, and thread termination require separate evidence. For bounded task/result pipelines, review the complete wait dependencies and keep result collection progressing while work is submitted. These distinctions need further practice in a complete worker program.

**中文：** 业务成功、线程正常返回、收到结果与线程终止需要分别判断。对于有界任务与结果通道组成的处理流程，应检查完整的等待关系，并在提交任务的同时持续收集结果。这些区别还需要通过完整的 worker 程序继续巩固。

## Common Mistakes / 常见错误

**English:** Confusing a returned Err with a panic. Returning an error value is normal control flow; calling unwrap on that error panics. When a worker returns Result, inspect both the outer join outcome and the inner business result.

**中文：** 混淆返回 Err 与发生 panic。返回错误值属于正常控制流；对这个错误调用 unwrap 才会触发 panic。worker 返回 Result 时，需要分别检查外层 join 结果与内层业务结果。

**English:** Treating a received result as proof that the worker has exited, or treating a successful join as proof that all submitted tasks succeeded. Code can remain after a send, and a normally returning worker can stop early or report a business failure.

**中文：** 把收到结果当作 worker 已退出的证据，或把 join 成功当作全部已提交任务成功的证据。发送之后可能仍有代码需要执行，正常返回的 worker 也可能提前停止或报告业务失败。

**English:** Looking only at individual channel capacities or moving join to the end without tracing the whole pipeline. Two bounded queues can still form a circular wait; a larger capacity is not a general solution for arbitrary task counts.

**中文：** 只看单个通道的容量，或者只把 join 移到最后，却不追踪整个处理流程。两个有界队列仍可能形成循环等待；增大容量并不能普遍解决任意任务数量下的问题。

## Next Steps / 下一步建议

**English:** Day 045: use struct, enum, and impl to model a task with an identifier and input data, plus an explicit success or failure result. Replace integer messages with these types so the main thread can account for each submitted task.

**中文：** Day045：使用 struct、enum 和 impl 建模包含编号与输入数据的任务，以及明确的成功或失败结果。用这些类型替换整数消息，让主线程能够核对每一个已提交任务的处理情况。

**English:** Then build a small bounded worker program with separate submission and result collection. Check result identifiers and counts, release channel endpoints deliberately, join every spawned thread, and exercise a normal business-error return separately from a worker panic.

**中文：** 随后编写一个将任务提交与结果收集分离的小型有界 worker 程序。核对结果编号与数量，明确释放通道端点，对每个启动的线程执行 join，并分别练习正常返回业务错误与 worker panic 两种情况。

## Validation / 验证

**English:** On 2026-09-23, temporary validation programs reproduced questions 1, 2, 4, 5, 6, 7, and 8 with rustc 1.100.0-nightly (330d31712 2026-09-17), using --edition=2021 -C panic=unwind. Fragments were placed in runnable programs, with imports and assertions added where needed. Question 1 processed [1, 2, 3]; question 4 processed [1, 2]. Question 5 returned Ok(Err("任务处理失败")), and question 6 produced a worker panic and an outer Err from join.

**中文：** 2026 年 9 月 23 日，使用 rustc 1.100.0-nightly (330d31712 2026-09-17)，通过 --edition=2021 -C panic=unwind，在临时验证程序中复现了第 1、2、4、5、6、7、8 题。代码片段被放入可运行程序，并按需增加导入与断言。第 1 题处理了 [1, 2, 3]；第 4 题处理了 [1, 2]。第 5 题返回 Ok(Err("任务处理失败"))，第 6 题产生 worker panic，且 join 返回外层 Err。

**English:** Questions 2 and 8 remained blocked through one-second subprocess timeouts. A constructed executable model of question 9, using two capacity-one channels and four tasks, also timed out. Each blocked subprocess was killed and reaped. These observations support the examples; the wait-dependency analysis explains why the stated flows cannot progress.

**中文：** 第 2、8 题在一秒子进程超时之前持续阻塞。为第 9 题构建的可执行模型使用两个容量为 1 的通道和四个任务，同样触发超时。每个阻塞的子进程均被终止并回收。这些观察支持示例中的现象；等待关系分析则解释了为什么所述流程无法继续推进。

**English:** A constructed model of question 10 used a separate submitting thread, a worker, and continuous result collection in the main thread. With both channel capacities set to one, all 100 task results were verified and both spawned threads were joined. Questions 9 and 10 were textual scenarios in the session; their validation models are not verbatim session code. All temporary sources and binaries were outside the repository and were removed afterward.

**中文：** 为第 10 题构建的模型包含独立提交线程、worker，以及主线程中的持续结果收集。两个通道容量均为 1 时，全部 100 个任务结果通过核对，两个启动的线程也均完成 join。第 9、10 题在会话中属于文字场景，其验证模型不是会话代码的逐字副本。所有临时源码与二进制文件均位于仓库外，并在验证后删除。

**English:** Question 3 was reviewed without execution because a single scheduling outcome cannot prove a completion guarantee. Question 7 compiled and ran; the observed cleanup print came before the receiving thread's print, but that one observation does not establish a fixed order or prove that result receipt implies thread termination. These are CPU thread/channel checks, with no GPU or performance claims.

**中文：** 第 3 题仅进行了分析，没有运行，因为单次调度结果不能证明任务完成保证。第 7 题编译并运行成功，本次观察中收尾消息先于接收线程的消息打印，但这个单次观察不能建立固定顺序，也不能证明收到结果就代表线程终止。这些验证仅涉及 CPU 线程与通道，不包含 GPU 或性能结论。

**English:** The repository-wide bilingual checker passed for all 79 Markdown files, and all seven checker unit tests passed. Review confirmed all ten paired questions, explanations, and correct answers, along with the date, topic, goal, clarification, summary, common mistakes, and next steps. The record excludes the learner's original answers. Documentation validation commands:

**中文：** 全仓库 79 个 Markdown 文件通过双语检查，检查器全部七项单元测试通过。复核确认十道题的问题、解说与正确答案均中英配对，并包含日期、主题、目标、补充讲解、总结、常见错误和下一步建议。记录未包含学习者的原始回答。文档验证命令：

```bash
python3 scripts/check_bilingual_docs.py
python3 -m unittest discover -s scripts/tests -p 'test_*.py'
git diff --cached --check
```
