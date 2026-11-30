---
title: 第 8 章 字符串处理
slug: python-08-strings
order: 8
estimated_hours: 5
tags: [字符串, 文本处理, 编码]
---

# 第 8 章 字符串处理

> 本章目标：熟练处理文本，掌握常用字符串方法、格式化、编码与正则表达式入门。
>
> **打个比方**：字符串像一串珠子，单颗不能改，但可以剪一段、接一段、换一种串法。文本处理日常做的就是：清洗、切分、拼接、查找。
>
> 用户输入、日志、网页内容、CSV 文件，本质上都是字符串，所以这一章非常实用。

## 8.1 创建字符串

```python
s1 = "hello"
s2 = 'hello'
s3 = "it's ok"            # 单双引号灵活使用
s4 = "第一行\n第二行"      # 转义换行
s5 = r"C:\Users\name"     # 原始字符串，反斜杠不转义
s6 = """多行
字符串"""
```

常用转义：`\n` 换行、`\t` 制表符、`\\` 反斜杠、`\"` 引号。

## 8.2 索引与切片

字符串和列表一样支持索引与切片，但**不可变**：

```python
s = "Python"
print(s[0])       # P
print(s[-1])      # n
print(s[0:3])     # Pyt
print(s[::-1])    # nohtyP

# s[0] = "p"      # TypeError
```

所有「修改」字符串的方法都会返回新字符串。

## 8.3 常用方法

| 方法 | 作用 | 示例 |
| --- | --- | --- |
| `strip()` | 去掉两端空白 | `"  hi  ".strip()` → `"hi"` |
| `split(sep)` | 按分隔符切分 | `"a,b".split(",")` → `['a', 'b']` |
| `join(iter)` | 用字符串连接 | `"-".join(["a", "b"])` → `"a-b"` |
| `replace(old, new)` | 替换 | `"abc".replace("a", "x")` |
| `find(sub)` | 查找位置，找不到返回 -1 | `"abc".find("b")` → 1 |
| `startswith(prefix)` | 是否以某前缀开头 | `"http://x".startswith("http")` |
| `endswith(suffix)` | 是否以某后缀结尾 | `"a.py".endswith(".py")` |
| `upper()` / `lower()` | 转大写 / 小写 | `"Ab".lower()` → `"ab"` |
| `title()` | 单词首字母大写 | `"hello world".title()` |
| `count(sub)` | 子串出现次数 | `"aaa".count("a")` → 3 |
| `isdigit()` | 是否全为数字 | `"123".isdigit()` → True |

`split` 与 `join` 是最常用的组合：

```python
line = "  Alice, 20, 杭州  "
parts = [p.strip() for p in line.split(",")]
print(parts)             # ['Alice', '20', '杭州']
print(" | ".join(parts)) # Alice | 20 | 杭州
```

## 8.4 格式化输出

f-string 支持对齐、补零、精度：

```python
name = "Alice"
score = 92.567

print(f"{name} 的分数是 {score:.1f}")   # 保留 1 位小数
print(f"{name:>10}")                   # 右对齐，宽度 10
print(f"{name:<10}|")                  # 左对齐
print(f"{name:^10}|")                  # 居中
print(f"{42:05d}")                     # 00042
print(f"{0.25:.0%}")                   # 25%
```

## 8.5 编码与解码

计算机存储的是字节，文本需要编码成字节：

```python
text = "你好"
data = text.encode("utf-8")     # b'\xe4\xbd\xa0\xe5\xa5\xbd'
print(data)
print(data.decode("utf-8"))     # 你好
```

读写文件时统一使用 `encoding="utf-8"`（第 10 章）。

## 8.6 正则表达式入门

正则用于匹配文本模式。先导入 `re`：

```python
import re

text = "我的电话是 13812345678，邮箱是 alice@example.com"

phone = re.search(r"1[3-9]\d{9}", text)
print(phone.group())        # 13812345678

email = re.search(r"[\w.]+@[\w.]+\.\w+", text)
print(email.group())        # alice@example.com
```

常用符号：

| 符号 | 含义 |
| --- | --- |
| `.` | 任意字符（除换行） |
| `\d` | 数字 |
| `\w` | 字母、数字、下划线 |
| `\s` | 空白 |
| `*` `+` `?` | 0 次以上 / 1 次以上 / 0 或 1 次 |
| `{n}` `{n,m}` | 重复次数范围 |
| `^` `$` | 行首 / 行尾 |
| `[...]` | 字符集合 |

常用函数：

```python
re.findall(r"\d+", "a1 b22 c333")   # ['1', '22', '333']
re.sub(r"\s+", " ", "a   b")        # 'a b'
re.fullmatch(r"\d{11}", "13812345678")  # 完整匹配
```

正则功能强大但可读性差，能用字符串方法解决时优先用字符串方法。

## 8.7 常见错误

| 错误 | 说明 |
| --- | --- |
| 中文引号 | `“abc”` 不是字符串，报 `SyntaxError` |
| 忘记 `strip` | 输入含空格导致比较失败 |
| `split()` 与 `split(" ")` 混淆 | 前者按任意空白切分，后者按单个空格 |
| 用 `+` 拼接大量字符串 | 性能差，改用 `join` |
| 文件编码不指定 | Windows 下可能乱码 |

## 实战案例：服务器日志清洗

**需求**：给定几行日志，统计各日志级别数量，并提取所有 ERROR 行。

```python
raw = """
2026-11-30 10:00:01 INFO  user login
2026-11-30 10:01:12 WARN  disk 80%
2026-11-30 10:02:45 ERROR database timeout
2026-11-30 10:03:10 INFO  order created
2026-11-30 10:04:59 ERROR payment failed
"""

counts = {}
errors = []

for line in raw.strip().splitlines():
    parts = line.split()
    level = parts[2]
    counts[level] = counts.get(level, 0) + 1
    if level == "ERROR":
        errors.append(line)

print("各级别数量：")
for level, count in counts.items():
    print(f"{level:<6}{count}")

print("\n错误日志：")
for line in errors:
    print(line)
```

**用到的字符串技能**：`strip()` 去掉首尾空行，`splitlines()` 按行切，`split()` 按空白切，f-string 的 `:<6` 左对齐。

**小挑战**：把日志里的时间提取出来（提示：`parts[0] + " " + parts[1]`；学完正则后也可以用 `re`）。

## 8.8 本章小结

- 字符串不可变，所有修改都返回新字符串；
- `strip`、`split`、`join`、`replace` 是最常用的文本处理方法；
- f-string 支持精度、对齐、百分比等格式；
- 文本与字节通过 `encode` / `decode` 转换，统一用 UTF-8；
- 正则适合模式匹配，简单场景优先用字符串方法。

## 8.9 练习

1. 输入一句话，统计其中单词个数、字符数（不含空格）。
2. 判断一个字符串是否为回文（忽略大小写和空格）。
3. 输入邮箱，用正则判断格式是否合法。
4. 把 `"2026-11-30"` 转换为 `"2026年11月30日"`。
5. 输入一段文本，把连续多个空格压缩成一个空格。
6. 统计一段文本中每个单词出现的次数，输出前 3 名。

## 参考答案

1.

```python
s = input("一句话：")
print("单词数", len(s.split()))
print("字符数", len(s.replace(" ", "")))
```

2.

```python
s = input("字符串：").lower().replace(" ", "")
print("回文" if s == s[::-1] else "不是回文")
```

3.

```python
import re
email = input("邮箱：")
pattern = r"[\w.+-]+@[\w-]+\.[\w.]+"
print(bool(re.fullmatch(pattern, email)))
```

4.

```python
date = "2026-11-30"
y, m, d = date.split("-")
print(f"{y}年{m}月{d}日")
```

5.

```python
import re
text = input("文本：")
print(re.sub(r"\s+", " ", text).strip())
```

6.

```python
text = input("文本：").lower()
counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1
top3 = sorted(counts.items(), key=lambda item: item[1], reverse=True)[:3]
print(top3)
```
