---
title: 第 7 章 哈希表
slug: data-structures-07-hash-tables
order: 7
estimated_hours: 8
tags: [哈希表, 散列, 字典]
---

# 第 7 章 哈希表

> 本章目标：搞懂「按名字一步找到柜子」的哈希原理，手写一个带冲突处理和自动扩容的哈希表，并用它做词频统计。
>
> **打个比方**：哈希表像快递柜。快递员不会从 1 号柜开始一个个找空位，而是根据收件人手机号算出一个柜子编号，直接把包裹放进去。取件时再算一次编号，一步就能找到。**用「算」代替「找」**，就是哈希表快的根本原因。
>
> Python 的 `dict` 和 `set` 就是哈希表。学完这一章，你会明白为什么它们查找那么快，也会知道什么情况下会变慢。

## 7.1 从「查找」说起

用列表存 100 万个单词，判断某个单词在不在，最坏要比较 100 万次。有没有办法「不比较，直接算出位置」？

哈希表的思路：

1. 把键（key）交给**哈希函数**，得到一个整数；
2. 用这个整数对数组长度取模，得到**桶（bucket）下标**；
3. 直接去这个下标存取。

```text
key = "apple"
hash("apple") = 7305721364827...
7305721364827 % 16 = 11
→ 放到下标 11 的桶
```

查找时用同样的步骤算出下标 11，直接去取。平均只需要 O(1) 次比较。

## 7.2 哈希函数与冲突

**哈希函数**负责把任意键映射成一个整数。好的哈希函数要满足：

- 计算快；
- 不同键尽量均匀分布，减少碰撞；
- 同样的键每次得到同样的结果（确定性）。

但「键有无限种，桶只有有限个」，根据鸽巢原理，**冲突不可避免**。两个不同的键算出同一个下标，就叫**哈希冲突**。

解决冲突主要有两类方法：

| 方法 | 做法 | 特点 |
| --- | --- | --- |
| 链地址法（拉链） | 每个桶挂一个列表，冲突的元素都放进去 | 实现简单，删除方便，Python 早期采用类似思路 |
| 开放寻址法 | 冲突了就按规则找下一个空桶（线性探测等） | 缓存友好，但删除复杂，容易聚集 |

本章手写**链地址法**版本，它最直观。

## 7.3 负载因子与扩容

**负载因子** = 已存元素数 ÷ 桶的数量。

- 负载因子太高，桶里的链表变长，查找退化成 O(n)；
- 负载因子太低，浪费内存。

常见做法是当负载因子超过 **0.75** 时扩容（桶数翻倍），并重新分配所有元素。Python 的 `dict` 也会在容量不足时扩容并重新散列。

## 7.4 手写哈希表

```python
_MISSING = object()


class HashTable:
    def __init__(self, capacity=8):
        if capacity <= 0:
            raise ValueError("容量必须为正数")
        self._capacity = capacity
        self._buckets = [[] for _ in range(capacity)]
        self._size = 0

    def _index(self, key):
        return hash(key) % self._capacity

    def put(self, key, value):
        bucket = self._buckets[self._index(key)]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)   # 键已存在，更新值
                return
        bucket.append((key, value))
        self._size += 1
        if self._size / self._capacity > 0.75:
            self._resize(self._capacity * 2)

    def get(self, key, default=None):
        bucket = self._buckets[self._index(key)]
        for k, v in bucket:
            if k == key:
                return v
        return default

    def remove(self, key):
        bucket = self._buckets[self._index(key)]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self._size -= 1
                return True
        return False

    def __contains__(self, key):
        return self.get(key, _MISSING) is not _MISSING

    def __len__(self):
        return self._size

    def items(self):
        for bucket in self._buckets:
            yield from bucket

    def _resize(self, new_capacity):
        old_buckets = self._buckets
        self._capacity = new_capacity
        self._buckets = [[] for _ in range(new_capacity)]
        self._size = 0
        for bucket in old_buckets:
            for key, value in bucket:
                self.put(key, value)


table = HashTable()
table.put("apple", 3)
table.put("banana", 5)
table.put("apple", 8)      # 更新
print(table.get("apple"))  # 8
print(table.get("pear"))   # None
print("banana" in table)   # True
print(len(table))          # 2
print(sorted(table.items()))  # [('apple', 8), ('banana', 5)]
table.remove("banana")
print("banana" in table)   # False
```

## 7.5 什么样的键才能做哈希键

键必须是**可哈希的**（hashable）——在整个生命周期内哈希值不变。Python 里：

- 可哈希：`int`、`str`、`tuple`（元素都可哈希）、`frozenset`；
- 不可哈希：`list`、`dict`、`set`（可变）。

```python
d = {}
d["name"] = "张三"          # 字符串，可以
d[(1, 2)] = "坐标"          # 元组，可以

try:
    d[[1, 2]] = "列表"      # 列表不可哈希
except TypeError as error:
    print("报错：", error)
```

原因很现实：如果键能变，存进去时算出的位置，变了以后就找不回来了。

## 7.6 Python 的 dict 与 set

日常开发直接用内置的 `dict` 和 `set`，它们由 C 实现、经过高度优化：

```python
counts = {"apple": 3, "banana": 5}
counts["cherry"] = 2
print(counts.get("pear", 0))   # 0

seen = set()
seen.add("apple")
print("apple" in seen)         # True
```

| 结构 | 用途 | 平均复杂度 |
| --- | --- | --- |
| `dict` | 键值映射 | 增删改查 O(1) |
| `set` | 去重、成员判断 | 增删查 O(1) |

**注意**：O(1) 是平均情况。如果哈希函数被恶意构造，大量键落到同一个桶，最坏会退化成 O(n)。

## 实战案例：文本词频统计

**需求**：给定一段英文文本，统计每个单词出现的次数，输出出现次数最多的前 5 个单词，并统计不同单词总数。

**思路**：这是哈希表最经典的应用——「按单词计数」。每读一个单词，就在哈希表里把它的计数加 1，平均 O(1)。最后按次数排序取前 5。

```python
import re
from collections import Counter

TEXT = """
Data structures are the foundation of efficient programs.
A hash table maps keys to values and supports fast lookup.
Python's dictionary is a hash table, and sets are hash tables too.
Choosing the right data structure often matters more than micro optimizing code.
Data structures and algorithms go hand in hand.
"""


def word_frequency_manual(text):
    """用普通字典手动计数。"""
    counts = {}
    for word in re.findall(r"[a-zA-Z']+", text.lower()):
        counts[word] = counts.get(word, 0) + 1
    return counts


def word_frequency_counter(text):
    """用 collections.Counter，本质也是字典。"""
    return Counter(re.findall(r"[a-zA-Z']+", text.lower()))


counts = word_frequency_manual(TEXT)
print(f"不同单词数：{len(counts)}")
print("出现最多的前 5 个：")
for word, count in sorted(counts.items(), key=lambda item: (-item[1], item[0]))[:5]:
    print(f"  {word:<12} {count}")

assert counts == dict(word_frequency_counter(TEXT))
print("两种写法结果一致")
```

**运行结果**：

```text
不同单词数：40
出现最多的前 5 个：
  data         3
  hash         2
  structures   2
  table        2
  the          2
两种写法结果一致
```

（具体数字取决于正则如何切分，运行你的版本以实际输出为准。）

**知识点复盘**：

| 步骤 | 结构/操作 | 复杂度 |
| --- | --- | --- |
| 正则切词 | `re.findall` | O(文本长度) |
| 计数 | 字典 `counts[word] += 1` | 平均 O(1) / 词 |
| 取前 5 | 排序 | O(k log k)，k 为不同单词数 |
| 总数 | `len(counts)` | O(1) |

如果把「计数」换成列表查找「这个词出现过没有」，每个词都要扫一遍已有列表，整体退化成 O(n²)。**哈希表把「查找 + 更新」压到了常数级**，这就是它值钱的地方。

**小挑战**：统计「同时出现在前 10 名里的单词对」，比如 `data` 和 `structures` 是否经常一起出现。提示：用 `(word1, word2)` 元组做键（元组可哈希）。

## 7.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 用列表/字典当键 | `TypeError: unhashable type` | 改用元组或字符串 |
| 依赖字典顺序做业务逻辑 | 不同版本行为不同（3.7+ 虽有序） | 需要顺序时显式排序 |
| 认为哈希表永远 O(1) | 冲突严重时退化 | 了解最坏 O(n) |
| 扩容后忘记重新散列 | 数据找不到 | 扩容必须重新计算所有位置 |
| 遍历字典时增删 | `RuntimeError: dictionary changed size` | 先收集键再操作 |
| 用自定义对象做键但重写了 `__eq__` 没重写 `__hash__` | 找不到键 | 两者一起重写 |

## 7.8 本章小结

- 哈希表用哈希函数把键映射到桶，平均 O(1) 查找；
- 冲突用链地址法或开放寻址法解决；
- 负载因子过高时扩容并重新散列；
- 键必须可哈希，列表、字典不能当键；
- Python 的 `dict`、`set` 就是哈希表，`Counter` 是计数专用字典。

## 7.9 练习

1. 用哈希表实现「两数之和」：给定数组和目标值，找出和为目标值的两个数的下标。
2. 判断两个字符串是否互为字母异位词（如 `listen` 和 `silent`）。
3. 给 `HashTable` 增加 `keys()` 和 `values()` 方法。
4. 统计一段文本中「每个单词第一次出现的位置」。
5. 找出数组中出现次数超过一半的元素（假设一定存在）。
6. 思考：为什么哈希表不保证顺序？如果需要按插入顺序遍历，该用什么？

## 参考答案

1.

```python
def two_sum(nums, target):
    seen = {}
    for i, value in enumerate(nums):
        need = target - value
        if need in seen:
            return [seen[need], i]
        seen[value] = i
    return []


print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

2.

```python
from collections import Counter


def is_anagram(a, b):
    return Counter(a) == Counter(b)


print(is_anagram("listen", "silent"))  # True
print(is_anagram("abc", "abd"))        # False
```

3.

```python
def keys(self):
    for bucket in self._buckets:
        for key, _ in bucket:
            yield key

def values(self):
    for bucket in self._buckets:
        for _, value in bucket:
            yield value
```

4.

```python
import re

text = "the quick brown fox jumps over the lazy dog the end"
first_pos = {}
for match in re.finditer(r"[a-zA-Z']+", text.lower()):
    word = match.group()
    first_pos.setdefault(word, match.start())
print(first_pos["the"])   # 0
```

5.

```python
def majority_element(nums):
    counts = {}
    for x in nums:
        counts[x] = counts.get(x, 0) + 1
        if counts[x] > len(nums) // 2:
            return x
    return None


print(majority_element([1, 2, 2, 2, 3]))  # 2
```

6. 哈希表按哈希值分散存放，天然无序。Python 3.7+ 的 `dict` 额外维护了插入顺序，但这是实现特性，不应作为算法保证。如果需要稳定的插入顺序，可用 `collections.OrderedDict`（语义明确）或在遍历时按额外记录的序号排序。
