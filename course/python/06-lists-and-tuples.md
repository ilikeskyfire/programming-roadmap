---
title: 第 6 章 列表与元组
slug: python-06-lists-and-tuples
order: 6
estimated_hours: 6
tags: [数据结构, 列表, 元组]
---

# 第 6 章 列表与元组

> 本章目标：用列表保存一组有序数据，掌握增删改查、切片、排序、推导式，并理解元组的用途。
>
> **打个比方**：列表像一排带编号的储物柜，`nums[0]` 是第一个柜子，`append` 是在末尾再加一个柜子；元组像封好的快递盒，里面的东西不能换，但可以整体搬走。
>
> 有了列表，你就能从「存一个值」升级到「管理一批值」。

## 6.1 列表的创建与访问

列表用方括号表示，元素可以是任意类型，也可以混合：

```python
nums = [1, 2, 3, 4, 5]
names = ["Alice", "Bob"]
mixed = [1, "two", 3.0, True]
empty = []
```

通过下标访问，下标从 0 开始，支持负数（从末尾数）：

```python
print(nums[0])     # 1
print(nums[-1])    # 5
print(nums[1:3])   # [2, 3]
```

越界会报 `IndexError`。

## 6.2 切片

格式：`list[start:stop:step]`，包含 `start`，不包含 `stop`。

```python
nums = [0, 1, 2, 3, 4, 5]

print(nums[1:4])    # [1, 2, 3]
print(nums[:3])     # [0, 1, 2]
print(nums[3:])     # [3, 4, 5]
print(nums[::2])    # [0, 2, 4]
print(nums[::-1])   # [5, 4, 3, 2, 1]，反转
```

切片会返回**新列表**，原列表不变。

## 6.3 增删改查

```python
fruits = ["apple", "banana"]

fruits.append("cherry")        # 末尾添加
fruits.insert(1, "orange")     # 指定位置插入
fruits.extend(["grape", "pear"])  # 批量添加

fruits[0] = "Apple"            # 修改
print(fruits[0])               # Apple

fruits.remove("banana")        # 按值删除，找不到报错
last = fruits.pop()            # 删除并返回末尾元素
first = fruits.pop(0)          # 删除并返回指定位置
del fruits[1]                  # 按位置删除
fruits.clear()                 # 清空
```

常用查询：

```python
nums = [3, 1, 4, 1, 5]
print(len(nums))        # 5
print(nums.count(1))    # 2
print(nums.index(4))    # 2
print(4 in nums)        # True
```

## 6.4 排序与反转

```python
nums = [3, 1, 4, 1, 5]

nums.sort()             # 原地排序，返回 None
print(nums)             # [1, 1, 3, 4, 5]

nums.sort(reverse=True)
print(nums)             # [5, 4, 3, 1, 1]

result = sorted([3, 1, 4])   # 返回新列表
print(result)                # [1, 3, 4]

nums.reverse()          # 原地反转
```

按指定规则排序：

```python
students = [("Alice", 90), ("Bob", 85), ("Cara", 95)]
students.sort(key=lambda item: item[1], reverse=True)
print(students)   # [('Cara', 95), ('Alice', 90), ('Bob', 85)]
```

## 6.5 遍历技巧

```python
names = ["Alice", "Bob", "Cara"]

for index, name in enumerate(names):
    print(index, name)

scores = [90, 85, 95]
for name, score in zip(names, scores):
    print(name, score)
```

`enumerate` 同时拿到下标和值，`zip` 把多个列表按位置配对。

## 6.6 列表推导式

用一行生成列表：

```python
squares = [x ** 2 for x in range(1, 6)]
print(squares)          # [1, 4, 9, 16, 25]

evens = [x for x in range(10) if x % 2 == 0]
print(evens)            # [0, 2, 4, 6, 8]

labels = ["偶数" if x % 2 == 0 else "奇数" for x in range(4)]
print(labels)           # ['偶数', '奇数', '偶数', '奇数']
```

结构：`[表达式 for 变量 in 可迭代对象 if 条件]`。

## 6.7 嵌套列表与拷贝

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
]

print(matrix[1][2])     # 6

for row in matrix:
    for value in row:
        print(value, end=" ")
    print()
```

**浅拷贝与引用**：

```python
a = [1, 2, 3]
b = a               # b 和 a 指向同一个列表
b.append(4)
print(a)            # [1, 2, 3, 4]

c = a.copy()        # 浅拷贝，新列表
c.append(5)
print(a)            # [1, 2, 3, 4]
```

嵌套列表要深拷贝：

```python
import copy
deep = copy.deepcopy(matrix)
```

## 6.8 元组

元组用圆括号表示，**创建后不能修改**：

```python
point = (3, 5)
print(point[0])     # 3

# point[0] = 10     # TypeError

single = (1,)       # 单元素元组必须有逗号
print(type(single)) # <class 'tuple'>
```

元组适合表示「固定结构」的数据，例如坐标、日期、数据库一行记录。它比列表更安全，也可作为字典的键。

解包：

```python
x, y = (3, 5)
print(x, y)

first, *rest = [1, 2, 3, 4]
print(first)   # 1
print(rest)    # [2, 3, 4]
```

## 6.9 常见错误

| 错误 | 说明 |
| --- | --- |
| `nums[10]` 越界 | 先判断长度或用切片 |
| 遍历时 `remove` | 遍历副本 `nums[:]` |
| `b = a` 以为复制 | 这是引用，复制用 `a.copy()` |
| `(1)` 当成元组 | 单元素要写 `(1,)` |
| `sort()` 后赋值 | `sort()` 返回 `None`，应使用 `sorted()` |

## 实战案例：读书清单管理器

**需求**：用菜单循环管理书单，支持添加、删除、查看（按书名排序）、统计。

```python
books = []

while True:
    print("\n1 添加  2 删除  3 查看  4 统计  0 退出")
    choice = input("选择：")

    if choice == "1":
        books.append(input("书名："))
    elif choice == "2":
        name = input("要删除的书名：")
        if name in books:
            books.remove(name)
        else:
            print("书单里没有这本书")
    elif choice == "3":
        for index, book in enumerate(sorted(books), start=1):
            print(f"{index}. {book}")
    elif choice == "4":
        print(f"共 {len(books)} 本，去重后 {len(set(books))} 本")
    elif choice == "0":
        break
    else:
        print("无效选择")
```

**这个案例串起了**：`append` 添加、`remove` 按值删除、`in` 判断存在、`sorted` 排序、`enumerate` 编号、`len` 统计。

**注意**：`remove` 找不到值会报错，所以先用 `in` 判断。真实项目里还要处理空输入和重复书名。

**小挑战**：把查看改成「按书名长度排序」，用 `sorted(books, key=len)`。

## 6.10 本章小结

- 列表有序、可变，支持索引、切片、增删改查；
- `sort` 原地排序返回 `None`，`sorted` 返回新列表；
- `enumerate`、`zip` 是遍历的常用组合；
- 列表推导式简洁但别写得太复杂；
- 元组不可变，适合固定结构数据与解包；
- 赋值是引用，复制要显式进行。

## 6.11 练习

1. 输入 5 个整数存入列表，输出最大值、最小值和平均值。
2. 把列表 `[1, 2, 3, 4, 5]` 反转并输出（分别用切片和 `reverse`）。
3. 用列表推导式生成 1~20 中所有奇数的平方。
4. 输入一句话，输出其中每个单词的长度列表。
5. 合并两个有序列表并保持有序（可用 `sorted`，也可手动实现）。
6. 给定 3×3 矩阵，输出转置后的矩阵。
7. 用列表实现一个简单的成绩表：输入若干成绩，输出及格人数和平均分。

## 参考答案

1.

```python
nums = [int(input("数字：")) for _ in range(5)]
print(f"最大值 {max(nums)}，最小值 {min(nums)}，平均 {sum(nums) / len(nums):.2f}")
```

2.

```python
nums = [1, 2, 3, 4, 5]
print(nums[::-1])

nums.reverse()
print(nums)
```

3.

```python
result = [x ** 2 for x in range(1, 21) if x % 2 == 1]
print(result)
```

4.

```python
sentence = input("一句话：")
lengths = [len(word) for word in sentence.split()]
print(lengths)
```

5.

```python
a = [1, 3, 5]
b = [2, 4, 6]
print(sorted(a + b))
```

6.

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
transposed = [list(row) for row in zip(*matrix)]
print(transposed)   # [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
```

7.

```python
scores = [int(x) for x in input("成绩，空格分隔：").split()]
passed = [s for s in scores if s >= 60]
print(f"及格人数 {len(passed)}，平均分 {sum(scores) / len(scores):.2f}")
```
