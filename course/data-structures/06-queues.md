---
title: 第 6 章 队列与双端队列
slug: data-structures-06-queues
order: 6
estimated_hours: 6
tags: [线性结构, 队列, 双端队列]
---

# 第 6 章 队列与双端队列

> 本章目标：掌握「先进先出」的队列、双端队列和循环队列，理解为什么不能拿普通列表当队列用，并完成一个打印任务模拟器。
>
> **打个比方**：队列就是排队买奶茶。先来的人先点单，后来的人排在队尾，没人能插队。而**双端队列**像一条两头都能进出的通道——既能从队尾进、队头出，也能反过来。
>
> 队列广泛用于任务调度、消息缓冲、广度优先搜索（第 12 章），是「公平」二字的代码化。

## 6.1 队列的抽象定义

队列（Queue）只允许**队尾进、队头出**，即先进先出（FIFO，First In First Out）：

| 操作 | 含义 | 复杂度 |
| --- | --- | --- |
| `enqueue(x)` | 入队，放到队尾 | O(1) |
| `dequeue()` | 出队，取出并移除队头 | O(1) |
| `front()` | 查看队头，不移除 | O(1) |
| `is_empty()` | 是否为空 | O(1) |
| `size()` | 元素个数 | O(1) |

## 6.2 为什么不能用 list.pop(0)

很多初学者这样写队列：

```python
queue = []
queue.append("A")
queue.append("B")
queue.append("C")
print(queue.pop(0))   # A
```

功能上没错，但 `pop(0)` 会把后面所有元素往前挪一格，复杂度是 **O(n)**。队列里元素一多，每次出队都很慢，整体退化成 O(n²)。

正确的选择是 `collections.deque`（双端队列），它在两端的操作都是 **O(1)**：

```python
from collections import deque

queue = deque()
queue.append("A")
queue.append("B")
queue.append("C")
print(queue.popleft())   # A
print(queue[0])          # B，查看队头
print(len(queue))        # 2
```

`deque` 内部用分块的双向链表实现，两端增删都快，还支持 `appendleft` / `pop` 从另一头操作。

## 6.3 封装一个队列

```python
from collections import deque


class Queue:
    def __init__(self):
        self._items = deque()

    def enqueue(self, item):
        self._items.append(item)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("队列为空，无法出队")
        return self._items.popleft()

    def front(self):
        if self.is_empty():
            raise IndexError("队列为空，无法查看队头")
        return self._items[0]

    def is_empty(self):
        return len(self._items) == 0

    def __len__(self):
        return len(self._items)

    def __repr__(self):
        return f"Queue({list(self._items)})"


q = Queue()
q.enqueue("任务1")
q.enqueue("任务2")
q.enqueue("任务3")
print(q)             # Queue(['任务1', '任务2', '任务3'])
print(q.dequeue())   # 任务1
print(q.front())     # 任务2
```

## 6.4 循环队列：用固定数组实现

如果必须用数组（比如在 C 语言里），可以用**循环队列**：把数组首尾相接，用两个指针 `head`（队头）和 `tail`（队尾）绕圈移动，避免出队后前面留下空洞。

```python
class CircularQueue:
    def __init__(self, capacity):
        if capacity <= 0:
            raise ValueError("容量必须为正数")
        self._data = [None] * capacity
        self._capacity = capacity
        self._head = 0
        self._size = 0

    def enqueue(self, value):
        if self._size == self._capacity:
            raise OverflowError("队列已满")
        tail = (self._head + self._size) % self._capacity
        self._data[tail] = value
        self._size += 1

    def dequeue(self):
        if self._size == 0:
            raise IndexError("队列为空")
        value = self._data[self._head]
        self._head = (self._head + 1) % self._capacity
        self._size -= 1
        return value

    def front(self):
        if self._size == 0:
            raise IndexError("队列为空")
        return self._data[self._head]

    def __repr__(self):
        items = [self._data[(self._head + i) % self._capacity] for i in range(self._size)]
        return f"CircularQueue({items})"


cq = CircularQueue(3)
cq.enqueue(1)
cq.enqueue(2)
cq.enqueue(3)
print(cq)              # CircularQueue([1, 2, 3])
print(cq.dequeue())    # 1
cq.enqueue(4)          # 绕回开头，占用刚空出的位置
print(cq)              # CircularQueue([2, 3, 4])
```

关键在下标取模：`(self._head + self._size) % self._capacity`。当指针走到数组末尾时，取模会回到 0，形成「环」。

## 6.5 双端队列（Deque）

双端队列允许在**两端**插入和删除：

| 操作 | 含义 |
| --- | --- |
| `append(x)` / `appendleft(x)` | 右端 / 左端加入 |
| `pop()` / `popleft()` | 右端 / 左端弹出 |
| `[i]` | 按下标访问（O(n)，中间插入仍是 O(n)） |

```python
from collections import deque

d = deque([2, 3])
d.appendleft(1)   # 左端加
d.append(4)       # 右端加
print(d)          # deque([1, 2, 3, 4])
print(d.popleft())  # 1
print(d.pop())      # 4
```

双端队列的一个经典应用是**滑动窗口最大值**：维护一个「单调递减」的下标队列，队头始终是当前窗口的最大值。

```python
from collections import deque


def max_sliding_window(nums, k):
    window = deque()   # 存下标，对应的值从队头到队尾递减
    result = []
    for i, value in enumerate(nums):
        # 1. 移出窗口左边的下标
        if window and window[0] <= i - k:
            window.popleft()
        # 2. 从队尾移除比当前值小的，它们不可能成为最大值
        while window and nums[window[-1]] < value:
            window.pop()
        window.append(i)
        # 3. 窗口满 k 个后开始记录
        if i >= k - 1:
            result.append(nums[window[0]])
    return result


print(max_sliding_window([1, 3, -1, -3, 5, 3, 6, 7], 3))
# [3, 3, 5, 5, 6, 7]
```

每个元素最多进出队列一次，所以时间复杂度 O(n)。如果每个窗口都重新扫一遍，就是 O(nk)。

## 实战案例：打印任务模拟器

**需求**：多个人先后提交打印任务，打印机一次只打印一份，按提交顺序处理。记录每份任务的等待时间和完成时间，最后计算平均等待时间。

**思路**：这是标准的 FIFO 场景。任务按到达时间排序，打印机空闲时等待下一个任务到达；有任务时从队头取出打印，打印时长 = 页数 ÷ 每分钟打印页数。

```python
from collections import deque
from dataclasses import dataclass


@dataclass
class PrintJob:
    user: str
    filename: str
    pages: int
    arrive: float   # 到达时间，单位：分钟


def simulate_printer(jobs, pages_per_minute=20):
    jobs = sorted(jobs, key=lambda job: job.arrive)
    queue = deque()
    clock = 0.0
    index = 0
    waits = []

    print(f"打印机速度：{pages_per_minute} 页/分钟")
    print("-" * 62)

    while index < len(jobs) or queue:
        # 把已经到达的任务加入队列
        while index < len(jobs) and jobs[index].arrive <= clock:
            queue.append(jobs[index])
            index += 1

        # 队列为空：打印机空闲，时间跳到下一个任务到达
        if not queue:
            clock = jobs[index].arrive
            continue

        job = queue.popleft()
        wait = clock - job.arrive
        duration = job.pages / pages_per_minute
        clock += duration
        waits.append(wait)

        print(
            f"{job.filename:<14} 用户 {job.user:<4} {job.pages:>3} 页"
            f" | 等待 {wait:4.1f} 分钟 | 完成于 t={clock:5.1f}"
        )

    print("-" * 62)
    print(f"共 {len(waits)} 个任务，平均等待 {sum(waits) / len(waits):.1f} 分钟")


jobs = [
    PrintJob("张三", "report.pdf", 40, 0),
    PrintJob("李四", "thesis.docx", 100, 2),
    PrintJob("王五", "poster.pptx", 20, 3),
    PrintJob("赵六", "invoice.pdf", 10, 12),
]

simulate_printer(jobs)
```

**运行结果**：

```text
打印机速度：20 页/分钟
--------------------------------------------------------------
report.pdf     用户 张三   40 页 | 等待  0.0 分钟 | 完成于 t=  2.0
thesis.docx    用户 李四  100 页 | 等待  0.0 分钟 | 完成于 t=  7.0
poster.pptx    用户 王五   20 页 | 等待  4.0 分钟 | 完成于 t=  8.0
invoice.pdf    用户 赵六   10 页 | 等待  0.0 分钟 | 完成于 t= 12.5
--------------------------------------------------------------
共 4 个任务，平均等待 1.0 分钟
```

**知识点复盘**：

| 现象 | 原因 |
| --- | --- |
| 李四等待 0 分钟 | 他到达时张三刚好打印完 |
| 王五等待 4 分钟 | 前面两份任务共占 7 分钟，他第 3 分钟到达 |
| 赵六等待 0 分钟 | 打印机空闲到第 12 分钟才开始处理 |
| 平均等待 1 分钟 | (0 + 0 + 4 + 0) ÷ 4 |

**小挑战**：给模拟器加一条规则——如果某份任务页数超过 50 页，就自动拆成两份连续打印，观察完成时间如何变化。再想想：如果允许「紧急任务插队」，应该把队列换成什么结构？（提示：第 10 章的优先队列）

## 6.6 队列的变体与适用场景

| 变体 | 规则 | 典型场景 |
| --- | --- | --- |
| 普通队列 | 先进先出 | 打印、消息、任务排队 |
| 循环队列 | 固定容量，首尾相接 | 缓冲区、嵌入式系统 |
| 双端队列 | 两端都能进出 | 滑动窗口、撤销历史 |
| 优先队列 | 按优先级出队 | 任务调度、最短路径（第 10 章） |
| 阻塞队列 | 空时等待、满时阻塞 | 生产者消费者、线程池 |

## 6.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 用 `list.pop(0)` 出队 | 数据多时极慢 | 用 `deque.popleft()` |
| 循环队列只对 tail 取模 | 下标越界 | `head`、`tail` 都要取模 |
| 循环队列用 `head == tail` 判满 | 空和满无法区分 | 额外记录 `size` 或空一格 |
| 以为 `deque` 中间插入也快 | 中间操作仍是 O(n) | 只在两端操作 |
| 模拟时忽略「空闲等待」 | 时间线错乱 | 队列空时直接跳到下个到达时间 |
| 多线程共用普通队列 | 数据竞争 | 用 `queue.Queue` |

## 6.8 本章小结

- 队列是先进先出（FIFO），队尾进、队头出；
- Python 用 `deque` 实现队列，两端操作 O(1)；
- `list.pop(0)` 是 O(n)，不适合做队列；
- 循环队列用取模让固定数组首尾相接；
- 双端队列适合滑动窗口等需要两头操作的场景；
- 优先队列按优先级出队，第 10 章用堆实现。

## 6.9 练习

1. 用 `deque` 实现一个队列，并编写测试验证先进先出。
2. 用两个栈实现队列，要求均摊 O(1)。
3. 实现循环队列，支持 `enqueue`、`dequeue`、`is_full`、`is_empty`。
4. 用队列模拟「击鼓传花」：n 个人围成一圈，数到 k 的人淘汰，最后剩下谁。
5. 求滑动窗口最大值，输入 `[1, 3, -1, -3, 5, 3, 6, 7]`，窗口大小 3。
6. 思考：为什么广度优先搜索（BFS）要用队列而不是栈？

## 参考答案

1.

```python
from collections import deque

q = deque()
for x in [1, 2, 3]:
    q.append(x)
assert q.popleft() == 1
assert q.popleft() == 2
assert q.popleft() == 3
print("FIFO 验证通过")
```

2.

```python
class QueueWithStacks:
    def __init__(self):
        self.in_stack = []
        self.out_stack = []

    def enqueue(self, x):
        self.in_stack.append(x)

    def dequeue(self):
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
        if not self.out_stack:
            raise IndexError("队列为空")
        return self.out_stack.pop()

    def is_empty(self):
        return not self.in_stack and not self.out_stack
```

3.

```python
class CircularQueue:
    def __init__(self, capacity):
        self._data = [None] * capacity
        self._capacity = capacity
        self._head = 0
        self._size = 0

    def enqueue(self, value):
        if self.is_full():
            raise OverflowError("队列已满")
        tail = (self._head + self._size) % self._capacity
        self._data[tail] = value
        self._size += 1

    def dequeue(self):
        if self.is_empty():
            raise IndexError("队列为空")
        value = self._data[self._head]
        self._head = (self._head + 1) % self._capacity
        self._size -= 1
        return value

    def is_full(self):
        return self._size == self._capacity

    def is_empty(self):
        return self._size == 0
```

4.

```python
from collections import deque


def hot_potato(names, k):
    queue = deque(names)
    while len(queue) > 1:
        for _ in range(k - 1):
            queue.append(queue.popleft())
        queue.popleft()   # 数到 k 的人淘汰
    return queue[0]


print(hot_potato(["A", "B", "C", "D", "E"], 3))  # D
```

5. 见本章 6.5 的 `max_sliding_window`，输出 `[3, 3, 5, 5, 6, 7]`。

6. BFS 要按「离起点由近到远」的顺序访问节点。队列先进先出，保证先发现的节点先扩展；栈是后进先出，会先深入一条路，那其实是 DFS。所以 BFS 用队列，DFS 用栈（或递归）。
