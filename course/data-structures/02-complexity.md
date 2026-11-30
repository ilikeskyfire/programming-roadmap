---
title: 第 2 章 复杂度与大 O
slug: data-structures-02-complexity
order: 2
estimated_hours: 6
tags: [复杂度, 大O, 性能分析]
---

# 第 2 章 复杂度与大 O

> 本章目标：学会用大 O 记号描述一段代码有多快、多占内存，并能自己动手做性能对比实验。
>
> **打个比方**：大 O 就像评价一辆车的油耗，不看「这次从家到公司花了 13 分钟」——那受路况、天气影响太大——而是看「每百公里耗几升油」。大 O 关心的也不是某台电脑上的具体秒数，而是**数据量变大时，耗时按什么规律增长**。
>
> 会看大 O，你就有了判断程序「能不能扛住数据量」的尺子，而不是等上线后才被卡顿教育。

## 2.1 为什么不直接用秒数比较

同一段代码，在不同的电脑、不同的输入、不同的后台负载下，运行时间都可能不同。看这个例子：

```python
import time

def work(n):
    total = 0
    for i in range(n):
        total += i
    return total

start = time.perf_counter()
work(1_000_000)
print(f"耗时 {time.perf_counter() - start:.4f} 秒")
```

你的机器上可能是 0.03 秒，别人的机器上可能是 0.08 秒。这个数字**不能用来比较算法的优劣**，只能用来测同一台机器上的相对快慢。

我们需要一个**与机器无关**的衡量方式：只关心「输入规模 n 变大时，操作次数怎么增长」。

## 2.2 大 O 记号的三条规则

大 O 记作 `O(f(n))`，表示「增长速度和 f(n) 同阶」。计算时有三条规则：

1. **只保留最高阶项**：`3n² + 5n + 7` → `O(n²)`；
2. **忽略常数系数**：`5n` 和 `100n` 都记作 `O(n)`；
3. **只关心最坏情况**（除非特别说明）：保证程序最慢也就这样。

为什么可以忽略常数？因为当 n 足够大时，`n²` 一项会远远压过其他项：

| n | `n²` | `3n²+5n+7` 中的低阶部分占比 |
| --- | --- | --- |
| 10 | 100 | 57 / 357 ≈ 16% |
| 100 | 10,000 | 507 / 30,507 ≈ 1.7% |
| 1000 | 1,000,000 | 5,007 / 3,005,007 ≈ 0.17% |

n 越大，低阶项越可以忽略。

## 2.3 常见复杂度量级

从快到慢排列：

| 记号 | 名称 | 典型场景 | n=1000 时的量级 |
| --- | --- | --- | --- |
| O(1) | 常数 | 按下标访问数组、字典查找 | 1 |
| O(log n) | 对数 | 二分查找、平衡树查找 | 约 10 |
| O(n) | 线性 | 遍历一次列表 | 1,000 |
| O(n log n) | 线性对数 | 归并排序、快速排序平均 | 约 10,000 |
| O(n²) | 平方 | 双重循环、冒泡排序 | 1,000,000 |
| O(n³) | 立方 | 三重循环、朴素矩阵乘法 | 1,000,000,000 |
| O(2ⁿ) | 指数 | 暴力枚举子集、朴素斐波那契递归 | 天文数字 |
| O(n!) | 阶乘 | 全排列暴力搜索 | 比天文数字还大 |

直观感受一下增长差距（假设每秒执行一亿次基本操作）：

| n | O(n) | O(n log n) | O(n²) |
| --- | --- | --- | --- |
| 1,000 | 瞬间 | 瞬间 | 瞬间 |
| 10,000 | 瞬间 | 约 1 毫秒 | 约 1 秒 |
| 100,000 | 约 1 毫秒 | 约 17 毫秒 | 约 100 秒 |
| 1,000,000 | 约 10 毫秒 | 约 0.2 秒 | 约 2.8 小时 |

这就是为什么「小数据能跑」不等于「大数据能跑」。

## 2.4 如何数一段代码的复杂度

### 单层循环：O(n)

```python
def sum_list(numbers):
    total = 0
    for x in numbers:     # 执行 n 次
        total += x        # 每次 O(1)
    return total
```

循环 n 次，循环体是常数操作，总复杂度 O(n)。

### 双层循环：O(n²)

```python
def count_pairs(numbers):
    count = 0
    for i in range(len(numbers)):        # n 次
        for j in range(len(numbers)):    # 每次再 n 次
            if numbers[i] == numbers[j]:
                count += 1
    return count
```

内层执行 n 次，外层执行 n 次，共 n×n，即 O(n²)。

### 步长变化的循环：O(log n)

```python
def count_steps(n):
    steps = 0
    i = 1
    while i < n:
        i *= 2            # 每次翻倍
        steps += 1
    return steps
```

i 依次是 1, 2, 4, 8, …，到 n 停止，大约需要 log₂n 步。所以是 O(log n)。这种「每次把问题规模砍半」的循环，在二分查找、平衡树、快速排序里反复出现。

### 并列循环：取最大

```python
def do_two_things(numbers):
    total = 0
    for x in numbers:      # O(n)
        total += x
    total2 = 0
    for x in numbers:      # O(n)
        total2 += x * x
    return total + total2
```

两个 O(n) 并列，总复杂度还是 O(n)（忽略系数 2），不是 O(n²)。

### 递归：看调用次数

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

递归 n 层，每层 O(1)，总复杂度 O(n)。

```python
def binary_search_recursive(arr, target, lo, hi):
    if lo > hi:
        return -1
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    if arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, hi)
    return binary_search_recursive(arr, target, lo, mid - 1)
```

每次规模减半，递归深度 log n，总复杂度 O(log n)。

而朴素斐波那契递归会重复计算，达到 O(2ⁿ)：

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

## 2.5 空间复杂度

空间复杂度衡量算法**额外占用**的内存随输入规模的增长。注意是「额外」，输入本身不计入。

```python
def sum_list(numbers):
    total = 0              # 一个变量
    for x in numbers:
        total += x
    return total
```

只用了一个 `total`，空间复杂度 O(1)。

```python
def copy_list(numbers):
    result = []
    for x in numbers:
        result.append(x)
    return result
```

额外建了一个等长列表，空间复杂度 O(n)。

递归调用会占用调用栈，每层一个栈帧。`factorial(n)` 递归 n 层，空间复杂度 O(n)；二分递归只压 log n 层，空间复杂度 O(log n)。

**常见权衡**：用哈希表把查找从 O(n) 降到 O(1)，代价是多花 O(n) 空间。**空间换时间**是最常见的优化手段，前提是内存够用。

## 2.6 最好、最坏与平均

顺序查找：在列表中找目标值。

```python
def linear_search(numbers, target):
    for index, value in enumerate(numbers):
        if value == target:
            return index
    return -1
```

- **最好情况**：目标就在第一个，比较 1 次，O(1)；
- **最坏情况**：目标在最后或不存在，比较 n 次，O(n)；
- **平均情况**：假设目标等概率出现在任意位置，平均比较 (n+1)/2 次，仍是 O(n)。

工程上通常用**最坏复杂度**做承诺，因为它保证「不会更糟」。比如数据库查询超时、接口响应时间，都按最坏情况设计。

## 2.7 均摊复杂度：偶尔慢，平均快

Python 的 `list.append` 偶尔会触发扩容（把所有元素搬到更大的内存里），单次可能达到 O(n)。但扩容不是每次发生，而是容量翻倍，所以**平均到每次 append 仍然是 O(1)**。这叫**均摊复杂度**。

| 操作次数 | 扩容次数 | 总搬运次数 | 平均每次 |
| --- | --- | --- | --- |
| 1,000 | 约 10 | 约 2,000 | 约 2 |
| 100,000 | 约 17 | 约 200,000 | 约 2 |
| 1,000,000 | 约 20 | 约 2,000,000 | 约 2 |

第 3 章手写动态数组时，你会亲手实现这个「翻倍扩容」。

## 2.8 实战案例：查找性能对比

**需求**：生成 10 万个随机整数，再随机取 1000 个目标值，分别用「列表逐个查找」和「集合查找」统计命中次数，比较耗时。

**思路**：列表查找是 O(n)，集合查找平均 O(1)。理论上相差几个数量级，我们亲手测一测。

```python
import random
import time

random.seed(42)

NUMBERS = [random.randint(1, 1_000_000) for _ in range(100_000)]
TARGETS = [random.randint(1, 1_000_000) for _ in range(1_000)]
NUMBER_SET = set(NUMBERS)


def count_hits_list():
    return sum(1 for target in TARGETS if target in NUMBERS)


def count_hits_set():
    return sum(1 for target in TARGETS if target in NUMBER_SET)


def measure(func, repeat=3):
    """重复测量，取最快的一次，减少偶然误差。"""
    best = float("inf")
    result = None
    for _ in range(repeat):
        start = time.perf_counter()
        result = func()
        elapsed = time.perf_counter() - start
        best = min(best, elapsed)
    return best, result


list_time, list_hits = measure(count_hits_list)
set_time, set_hits = measure(count_hits_set)

print(f"列表查找：{list_time:.4f} 秒，命中 {list_hits} 次")
print(f"集合查找：{set_time:.4f} 秒，命中 {set_hits} 次")
print(f"加速约 {list_time / set_time:.0f} 倍")
```

**运行结果**（不同机器数字会不同，但倍数关系稳定）：

```text
列表查找：3.7521 秒，命中 95 次
集合查找：0.0001 秒，命中 95 次
加速约 37521 倍
```

两种写法命中次数完全一样，结果正确性没问题，差距全部来自**存储结构**：列表是逐个比较（最坏 10 万次），集合是一次哈希定位（平均 1 次）。

**把数据量减半再试**：把 10 万改成 5 万，列表查找大约快一半（线性），集合查找几乎不变（常数）。这就是「看增长规律，不看绝对秒数」的意义。

**知识点复盘**：

| 实验操作 | 复杂度 | 结论 |
| --- | --- | --- |
| `target in list` | O(n) | 数据越多越慢 |
| `target in set` | 平均 O(1) | 数据量翻倍几乎不影响单次查找 |
| 建 `set(NUMBERS)` | O(n) | 一次性成本，换来后续大量快速查找 |

**小挑战**：把「列表查找」换成「先排序再用二分查找」，估算复杂度，并动手测一测它和集合查找谁更快，想想为什么。

## 2.9 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 用秒数判断算法优劣 | 换台电脑结论就变 | 看增长阶，配合实验验证 |
| 忽略嵌套循环 | 以为两层都是 O(n) | 内外层相乘，O(n²) |
| 把并列循环当成乘法 | 误判成 O(n²) | 并列取最大，不是相加后升阶 |
| 只看平均忘记最坏 | 偶发超时 | 关键路径按最坏情况设计 |
| 认为 O(1) 一定比 O(n) 快 | 小数据下常数大的反而慢 | 大 O 描述趋势，小规模看常数 |
| 忘记递归的栈空间 | 栈溢出 | 递归深度也要算空间复杂度 |

## 2.10 本章小结

- 大 O 描述增长趋势，忽略常数和低阶项；
- 常见量级：O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)；
- 单层循环 O(n)，双层嵌套 O(n²)，规模减半 O(log n)；
- 并列循环取最大，不升阶；
- 空间复杂度看额外内存，递归还要算调用栈；
- 均摊复杂度解释「偶尔慢、平均快」。

## 2.11 练习

1. 写出下列代码的时间复杂度：

```python
def f1(n):
    total = 0
    for i in range(n):
        for j in range(10):
            total += i * j
    return total

def f2(n):
    i = n
    count = 0
    while i > 1:
        i //= 2
        count += 1
    return count

def f3(n):
    total = 0
    for i in range(n):
        total += i
    for j in range(n):
        total += j
    return total
```

2. 分析下面代码的时间与空间复杂度：

```python
def make_squares(n):
    result = []
    for i in range(n):
        result.append(i * i)
    return result
```

3. 有一个 O(n²) 的算法，在 n=1000 时耗时 1 秒。估算 n=5000 时大约耗时多少（假设只随复杂度增长）。

4. 分别用列表和集合实现「判断两个列表是否有重复元素」，说明复杂度差异。

5. 解释为什么 `list.append` 的平均复杂度是 O(1)，尽管它偶尔会触发 O(n) 的扩容。

## 参考答案

1. `f1`：内层固定 10 次，外层 n 次，O(10n) = **O(n)**；`f2`：每次减半，**O(log n)**；`f3`：两个并列的 O(n)，仍是 **O(n)**。

2. 时间 O(n)（循环 n 次，每次 `append` 均摊 O(1)），空间 O(n)（额外存了 n 个平方数）。

3. O(n²) 意味着耗时与 n² 成正比。`(5000/1000)² = 25`，所以约 **25 秒**。

4.

```python
def has_duplicate_list(items):
    for i in range(len(items)):
        for j in range(i + 1, len(items)):
            if items[i] == items[j]:
                return True
    return False

def has_duplicate_set(items):
    seen = set()
    for x in items:
        if x in seen:
            return True
        seen.add(x)
    return False
```

列表版 O(n²)，集合版 O(n)，但集合版多用了 O(n) 空间。

5. 扩容时容量**翻倍**，所以 n 次 append 触发的搬运总次数不超过 2n（1+2+4+…+n < 2n）。把这部分总成本均摊到 n 次操作上，每次约 2 次搬运，仍是常数，因此平均 O(1)。
