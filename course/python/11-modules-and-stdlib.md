---
title: 第 11 章 模块、包与标准库
slug: python-11-modules-and-stdlib
order: 11
estimated_hours: 6
tags: [模块, 包, 标准库, 虚拟环境]
---

# 第 11 章 模块、包与标准库

> 本章目标：把代码拆成模块与包，会用虚拟环境和 pip，熟悉最常用的标准库。
>
> **打个比方**：模块像一个个工具箱，包像把工具箱分层的工具柜；虚拟环境则像给每个项目单独准备的厨房，调料不会串味。
>
> 这一章之后，你写的就不再是「一个文件里的几百行」，而是「一组可以互相调用的零件」。

## 11.1 导入模块

```python
import math
print(math.sqrt(16))        # 4.0

from math import sqrt, pi
print(sqrt(25), pi)

import datetime as dt
print(dt.date.today())

from pathlib import Path
```

建议：标准库、第三方库放文件顶部，按「标准库 → 第三方 → 自己的模块」分组。

## 11.2 编写自己的模块

新建 `tools.py`：

```python
# tools.py
def add(a, b):
    return a + b


def average(nums):
    return sum(nums) / len(nums) if nums else 0
```

在另一个文件里使用：

```python
import tools

print(tools.add(1, 2))
print(tools.average([80, 90]))
```

## 11.3 `__name__ == "__main__"`

模块被导入时，顶层的测试代码也会执行。用下面的写法区分「直接运行」和「被导入」：

```python
# tools.py
def add(a, b):
    return a + b


if __name__ == "__main__":
    print("直接运行时的测试：", add(1, 2))
```

- 直接 `python3 tools.py`：`__name__` 是 `"__main__"`，会执行测试；
- 被 `import tools`：`__name__` 是 `"tools"`，测试不执行。

## 11.4 包

包是带 `__init__.py` 的目录：

```text
myapp/
├── __init__.py
├── utils.py
└── models/
    ├── __init__.py
    └── user.py
```

```python
from myapp.utils import add
from myapp.models.user import User
```

`__init__.py` 可以是空文件，也可以导出常用接口。

## 11.5 虚拟环境与 pip

每个项目使用独立虚拟环境，避免依赖冲突：

```bash
python3 -m venv .venv

# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install requests
pip freeze > requirements.txt
pip install -r requirements.txt
deactivate
```

`.venv/` 不要提交到 Git，加入 `.gitignore`。

## 11.6 常用标准库

### datetime

```python
from datetime import datetime, timedelta

now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))
tomorrow = now + timedelta(days=1)
print(tomorrow.date())

birth = datetime.strptime("2000-01-01", "%Y-%m-%d")
print((now - birth).days)
```

### random

```python
import random

print(random.randint(1, 100))          # 1~100 的整数
print(random.choice(["a", "b", "c"]))
items = [1, 2, 3, 4]
random.shuffle(items)
print(items)
```

### collections

```python
from collections import Counter, defaultdict, deque

words = ["apple", "banana", "apple"]
print(Counter(words))                  # Counter({'apple': 2, 'banana': 1})

groups = defaultdict(list)
groups["fruit"].append("apple")
print(groups)

queue = deque([1, 2, 3])
queue.append(4)
queue.popleft()
print(queue)
```

### itertools

```python
import itertools

for pair in itertools.combinations([1, 2, 3], 2):
    print(pair)      # (1, 2) (1, 3) (2, 3)

for item in itertools.chain([1, 2], [3, 4]):
    print(item)
```

### argparse

```python
import argparse

parser = argparse.ArgumentParser(description="计算两个整数之和")
parser.add_argument("a", type=int, help="第一个数")
parser.add_argument("b", type=int, help="第二个数")
parser.add_argument("--verbose", action="store_true", help="输出过程")
args = parser.parse_args()

if args.verbose:
    print(f"{args.a} + {args.b}")

print(args.a + args.b)
```

运行：`python3 add.py 1 2 --verbose`。

## 11.7 常见错误

| 错误 | 说明 |
| --- | --- |
| 模块名与标准库重名 | 例如自己写 `random.py`，导入会被覆盖 |
| 循环导入 | A 导入 B，B 又导入 A，重构拆分 |
| 忘记激活虚拟环境 | 包装到全局环境 |
| 提交 `.venv` | 加入 `.gitignore` |
| 用相对路径导入失败 | 从项目根目录运行，或使用包结构 |

## 实战案例：文件整理 CLI

**需求**：一条命令把某个目录里的文件按扩展名归类到子文件夹，例如图片进 `jpg/`、文档进 `pdf/`，并支持先预览不移动。

```python
import argparse
import shutil
from pathlib import Path


def organize(folder, dry_run=False):
    folder = Path(folder)
    moved = 0
    for file in folder.iterdir():
        if not file.is_file():
            continue
        suffix = file.suffix.lstrip(".").lower() or "others"
        target_dir = folder / suffix
        target = target_dir / file.name

        print(f"{file.name} -> {target_dir}/")
        if not dry_run:
            target_dir.mkdir(exist_ok=True)
            shutil.move(str(file), str(target))
        moved += 1

    print(f"{'预览' if dry_run else '完成'}，共 {moved} 个文件")


def main():
    parser = argparse.ArgumentParser(description="按扩展名整理文件")
    parser.add_argument("folder", help="要整理的目录")
    parser.add_argument("--dry-run", action="store_true", help="只预览不移动")
    args = parser.parse_args()
    organize(args.folder, args.dry_run)


if __name__ == "__main__":
    main()
```

使用方式：

```bash
python3 organize.py ~/Downloads --dry-run
python3 organize.py ~/Downloads
```

**设计要点**：默认只预览、加参数才真正移动，是对用户数据的基本尊重；`iterdir` 只处理当前层文件，子目录会被跳过。

**小挑战**：增加 `--keep` 参数，指定某些扩展名不整理。

## 11.8 本章小结

- `import` 让代码可复用，模块是 `.py` 文件，包是目录；
- `__name__ == "__main__"` 区分直接运行与导入；
- 每个项目用独立虚拟环境，依赖写入 `requirements.txt`；
- `datetime`、`random`、`collections`、`itertools`、`argparse` 是高频标准库。

## 11.9 练习

1. 把第 9 章的素数判断函数放到 `mathutils.py`，在另一个文件中导入使用。
2. 给 `mathutils.py` 加 `if __name__ == "__main__"` 自测。
3. 创建虚拟环境，安装 `requests`，生成 `requirements.txt`。
4. 用 `argparse` 写一个命令行工具，输入姓名和年龄，输出问候语。
5. 用 `Counter` 统计一段文本中出现次数最多的 3 个单词。
6. 用 `datetime` 计算距离下一个新年还有多少天。

## 参考答案

1.

```python
# mathutils.py
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True
```

```python
# main.py
from mathutils import is_prime
print(is_prime(97))
```

2.

```python
if __name__ == "__main__":
    assert is_prime(2)
    assert not is_prime(1)
    print("自测通过")
```

3.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install requests
pip freeze > requirements.txt
```

4.

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("name")
parser.add_argument("age", type=int)
args = parser.parse_args()
print(f"你好，{args.name}，你今年 {args.age} 岁")
```

5.

```python
from collections import Counter

text = input("文本：").lower()
print(Counter(text.split()).most_common(3))
```

6.

```python
from datetime import datetime

now = datetime.now()
next_year = datetime(now.year + 1, 1, 1)
print((next_year - now).days, "天")
```
