---
title: 第 2 章 变量、类型与输入输出
slug: python-02-variables-and-types
order: 2
estimated_hours: 4
tags: [基础语法, 数据类型]
---

# 第 2 章 变量、类型与输入输出

> 本章目标：理解变量和常见数据类型，学会类型转换，能写出与用户交互的小程序。
>
> **打个比方**：变量就像贴了标签的收纳盒，标签是变量名，盒子里装的是数据。数据也分种类：整数是弹珠，小数是带刻度的量杯，字符串是一串珠子，布尔值只有「是」和「否」两个开关。
>
> 这一章的重点不是背概念，而是学会「把用户输入的字，变成能计算的数」。

## 2.1 变量与赋值

变量是给数据起的名字。用 `=` 赋值：

```python
name = "Alice"
age = 20
score = 92.5
is_student = True
```

Python 是**动态类型**语言：变量本身没有类型，它指向的值有类型，同一个变量可以先后指向不同类型：

```python
x = 1
x = "one"   # 合法，但不建议在同一段逻辑里这样做
```

### 命名规则

- 只能包含字母、数字、下划线，不能以数字开头；
- 区分大小写，`age` 和 `Age` 是两个变量；
- 不能使用关键字，如 `if`、`for`、`class`；
- 约定使用小写 + 下划线（snake_case），如 `user_name`、`total_price`。

```python
user_name = "小明"      # 推荐
userName = "小明"       # 不推荐，不符合 Python 风格
2name = "x"             # 报错：不能以数字开头
```

## 2.2 基本数据类型

| 类型 | 说明 | 示例 |
| --- | --- | --- |
| `int` | 整数，任意精度 | `42`、`-7`、`10**30` |
| `float` | 浮点数（小数） | `3.14`、`-0.5`、`1e6` |
| `str` | 字符串 | `"hello"`、`'你好'` |
| `bool` | 布尔值 | `True`、`False` |
| `NoneType` | 空值 | `None` |

用 `type()` 查看类型：

```python
print(type(42))       # <class 'int'>
print(type(3.14))     # <class 'float'>
print(type("hi"))     # <class 'str'>
print(type(True))     # <class 'bool'>
print(type(None))     # <class 'NoneType'>
```

## 2.3 类型转换

常用的转换函数：

```python
int("123")      # 123
int(3.9)        # 3，截断小数部分
float("3.14")   # 3.14
str(100)        # "100"
bool(0)         # False
bool("")        # False
bool("0")       # True，非空字符串都是 True
```

注意：

```python
int("3.14")     # 报错，不能直接转带小数点的字符串
int(float("3.14"))  # 正确：先转 float 再转 int
```

## 2.4 输入：input()

`input()` 读取一行输入，**返回值永远是字符串**：

```python
age = input("请输入年龄：")
print(type(age))          # <class 'str'>
age_num = int(age)        # 转成整数
print(age_num + 1)
```

常见错误：直接用 `input()` 的结果做数学运算。

```python
a = input("第一个数：")
b = input("第二个数：")
print(a + b)      # 输入 1 和 2，输出 12（字符串拼接）
print(int(a) + int(b))  # 输出 3
```

## 2.5 输出：print 与 f-string

```python
name = "小明"
score = 92.5

print("姓名：", name, "分数：", score)   # 逗号分隔，自动加空格
print(f"姓名：{name}，分数：{score}")     # f-string，推荐
print(f"分数保留一位小数：{score:.1f}")
```

`print` 的两个常用参数：

```python
print("a", "b", "c", sep="-")    # a-b-c
print("hello", end="")           # 不换行
print("world")                   # helloworld
```

## 2.6 变量交换与多重赋值

```python
a, b = 1, 2
a, b = b, a          # 交换，无需临时变量
print(a, b)          # 2 1

x = y = z = 0        # 链式赋值
```

## 2.7 可变与不可变（初步）

- `int`、`float`、`str`、`bool`、`tuple` 是**不可变**的：修改会创建新对象；
- `list`、`dict`、`set` 是**可变**的：可以原地修改。

```python
s = "abc"
s2 = s.upper()      # 返回新字符串，s 本身不变
print(s, s2)        # abc ABC
```

这一点在第 6、7 章会反复用到。

## 2.8 常见错误

| 错误写法 | 现象 | 正确做法 |
| --- | --- | --- |
| `a = input(); a + 1` | `TypeError` | `a = int(input())` |
| 用中文引号 `“hello”` | `SyntaxError` | 改用英文引号 |
| `1 = x` | `SyntaxError` | 变量在左，值在右 |
| `print(age)` 但没赋值 | `NameError` | 先赋值再使用 |
| `int("abc")` | `ValueError` | 先校验输入内容 |

## 实战案例：旅行预算计算器

**需求**：输入旅行天数、每晚住宿费、每天餐饮费、往返交通费，按两人出行计算总预算和人均费用。

**先想清楚单位**：天数和人数是整数，钱可能是小数，所以分别用 `int()` 和 `float()` 转换。

```python
days = int(input("旅行天数："))
hotel = float(input("每晚住宿费："))
food = float(input("每天餐饮费："))
transport = float(input("往返交通费："))
people = 2

total = hotel * days + food * days + transport
per_person = total / people

print(f"住宿合计：{hotel * days:.2f} 元")
print(f"餐饮合计：{food * days:.2f} 元")
print(f"交通合计：{transport:.2f} 元")
print(f"总预算：{total:.2f} 元")
print(f"两人人均：{per_person:.2f} 元")
```

**常见翻车现场**：如果写成 `days = input(...)`，`days` 就是字符串，`hotel * days` 要么把字符串重复若干次，要么直接报错。记住：**只要参与计算，先转数字**。

**再进一步**：把人数也改成输入，并判断预算是否超过 5000 元（下一章学完条件就能做）。

## 2.9 本章小结

- 变量是值的名字，命名用 snake_case；
- 五种基础类型：`int`、`float`、`str`、`bool`、`None`；
- `input()` 返回字符串，参与计算前要转换；
- `print` 支持 `sep`、`end`，f-string 是最常用的格式化方式；
- 区分可变与不可变对象。

## 2.10 练习

1. 输入摄氏温度，输出华氏温度。公式：`F = C * 9 / 5 + 32`。
2. 输入总秒数（如 `3725`），输出「1 小时 2 分 5 秒」。
3. 输入身高（米）和体重（千克），输出 BMI，保留两位小数。公式：`BMI = 体重 / 身高²`。
4. 输入两个整数，输出它们的和、差、积、商（商保留两位小数）。
5. 输入姓名和年龄，输出「我叫 X，今年 Y 岁，明年 Z 岁」。

## 参考答案

1.

```python
c = float(input("摄氏温度："))
f = c * 9 / 5 + 32
print(f"{c}°C = {f:.1f}°F")
```

2.

```python
total = int(input("总秒数："))
hours = total // 3600
minutes = total % 3600 // 60
seconds = total % 60
print(f"{hours} 小时 {minutes} 分 {seconds} 秒")
```

3.

```python
height = float(input("身高（米）："))
weight = float(input("体重（千克）："))
bmi = weight / height ** 2
print(f"BMI = {bmi:.2f}")
```

4.

```python
a = int(input("第一个整数："))
b = int(input("第二个整数："))
print(f"和：{a + b}")
print(f"差：{a - b}")
print(f"积：{a * b}")
print(f"商：{a / b:.2f}")
```

5.

```python
name = input("姓名：")
age = int(input("年龄："))
print(f"我叫 {name}，今年 {age} 岁，明年 {age + 1} 岁")
```
