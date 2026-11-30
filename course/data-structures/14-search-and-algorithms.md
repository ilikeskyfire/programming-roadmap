---
title: 第 14 章 查找与算法思想
slug: data-structures-14-search-and-algorithms
order: 14
estimated_hours: 8
tags: [二分查找, 递归, 分治, 贪心, 动态规划]
---

# 第 14 章 查找与算法思想

> 本章目标：掌握二分查找的边界写法，认识递归、分治、贪心、动态规划四种思想，并知道同一道题为什么有时贪心会错。
>
> **打个比方**：算法思想是「做事的套路」。分治是「大事化小」；贪心是「每步都选眼前最好的」；动态规划是「把做过的题记下来，别重复算」；二分是「每次排除一半」。
>
> 前 13 章给了你各种「容器」，这一章开始教你怎么「思考」。刷题时真正拉开差距的，往往不是会不会写代码，而是能不能想到正确的套路。

## 14.1 线性查找

从头到尾逐个比较，不要求数据有序：

```python
def linear_search(arr, target):
    for index, value in enumerate(arr):
        if value == target:
            return index
    return -1


print(linear_search([4, 2, 7, 1], 7))   # 2
print(linear_search([4, 2, 7, 1], 9))   # -1
```

时间复杂度 O(n)，空间 O(1)。数据量小或没有排序时够用。

## 14.2 二分查找

二分要求数据**有序**。每次看中点：

- 中点等于目标，返回；
- 中点小于目标，目标在右半；
- 中点大于目标，目标在左半。

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1


print(binary_search([1, 3, 5, 7, 9, 11], 7))   # 3
print(binary_search([1, 3, 5, 7, 9, 11], 4))   # -1
```

复杂度 O(log n)：n=100 万时最多约 20 次比较。

### 边界问题：第一个大于等于目标的位置

`bisect_left` 式的写法，循环条件用 `lo < hi`：

```python
def lower_bound(arr, target):
    lo, hi = 0, len(arr)
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo


print(lower_bound([1, 2, 2, 2, 3], 2))   # 1
print(lower_bound([1, 2, 2, 2, 3], 4))   # 5
```

Python 标准库 `bisect` 已经提供了这些函数：

```python
import bisect

nums = [1, 2, 2, 2, 3]
print(bisect.bisect_left(nums, 2))    # 1，第一个 2 的位置
print(bisect.bisect_right(nums, 2))   # 4，最后一个 2 的右边
```

## 14.3 递归与分治

**递归**是函数调用自身，必须有：

1. **终止条件**（base case）；
2. **向终止条件靠近**的递推。

```python
def factorial(n):
    if n <= 1:          # 终止条件
        return 1
    return n * factorial(n - 1)


print(factorial(5))   # 120
```

**分治**是递归的进阶：把问题分成若干规模更小的同类子问题，分别求解，再合并。

```text
归并排序：分两半 → 分别排序 → 合并
快速排序：选基准 → 分左右 → 分别排序
二分查找：看中点 → 只处理一半
```

分治的复杂度常满足 `T(n) = a·T(n/b) + f(n)`，归并和快排是 `T(n) = 2T(n/2) + O(n)`，解得 O(n log n)。

## 14.4 贪心

贪心每一步都选**当前看起来最好**的选项，不回头。它简单快速，但**不保证全局最优**。

零钱兑换：用尽量少的硬币凑出金额。

```python
def greedy_coin_change(coins, amount):
    coins = sorted(coins, reverse=True)
    used = {}
    for coin in coins:
        if amount >= coin:
            count = amount // coin
            used[coin] = count
            amount -= count * coin
    return used if amount == 0 else None


print(greedy_coin_change([25, 10, 5, 1], 63))
# {25: 2, 10: 1, 5: 0?} —— 注意 0 也会被记录，下面会改进
```

上面的写法会把 0 也记进去。更干净的版本：

```python
def greedy_coin_change(coins, amount):
    used = {}
    for coin in sorted(coins, reverse=True):
        count = amount // coin
        if count:
            used[coin] = count
            amount -= count * coin
    return used if amount == 0 else None


print(greedy_coin_change([25, 10, 5, 1], 63))   # {25: 2, 10: 1, 1: 3}
```

人民币、美元这类「规范币制」下，贪心确实最优。但换成 `[1, 3, 4]`、金额 6：

```python
print(greedy_coin_change([1, 3, 4], 6))   # {4: 1, 1: 2}，用了 3 枚
```

最优解是 `3 + 3`，只用 2 枚。**贪心在这里错了**，因为它先拿了最大的 4。

## 14.5 动态规划入门

动态规划（DP）把问题拆成子问题，并把子问题的结果**存起来**，避免重复计算。两个要素：

1. **状态定义**：`dp[i]` 表示什么；
2. **状态转移**：`dp[i]` 怎么由之前的状态推出来。

### 爬楼梯

一次可以爬 1 阶或 2 阶，问爬到第 n 阶有多少种方法。

- `dp[i]`：爬到第 i 阶的方法数；
- 最后一步要么从 i-1 来，要么从 i-2 来，所以 `dp[i] = dp[i-1] + dp[i-2]`；
- 初始：`dp[0] = 1`（不动算一种），`dp[1] = 1`。

```python
def climb_stairs(n):
    if n <= 1:
        return 1
    prev, curr = 1, 1
    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr
    return curr


print(climb_stairs(5))   # 8
```

### 零钱兑换（最少硬币数）

```python
def dp_coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount       # dp[i]：凑出 i 元最少用几枚
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i and dp[i - coin] + 1 < dp[i]:
                dp[i] = dp[i - coin] + 1
    return dp[amount] if dp[amount] != INF else -1


print(dp_coin_change([1, 3, 4], 6))   # 2
print(dp_coin_change([2], 3))         # -1
```

时间复杂度 O(金额 × 硬币种数)，空间 O(金额)。

## 14.6 四种思想对比

| 思想 | 核心 | 适用条件 | 典型问题 |
| --- | --- | --- | --- |
| 分治 | 拆成同类子问题，合并结果 | 子问题独立、可合并 | 归并排序、快排、二分 |
| 贪心 | 每步选局部最优 | 贪心选择性质 + 最优子结构 | 活动选择、Huffman、规范币制 |
| 动态规划 | 记录子问题结果，避免重复 | 重叠子问题 + 最优子结构 | 零钱兑换、背包、最长子序列 |
| 回溯 | 尝试 + 撤销，穷举所有可能 | 需要枚举组合/排列 | 八皇后、数独、全排列 |

> **贪心和 DP 的区别**：贪心做完决定就不回头；DP 会把所有可能都算一遍再取最优。能用贪心就贪心，不能就用 DP。

## 实战案例：猜数字与找零钱

**需求**：

1. 程序想一个 1~100 的整数，分别用「从 1 挨个猜」和「二分猜」两种策略，统计猜中需要几次，展示差距；
2. 对同一组硬币，分别用贪心和 DP 求最少硬币数，找出贪心失败的例子。

**思路**：第 1 问是二分的直观演示；第 2 问用 `[1, 3, 4]` 和金额 6 暴露贪心的局限。

```python
import random


def guess_linear(target, low=1, high=100):
    guesses = 0
    for value in range(low, high + 1):
        guesses += 1
        if value == target:
            return value, guesses


def guess_binary(target, low=1, high=100):
    guesses = 0
    while low <= high:
        guesses += 1
        mid = (low + high) // 2
        if mid == target:
            return mid, guesses
        if mid < target:
            low = mid + 1
        else:
            high = mid - 1
    return None, guesses


def greedy_coin_change(coins, amount):
    used = {}
    for coin in sorted(coins, reverse=True):
        count = amount // coin
        if count:
            used[coin] = count
            amount -= count * coin
    return used if amount == 0 else None


def dp_coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i and dp[i - coin] + 1 < dp[i]:
                dp[i] = dp[i - coin] + 1
    return dp[amount] if dp[amount] != INF else -1


random.seed(7)
target = random.randint(1, 100)
_, linear_guesses = guess_linear(target)
_, binary_guesses = guess_binary(target)

print(f"目标数字：{target}")
print(f"从 1 挨个猜：{linear_guesses} 次")
print(f"二分猜：{binary_guesses} 次")
print()

coins = [1, 3, 4]
amount = 6
greedy_result = greedy_coin_change(coins, amount)
dp_result = dp_coin_change(coins, amount)

print(f"硬币 {coins}，金额 {amount}")
print(f"贪心：{greedy_result}，共 {sum(greedy_result.values())} 枚")
print(f"DP：最少 {dp_result} 枚（例如 3 + 3）")
```

**示例输出**：

```text
目标数字：82
从 1 挨个猜：82 次
二分猜：6 次

硬币 [1, 3, 4]，金额 6
贪心：{4: 1, 1: 2}，共 3 枚
DP：最少 2 枚（例如 3 + 3）
```

**知识点复盘**：

| 问题 | 方法 | 复杂度 | 结论 |
| --- | --- | --- | --- |
| 挨个猜 | 线性查找 | O(n) | 100 个数最坏 100 次 |
| 二分猜 | 二分查找 | O(log n) | 100 个数最多 7 次 |
| 贪心找零 | 每次取最大面值 | O(k) | 快，但可能不是最优 |
| DP 找零 | 枚举所有金额 | O(金额 × 硬币数) | 一定最优，代价是更多计算 |

**小挑战**：把猜数字范围改成 1~1000000，估算两种策略的最坏次数；再给零钱兑换加一个「输出具体用了哪些硬币」的功能。

## 14.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 对无序数组二分 | 结果随机错误 | 先排序 |
| 写 `lo = mid` 且 `lo < hi` | 死循环 | 收缩时用 `mid + 1` / `mid - 1` |
| 循环条件写成 `lo < hi` 却要查中点 | 漏掉最后一个元素 | 明确用哪种模板 |
| 递归忘记终止条件 | 无限递归 | 先写 base case |
| 认为贪心一定最优 | 某些用例答案错 | 证明或改用 DP |
| DP 数组初始值设错 | 结果偏大或为 0 | 不可达用 `inf`，计数用 0 |

## 14.8 本章小结

- 线性查找 O(n)，二分查找 O(log n)，二分要求有序；
- 二分边界要小心：`lo <= hi` 与 `lo < hi` 对应不同模板；
- 递归必须有终止条件，分治是「拆 + 合并」；
- 贪心每步选局部最优，快但不保证最优；
- DP 记录子问题结果，适合有重叠子问题的最优化问题；
- 能用 `bisect` 时不要手写二分。

## 14.9 练习

1. 实现递归版二分查找。
2. 在有序数组中查找目标值的第一个和最后一个位置。
3. 用二分求非负整数 n 的平方根（向下取整）。
4. 用 DP 求爬楼梯方法数，n=10。
5. 用 DP 求零钱兑换最少硬币数，硬币 `[2, 5, 7]`，金额 27。
6. 举一个贪心会失败的例子（不能是本章的零钱兑换）。

## 参考答案

1.

```python
def binary_search_recursive(arr, target, lo=0, hi=None):
    if hi is None:
        hi = len(arr) - 1
    if lo > hi:
        return -1
    mid = (lo + hi) // 2
    if arr[mid] == target:
        return mid
    if arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, hi)
    return binary_search_recursive(arr, target, lo, mid - 1)
```

2.

```python
import bisect


def search_range(arr, target):
    left = bisect.bisect_left(arr, target)
    right = bisect.bisect_right(arr, target) - 1
    if left <= right and left < len(arr) and arr[left] == target:
        return [left, right]
    return [-1, -1]


print(search_range([5, 7, 7, 8, 8, 10], 8))   # [3, 4]
print(search_range([5, 7, 7, 8, 8, 10], 6))   # [-1, -1]
```

3.

```python
def sqrt_floor(n):
    lo, hi = 0, n
    answer = 0
    while lo <= hi:
        mid = (lo + hi) // 2
        if mid * mid <= n:
            answer = mid
            lo = mid + 1
        else:
            hi = mid - 1
    return answer


print(sqrt_floor(10))   # 3
```

4. 见本章 14.5 的 `climb_stairs`，`climb_stairs(10)` = 89。

5.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [0] + [INF] * amount
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)
    return dp[amount] if dp[amount] != INF else -1


print(coin_change([2, 5, 7], 27))   # 5
```

27 的最优组合是 `7 + 5 + 5 + 5 + 5`，共 5 枚。

6. 例子：用最少数量的硬币凑 10 分，硬币面值 `[1, 5, 6]`。贪心先选 6，剩 4 只能用 4 个 1，共 5 枚；最优是 5 + 5，共 2 枚。可见「先拿最大面值」并不总是最优。
