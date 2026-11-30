---
title: 第 5 章 循环
slug: python-05-loops
order: 5
estimated_hours: 6
tags: [流程控制, 循环]
---

# 第 5 章 循环

> 本章目标：用 `while` 和 `for` 重复执行代码，掌握计数、累加、遍历与循环控制。
>
> **打个比方**：循环就是流水线。`for` 像「把一箱苹果逐个拿起来检查」，`while` 像「一直跑到终点线为止」。`break` 是紧急停车，`continue` 是跳过这个次品继续下一个。
>
> 不会循环，程序只能干一件事；会了循环，程序才能处理成百上千条数据。

## 5.1 while 循环

`while` 在条件为真时反复执行：

```python
count = 1
while count <= 5:
    print(count)
    count += 1      # 必须有让条件趋向结束的语句
```

输出 1 到 5。忘记更新 `count` 会导致**死循环**，此时按 `Ctrl+C` 中断。

常用模式：让用户反复输入，直到输入合法：

```python
while True:
    text = input("请输入一个正整数：")
    if text.isdigit() and int(text) > 0:
        break
    print("输入无效，请重试")
print("你输入了", text)
```

## 5.2 for 循环与 range

`for` 用于遍历一个可迭代对象：

```python
for i in range(5):
    print(i)          # 0 1 2 3 4

for ch in "abc":
    print(ch)         # a b c

for name in ["Alice", "Bob"]:
    print(name)
```

`range` 的三种写法：

```python
range(5)          # 0,1,2,3,4
range(1, 6)       # 1,2,3,4,5
range(1, 10, 2)   # 1,3,5,7,9
range(5, 0, -1)   # 5,4,3,2,1
```

注意 `range` 包含起点、**不包含终点**。

## 5.3 累加与计数

```python
total = 0
for i in range(1, 101):
    total += i
print(total)        # 5050

count = 0
for i in range(1, 101):
    if i % 2 == 0:
        count += 1
print(count)        # 50
```

求最大值：

```python
numbers = [3, 9, 2, 7]
largest = numbers[0]
for n in numbers:
    if n > largest:
        largest = n
print(largest)      # 9
```

## 5.4 break、continue 与 else

- `break`：立即结束整个循环；
- `continue`：跳过本次，进入下一次；
- `else`：循环**正常结束**（没有被 `break` 打断）时执行。

```python
for i in range(1, 10):
    if i == 5:
        break
    print(i)          # 1 2 3 4

for i in range(1, 6):
    if i % 2 == 0:
        continue
    print(i)          # 1 3 5

for n in [2, 3, 4]:
    if n == 3:
        break
else:
    print("正常结束")  # 不会执行，因为被 break 了
```

## 5.5 嵌套循环

```python
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}*{i}={i * j}", end="\t")
    print()           # 每行结束换行
```

上面的代码输出九九乘法表。外层控制行，内层控制列。

打印三角形：

```python
n = 5
for i in range(1, n + 1):
    print("*" * i)
```

## 5.6 遍历时的常见写法

```python
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(index, fruit)

for name, score in [("Alice", 90), ("Bob", 85)]:
    print(name, score)

for name in fruits:
    if name.startswith("b"):
        print(name)
```

## 5.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 忘记 `i += 1` | 死循环 | 确保条件会变为假 |
| `range(1, 5)` 以为包含 5 | 少一次 | 记住右边界不包含 |
| 在遍历列表时删除元素 | 漏遍历 | 遍历副本或倒序删除 |
| 缩进错误 | 循环体范围不对 | 检查缩进 |
| 用 `for i in 5` | `TypeError` | 改为 `range(5)` |

遍历时删除的反例：

```python
nums = [1, 2, 3, 4]
# 错误：会跳过元素
for n in nums:
    if n % 2 == 0:
        nums.remove(n)

# 正确：遍历副本
for n in nums[:]:
    if n % 2 == 0:
        nums.remove(n)
```

## 实战案例：班级成绩统计器

**需求**：不断输入成绩，输入 -1 结束；统计人数、总分、平均分、最高分和不及格人数。

**思路**：这是「累加 + 计数 + 求最值 + 提前结束」的组合，几乎涵盖了循环最常用的套路。

```python
total = 0
count = 0
highest = 0
failed = 0

while True:
    score = int(input("成绩（-1 结束）："))
    if score == -1:
        break
    if score < 0 or score > 100:
        print("成绩需在 0~100 之间")
        continue

    total += score
    count += 1

    if score > highest:
        highest = score
    if score < 60:
        failed += 1

if count == 0:
    print("没有录入任何成绩")
else:
    print(f"人数：{count}")
    print(f"总分：{total}")
    print(f"平均分：{total / count:.2f}")
    print(f"最高分：{highest}")
    print(f"不及格人数：{failed}")
```

**关键点**：`break` 负责结束录入，`continue` 负责跳过非法成绩；`count == 0` 的判断放在循环后面，避免除以 0。

**小挑战**：再加一个「最低分」，想想初始值应该设成多少才不会被真实成绩干扰。

## 5.8 本章小结

- `while` 适合次数未知、依赖条件的循环；
- `for + range` 适合已知次数的循环；
- 累加、计数、求最值是循环的三大基础模式；
- `break` 提前结束，`continue` 跳过本次；
- 嵌套循环注意内外层职责。

## 5.9 练习

1. 用 `while` 和 `for` 分别求 1 到 100 的和。
2. 输出 1 到 100 中所有能被 3 或 5 整除的数。
3. 打印九九乘法表（下三角）。
4. 猜数字游戏：程序随机生成 1~100 的整数，用户反复猜，提示「大了」「小了」，猜中后输出尝试次数。
5. 输入一个大于 1 的整数，判断是否为素数。
6. 输出前 20 个斐波那契数。
7. 打印如下图形（行数由输入决定）：

```text
*
**
***
****
*****
```

## 参考答案

1.

```python
total = 0
i = 1
while i <= 100:
    total += i
    i += 1
print(total)

total = sum(range(1, 101))
print(total)
```

2.

```python
for i in range(1, 101):
    if i % 3 == 0 or i % 5 == 0:
        print(i)
```

3.

```python
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}*{i}={i * j}", end="\t")
    print()
```

4.

```python
import random

target = random.randint(1, 100)
tries = 0
while True:
    guess = int(input("猜一个 1~100 的数："))
    tries += 1
    if guess > target:
        print("大了")
    elif guess < target:
        print("小了")
    else:
        print(f"猜中了，共猜了 {tries} 次")
        break
```

5.

```python
n = int(input("整数："))
is_prime = n > 1
for i in range(2, int(n ** 0.5) + 1):
    if n % i == 0:
        is_prime = False
        break
print("素数" if is_prime else "不是素数")
```

6.

```python
a, b = 0, 1
for _ in range(20):
    print(a, end=" ")
    a, b = b, a + b
```

7.

```python
n = int(input("行数："))
for i in range(1, n + 1):
    print("*" * i)
```
