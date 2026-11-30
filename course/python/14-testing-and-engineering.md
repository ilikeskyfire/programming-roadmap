---
title: 第 14 章 测试、调试与工程化
slug: python-14-testing-and-engineering
order: 14
estimated_hours: 6
tags: [测试, 调试, 日志, 工程化]
---

# 第 14 章 测试、调试与工程化

> 本章目标：让代码可验证、可排查、可维护，掌握 pytest、logging、调试与项目规范。
>
> **打个比方**：测试像出厂质检，不是不信任装配工人，而是保证每台机器都按同一标准工作；日志像行车记录仪，平时不起眼，出事时能还原现场。
>
> 会写代码只是及格线，能证明代码没坏、坏了能查，才是能交付。

## 14.1 为什么需要测试

手工点一遍只能证明「这次看起来没问题」。测试把预期写成代码，修改后能快速发现回归。

一个最小的测试：

```python
def add(a, b):
    return a + b


assert add(1, 2) == 3
```

`assert` 失败时抛 `AssertionError`，适合临时验证，不适合组织完整测试套件。

## 14.2 unittest

Python 内置的测试框架：

```python
import unittest


def divide(a, b):
    if b == 0:
        raise ValueError("除数不能为 0")
    return a / b


class TestDivide(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(divide(6, 3), 2)

    def test_zero(self):
        with self.assertRaises(ValueError):
            divide(1, 0)


if __name__ == "__main__":
    unittest.main()
```

运行：`python3 -m unittest test_divide.py`。

## 14.3 pytest（推荐）

安装：`pip install pytest`，测试文件命名 `test_*.py`：

```python
import pytest


def test_add():
    assert 1 + 1 == 2


def test_divide_zero():
    with pytest.raises(ValueError):
        divide(1, 0)
```

运行：`pytest -q`。

### 常用功能

```python
import pytest


@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_add(a, b, expected):
    assert add(a, b) == expected


def test_write_file(tmp_path):
    path = tmp_path / "data.txt"
    path.write_text("hello", encoding="utf-8")
    assert path.read_text(encoding="utf-8") == "hello"
```

`tmp_path` 是 pytest 内置 fixture，提供临时目录，自动清理。

### fixture

```python
import pytest


@pytest.fixture
def sample_scores():
    return [90, 85, 95]


def test_average(sample_scores):
    assert sum(sample_scores) / len(sample_scores) == 90
```

多个测试需要同一份准备数据时，用 fixture 复用。

## 14.4 调试

### print 与断言

最简单的调试是打印中间值，但记得提交前清理或改用日志。

### logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)

logger = logging.getLogger(__name__)

logger.debug("调试信息")
logger.info("程序启动")
logger.warning("磁盘空间不足")
logger.error("请求失败")
```

级别从低到高：`DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`。生产环境通常设 `INFO`。

日志比 `print` 好在：带时间、级别、模块名，可输出到文件，可按级别过滤。

### pdb

在怀疑的位置插入：

```python
breakpoint()
```

常用命令：`n` 下一行、`s` 进入函数、`c` 继续、`p 变量` 打印、`q` 退出。

## 14.5 代码规范

- 遵循 PEP 8：4 空格缩进、变量 snake_case、类名 CamelCase、常量 UPPER_CASE；
- 行宽约 88~100 字符；
- 函数短小、职责单一；
- 导入分组：标准库、第三方、本地。

工具：

```bash
pip install ruff black
ruff check .
black .
```

`ruff` 做静态检查，`black` 自动格式化。

## 14.6 项目结构

一个可维护的小项目：

```text
my_project/
├── pyproject.toml
├── README.md
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
└── tests/
    └── test_core.py
```

原则：

- 业务逻辑与命令行入口分离，方便测试；
- 测试目录独立；
- 依赖写入 `pyproject.toml` 或 `requirements.txt`；
- README 写清安装、运行、测试命令。

## 14.7 常见错误

| 错误 | 说明 |
| --- | --- |
| 只测「正常路径」 | 边界、异常、空输入更值得测 |
| 测试依赖执行顺序 | 每个测试应独立 |
| 用 `print` 当日志 | 无法分级、无法关闭 |
| 捕获异常后不记录 | 问题被隐藏 |
| 测试里用真实网络/数据库 | 用 mock 或临时文件 |

## 实战案例：给运费计算器补测试

**需求**：第 4 章的运费规则已经写成了函数，现在要证明它在各种情况下都算对，并且重量非法时会报错。

先把业务逻辑单独放进 `shipping.py`：

```python
def shipping_fee(weight, region="普通", vip=False):
    if weight <= 0:
        raise ValueError("重量必须大于 0")

    fee = 10 if weight <= 1 else 10 + (weight - 1) * 5
    if region in ("新疆", "西藏"):
        fee += 8
    if vip:
        fee *= 0.8
    return fee
```

测试文件 `test_shipping.py`：

```python
import pytest

from shipping import shipping_fee


@pytest.mark.parametrize("weight,region,vip,expected", [
    (1, "普通", False, 10),
    (3, "普通", False, 20),
    (3, "新疆", True, 22.4),
])
def test_shipping_fee(weight, region, vip, expected):
    assert shipping_fee(weight, region, vip) == pytest.approx(expected)


def test_invalid_weight():
    with pytest.raises(ValueError):
        shipping_fee(0)
```

**为什么用 `pytest.approx`**：浮点数计算 `28 * 0.8` 可能得到 `22.400000000000002`，直接 `==` 会失败。`approx` 允许微小误差。

**加一行日志**：

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logging.info("运费计算：%.2f 元", shipping_fee(3, "新疆", True))
```

**小挑战**：再加一个用例，验证「会员 + 西藏 + 10kg」的运费；先手算，再让测试告诉你对不对。

## 14.8 本章小结

- 测试把预期固化，防止回归；
- `pytest` 语法简单，支持参数化与 fixture；
- 日志分级输出，替代散落的 `print`；
- `breakpoint()` 可进入交互式调试；
- 用 `ruff` / `black` 保持风格一致；
- 业务逻辑与入口分离，项目才可测试、可维护。

## 14.9 练习

1. 为第 9 章的 `is_prime` 写 5 个 pytest 用例，覆盖 1、2、偶数和较大素数。
2. 用 `pytest.mark.parametrize` 测试 `calculate(a, b, op)` 的四种运算。
3. 用 `tmp_path` 测试一个读写 JSON 的函数。
4. 把项目中的 `print` 替换为 `logging`，输出到控制台。
5. 运行 `ruff check .`，修复至少 3 个问题。
6. 用 `breakpoint()` 调试一个故意写错的循环，观察变量变化。

## 参考答案

1.

```python
import pytest
from mathutils import is_prime


@pytest.mark.parametrize("n,expected", [
    (1, False),
    (2, True),
    (4, False),
    (97, True),
    (100, False),
])
def test_is_prime(n, expected):
    assert is_prime(n) is expected
```

2.

```python
import pytest
from calculator import calculate


@pytest.mark.parametrize("a,b,op,expected", [
    (1, 2, "+", 3),
    (5, 3, "-", 2),
    (2, 4, "*", 8),
    (8, 2, "/", 4),
])
def test_calculate(a, b, op, expected):
    assert calculate(a, b, op) == expected
```

3.

```python
import json


def save_json(path, data):
    path.write_text(json.dumps(data), encoding="utf-8")


def test_save_json(tmp_path):
    path = tmp_path / "data.json"
    save_json(path, {"a": 1})
    assert json.loads(path.read_text(encoding="utf-8")) == {"a": 1}
```

4.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)
logging.info("程序启动")
```

5. 按 `ruff` 提示逐条修复，常见问题是未使用导入、行过长、变量命名不规范。

6. 在循环内插入 `breakpoint()`，用 `p` 查看循环变量，用 `n` 单步执行，确认边界条件。
