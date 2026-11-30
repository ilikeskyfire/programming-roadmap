---
title: 第 10 章 堆与优先队列
slug: data-structures-10-heaps
order: 10
estimated_hours: 6
tags: [堆, 优先队列, 完全二叉树]
---

# 第 10 章 堆与优先队列

> 本章目标：理解堆「只保证堆顶最值」的巧妙设计，手写上浮与下沉，掌握 `heapq`，并用优先队列实现任务调度。
>
> **打个比方**：堆像一个「只看第一名」的比赛排行榜。它不要求所有选手完全排好序，只保证最厉害的那个永远站在最前面。想取第一名，直接拿；取走后，让最后一名暂时顶上，再一路比较、调整，很快又能找出新的第一名。**用部分有序，换来了极低的维护成本。**
>
> 优先队列就是「按重要性而非到达顺序」出队的队列：急诊室先救重伤员，操作系统先跑高优先级进程，最短路径算法每次先扩展最近的节点。

## 10.1 优先队列是什么

普通队列先进先出，但现实中经常需要「谁重要谁先来」：

| 场景 | 出队规则 |
| --- | --- |
| 急诊分诊 | 病情最重的先看 |
| 操作系统调度 | 优先级高的进程先运行 |
| 任务调度 | 截止时间最近的先做 |
| 最短路径 | 距离起点最近的节点先扩展 |

优先队列的接口和队列一样（`push`、`pop`），但 `pop` 取出的是**优先级最高（或最低）**的元素。堆是实现优先队列最常用的结构。

## 10.2 堆的定义

**堆（Heap）** 是一棵**完全二叉树**，并满足**堆序性质**：

- **小顶堆（min-heap）**：每个节点的值都 ≤ 它的孩子，堆顶是全局最小值；
- **大顶堆（max-heap）**：每个节点的值都 ≥ 它的孩子，堆顶是全局最大值。

```text
小顶堆：            大顶堆：
      1                  9
    /   \              /   \
   3     2            7     8
  / \   /            / \   /
 7   5 4            3   6 5
```

注意：堆**只保证父子关系**，兄弟之间、左右子树之间没有顺序要求。所以堆不是排序结构，中序遍历也不会得到有序序列。

## 10.3 用数组存完全二叉树

完全二叉树可以紧凑地放进数组，不浪费任何空位。下标关系是：

```text
节点 i 的父节点：  (i - 1) // 2
节点 i 的左孩子：  2 * i + 1
节点 i 的右孩子：  2 * i + 2
```

```text
        1(0)
       /    \
    3(1)    2(2)
    /  \    /
 7(3) 5(4) 4(5)

数组：[1, 3, 2, 7, 5, 4]
```

这带来两个好处：不用存指针，省内存；按下标计算父子，速度快。堆的所有操作都只在这一个数组里交换元素。

## 10.4 上浮与下沉

堆只有两个核心动作：

- **上浮（sift up）**：新元素放到数组末尾，然后不断和父节点比较，比父节点更「优先」就交换，直到位置正确；
- **下沉（sift down）**：堆顶被取走后，把最后一个元素放到堆顶，然后不断和更「优先」的孩子比较并交换，直到位置正确。

```text
插入 0 到小顶堆：
     1                1                0
   /   \            /   \            /   \
  3     2    →     3     2    →     3     1
 / \   /          / \   /          / \   /
7   5 4          7   5 4  0       7   5 4  2
（0 放到末尾）（0 和 2 交换）（0 和 1 交换，完成）
```

## 10.5 手写小顶堆

```python
class MinHeap:
    def __init__(self):
        self._data = []

    def __len__(self):
        return len(self._data)

    def peek(self):
        if not self._data:
            raise IndexError("堆为空")
        return self._data[0]

    def push(self, item):
        self._data.append(item)
        self._sift_up(len(self._data) - 1)

    def pop(self):
        if not self._data:
            raise IndexError("堆为空")
        top = self._data[0]
        last = self._data.pop()
        if self._data:
            self._data[0] = last
            self._sift_down(0)
        return top

    def _sift_up(self, index):
        while index > 0:
            parent = (index - 1) // 2
            if self._data[index] < self._data[parent]:
                self._data[index], self._data[parent] = (
                    self._data[parent],
                    self._data[index],
                )
                index = parent
            else:
                break

    def _sift_down(self, index):
        size = len(self._data)
        while True:
            left = 2 * index + 1
            right = left + 1
            smallest = index

            if left < size and self._data[left] < self._data[smallest]:
                smallest = left
            if right < size and self._data[right] < self._data[smallest]:
                smallest = right
            if smallest == index:
                break

            self._data[index], self._data[smallest] = (
                self._data[smallest],
                self._data[index],
            )
            index = smallest

    def __repr__(self):
        return f"MinHeap({self._data})"


heap = MinHeap()
for x in [5, 3, 8, 1, 9, 2]:
    heap.push(x)
print(heap)              # MinHeap([1, 3, 2, 5, 9, 8])
print(heap.peek())       # 1
print(heap.pop())        # 1
print(heap.pop())        # 2
print(heap)              # MinHeap([3, 5, 8, 9])
```

`push` 最多沿树高上浮，`pop` 最多沿树高下沉，时间复杂度都是 **O(log n)**。

## 10.6 建堆为什么是 O(n)

如果一个个 `push`，n 个元素要 O(n log n)。但把整个数组一次性调整成堆（**heapify**）只需要 **O(n)**：

- 从最后一个非叶子节点（下标 `n//2 - 1`）开始，往前对每个节点做一次下沉；
- 大部分节点在底层，下沉距离很短，总代价收敛到 O(n)。

```python
def build_heap(items):
    heap = MinHeap()
    heap._data = list(items)
    for index in range(len(heap._data) // 2 - 1, -1, -1):
        heap._sift_down(index)
    return heap


big = build_heap([7, 3, 9, 1, 5, 8, 2, 6, 4])
print(big)   # MinHeap([1, 3, 2, 6, 5, 8, 9, 7, 4])
print(big.peek())  # 1
```

## 10.7 Python 的 heapq

标准库 `heapq` 提供的是**小顶堆**，直接操作普通列表：

```python
import heapq

nums = [5, 3, 8, 1]
heapq.heapify(nums)          # 原地建堆，O(n)
print(nums)                  # [1, 3, 8, 5]

heapq.heappush(nums, 0)
print(nums[0])               # 0
print(heapq.heappop(nums))   # 0

print(heapq.nlargest(2, [5, 3, 8, 1]))   # [8, 5]
print(heapq.nsmallest(2, [5, 3, 8, 1]))  # [1, 3]
```

想让 `heapq` 当大顶堆用，常见做法是**存负数**：

```python
max_heap = []
for x in [5, 3, 8, 1]:
    heapq.heappush(max_heap, -x)
print(-heapq.heappop(max_heap))   # 8
```

存放元组时，`heapq` 按元组第一位比较。因此常用 `(优先级, 序号, 数据)`，序号用来在优先级相同时避免比较数据本身。

## 实战案例：任务调度器

**需求**：一批任务各有优先级（数字越小越紧急）和预计耗时。按优先级依次执行，输出开始时间、完成时间，并统计总耗时和平均等待时间。

**思路**：把任务放进小顶堆，每次弹出优先级最高的执行。用 `dataclass(order=True)` 让任务可直接比较，但只比较优先级；再加一个到达序号，保证同优先级时按提交顺序执行、结果稳定。

```python
import heapq
from dataclasses import dataclass, field


@dataclass(order=True)
class Task:
    priority: int
    order: int
    name: str = field(compare=False)
    duration: int = field(compare=False)


def format_time(minutes):
    hour = int(minutes // 60)
    minute = int(minutes % 60)
    return f"{hour:02d}:{minute:02d}"


def run_scheduler(tasks, start_hour=9):
    heapq.heapify(tasks)
    clock = start_hour * 60
    start = clock
    done = 0

    print(f"调度开始：{format_time(start)}")
    print("-" * 66)
    while tasks:
        task = heapq.heappop(tasks)
        print(
            f"{format_time(clock)}  开始  [P{task.priority}] "
            f"{task.name}，预计 {task.duration} 分钟"
        )
        clock += task.duration
        done += 1
        print(f"{format_time(clock)}  完成  {task.name}")

    print("-" * 66)
    print(f"共完成 {done} 个任务，总耗时 {clock - start} 分钟")


tasks = [
    Task(3, 0, "写周报", 30),
    Task(1, 1, "修复线上故障", 45),
    Task(2, 2, "代码评审", 20),
    Task(1, 3, "回复客户邮件", 10),
    Task(3, 4, "整理文档", 15),
]

run_scheduler(tasks)
```

**运行结果**：

```text
调度开始：09:00
------------------------------------------------------------------
09:00  开始  [P1] 修复线上故障，预计 45 分钟
09:45  完成  修复线上故障
09:45  开始  [P1] 回复客户邮件，预计 10 分钟
09:55  完成  回复客户邮件
09:55  开始  [P2] 代码评审，预计 20 分钟
10:15  完成  代码评审
10:15  开始  [P3] 写周报，预计 30 分钟
10:45  完成  写周报
10:45  开始  [P3] 整理文档，预计 15 分钟
11:00  完成  整理文档
------------------------------------------------------------------
共完成 5 个任务，总耗时 120 分钟
```

**知识点复盘**：

| 操作 | 复杂度 | 说明 |
| --- | --- | --- |
| `heapify(tasks)` | O(n) | 一次性建堆 |
| 每次 `heappop` | O(log n) | 取出当前最紧急任务 |
| 总调度 | O(n log n) | n 个任务依次出堆 |
| 同优先级 | 按 `order` 排序 | 稳定，结果可复现 |

**小挑战**：任务可能中途新增，改成「每完成一个任务后，把新到达的任务加入堆」。再想想：如果要求「同优先级时耗时短的先做」，`order` 应该换成什么？

## 10.8 堆的经典应用

| 应用 | 用什么堆 | 思路 |
| --- | --- | --- |
| Top K 最大 | 小顶堆（容量 k） | 堆里只保留最大的 k 个，堆顶是其中最小 |
| Top K 最小 | 大顶堆（容量 k） | 对称处理 |
| 合并 K 个有序列表 | 小顶堆 | 每次取 k 个队头中最小 |
| 数据流中位数 | 大顶堆 + 小顶堆 | 两边各存一半，堆顶就是中间 |
| Dijkstra 最短路径 | 小顶堆 | 每次扩展当前距离最小的节点（第 15 章） |
| 堆排序 | 大顶堆 | 反复把堆顶换到末尾（第 13 章） |

## 10.9 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 以为堆是完全排序的 | 遍历结果不是有序 | 堆只保证堆顶最值 |
| 用 `heapq` 当大顶堆 | 取出的是最小值 | 存负数或自定义包装 |
| 比较元组时数据不可比较 | `TypeError` | 加序号 `(priority, seq, data)` |
| 直接 `sorted` 找 Top K | O(n log n)，数据大时慢 | 用大小为 k 的堆，O(n log k) |
| 建堆时逐个 push | O(n log n) | `heapify` 或从中间下沉 O(n) |
| 修改堆中元素后不调整 | 堆序被破坏 | 改完重新上浮/下沉，或换新元素 |

## 10.10 本章小结

- 堆是完全二叉树 + 堆序性质，堆顶是全局最值；
- 用数组存储，父子下标可计算；
- `push` 上浮、`pop` 下沉，都是 O(log n)；
- 一次性建堆 `heapify` 是 O(n)；
- `heapq` 是小顶堆，大顶堆用负数；
- 优先队列广泛用于调度、Top K、最短路径。

## 10.11 练习

1. 用 `heapq` 求数组中第 k 大的元素。
2. 统计一段文本中出现频率最高的前 3 个单词。
3. 合并 k 个有序列表，返回一个有序列表。
4. 用两个堆实现「数据流中位数」。
5. 实现一个最大堆（自己写，不取负）。
6. 思考：为什么「求最大的 k 个数」要用小顶堆，而不是大顶堆？

## 参考答案

1.

```python
import heapq


def kth_largest(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)
    for x in nums[k:]:
        if x > heap[0]:
            heapq.heapreplace(heap, x)
    return heap[0]


print(kth_largest([3, 2, 1, 5, 6, 4], 2))  # 5
```

2.

```python
import heapq
from collections import Counter

text = "the quick brown fox jumps over the lazy dog the fox"
counts = Counter(text.split())
top3 = heapq.nlargest(3, counts.items(), key=lambda item: item[1])
print(top3)   # [('the', 3), ('fox', 2), ('quick', 1)]
```

3.

```python
import heapq


def merge_k(lists):
    heap = []
    for list_index, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], list_index, 0))

    result = []
    while heap:
        value, list_index, element_index = heapq.heappop(heap)
        result.append(value)
        next_index = element_index + 1
        if next_index < len(lists[list_index]):
            heapq.heappush(
                heap,
                (lists[list_index][next_index], list_index, next_index),
            )
    return result


print(merge_k([[1, 4, 7], [2, 5, 8], [3, 6, 9]]))
# [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

4.

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.low = []    # 大顶堆（存负数），保存较小的一半
        self.high = []   # 小顶堆，保存较大的一半

    def add(self, num):
        heapq.heappush(self.low, -num)
        heapq.heappush(self.high, -heapq.heappop(self.low))
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def median(self):
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2


finder = MedianFinder()
for x in [1, 2, 3]:
    finder.add(x)
    print(finder.median())   # 1, 1.5, 2
```

5.

```python
class MaxHeap:
    def __init__(self):
        self._data = []

    def push(self, item):
        self._data.append(item)
        index = len(self._data) - 1
        while index > 0:
            parent = (index - 1) // 2
            if self._data[index] > self._data[parent]:
                self._data[index], self._data[parent] = (
                    self._data[parent], self._data[index]
                )
                index = parent
            else:
                break

    def pop(self):
        top = self._data[0]
        last = self._data.pop()
        if self._data:
            self._data[0] = last
            self._sift_down(0)
        return top

    def _sift_down(self, index):
        size = len(self._data)
        while True:
            left = 2 * index + 1
            right = left + 1
            largest = index
            if left < size and self._data[left] > self._data[largest]:
                largest = left
            if right < size and self._data[right] > self._data[largest]:
                largest = right
            if largest == index:
                break
            self._data[index], self._data[largest] = (
                self._data[largest], self._data[index]
            )
            index = largest
```

6. 维护「最大的 k 个数」时，堆里只留 k 个元素，堆顶应该是这 k 个中**最小**的那个。这样新来一个数，只要跟堆顶比：比堆顶大就替换掉堆顶。若用大顶堆，堆顶是 k 个中最大的，无法判断新数是否该进入前 k。所以求最大 Top K 用小顶堆，求最小 Top K 用大顶堆。
