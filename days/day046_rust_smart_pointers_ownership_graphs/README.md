# Day 046 · Rust Smart Pointers and Ownership Graphs / Rust 智能指针与所有权图

Date / 日期: 2026-12-14

**English:** This session began on December 13 and finished on December 14, 2026 (Asia/Shanghai).

**中文：** 本次学习于北京时间 2026 年 12 月 13 日开始，12 月 14 日完成。

## Topic / 主题

**English:** Follow the ownership of a boxed value, a linked-list node, a child shared by two handles, and a task log shared by two threads.

**中文：** 从装在 `Box` 里的值和链表节点出发，跟踪两个句柄共享的子节点，以及两个线程共享的任务记录，判断每一步谁拥有数据。

## Goal / 目标

**English:** Explain how Rust determines a recursive node's size, predict which method a trait object calls, and trace when a value is dropped. For shared data, identify who owns it and what grants permission to change it.

**中文：** 解释 Rust 如何确定递归节点的大小，判断 trait 对象会调用哪个方法，追踪值何时被销毁。遇到共享数据时，能指出谁拥有它，以及修改它需要取得什么权限。

## 10 Concept Questions / 10 个概念问题

### 1. Moving a box / 移动 Box 的所有权

**Question (English):** What happens if the last print statement is uncommented? Which binding owns the box after the assignment?

**问题（中文）：** 取消最后一条打印语句的注释后会发生什么？赋值完成后，哪个变量拥有这个 box？

```rust
fn main() {
    let task = Box::new(String::from("vector_add"));
    let queued_task = task;

    println!("{queued_task}");
    // println!("{task}");
}
```

**Explanation (English):** Assigning the box transfers ownership of the existing allocation. The string contents stay in place. The first print borrows the value through its new owner.

**解说（中文）：** 赋值转移了对现有堆分配的所有权，字符串内容仍在原处。第一条打印语句通过新所有者借用该值。

**Correct Answer (English):** As written, the program prints `vector_add`. The box now belongs to `queued_task`. Uncommenting the second print uses the moved binding `task` and causes compiler error E0382.

**正确答案（中文）：** 按原样运行会打印 `vector_add`。此时 box 归 `queued_task` 所有。取消第二条打印语句的注释后，代码会使用已移走的 `task`，触发编译错误 E0382。

### 2. The size of a recursive node / 递归节点的大小

**Question (English):** Why does this definition fail even if the last node's `next` field is `None`? Why does changing the field to `Option<Box<Node>>` make the definition compile?

**问题（中文）：** 即使链表最后一个节点的 `next` 是 `None`，下面的定义为什么仍然编译失败？为什么把字段类型改为 `Option<Box<Node>>` 就能通过编译？

```rust
struct Node {
    value: i32,
    next: Option<Node>,
}
```

**Explanation (English):** Every value of this type needs one fixed layout. The `next` field must have room for its largest variant, including an entire inline node in `Some(node)`. That inner node needs room for its own `value` and `next`. Calculating the layout thus asks for the size of `Node` again. Choosing `None` at run time ends a particular list, but the type must already have a layout before that list can be built.

**解说（中文）：** 同一类型的所有值共用一个固定布局。`next` 字段要容得下最大的变体，而 `Some(node)` 会把完整节点放在字段内部。内层节点还需要容纳自己的 `value` 和 `next`，计算时又用到了 `Node` 自身的大小。运行时选用 `None` 可以结束一条具体的链表，但创建这条链表之前就得先确定类型布局。

**Correct Answer (English):** The inline definition causes E0072. With `Option<Box<Node>>`, the link occupies a pointer-sized slot. `Some` owns the next node in a separate heap allocation, and `None` fits in the same slot. If `A` contains just an `i32`, then a type `B` holding an `i32` and an `Option<A>` also compiles. Its layout dependencies end at `A`'s integer field.

**正确答案（中文）：** 直接内嵌节点的定义触发 E0072。使用 `Option<Box<Node>>` 时，链接字段只占一个指针大小的空间。`Some` 通过 box 拥有单独分配在堆上的下一个节点，`None` 也能用这个空间表示。若 `A` 只含一个 `i32`，则含有一个 `i32` 和一个 `Option<A>` 的 `B` 也能编译，因为布局计算追溯到 `A` 的整数字段就结束了。

#### A two-node list / 两个节点的链表

```rust
struct Node {
    value: i32,
    next: Option<Box<Node>>,
}

fn main() {
    let tail = Node { value: 20, next: None };
    let head = Node { value: 10, next: Some(Box::new(tail)) };
    assert_eq!(head.value, 10);
    assert_eq!(head.next.as_ref().unwrap().value, 20);
}
```

**English:** The head owns the second node through a pointer. Adding another node changes the total storage for the list while the head keeps its original size. The table gives byte counts measured on the session's x86-64 Rust toolchain.

**中文：** 头节点通过指针拥有第二个节点。再接一个节点会增加整条链表占用的空间，头节点本身的大小保持固定。下表是本次在 x86-64 Rust 工具链上测得的字节数。

| Definition / 定义 | Type measured / 测量的类型 | Bytes / 字节 |
| --- | --- | ---: |
| Only an `i32` field / 仅含一个 `i32` 字段 | `Node` | 4 |
| Same plain node / 同一普通节点类型 | `Option<Node>` | 8 |
| Link in the list above / 上述链表中的链接字段 | `Option<Box<Node>>` | 8 |
| One complete list node / 一个完整链表节点 | `Node` | 16 |
| Optional list head / 可选的链表头节点 | `Option<Node>` | 24 |

**English:** In the last row, an empty list, a one-node list, and a two-node list all have the same size for the optional head. The measurement counts the head's inline storage. Each additional boxed node has its own allocation.

**中文：** 在最后一行，空链表、单节点链表和双节点链表的可选头节点大小都相同。这里测量的是头节点直接占用的空间，每个由 box 持有的后续节点各有一块独立分配。

### 3. Dynamic dispatch through a box / 通过 Box 动态分发

**Question (English):** What does this loop print, in order? How can the same call run two different implementations?

**问题（中文）：** 这个循环依次打印什么？为什么同一行调用能执行两种不同的实现？

```rust
trait Operation {
    fn compute(&self, x: i32) -> i32;
}

struct Double;
struct Square;

impl Operation for Double {
    fn compute(&self, x: i32) -> i32 {
        x * 2
    }
}

impl Operation for Square {
    fn compute(&self, x: i32) -> i32 {
        x * x
    }
}

fn main() {
    let operations: Vec<Box<dyn Operation>> = vec![
        Box::new(Double),
        Box::new(Square),
    ];

    for op in operations {
        println!("{}", op.compute(3));
    }
}
```

**Explanation (English):** The vector holds boxes with a common trait-object type. Dynamic dispatch selects the implementation for the concrete object in the current box. The argument is the literal `3` on both iterations.

**解说（中文）：** 向量中的 box 具有统一的 trait 对象类型。动态分发会依据当前 box 指向的具体对象选择实现。两次循环传入的实参都是字面量 `3`。

**Correct Answer (English):** The first call doubles 3. The second squares 3. The output is two lines.

**正确答案（中文）：** 第一次将 3 翻倍，第二次求 3 的平方，依次输出两行。

```text
6
9
```

### 4. Cloning an Rc / 克隆 Rc

**Question (English):** What does the strong count show after cloning? Which allocation does each binding point to?

**问题（中文）：** 克隆后，程序打印的强引用数是多少？两个变量各自指向哪一份分配？

```rust
use std::rc::Rc;

fn main() {
    let first = Rc::new(String::from("GPU"));
    let second = Rc::clone(&first);

    println!("{}", Rc::strong_count(&second));
}
```

**Explanation (English):** The shared allocation holds the reference counts and one `String` value. That string manages its own byte buffer. Cloning the `Rc` creates another owning handle to this allocation.

**解说（中文）：** 共享分配中保存了引用计数和一个 `String` 值，这个字符串管理着自己的字节缓冲区。克隆 `Rc` 会再创建一个拥有该共享分配的句柄。

**Correct Answer (English):** The count is 2. Both `first` and `second` keep the same string alive.

**正确答案（中文）：** 强引用数为 2。`first` 和 `second` 共同维持同一个字符串的生命周期。

### 5. Moving an Rc into a thread / 将 Rc 移入线程

**Question (English):** Both threads only read the string. Can the new thread take `second` through this `move` closure?

**问题（中文）：** 两个线程都只读取字符串。这段代码能通过 `move` 闭包把 `second` 交给新线程吗？

```rust
use std::{rc::Rc, thread};

fn main() {
    let first = Rc::new(String::from("GPU"));
    let second = Rc::clone(&first);

    let worker = thread::spawn(move || println!("{second}"));
    println!("{first}");
    worker.join().unwrap();
}
```

**Explanation (English):** The closure takes ownership of its handle, while both handles still share the reference counts. Dropping an `Rc` writes to the strong count even when the string is read-only. `Rc` uses non-atomic count updates.

**解说（中文）：** 闭包取得了一个句柄的所有权，两个句柄仍共享引用计数。即使字符串只供读取，销毁 `Rc` 时仍要修改强引用数。`Rc` 使用非原子操作更新计数。

**Correct Answer (English):** Compilation fails at `thread::spawn` with E0277. Sending the captured handle to a new thread requires `Send`. For this string, `Arc<String>` supports that transfer.

**正确答案（中文）：** 编译器在 `thread::spawn` 处报错 E0277。将捕获的句柄交给新线程要求它实现 `Send`。对于这里的字符串，可以用 `Arc<String>` 完成这种转移。

### 6. A child's link to its parent / 子节点指向父节点的链接

**Question (English):** A root owns its child through an `Rc`, and an external handle also owns that child. Should the child store an `Rc<Node>` or a `Weak<Node>` for its parent so that dropping the external root handle can destroy the parent while the child lives on?

**问题（中文）：** 根节点通过 `Rc` 拥有子节点，外部也保留一份指向子节点的强引用。希望销毁外部根节点句柄时父节点能被销毁，子节点仍可使用。子节点的父链接应该用 `Rc<Node>` 还是 `Weak<Node>`？

**Explanation (English):** Creating the back-link with `Rc::downgrade(&root)` leaves the parent's strong count at 1. Dropping `root` takes it to zero, drops the parent value, and releases the parent's strong link to the child.

**解说（中文）：** 用 `Rc::downgrade(&root)` 创建回指链接时，父节点的强引用数仍为 1。`drop(root)` 将其降至 0，父节点的值随即被销毁，它持有的子节点强引用也随之释放。

**Correct Answer (English):** Use `Weak<Node>`. The external child handle keeps the child alive. Its parent link now returns `None` from `upgrade()`. The parent's allocation remains available for weak-reference bookkeeping until its last weak handle is dropped.

**正确答案（中文）：** 选择 `Weak<Node>`。外部的子节点句柄使子节点继续存活，此时对它的父链接调用 `upgrade()` 会得到 `None`。父节点的值销毁后，对应的分配仍用于维护弱引用，最后一个弱句柄被销毁时才会释放这块内存。

### 7. A cycle of strong references / 强引用环

**Question (English):** Change the back-link in question 6 to a strong `Rc`. Each node now has one external owner and one incoming strong link from the other node. After dropping the external handles `root` and `child` in that order, what counts remain? When are the nodes destroyed?

**问题（中文）：** 将第 6 题中的回指改为强引用 `Rc`。此时每个节点都有一个外部所有者和一个来自对方的强引用。依次销毁外部句柄 `root` 和 `child` 后，两边的强引用数还剩多少？节点何时会被销毁？

**Explanation (English):** Dropping each external handle removes one owner. The two fields inside the nodes still own their targets.

**解说（中文）：** 每销毁一个外部句柄就减少一个所有者，两个节点内部的字段仍分别拥有对方。

| Step / 步骤 | Parent strong count / 父节点强引用数 | Child strong count / 子节点强引用数 |
| --- | ---: | ---: |
| Both external handles live / 两个外部句柄均存活 | 2 | 2 |
| After `drop(root)` / 销毁外部根节点句柄后 | 1 | 2 |
| After `drop(child)` / 销毁外部子节点句柄后 | 1 | 1 |

**Correct Answer (English):** Both counts end at 1. Each node keeps the other alive, so dropping both external handles leaves both nodes allocated. Breaking a strong link while the cycle is reachable lets reference counting reclaim them.

**正确答案（中文）：** 最后两个强引用数都为 1。两个节点相互维持对方的生命周期，销毁两个外部句柄后，它们仍占用内存。在环仍然可访问时断开一条强引用，引用计数机制才能将它们回收。

### 8. A conflicting RefCell borrow / RefCell 的借用冲突

**Question (English):** Does this program fail to compile, panic at run time, or print a value? What guard is alive when the assignment requests a mutable borrow?

**问题（中文）：** 这段程序会编译报错、运行时 panic，还是打印一个值？赋值语句请求可变借用时，哪个守卫仍然存活？

```rust
use std::cell::RefCell;

fn main() {
    let value = RefCell::new(10);
    let reader = value.borrow();

    *value.borrow_mut() = 20;
    println!("{}", *reader);
}
```

**Explanation (English):** The named `reader` holds a shared borrow. `borrow_mut()` checks for active borrows before it can return an exclusive `RefMut` guard.

**解说（中文）：** 名为 `reader` 的守卫仍持有共享借用。`borrow_mut()` 会先检查当前借用状态，通过后才会返回独占的 `RefMut` 守卫。

**Correct Answer (English):** The program compiles and panics at `borrow_mut()`. The check fails before the assignment or the print can execute.

**正确答案（中文）：** 代码可以编译，运行时在 `borrow_mut()` 处 panic。借用检查失败，后续赋值和打印都不会执行。

### 9. Editing a shared child / 修改共享的子节点

**Question (English):** After the assignment, does the final read through `root` print 10, print 20, or panic? Trace both the cloned handle and the temporary write guard.

**问题（中文）：** 赋值结束后，通过 `root` 读取子节点会打印 10、打印 20，还是 panic？请跟踪被克隆的句柄和临时写守卫。

```rust
use std::{cell::RefCell, rc::Rc};

struct Node {
    value: i32,
    children: Vec<Rc<RefCell<Node>>>,
}

fn main() {
    let leaf = Node { value: 10, children: vec![] };
    let child = Rc::new(RefCell::new(leaf));
    let root = Node {
        value: 0,
        children: vec![Rc::clone(&child)],
    };

    child.borrow_mut().value = 20;
    println!("{}", root.children[0].borrow().value);
}
```

**Explanation (English):** The child handle and the handle stored in the vector reach the same `RefCell<Node>`. The temporary `RefMut` used for the assignment drops at the end of that statement, releasing the exclusive borrow.

**解说（中文）：** 子节点句柄和向量里保存的句柄指向同一个 `RefCell<Node>`。赋值使用的临时 `RefMut` 在这条语句末尾被销毁，独占借用随之结束。

**Correct Answer (English):** The print acquires a shared borrow and reads the updated value, 20.

**正确答案（中文）：** 打印语句成功取得共享借用，读到更新后的值 20。

### 10. A task log shared across threads / 跨线程共享任务记录

**Question (English):** Two workers each own a handle to one task log and append completed task IDs with `push`. Which type should they use? What does each layer provide?

**问题（中文）：** 两个工作线程各自持有同一份任务记录的句柄，并用 `push` 追加已完成的任务编号。应该选择哪种类型？外层和内层各负责什么？

- A. `Rc<Mutex<Vec<u32>>>`
- B. `Arc<RefCell<Vec<u32>>>`
- C. `Arc<Mutex<Vec<u32>>>`

**Explanation (English):** Sharing the log requires thread-safe ownership counts and exclusive access while a worker changes the vector. In A, `Rc` uses single-threaded reference counts. In B, `RefCell` checks borrows within one thread and lacks the `Sync` implementation required to share it this way.

**解说（中文）：** 共享任务记录需要线程安全的所有权计数，修改向量时还需要独占访问。A 中的 `Rc` 采用单线程引用计数。B 中的 `RefCell` 在单线程内检查借用，缺少以这种方式跨线程共享所需的 `Sync` 实现。

**Correct Answer (English):** Choose C. `Arc` uses atomic reference counts to keep the same log alive for both workers. A successful `Mutex::lock` yields a `MutexGuard` with exclusive access to read or update the vector. Dropping the guard unlocks the mutex.

**正确答案（中文）：** 选择 C。`Arc` 通过原子引用计数让两个线程共同持有这份记录。`Mutex::lock` 成功后返回 `MutexGuard`，持有者可以独占地读取或修改向量。守卫被销毁时会自动解锁。

## Summary / 总结

**English:** The exercises traced ownership through a move, a clone, and a weak back-link. Following the strong references explained when each node's value was dropped. Following each guard to the end of its statement or scope explained why one shared-node update succeeded and the conflicting borrow panicked.

**中文：** 练习跟踪了移动、克隆、弱引用回指三种操作中的所有权变化。沿强引用追踪可以判断节点的值何时被销毁，检查守卫在哪条语句或哪个作用域末尾释放，可以解释为何修改共享节点能成功，而有借用冲突时会 panic。

## Common Mistakes / 常见错误

**English:** A final `None` ends traversal at run time. To determine the size of a field at compile time, also consider what its `Some` variant must hold. For a recursive link, check whether the next node is inline or behind a pointer.

**中文：** 尾节点的 `None` 决定运行时遍历在哪里结束。判断字段的编译期大小时，还要看 `Some` 变体需要容纳什么。遇到递归链接，先看下一个节点是直接内嵌，还是由指针指向。

**English:** Read the receiver and the argument of a dynamic call separately. In question 3, `op` changes on each iteration and the input stays at 3. In borrow and lock examples, identify the exact call that succeeds before assuming a guard exists.

**中文：** 阅读动态调用时，分别跟踪接收者和实参。第 3 题每轮的 `op` 都会换，输入始终是 3。在借用和加锁的例子中，先确认哪一次调用成功，再判断当前持有哪些守卫。

## Next Steps / 下一步建议

**English:** Build the shared log from question 10. Have two threads append 101 and 102, join both, then check that each ID occurs once. Either order is valid because lock acquisition determines which append happens first.

**中文：** 把第 10 题的共享记录写成小程序。让两个线程分别追加 101 和 102，主线程等待二者结束后，检查两个编号是否各出现一次。哪个线程先拿到锁，哪个编号就先写入，两种顺序都有效。

## Validation / 验证

**English:** On x86-64 Linux, `rustc 1.102.0-nightly (4d56d8a17)` reproduced E0382 (use after move), E0072 (inline recursive type), and E0277 (sending an `Rc` to a new thread). The runnable examples confirmed the layout table, the printed values, and the borrow panic in question 8. Separate programs checked the weak parent link in question 6, the counts after each drop in question 7, and the two task IDs after joining the workers in question 10.

**中文：** 在 x86-64 Linux 上，使用 `rustc 1.102.0-nightly (4d56d8a17)` 复现了 E0382（移动后使用）、E0072（直接内嵌的递归类型）和 E0277（跨线程传递 `Rc`）。运行示例核对了布局表中的字节数、各项输出，以及第 8 题的借用冲突 panic。另外用独立程序核对了第 6 题的父节点弱引用、第 7 题每次销毁句柄后的强引用数，以及第 10 题等待两个线程结束后的任务编号。
