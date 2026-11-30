---
title: 第 3 章 运算符与表达式
slug: python-03-operators
order: 3
estimated_hours: 4
tags: [基础语法, 运算符]
---

# 第 3 章 运算符与表达式

> 本章目标：掌握算术、比较、逻辑与赋值运算，理解优先级和浮点数精度问题。

## 3.1 算术运算符

| 运算符 | 含义 | 示例 | 结果 |
| --- | --- | --- | --- |
| `+` | 加 | `7 + 2` | `9` |
| `-` | 减 | `7 - 2` | `5` |
| `*` | 乘 | `7 * 2` | `14` |
| `/` | 真除法 | `7 / 2` | `3.5` |
| `//` | 整除（向下取整） | `7 // 2` | `3` |
| `%` | 取余 | `7 % 2` | `1` |
| `**` | 幂 | `2 ** 10` | `1024` |

注意 `/` 的结果总是 `float`；`//` 对负数是**向下取整**：

```python
print(7 / 2)      # 3.5
print(-7 // 2)    # -4
print(-7 % 2)     # 1
```

## 3.2 比较运算符

| 运算符 | 含义 |
| --- | --- |
| `==` | 等于 |
| `!=` | 不等于 |
| `>` `<` `>=` `<=` | 大小比较 |

比较的结果是 `bool`：

```python
print(3 > 2)          # True
print("abc" == "abc") # True
a = 1
b = 1.0
print(a == b)         # True，值相等
print(a is b)         # False，类型不同
```

Python 支持链式比较：

```python
x = 5
print(1 < x < 10)     # True，等价于 1 < x and x < 10
```

## 3.3 逻辑运算符

| 运算符 | 含义 | 短路规则 |
| --- | --- | --- |
| `and` | 与 | 左边为假，直接返回左边 |
| `or` | 或 | 左边为真，直接返回左边 |
| `not` | 非 | 取反 |

```python
print(True and False)   # False
print(True or False)    # True
print(not True)         # False

# 短路：右边不会执行
print(False and (1 / 0))  # False，不会除零报错
print(True or (1 / 0))    # True
```

`and` / `or` 返回的不一定是 `bool`，而是参与运算的操作数：

```python
print(0 or "default")    # default
print("abc" and 123)     # 123
```

## 3.4 赋值运算符

```python
x = 10
x += 5     # 等价于 x = x + 5，结果 15
x -= 3     # 12
x *= 2     # 24
x //= 5    # 4
x **= 2    # 16
x %= 5     # 1
```

链式赋值与多重赋值：

```python
a = b = 0
x, y = 1, 2
```

## 3.5 成员与身份运算符

```python
print("a" in "cat")        # True
print(3 in [1, 2, 3])      # True
print("age" in {"age": 18})# True，判断键

a = [1, 2]
b = a
c = [1, 2]
print(a is b)              # True，同一对象
print(a == c)              # True，值相等
print(a is c)              # False，不同对象
```

经验法则：**比较值用 `==`，判断是否为 `None` 用 `is None`**。

## 3.6 位运算符（了解）

| 运算符 | 含义 | 示例 |
| --- | --- | --- |
| `&` | 按位与 | `5 & 3` → `1` |
| `|` | 按位或 | `5 | 3` → `7` |
| `^` | 按位异或 | `5 ^ 3` → `6` |
| `~` | 按位取反 | `~5` → `-6` |
| `<<` `>>` | 左移/右移 | `1 << 3` → `8` |

初学阶段了解即可，底层编程和算法中会用到。

## 3.7 优先级

从高到低（常见部分）：

1. `**`
2. `*` `/` `//` `%`
3. `+` `-`
4. 比较运算符
5. `not`
6. `and`
7. `or`

不确定时**加括号**，可读性永远优先：

```python
result = (a + b) * c
```

## 3.8 浮点数精度

```python
print(0.1 + 0.2)          # 0.30000000000000004
print(0.1 + 0.2 == 0.3)   # False
```

这不是 Python 的 bug，而是二进制浮点数的固有精度问题。处理金额等精确计算时：

```python
from decimal import Decimal

print(Decimal("0.1") + Decimal("0.2"))  # 0.3
```

或者比较时允许误差：

```python
abs((0.1 + 0.2) - 0.3) < 1e-9   # True
```

## 3.9 常见错误

| 错误 | 说明 |
| --- | --- |
| `=` 与 `==` 混用 | `=` 是赋值，`==` 是比较 |
| `1 / 0` | `ZeroDivisionError`，除法前要判断 |
| `"1" + 1` | `TypeError`，字符串和数字不能直接相加 |
| 忘记括号导致优先级错误 | 用括号明确表达意图 |
| 用 `==` 比较浮点数 | 改用误差范围或 `Decimal` |

## 3.10 本章小结

- 算术运算注意 `/`、`//`、`%` 的区别；
- 比较返回 `bool`，支持链式比较；
- `and` / `or` 有短路特性；
- 赋值运算符可简化累加类操作；
- 比较值用 `==`，比较身份用 `is`；
- 浮点数存在精度误差，金额计算用 `Decimal`。

## 3.11 练习

1. 输入一个三位整数，输出它的百位、十位、个位以及各位数字之和。
2. 输入圆的半径，输出面积和周长，保留两位小数（π 取 3.14159）。
3. 输入一个整数，输出它是否为偶数（输出 `True` / `False`）。
4. 已知总价和人数，计算每人应付金额，保留两位小数，并输出总价是否超过 100 元。
5. 运行 `print(0.1 + 0.2 == 0.3)`，解释结果，并用 `Decimal` 得到正确比较。

## 参考答案

1.

```python
n = int(input("三位整数："))
hundreds = n // 100
tens = n % 100 // 10
ones = n % 10
print(f"百位 {hundreds}，十位 {tens}，个位 {ones}，和 {hundreds + tens + ones}")
```

2.

```python
r = float(input("半径："))
pi = 3.14159
print(f"面积：{pi * r ** 2:.2f}")
print(f"周长：{2 * pi * r:.2f}")
```

3.

```python
n = int(input("整数："))
print(n % 2 == 0)
```

4.

```python
total = float(input("总价："))
people = int(input("人数："))
print(f"每人应付：{total / people:.2f}")
print(total > 100)
```

5. 输出 `False`，因为二进制无法精确表示 0.1 和 0.2，相加结果是 `0.30000000000000004`。

```python
from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))  # True
```
