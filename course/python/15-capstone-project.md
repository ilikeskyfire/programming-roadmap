---
title: 第 15 章 综合项目：命令行记账本
slug: python-15-capstone-project
order: 15
estimated_hours: 12
tags: [项目实战, CLI, 打包]
---

# 第 15 章 综合项目：命令行记账本

> 本章目标：把前 14 章的知识整合成一个可安装、可测试、可交付的命令行工具。
>
> **打个比方**：做项目像开一家小店。需求是菜单，分层是后厨分工（切菜、炒菜、打包各司其职），测试是试营业，打包是把店开成可以复制的连锁店。
>
> 这一章不引入新语法，重点是把已有知识组织成一个「别人拿了能用」的成品。

## 15.1 需求

做一个 `ledger` 命令，支持：

- `add`：添加一笔收入或支出（正数为收入，负数为支出）；
- `list`：按日期列出所有记录；
- `summary`：统计总收入、总支出和结余；
- `remove`：按编号删除记录；
- 数据保存到 JSON 文件，重启后仍在；
- 有单元测试，能一条命令运行；
- 可以 `pip install` 后直接使用 `ledger` 命令。

## 15.2 项目结构

```text
ledger/
├── pyproject.toml
├── README.md
├── src/
│   └── ledger/
│       ├── __init__.py
│       ├── models.py
│       ├── storage.py
│       ├── service.py
│       └── cli.py
└── tests/
    └── test_service.py
```

分层理由：`models` 管数据结构，`storage` 管持久化，`service` 管业务规则，`cli` 只管解析参数和输出。这样业务逻辑可以脱离命令行测试。

## 15.3 数据模型

```python
# src/ledger/models.py
from dataclasses import asdict, dataclass


@dataclass
class Record:
    id: int
    amount: float
    category: str
    note: str
    date: str

    def to_dict(self) -> dict:
        return asdict(self)

    @classmethod
    def from_dict(cls, data: dict) -> "Record":
        return cls(**data)
```

正数表示收入，负数表示支出，省去额外字段。

## 15.4 持久化

```python
# src/ledger/storage.py
import json
from pathlib import Path

from .models import Record


class Storage:
    def __init__(self, path: str | Path):
        self.path = Path(path)

    def load(self) -> list[Record]:
        if not self.path.exists():
            return []
        data = json.loads(self.path.read_text(encoding="utf-8"))
        return [Record.from_dict(item) for item in data]

    def save(self, records: list[Record]) -> None:
        self.path.parent.mkdir(parents=True, exist_ok=True)
        text = json.dumps(
            [record.to_dict() for record in records],
            ensure_ascii=False,
            indent=2,
        )
        self.path.write_text(text, encoding="utf-8")
```

## 15.5 业务逻辑

```python
# src/ledger/service.py
from datetime import date

from .models import Record
from .storage import Storage


class LedgerService:
    def __init__(self, storage: Storage):
        self.storage = storage
        self.records = storage.load()

    def add(self, amount: float, category: str, note: str = "") -> Record:
        if amount == 0:
            raise ValueError("金额不能为 0")
        next_id = max((record.id for record in self.records), default=0) + 1
        record = Record(
            id=next_id,
            amount=amount,
            category=category,
            note=note,
            date=date.today().isoformat(),
        )
        self.records.append(record)
        self.storage.save(self.records)
        return record

    def list_all(self) -> list[Record]:
        return sorted(self.records, key=lambda record: record.date)

    def summary(self) -> dict[str, float]:
        income = sum(r.amount for r in self.records if r.amount > 0)
        expense = sum(-r.amount for r in self.records if r.amount < 0)
        return {
            "income": income,
            "expense": expense,
            "balance": income - expense,
        }

    def remove(self, record_id: int) -> None:
        remaining = [r for r in self.records if r.id != record_id]
        if len(remaining) == len(self.records):
            raise ValueError("记录不存在")
        self.records = remaining
        self.storage.save(self.records)
```

## 15.6 命令行入口

```python
# src/ledger/cli.py
import argparse

from .service import LedgerService
from .storage import Storage


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="ledger", description="命令行记账本")
    parser.add_argument("--file", default="ledger.json", help="数据文件路径")
    sub = parser.add_subparsers(dest="command", required=True)

    add = sub.add_parser("add", help="添加记录")
    add.add_argument("amount", type=float, help="金额，正数为收入，负数为支出")
    add.add_argument("category", help="分类")
    add.add_argument("-n", "--note", default="", help="备注")

    sub.add_parser("list", help="列出记录")
    sub.add_parser("summary", help="统计收支")

    remove = sub.add_parser("remove", help="删除记录")
    remove.add_argument("id", type=int, help="记录编号")

    return parser


def main() -> None:
    args = build_parser().parse_args()
    service = LedgerService(Storage(args.file))

    if args.command == "add":
        record = service.add(args.amount, args.category, args.note)
        print(f"已添加 #{record.id}")
    elif args.command == "list":
        for record in service.list_all():
            print(
                f"#{record.id:<3} {record.date} "
                f"{record.amount:+8.2f}  {record.category}  {record.note}"
            )
    elif args.command == "summary":
        result = service.summary()
        print(f"收入 {result['income']:.2f}")
        print(f"支出 {result['expense']:.2f}")
        print(f"结余 {result['balance']:.2f}")
    elif args.command == "remove":
        service.remove(args.id)
        print(f"已删除 #{args.id}")
```

## 15.7 测试

```python
# tests/test_service.py
import pytest

from ledger.service import LedgerService
from ledger.storage import Storage


@pytest.fixture
def service(tmp_path):
    return LedgerService(Storage(tmp_path / "data.json"))


def test_add_and_summary(service):
    service.add(100, "工资")
    service.add(-30, "午餐")
    result = service.summary()
    assert result["income"] == 100
    assert result["expense"] == 30
    assert result["balance"] == 70


def test_persistence(tmp_path):
    path = tmp_path / "data.json"
    first = LedgerService(Storage(path))
    first.add(50, "红包")

    second = LedgerService(Storage(path))
    assert len(second.list_all()) == 1


def test_remove_missing(service):
    with pytest.raises(ValueError):
        service.remove(999)


def test_zero_amount(service):
    with pytest.raises(ValueError):
        service.add(0, "无效")
```

运行：

```bash
pytest -q
```

## 15.8 打包与安装

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "ledger"
version = "0.1.0"
description = "一个极简命令行记账本"
requires-python = ">=3.10"
dependencies = []

[project.scripts]
ledger = "ledger.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

在项目根目录执行：

```bash
pip install -e .
```

之后可直接运行：

```bash
ledger add 100 工资 -n 十月
ledger add -30 午餐
ledger list
ledger summary
ledger remove 2
```

## 15.9 README 与交付清单

一个可交付项目至少包含：

- [ ] 一句话说明项目用途
- [ ] 环境要求（Python 版本）
- [ ] 安装命令
- [ ] 3~5 条常用命令示例
- [ ] 数据文件位置说明
- [ ] 如何运行测试
- [ ] 目录结构说明

示例 README 片段：

````markdown
# ledger

一个极简命令行记账本，数据保存在本地 JSON 文件。

## 安装

```bash
pip install -e .
```

## 使用

```bash
ledger add 100 工资
ledger add -30 午餐
ledger list
ledger summary
```

## 测试

```bash
pytest -q
```
````

## 15.10 验收标准

完成以下全部内容，才算真正做完：

1. `ledger add/list/summary/remove` 四个命令都能正常工作；
2. 重启程序后数据仍在；
3. `pytest` 全部通过，覆盖添加、统计、删除、持久化；
4. `pip install -e .` 后能在任意目录运行 `ledger`；
5. README 按文档操作可以一次跑通；
6. 代码通过 `ruff check .`；
7. 能向别人讲清楚分层结构与每个文件职责。

## 15.11 扩展方向

- 增加 `--month 2026-11` 按月份筛选；
- 支持分类统计与预算提醒；
- 增加导出 CSV；
- 用 `rich` 美化终端表格；
- 改用 SQLite 存储；
- 加一个简单的 Web 界面（进入后续 Web 开发阶段）。

## 实战复盘：一个需求是怎么落地的

回头看这个项目，从一句话需求到可安装工具，实际走了七步：

| 步骤 | 做的事 | 对应章节 |
| --- | --- | --- |
| 1. 需求 | 明确四个命令和数据要持久化 | 本章 15.1 |
| 2. 建模 | 用 `Record` 表示一笔账 | 第 12 章 dataclass |
| 3. 存储 | JSON 读写，文件不存在返回空列表 | 第 10 章 |
| 4. 业务 | 增删、统计、校验，不关心命令行 | 第 9 章函数、第 12 章类 |
| 5. 入口 | argparse 解析参数，只负责展示 | 第 11 章 |
| 6. 测试 | 覆盖添加、统计、删除、持久化 | 第 14 章 |
| 7. 打包 | `pyproject.toml` + 入口脚本 | 本章 15.8 |

**三个最容易踩的坑**：

1. **路径问题**：`ledger.json` 是相对当前终端目录的。换一个目录运行，数据就「消失」了。真实工具通常把数据放在用户目录，并提供 `--file` 覆盖。
2. **金额用浮点数**：`0.1 + 0.2` 的精度问题同样存在于记账。金额要求精确时，应改用整数「分」或 `Decimal`。
3. **绕过业务方法**：如果直接在命令行里改 `service.records`，就跳过了校验和保存。所有修改都应走 service 的方法。

**如果重新做一次，我会怎么排顺序**：

1. 先写 `models` 和 `storage`，用几行脚本验证能存能读；
2. 再写 `service`，先让测试通过，不碰命令行；
3. 最后写 `cli`，只做参数解析和打印；
4. 全部跑通后再补 README 和打包。

这就是「先内核、后外壳」的开发顺序：核心逻辑稳定了，界面换几层都不怕。

**交付前的自检**：把项目发给一个没看过代码的朋友，只给他 README，看能否在 5 分钟内装好并跑出第一条记录。能，才算真正交付。

## 15.12 本章小结

- 真实项目从需求、结构、实现到测试、打包、文档缺一不可；
- 分层让业务逻辑可测试、可替换；
- `dataclass` 简化数据模型；
- `pytest` 保证修改不破坏已有功能；
- `pyproject.toml` 让项目可安装、可分发。

完成这一章，你已经具备独立交付一个小型 Python 项目的能力。
