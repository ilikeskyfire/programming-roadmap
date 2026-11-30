---
title: 第 9 章 函数
slug: python-09-functions
order: 9
estimated_hours: 6
tags: [函数, 参数, 作用域]
---

# 第 9 章 函数

> 本章目标：把代码拆成可复用的函数，掌握参数传递、返回值、作用域与递归。
>
> **打个比方**：函数像一台豆浆机。放进黄豆（参数），按下开关（调用），倒出豆浆（返回值）。换不同的豆子，就得到不同的豆浆；机器本身不用重造。
>
> 函数的意义不是「让代码变短」，而是「让每段逻辑只负责一件事」，出问题时能快速定位。

## 9.1 定义与调用

```python
def greet(name):
    message = f"你好，{name}！"
    return message

result = greet("小明")
print(result)          # 你好，小明！
```

- `def` 定义函数，函数名后是参数列表；
- 函数体缩进；
- `return` 返回值，没有 `return` 时返回 `None`。

```python
def show():
    print("hello")

x = show()      # 打印 hello
print(x)        # None
```

## 9.2 参数

### 位置参数与关键字参数

```python
def introduce(name, age):
    print(f"{name}，{age} 岁")

introduce("Alice", 20)          # 位置参数
introduce(age=20, name="Alice") # 关键字参数
```

### 默认参数

```python
def greet(name, greeting="你好"):
    return f"{greeting}，{name}"

print(greet("Alice"))              # 你好，Alice
print(greet("Bob", "早上好"))       # 早上好，Bob
```

**默认参数不要用可变对象**：

```python
# 错误：默认列表在多次调用间共享
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item(1))   # [1]
print(add_item(2))   # [1, 2]，不是预期的 [2]

# 正确
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

### 可变参数

```python
def total(*args):
    return sum(args)

print(total(1, 2, 3))       # 6

def show_info(**kwargs):
    for key, value in kwargs.items():
        print(key, value)

show_info(name="Alice", age=20)
```

`*args` 收集位置参数为元组，`**kwargs` 收集关键字参数为字典。

## 9.3 返回值

```python
def divide(a, b):
    if b == 0:
        return None
    return a / b

def min_max(nums):
    return min(nums), max(nums)   # 返回元组

low, high = min_max([3, 1, 4])
print(low, high)                  # 1 4
```

一个函数可以有多个 `return`，执行到第一个就结束。

## 9.4 作用域

Python 查找变量遵循 LEGB：Local → Enclosing → Global → Built-in。

```python
x = "global"

def outer():
    x = "enclosing"

    def inner():
        x = "local"
        print(x)

    inner()

outer()      # local
```

在函数内修改全局变量需要 `global`（不推荐滥用）：

```python
count = 0

def increase():
    global count
    count += 1

increase()
print(count)    # 1
```

嵌套函数修改外层变量用 `nonlocal`：

```python
def counter():
    n = 0
    def inc():
        nonlocal n
        n += 1
        return n
    return inc

c = counter()
print(c(), c())    # 1 2
```

## 9.5 函数是一等对象

函数可以赋值给变量、作为参数、作为返回值：

```python
def square(x):
    return x ** 2

f = square
print(f(4))        # 16

def apply(func, value):
    return func(value)

print(apply(square, 5))   # 25
```

`lambda` 定义简单的匿名函数：

```python
nums = [3, 1, 2]
nums.sort(key=lambda x: -x)
print(nums)        # [3, 2, 1]

add = lambda a, b: a + b
print(add(1, 2))   # 3
```

复杂逻辑仍然用 `def`，可读性更好。

## 9.6 递归

函数调用自身。必须有**终止条件**，否则会栈溢出。

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))    # 120

def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(10))         # 55
```

递归写法简洁，但可能重复计算；生产代码可加缓存或用迭代。

## 9.7 文档字符串

```python
def average(nums):
    """返回一组数字的平均值。

    nums 为空时返回 0。
    """
    if not nums:
        return 0
    return sum(nums) / len(nums)

print(average.__doc__)
```

好函数的标准：**职责单一、名字清晰、参数少、有返回值或明确的副作用**。

## 9.8 常见错误

| 错误 | 说明 |
| --- | --- |
| 可变默认参数 | 多次调用共享同一个列表 |
| 忘记 `return` | 调用结果是 `None` |
| 参数顺序错误 | 位置参数顺序要一致 |
| 递归没有终止条件 | `RecursionError` |
| 在函数内直接改全局变量 | 需要 `global`，但应尽量避免 |

## 实战案例：个人财务工具箱

**需求**：把「解析金额、计算月结余、格式化报告」拆成三个函数，再组合使用。

```python
def parse_amount(text):
    """把 '1,200 元' 解析成 1200.0。"""
    cleaned = text.replace(",", "").replace("元", "").strip()
    return float(cleaned)


def monthly_summary(income, expenses):
    """返回（总支出，结余）。"""
    total = sum(expenses)
    return total, income - total


def format_report(income, total, balance):
    return (
        f"收入：{income:.2f} 元\n"
        f"支出：{total:.2f} 元\n"
        f"结余：{balance:.2f} 元"
    )


income = parse_amount(input("本月收入："))
expenses = [
    parse_amount(input("支出 1：")),
    parse_amount(input("支出 2：")),
    parse_amount(input("支出 3：")),
]

total, balance = monthly_summary(income, expenses)
print(format_report(income, total, balance))
```

**为什么要拆函数**：`parse_amount` 只负责解析，`monthly_summary` 只负责算钱，`format_report` 只负责展示。以后要支持「元/美元」，只改第一个函数即可。

**小挑战**：给 `monthly_summary` 加一个参数 `fixed_cost=0`，把房租等固定支出也算进去。

## 9.9 本章小结

- `def` 定义函数，`return` 返回结果；
- 参数支持位置、关键字、默认值和可变参数；
- 默认参数不要用可变对象；
- 作用域遵循 LEGB，尽量少用 `global`；
- 函数是一等对象，可配合 `lambda`、`sorted` 使用；
- 递归必须有终止条件。

## 9.10 练习

1. 写函数 `is_prime(n)` 判断素数，并输出 1~50 中的所有素数。
2. 写函数 `calculate(a, b, op)` 支持加减乘除，除数为 0 时返回 `None`。
3. 写函数 `count_vowels(text)` 统计元音字母个数（aeiou，忽略大小写）。
4. 写函数 `flatten(matrix)` 把二维列表展平为一维列表。
5. 用递归实现斐波那契数列第 n 项，并比较与迭代版本的差异。
6. 写函数 `safe_divide(a, b, default=0)`，除数为 0 时返回默认值。

## 参考答案

1.

```python
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

print([n for n in range(1, 51) if is_prime(n)])
```

2.

```python
def calculate(a, b, op):
    if op == "+":
        return a + b
    if op == "-":
        return a - b
    if op == "*":
        return a * b
    if op == "/":
        return None if b == 0 else a / b
    return None
```

3.

```python
def count_vowels(text):
    return sum(1 for ch in text.lower() if ch in "aeiou")
```

4.

```python
def flatten(matrix):
    return [item for row in matrix for item in row]
```

5.

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

def fib_iter(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

递归版本指数级重复计算，`fib(35)` 会明显变慢；迭代版本是线性时间。

6.

```python
def safe_divide(a, b, default=0):
    if b == 0:
        return default
    return a / b
```
