---
title: 第 10 章 文件与异常
slug: python-10-files-and-exceptions
order: 10
estimated_hours: 6
tags: [文件, 异常, JSON, CSV]
---

# 第 10 章 文件与异常

> 本章目标：读写文件、处理路径与结构化数据，用异常机制让程序在出错时保持可控。
>
> **打个比方**：文件像一本笔记本，程序关掉之后数据还在；异常处理像安全气囊，出错时不一定能避免事故，但能让程序不至於直接「车毁人亡」。
>
> 只会打印结果的程序是玩具，能把数据存下来、出错还能继续跑的程序才是工具。

## 10.1 打开与关闭文件

```python
f = open("data.txt", "r", encoding="utf-8")
content = f.read()
f.close()
```

必须记得关闭文件，否则可能丢失数据或占用句柄。更推荐 `with`，离开代码块时自动关闭：

```python
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

常用模式：

| 模式 | 含义 | 文件不存在时 |
| --- | --- | --- |
| `"r"` | 只读 | 报错 |
| `"w"` | 写入，清空原内容 | 创建 |
| `"a"` | 追加 | 创建 |
| `"x"` | 独占创建 | 报错 |
| `"b"` | 二进制模式，如 `"rb"` | — |

## 10.2 读取方式

```python
with open("data.txt", encoding="utf-8") as f:
    text = f.read()             # 全部读成一个字符串

with open("data.txt", encoding="utf-8") as f:
    lines = f.readlines()       # 读成列表，每行含换行符

with open("data.txt", encoding="utf-8") as f:
    for line in f:              # 逐行读取，适合大文件
        print(line.strip())
```

## 10.3 写入

```python
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")

with open("output.txt", "a", encoding="utf-8") as f:
    f.write("追加一行\n")

with open("output.txt", "w", encoding="utf-8") as f:
    f.writelines(["a\n", "b\n"])
```

`write` 不会自动换行，需要自己加 `\n`。

## 10.4 路径处理：pathlib

```python
from pathlib import Path

p = Path("data") / "notes.txt"
p.parent.mkdir(parents=True, exist_ok=True)

p.write_text("你好", encoding="utf-8")
print(p.read_text(encoding="utf-8"))
print(p.exists())
print(p.suffix)        # .txt
print(p.stem)          # notes
print(p.name)          # notes.txt
```

`pathlib` 比字符串拼接路径更安全，跨平台。

## 10.5 CSV 文件

```python
import csv

# 写
with open("scores.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "score"])
    writer.writerow(["Alice", 90])
    writer.writerow(["Bob", 85])

# 读
with open("scores.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["score"])
```

## 10.6 JSON 文件

JSON 适合保存配置和结构化数据：

```python
import json
from pathlib import Path

config = {"name": "demo", "version": 1, "tags": ["python", "cli"]}

Path("config.json").write_text(
    json.dumps(config, ensure_ascii=False, indent=2),
    encoding="utf-8",
)

loaded = json.loads(Path("config.json").read_text(encoding="utf-8"))
print(loaded["name"])

# 也可以直接用文件对象
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(config, f, ensure_ascii=False, indent=2)

with open("config.json", encoding="utf-8") as f:
    data = json.load(f)
```

## 10.7 异常处理

```python
try:
    n = int(input("整数："))
    result = 10 / n
except ValueError:
    print("输入的不是整数")
except ZeroDivisionError:
    print("不能除以 0")
else:
    print("结果是", result)
finally:
    print("无论成功失败都会执行")
```

- `try`：可能出错的代码；
- `except`：捕获指定异常；
- `else`：没有异常时执行；
- `finally`：无论如何都执行，常用于清理资源。

捕获多个异常：

```python
try:
    value = int("abc")
except (ValueError, TypeError) as e:
    print("出错了：", e)
```

不要捕获后什么都不做：

```python
# 不推荐：吞掉错误，难以排查
try:
    do_something()
except Exception:
    pass
```

## 10.8 抛出异常与自定义异常

```python
def set_age(age):
    if age < 0 or age > 150:
        raise ValueError(f"年龄不合法：{age}")
    return age


class BalanceError(Exception):
    """余额不足。"""


def withdraw(balance, amount):
    if amount > balance:
        raise BalanceError("余额不足")
    return balance - amount
```

自定义异常让调用方能精确捕获业务错误。

## 10.9 常见错误

| 错误 | 说明 |
| --- | --- |
| 路径写相对路径但工作目录不对 | 用 `Path(__file__).parent` 定位 |
| 忘记 `encoding="utf-8"` | 跨平台乱码 |
| 用 `"w"` 打开以为能追加 | `"w"` 会清空，追加用 `"a"` |
| `except Exception: pass` | 隐藏问题，至少记录日志 |
| 文件不存在直接 `open` | 会报 `FileNotFoundError`，先判断或捕获 |
| JSON 里有 `datetime` 等对象 | 默认不可序列化，需先转换 |

## 实战案例：CSV 通讯录导入导出

**需求**：把联系人保存到 CSV，程序重启后还能读回来；遇到缺失字段的坏数据要跳过，而不是整个崩溃。

```python
import csv
from pathlib import Path

FILE = Path("contacts.csv")


def load_contacts(path=FILE):
    if not path.exists():
        return []
    contacts = []
    with path.open(newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            try:
                contacts.append({
                    "name": row["name"].strip(),
                    "phone": row["phone"].strip(),
                })
            except (KeyError, AttributeError):
                print("跳过一行格式错误的数据")
    return contacts


def save_contacts(contacts, path=FILE):
    with path.open("w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["name", "phone"])
        writer.writeheader()
        writer.writerows(contacts)


contacts = load_contacts()
contacts.append({"name": "小明", "phone": "13800000000"})
save_contacts(contacts)
print(f"共保存 {len(contacts)} 条联系人")
```

**几个容易忽略的细节**：

- `newline=""` 是 CSV 模块的推荐写法，避免 Windows 下多出空行；
- `encoding="utf-8"` 防止中文乱码；
- 文件不存在时返回空列表，而不是直接报错；
- 单行格式错误只跳过这一行，不影响其他数据。

**小挑战**：增加「按姓名查找」功能，并把结果打印成对齐的表格。

## 10.10 本章小结

- 用 `with open(...)` 自动管理文件；
- 文本文件统一指定 UTF-8；
- `pathlib` 处理路径更可靠；
- CSV 用 `csv` 模块，JSON 用 `json` 模块；
- 用 `try/except/else/finally` 处理异常；
- 业务错误可自定义异常。

## 10.11 练习

1. 创建 `diary.txt`，写入三行文字，再读出来逐行打印。
2. 统计一个文本文件的行数、单词数和字符数。
3. 把 `[{"name": "Alice", "score": 90}, {"name": "Bob", "score": 85}]` 保存为 JSON，再读回并计算平均分。
4. 读取 CSV 成绩表，输出每人的成绩和总分。
5. 写一个 `safe_int(text, default=0)`，输入非法时返回默认值。
6. 写一个函数，把大文件按每 100 行拆分成多个小文件。

## 参考答案

1.

```python
with open("diary.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n第二行\n第三行\n")

with open("diary.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

2.

```python
with open("diary.txt", encoding="utf-8") as f:
    text = f.read()
print("行数", len(text.splitlines()))
print("单词数", len(text.split()))
print("字符数", len(text))
```

3.

```python
import json

data = [{"name": "Alice", "score": 90}, {"name": "Bob", "score": 85}]
with open("scores.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False)

with open("scores.json", encoding="utf-8") as f:
    loaded = json.load(f)

avg = sum(item["score"] for item in loaded) / len(loaded)
print(avg)
```

4.

```python
import csv

with open("scores.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

total = 0
for row in rows:
    total += int(row["score"])
    print(row["name"], row["score"])
print("总分", total)
```

5.

```python
def safe_int(text, default=0):
    try:
        return int(text)
    except (ValueError, TypeError):
        return default
```

6.

```python
from pathlib import Path

def split_file(path, lines_per_file=100):
    lines = Path(path).read_text(encoding="utf-8").splitlines(keepends=True)
    for index in range(0, len(lines), lines_per_file):
        part = lines[index:index + lines_per_file]
        out = Path(path).with_name(f"{Path(path).stem}_{index // lines_per_file + 1}.txt")
        out.write_text("".join(part), encoding="utf-8")

split_file("big.txt")
```
