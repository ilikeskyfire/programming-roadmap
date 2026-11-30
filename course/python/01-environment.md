---
title: 第 1 章 环境搭建与第一个程序
slug: python-01-environment
order: 1
estimated_hours: 3
tags: [环境, 入门]
---

# 第 1 章 环境搭建与第一个程序

> 本章目标：在自己的电脑上装好 Python，理解代码是怎么被执行的，写出并运行第一个程序。

## 1.1 Python 是什么

Python 是一门**解释型、动态类型**的编程语言。你写的 `.py` 文件由 Python 解释器逐行读取并执行，不需要提前编译成机器码。

它的特点：

- 语法接近自然语言，适合作为第一门语言；
- 自带大量标准库，第三方库生态丰富；
- 用途广：自动化脚本、Web 后端、数据分析、人工智能、爬虫等。

## 1.2 安装 Python

1. 打开官网 https://www.python.org/downloads/ ，下载最新稳定版。
2. **Windows**：安装时务必勾选 `Add python.exe to PATH`，否则终端找不到 `python`。
3. **macOS**：可用官网安装包，或 `brew install python`。
4. **Linux**：多数发行版自带 `python3`，没有则 `sudo apt install python3`。

安装完成后打开终端（Windows 用 PowerShell），验证：

```bash
python --version
# 或
python3 --version
```

能输出版本号（如 `Python 3.12.4`）即安装成功。

> 注意：有些系统里 `python` 指向 Python 2 或不存在，此时统一使用 `python3`。后文命令以 `python3` 为例。

## 1.3 选择编辑器

- **VS Code**（推荐）：安装 Python 扩展后，有语法高亮、补全、运行和调试功能。
- **PyCharm Community**：开箱即用的 Python IDE，适合喜欢完整功能的人。
- **记事本也能写**，但没有补全和报错提示，不建议长期使用。

## 1.4 三种运行方式

### 方式一：交互式解释器（REPL）

在终端输入 `python3`，会看到 `>>>` 提示符，可以逐行输入代码并立即看到结果：

```text
>>> 1 + 2
3
>>> print("hello")
hello
>>> exit()
```

适合做小实验、验证语法，不适合写完整程序。

### 方式二：脚本文件

新建文件 `hello.py`，写入：

```python
print("Hello, Python!")
```

在终端进入文件所在目录，运行：

```bash
python3 hello.py
```

### 方式三：编辑器运行

VS Code 中打开 `.py` 文件，点击右上角运行按钮，或在集成终端执行命令。本质上仍是方式二。

## 1.5 第一个程序

```python
# hello.py
# 这是注释，解释器会忽略以 # 开头的内容

print("Hello, Python!")          # 输出一行文字
name = input("你叫什么名字？")     # 读取用户输入，结果是字符串
print(f"你好，{name}！")          # f-string：把变量嵌入字符串
```

运行后终端会等待输入，输入名字并回车，得到问候语。

三个要点：

- `print()` 负责输出，`input()` 负责输入；
- `input()` 得到的永远是**字符串**，后面章节会讲如何转成数字；
- Python 用**缩进**表示代码块，通常 4 个空格，不能随意混用 Tab 和空格。

## 1.6 读懂报错信息

报错不可怕，它是 Python 在告诉你哪里出了问题。读报错从**最后一行**开始：

| 报错 | 含义 | 常见原因 |
| --- | --- | --- |
| `SyntaxError` | 语法错误 | 少括号、少引号、中文标点 |
| `IndentationError` | 缩进错误 | 缩进不一致、该缩进没缩进 |
| `NameError` | 名字未定义 | 变量名拼错、使用前未赋值 |
| `ModuleNotFoundError` | 找不到模块 | 模块名拼错或未安装 |
| `FileNotFoundError` | 找不到文件 | 路径写错、文件不在当前目录 |

示例：

```text
>>> print("hello"
  File "<stdin>", line 1
    print("hello"
         ^
SyntaxError: '(' was never closed
```

最后一行明确说：括号没有闭合。

## 1.7 常见问题

- **`python` 不是内部或外部命令**：安装时没勾选 PATH，重新安装并勾选，或改用 `python3`。
- **中文显示乱码**：确认文件以 UTF-8 保存；Windows 终端可执行 `chcp 65001`。
- **代码没反应**：程序在等待 `input()`，在终端输入内容并回车。
- **改了代码结果没变**：确认保存了文件，并运行的是同一个文件。

## 1.8 本章小结

- Python 由解释器执行，源码保存为 `.py` 文件；
- 三种运行方式：REPL、脚本、编辑器；
- `print()` 输出，`input()` 输入且返回字符串；
- 缩进是语法的一部分；
- 报错从最后一行读起。

## 1.9 练习

1. 安装 Python，并在终端输出版本号。
2. 新建 `profile.py`，用 `print()` 输出你的姓名、城市和一句自我介绍。
3. 在 REPL 中计算 `(1 + 2) * 3` 和 `2 ** 10`，观察结果。
4. 运行下面这段代码，解释报错原因并修复：

```python
print("Hello)
```

5. 用 `input()` 读取你的年龄，再原样输出「你今年 X 岁」。观察输出类型。

## 参考答案

1. 终端执行 `python3 --version`。

2.

```python
print("姓名：小明")
print("城市：杭州")
print("自我介绍：正在学习 Python。")
```

3. 结果分别为 `9` 和 `1024`。

4. 字符串引号没有闭合，应为 `print("Hello")`。报错类型是 `SyntaxError`。

5.

```python
age = input("请输入年龄：")
print(f"你今年 {age} 岁")
```

`age` 是字符串，若要参与计算需用 `int(age)` 转换。
