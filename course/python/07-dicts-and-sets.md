---
title: 第 7 章 字典与集合
slug: python-07-dicts-and-sets
order: 7
estimated_hours: 5
tags: [数据结构, 字典, 集合, 哈希]
---

# 第 7 章 字典与集合

> 本章目标：用字典保存键值对、用集合去重与做集合运算，理解哈希表的基本思想。
>
> **打个比方**：字典像手机通讯录——名字是键，电话是值，按名字一查就能找到；集合像一袋不重复的弹珠，同样颜色的只留一颗。
>
> 列表擅长「按顺序放」，字典擅长「按名字找」，集合擅长「去重和比较」。

## 7.1 字典的创建与访问

字典保存「键 → 值」的映射，键必须唯一：

```python
student = {
    "name": "Alice",
    "age": 20,
    "scores": [90, 85, 95],
}

print(student["name"])        # Alice
print(student["scores"][0])   # 90
```

用不存在的键访问会报 `KeyError`，推荐用 `get`：

```python
print(student.get("city"))          # None
print(student.get("city", "未知"))  # 未知
```

## 7.2 增删改

```python
student = {"name": "Alice"}

student["age"] = 20              # 新增
student["age"] = 21              # 修改
student.update({"city": "杭州"})  # 批量更新

age = student.pop("age")         # 删除并返回
del student["city"]              # 按 key 删除
student.clear()                  # 清空
```

`setdefault` 在键不存在时设置默认值并返回：

```python
counts = {}
counts.setdefault("apple", 0)
counts["apple"] += 1
print(counts)    # {'apple': 1}
```

## 7.3 遍历字典

```python
scores = {"Alice": 90, "Bob": 85}

for name in scores:                 # 默认遍历键
    print(name)

for name, score in scores.items():  # 同时拿键和值
    print(name, score)

for score in scores.values():
    print(score)

print(list(scores.keys()))          # ['Alice', 'Bob']
```

遍历时不要增删键，需要的话先转成列表：

```python
for name in list(scores.keys()):
    if scores[name] < 88:
        del scores[name]
```

## 7.4 嵌套字典

```python
users = {
    "u1": {"name": "Alice", "age": 20},
    "u2": {"name": "Bob", "age": 22},
}

print(users["u1"]["name"])      # Alice

for uid, info in users.items():
    print(uid, info["name"])
```

列表套字典也很常见，例如接口返回的 JSON 数据。

## 7.5 字典推导式

```python
squares = {x: x ** 2 for x in range(1, 6)}
print(squares)      # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# 翻转键值
original = {"a": 1, "b": 2}
flipped = {v: k for k, v in original.items()}
print(flipped)      # {1: 'a', 2: 'b'}
```

## 7.6 哈希与键的要求

字典和集合底层是**哈希表**，查找、插入、删除平均是 O(1)。

因此键必须是**可哈希**（不可变）的对象：

```python
d = {}
d["name"] = "Alice"      # 字符串，可以
d[1] = "one"             # 数字，可以
d[(1, 2)] = "point"      # 元组，可以

# d[[1, 2]] = "x"        # TypeError：列表不可哈希
```

## 7.7 集合

集合保存**不重复**的元素，且无序：

```python
fruits = {"apple", "banana", "apple"}
print(fruits)            # {'apple', 'banana'}
print(len(fruits))       # 2

empty = set()            # 空集合，不能写 {}
```

常用操作：

```python
s = {1, 2, 3}
s.add(4)
s.remove(2)              # 不存在会报错
s.discard(99)            # 不存在也不报错
print(3 in s)            # True
```

集合运算：

```python
a = {1, 2, 3, 4}
b = {3, 4, 5}

print(a | b)      # 并集 {1, 2, 3, 4, 5}
print(a & b)      # 交集 {3, 4}
print(a - b)      # 差集 {1, 2}
print(a ^ b)      # 对称差 {1, 2, 5}

print({1, 2} <= a)  # 子集 True
```

## 7.8 典型应用

**计数**：

```python
words = ["apple", "banana", "apple", "cherry", "apple"]
counts = {}
for word in words:
    counts[word] = counts.get(word, 0) + 1
print(counts)    # {'apple': 3, 'banana': 1, 'cherry': 1}
```

**去重**：

```python
nums = [1, 2, 2, 3, 1]
unique = list(set(nums))         # 顺序不保证
print(unique)
```

**保序去重**：

```python
seen = set()
result = []
for n in nums:
    if n not in seen:
        seen.add(n)
        result.append(n)
print(result)    # [1, 2, 3]
```

**查找表**：

```python
price = {"apple": 5, "banana": 3}
print(price.get("apple", 0) * 2)
```

## 7.9 常见错误

| 错误 | 说明 |
| --- | --- |
| `d["missing"]` | 抛 `KeyError`，改用 `get` |
| `{}` 当空集合 | `{}` 是空字典，空集合用 `set()` |
| 用列表做键 | 不可哈希，报 `TypeError` |
| 遍历字典时删除 | 先 `list(d.keys())` |
| 以为集合有序 | 集合无序，需要顺序用列表 |

## 实战案例：家庭库存管理器

**需求**：用字典记录「物品 → 数量」，支持入库、出库、查看和缺货提醒。

```python
stock = {}

while True:
    print("\n1 入库  2 出库  3 查看  4 缺货提醒  0 退出")
    choice = input("选择：")

    if choice == "1":
        name = input("物品：")
        qty = int(input("数量："))
        stock[name] = stock.get(name, 0) + qty
    elif choice == "2":
        name = input("物品：")
        qty = int(input("数量："))
        current = stock.get(name, 0)
        if qty > current:
            print(f"库存不足，当前只有 {current}")
        else:
            stock[name] = current - qty
    elif choice == "3":
        for name, qty in sorted(stock.items()):
            print(f"{name}：{qty}")
    elif choice == "4":
        low = [name for name, qty in stock.items() if qty <= 2]
        print("需要补货：", low if low else "暂无")
    elif choice == "0":
        break
    else:
        print("无效选择")
```

**为什么用字典**：按名字查库存平均是 O(1)，比在列表里一个个找快得多；`get(name, 0)` 让第一次入库不用特判。

**小挑战**：增加「删除物品」，并处理物品不存在的情况。

## 7.10 本章小结

- 字典是键值映射，键唯一且可哈希；
- `get` 避免 `KeyError`，`items()` 同时遍历键值；
- 字典推导式适合构造映射；
- 集合用于去重和交并差运算；
- 哈希表让查找接近 O(1)。

## 7.11 练习

1. 统计一句话中每个单词出现的次数（忽略大小写）。
2. 给定两个列表，输出它们的交集、并集和差集。
3. 把字典 `{"a": 1, "b": 2}` 的键和值互换。
4. 输入若干学生姓名和成绩，输出成绩最高的学生（用字典保存）。
5. 列表 `[1, 2, 2, 3, 1, 4]` 保序去重。
6. 用字典实现一个简易电话簿：支持添加、查询、删除联系人（用循环 + 菜单）。

## 参考答案

1.

```python
sentence = input("一句话：").lower()
counts = {}
for word in sentence.split():
    counts[word] = counts.get(word, 0) + 1
print(counts)
```

2.

```python
a = set([1, 2, 3, 4])
b = set([3, 4, 5])
print("交集", a & b)
print("并集", a | b)
print("差集", a - b)
```

3.

```python
original = {"a": 1, "b": 2}
flipped = {v: k for k, v in original.items()}
print(flipped)
```

4.

```python
students = {"Alice": 90, "Bob": 85, "Cara": 95}
best = max(students, key=students.get)
print(best, students[best])
```

5.

```python
nums = [1, 2, 2, 3, 1, 4]
seen = set()
result = []
for n in nums:
    if n not in seen:
        seen.add(n)
        result.append(n)
print(result)
```

6.

```python
phonebook = {}
while True:
    print("1 添加  2 查询  3 删除  0 退出")
    choice = input("选择：")
    if choice == "1":
        name = input("姓名：")
        phone = input("电话：")
        phonebook[name] = phone
    elif choice == "2":
        name = input("姓名：")
        print(phonebook.get(name, "未找到"))
    elif choice == "3":
        name = input("姓名：")
        phonebook.pop(name, None)
    elif choice == "0":
        break
    else:
        print("无效选择")
```
