---
title: 第 4 章 条件分支
slug: python-04-conditionals
order: 4
estimated_hours: 4
tags: [流程控制, 条件]
---

# 第 4 章 条件分支

> 本章目标：让程序根据不同的情况执行不同的代码，掌握 `if`、`elif`、`else` 与真值判断。
>
> **打个比方**：写程序像走岔路口。条件就是路牌：如果下雨，带伞；否则，戴帽子。`if/elif/else` 让程序学会「看情况办事」。
>
> 现实里的规则几乎都能翻译成条件：满 30 减 5、成绩 60 分及格、会员打八折。

## 4.1 布尔值与真值

`if` 后面跟的是一个表达式，Python 会判断它是「真」还是「假」。以下值会被当作假：

```python
0, 0.0, "", [], {}, set(), None, False
```

其余大多数值都是真，包括字符串 `"0"`、`"False"`。

```python
if "0":
    print("非空字符串为真")   # 会执行

if 0:
    print("不会执行")
```

所以判断列表是否为空，可以直接写 `if items:`，不必写 `if len(items) > 0:`。

## 4.2 if / elif / else

```python
score = int(input("请输入分数："))

if score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

要点：

- 条件从上往下判断，命中一个分支后，其余分支不再执行；
- `elif` 可以有多个，`else` 最多一个且必须放最后；
- 每个分支下的代码必须缩进 4 个空格。

## 4.3 嵌套条件

```python
age = int(input("年龄："))
has_ticket = input("有票吗（y/n）：") == "y"

if age >= 18:
    if has_ticket:
        print("可以入场")
    else:
        print("请先买票")
else:
    print("未成年人需监护人陪同")
```

嵌套过深会降低可读性，可以合并条件：

```python
if age >= 18 and has_ticket:
    print("可以入场")
```

## 4.4 三元表达式

用一行完成简单的二选一：

```python
age = 20
label = "成年" if age >= 18 else "未成年"
print(label)      # 成年
```

格式：`值1 if 条件 else 值2`。条件成立取值1，否则取值2。

## 4.5 match-case（Python 3.10+）

当需要根据一个值匹配多个固定选项时，`match` 比一长串 `elif` 更清晰：

```python
command = input("请输入命令：")

match command:
    case "add":
        print("添加记录")
    case "list":
        print("列出记录")
    case "quit":
        print("退出")
    case _:
        print("未知命令")
```

`case _` 相当于 `else`，匹配所有剩余情况。初学阶段了解即可，多数场景 `if/elif` 足够。

## 4.6 条件组合

```python
x = 75

if 60 <= x < 80:          # 链式比较
    print("中等")

if x == 100 or x == 0:    # 或
    print("边界值")

if not (x < 60):          # 非
    print("及格")
```

## 4.7 常见错误

| 错误 | 说明 |
| --- | --- |
| `if x = 1:` | 赋值写成比较，应使用 `==` |
| 缩进不一致 | `IndentationError`，统一 4 空格 |
| 条件顺序错误 | `if score >= 60` 放在 `>= 90` 前面，导致永远命中 |
| 忘记冒号 | `if x > 0` 后必须有 `:` |
| 用 `if x == True` | 直接写 `if x:` 更简洁 |

条件顺序错误示例：

```python
# 错误：90 分也会先命中 >= 60
if score >= 60:
    print("及格")
elif score >= 90:
    print("优秀")
```

应把更严格的条件放前面。

## 实战案例：快递运费计算器

**规则**：首重 1kg 10 元，超过 1kg 的部分每 kg 加 5 元；新疆、西藏加收 8 元；会员打 8 折。

```python
weight = int(input("包裹重量（kg）："))
region = input("收货地区（普通/新疆/西藏）：")
is_vip = input("是否会员（y/n）：") == "y"

fee = 10
if weight > 1:
    fee += (weight - 1) * 5

if region in ("新疆", "西藏"):
    fee += 8

if is_vip:
    fee *= 0.8

print(f"运费：{fee:.2f} 元")
```

**运行示例**：重量 3kg、新疆、会员 → 10 + 2×5 + 8 = 28，再打 8 折 = 22.40 元。

**为什么用 `in`**：`region in ("新疆", "西藏")` 比写两个 `or` 更短，也不容易漏掉括号。

**练一练**：再加一条规则——重量超过 10kg 拒收，用 `if` 提前提示，并让后续计算不再执行（可以配合 `else`）。

## 4.8 本章小结

- 空值、空容器、`0`、`None` 为假；
- `if/elif/else` 从上到下匹配，命中即停止；
- 嵌套可以合并条件来简化；
- 简单二选一用三元表达式；
- 多固定选项可用 `match-case`。

## 4.9 练习

1. 输入分数，输出等级：90 及以上优秀，80~89 良好，60~79 及格，其余不及格。
2. 输入年份，判断是否为闰年。规则：能被 4 整除且不能被 100 整除，或能被 400 整除。
3. 输入身高和体重，计算 BMI 并输出分类：偏瘦（<18.5）、正常（18.5~23.9）、超重（24~27.9）、肥胖（≥28）。
4. 输入三个整数，输出最大值（不使用 `max()`）。
5. 实现一个简单菜单：输入 1 输出「开始 game」，输入 2 输出「加载存档」，输入 0 输出「退出」，其他提示「无效输入」。

## 参考答案

1.

```python
score = int(input("分数："))
if score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

2.

```python
year = int(input("年份："))
if (year % 4 == 0 and year % 100 != 0) or year % 400 == 0:
    print("闰年")
else:
    print("平年")
```

3.

```python
height = float(input("身高（米）："))
weight = float(input("体重（千克）："))
bmi = weight / height ** 2
if bmi < 18.5:
    category = "偏瘦"
elif bmi < 24:
    category = "正常"
elif bmi < 28:
    category = "超重"
else:
    category = "肥胖"
print(f"BMI = {bmi:.2f}，{category}")
```

4.

```python
a = int(input("a："))
b = int(input("b："))
c = int(input("c："))
if a >= b and a >= c:
    print(a)
elif b >= a and b >= c:
    print(b)
else:
    print(c)
```

5.

```python
choice = input("1 开始 2 读档 0 退出：")
match choice:
    case "1":
        print("开始 game")
    case "2":
        print("加载存档")
    case "0":
        print("退出")
    case _:
        print("无效输入")
```
