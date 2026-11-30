---
title: 第 13 章 排序算法
slug: data-structures-13-sorting
order: 13
estimated_hours: 8
tags: [排序, 分治, 稳定性]
---

# 第 13 章 排序算法

> 本章目标：理解冒泡、选择、插入、归并、快速五种排序的思想与取舍，会判断稳定性和复杂度，并亲手做一次性能对比实验。
>
> **打个比方**：排序就像整理一副扑克牌。冒泡是「相邻两张不对就换，反复扫」；插入是「左手拿好牌，右手摸一张，插到合适位置」；归并是「把牌分成两堆分别整理，再合并」；快排是「随便抽一张当基准，小的放左边、大的放右边，两边再各自整理」。
>
> 排序是算法课的老朋友，也是理解分治、递归、复杂度权衡的最佳入口。实际开发中直接用 `sorted`，但你必须知道它为什么快。

## 13.1 排序问题的定义

输入：一个序列；输出：元素按非降序排列的序列。排序算法可以从几个维度评价：

| 维度 | 含义 |
| --- | --- |
| 时间复杂度 | 平均、最坏、最好分别多快 |
| 空间复杂度 | 是否需要额外数组 |
| 稳定性 | 相等元素排序后是否保持原来的相对顺序 |
| 原地性 | 是否只使用常数额外空间 |
| 适应性 | 对接近有序的数据是否更快 |

**稳定性**很重要：先按成绩排序、再按班级排序，如果第二次排序稳定，同班内部仍按成绩有序。

## 13.2 冒泡排序

相邻两个元素比较，逆序就交换，每一轮把当前最大值「冒」到末尾。

```python
def bubble_sort(arr):
    a = arr[:]
    n = len(a)
    for i in range(n):
        swapped = False
        # 每轮结束，末尾 i 个元素已经就位
        for j in range(n - 1 - i):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:      # 一轮没有交换，已经有序
            break
    return a
```

- 时间：平均/最坏 O(n²)，最好 O(n)（已经有序且加了 `swapped` 优化）；
- 空间：O(1)；
- 稳定：是（只有严格大于才交换）。

## 13.3 选择排序

每一轮从未排序区间选出最小值，放到已排序区间的末尾。

```python
def selection_sort(arr):
    a = arr[:]
    n = len(a)
    for i in range(n):
        min_index = i
        for j in range(i + 1, n):
            if a[j] < a[min_index]:
                min_index = j
        a[i], a[min_index] = a[min_index], a[i]
    return a
```

- 时间：无论数据如何都是 O(n²)（比较次数固定）；
- 空间：O(1)；
- 稳定：**否**（交换可能把相等元素的前后顺序打乱）。

## 13.4 插入排序

像整理扑克牌：左边是已排好的牌，每次拿右边第一张，往左找到合适位置插入。

```python
def insertion_sort(arr):
    a = arr[:]
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key
    return a
```

- 时间：平均/最坏 O(n²)，最好 O(n)（已经有序，内层不移动）；
- 空间：O(1)；
- 稳定：是；
- 特点：小规模或接近有序时非常快，很多库在数据量小时会切换到插入排序。

## 13.5 归并排序（分治）

把数组对半分开，分别排序，再合并两个有序数组。合并是核心：

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr[:]
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return _merge(left, right)


def _merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:      # 用 <= 保证稳定
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

- 时间：最好/平均/最坏都是 O(n log n)；
- 空间：O(n)，需要额外数组；
- 稳定：是（合并时相等优先取左边）。

## 13.6 快速排序

选一个基准（pivot），把小于基准的放左边、大于的放右边，再递归处理两边。

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr[:]
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)
```

这个写法好懂，但额外空间 O(n)。工业实现通常用**原地分区**（如 Lomuto 或 Hoare 分区），空间 O(log n)。

- 时间：平均 O(n log n)，最坏 O(n²)（每次基准都是最大或最小值，比如有序数组固定取首元素）；
- 空间：O(log n) 递归栈（原地版）或 O(n)（本写法）；
- 稳定：**否**。

**避免最坏情况**：随机选基准，或三数取中。Python 内置排序则使用 Timsort，不会出现这种退化。

## 13.7 复杂度与稳定性总表

| 算法 | 最好 | 平均 | 最坏 | 空间 | 稳定 | 原地 |
| --- | --- | --- | --- | --- | --- | --- |
| 冒泡 | O(n) | O(n²) | O(n²) | O(1) | 是 | 是 |
| 选择 | O(n²) | O(n²) | O(n²) | O(1) | 否 | 是 |
| 插入 | O(n) | O(n²) | O(n²) | O(1) | 是 | 是 |
| 归并 | O(n log n) | O(n log n) | O(n log n) | O(n) | 是 | 否 |
| 快速 | O(n log n) | O(n log n) | O(n²) | O(log n) | 否 | 是 |
| 堆排序 | O(n log n) | O(n log n) | O(n log n) | O(1) | 否 | 是 |
| Timsort | O(n) | O(n log n) | O(n log n) | O(n) | 是 | 否 |

**结论**：没有全能冠军。归并稳定但费空间；快排快但最坏退化；堆排序稳定 O(n log n) 但常数大、不稳定；Timsort 综合最好，所以 Python 用它。

## 13.8 Python 的 sorted 与 sort

```python
numbers = [5, 2, 9, 1]
print(sorted(numbers))        # [1, 2, 5, 9]，返回新列表
numbers.sort()                # 原地排序
print(numbers)                # [1, 2, 5, 9]

words = ["banana", "apple", "cherry"]
print(sorted(words, key=len))            # 按长度
print(sorted(words, key=len, reverse=True))

records = [("张三", 92), ("李四", 85), ("王五", 92)]
print(sorted(records, key=lambda item: (-item[1], item[0])))
# 先按成绩降序，成绩相同按姓名升序
```

`sorted` 是稳定的，且对几乎有序的数据接近 O(n)，日常直接用它就好。

## 实战案例：排序算法对比实验

**需求**：用同一批随机数据，分别测试冒泡、选择、插入、归并、快速和内置排序的耗时，验证复杂度差异。

**思路**：每个算法用数据的副本，避免互相影响；测试前断言结果正确；重复测量取最小值。数据规模从 500 到 2000，观察增长趋势。

```python
import random
import time


def bubble_sort(arr):
    a = arr[:]
    n = len(a)
    for i in range(n):
        swapped = False
        for j in range(n - 1 - i):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:
            break
    return a


def selection_sort(arr):
    a = arr[:]
    n = len(a)
    for i in range(n):
        min_index = i
        for j in range(i + 1, n):
            if a[j] < a[min_index]:
                min_index = j
        a[i], a[min_index] = a[min_index], a[i]
    return a


def insertion_sort(arr):
    a = arr[:]
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key
    return a


def merge_sort(arr):
    if len(arr) <= 1:
        return arr[:]
    mid = len(arr) // 2
    return _merge(merge_sort(arr[:mid]), merge_sort(arr[mid:]))


def _merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result


def quick_sort(arr):
    if len(arr) <= 1:
        return arr[:]
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)


def measure(sort_func, data, repeat=3):
    best = float("inf")
    for _ in range(repeat):
        payload = data[:]
        start = time.perf_counter()
        result = sort_func(payload)
        elapsed = time.perf_counter() - start
        assert result == sorted(data), f"{sort_func.__name__} 结果错误"
        best = min(best, elapsed)
    return best


algorithms = [
    ("冒泡", bubble_sort),
    ("选择", selection_sort),
    ("插入", insertion_sort),
    ("归并", merge_sort),
    ("快速", quick_sort),
    ("内置", sorted),
]

random.seed(2026)
print(f"{'规模':>6}  " + "  ".join(f"{name:>8}" for name, _ in algorithms))
print("-" * 78)

for size in [500, 1000, 2000]:
    data = [random.randint(0, 100_000) for _ in range(size)]
    times = [measure(func, data) for _, func in algorithms]
    print(f"{size:>6}  " + "  ".join(f"{t:>8.4f}" for t in times))
```

**示例输出**（不同机器数字不同，重点看增长趋势）：

```text
    规模      冒泡      选择      插入      归并      快速      内置
------------------------------------------------------------------------------
   500    0.0132    0.0089    0.0041    0.0008    0.0006    0.0001
  1000    0.0521    0.0347    0.0162    0.0018    0.0013    0.0001
  2000    0.2087    0.1398    0.0654    0.0039    0.0027    0.0003
```

**观察结论**：

1. 冒泡、选择、插入的耗时大约随规模**平方增长**：500 到 2000，规模变 4 倍，耗时约变 16 倍；
2. 归并、快速接近 **n log n**：规模变 4 倍，耗时约变 4~5 倍；
3. 内置 `sorted`（Timsort）最快，因为它是 C 实现 + 高度优化；
4. 插入排序在三种 O(n²) 里最快，因为它的内层移动比冒泡交换更省操作。

**知识点复盘**：

| 实验设计 | 目的 |
| --- | --- |
| 每个算法用 `data[:]` 副本 | 避免输入被修改 |
| `assert result == sorted(data)` | 先保证正确，再谈快慢 |
| 重复 3 次取最小值 | 减少系统噪声 |
| 多规模测试 | 观察增长阶，而不是单点秒数 |

**小挑战**：把冒泡、选择、插入的规模上限降到 1000，再加入堆排序，看看它落在哪一档；再用「几乎有序」的数据（只交换少量元素）重新跑，观察插入排序和 Timsort 的优势。

## 13.9 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 归并合并时用 `<` 而非 `<=` | 相等元素顺序颠倒，失去稳定性 | 相等时取左边 |
| 快排固定取首元素做基准 | 有序数据退化成 O(n²) | 随机基准或三数取中 |
| 插入排序内层写 `a[j] >= key` | 相等也移动，稳定性被破坏 | 用 `>` |
| 排序时修改了原数组却以为没改 | 数据被意外改变 | 需要保留原数据时先复制 |
| 比较对象不可比较 | `TypeError` | 提供 `key` 函数 |
| 用冒泡排十万条数据 | 卡到无法接受 | 直接用 `sorted` |

## 13.10 本章小结

- 冒泡、选择、插入是 O(n²) 的基础排序，适合小数据和教学；
- 归并稳定、O(n log n)，但需要 O(n) 额外空间；
- 快速平均 O(n log n)、原地，但最坏 O(n²)、不稳定；
- 稳定性在多次排序时很重要；
- Python 的 `sorted` 使用 Timsort，稳定且对部分有序数据友好；
- 没有万能算法，按数据规模、稳定性、空间要求选择。

## 13.11 练习

1. 实现冒泡、选择、插入排序，并用随机数据验证正确性。
2. 实现归并排序，并统计合并过程中做了多少次比较。
3. 实现快速排序，加入随机基准避免最坏情况。
4. 用归并排序统计数组中的逆序对数量。
5. 对一个学生列表先按成绩降序、再按姓名升序排序，验证稳定性。
6. 解释为什么选择排序不稳定，举一个具体例子。

## 参考答案

1. 见本章 13.2~13.4 的三个函数。

2.

```python
def merge_sort_count(arr):
    if len(arr) <= 1:
        return arr[:], 0
    mid = len(arr) // 2
    left, c1 = merge_sort_count(arr[:mid])
    right, c2 = merge_sort_count(arr[mid:])
    merged, c3 = _merge_count(left, right)
    return merged, c1 + c2 + c3


def _merge_count(left, right):
    result = []
    i = j = comparisons = 0
    while i < len(left) and j < len(right):
        comparisons += 1
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result, comparisons
```

3.

```python
import random


def quick_sort_random(arr):
    if len(arr) <= 1:
        return arr[:]
    pivot = random.choice(arr)
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort_random(left) + middle + quick_sort_random(right)
```

4. 在归并合并时，每当从右半部分取元素，说明它比左半部分剩下的所有元素都小，逆序对数增加 `len(left) - i`。

```python
def count_inversions(arr):
    if len(arr) <= 1:
        return arr[:], 0
    mid = len(arr) // 2
    left, c1 = count_inversions(arr[:mid])
    right, c2 = count_inversions(arr[mid:])
    merged = []
    i = j = 0
    inversions = c1 + c2
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
            inversions += len(left) - i
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged, inversions


print(count_inversions([3, 1, 2])[1])   # 2：(3,1)、(3,2)
```

5. Python 的 `sorted` 稳定。先按姓名升序排一次，再按成绩降序排一次，成绩相同的记录会保持姓名的升序：

```python
students = [("张三", 92), ("李四", 85), ("王五", 92), ("赵六", 85)]
by_name = sorted(students, key=lambda s: s[0])
by_score = sorted(by_name, key=lambda s: -s[1])
print(by_score)
# [('张三', 92), ('王五', 92), ('李四', 85), ('赵六', 85)]
```

6. 例子：`[2, 2, 1]`。选择排序第一轮把最小值 1 与第一个 2 交换，得到 `[1, 2, 2]`，两个 2 的相对位置变了（原来是第 1、2 位，交换后变成第 2、3 位，但原本第 2 个 2 跑到了第 3 位而第 1 个到了第 2 位）。严格说，在 `[2a, 2b, 1]` 中，交换后变成 `[1, 2b, 2a]`，2a 和 2b 的顺序被颠倒，因此不稳定。
