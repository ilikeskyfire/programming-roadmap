---
title: 第 15 章 综合项目：校园导航系统
slug: data-structures-15-capstone-project
order: 15
estimated_hours: 12
tags: [项目实战, 图, Dijkstra, 堆, CLI]
---

# 第 15 章 综合项目：校园导航系统

> 本章目标：把前 14 章的知识整合成一个可以安装、可以测试的校园导航工具：图建模 + Dijkstra 最短路径 + 堆 + 哈希表 + 命令行界面。
>
> **打个比方**：做项目像规划一次校园开放日。先画地图（图建模），再标出每条路的步行时间（带权边），然后设计「从校门到体育馆怎么走最快」的算法（Dijkstra），最后做一个指示牌让访客能自己查（CLI）。单个零件都学过，难的是把它们拼成一个能交付的整体。
>
> 这一章不引入新数据结构，重点是**结构选型、分层设计、边界处理和交付意识**。

## 15.1 需求

做一个 `campus-nav` 命令，支持：

- `places`：列出所有地点；
- `route 起点 终点`：输出最短耗时和完整路线；
- `near 地点 --minutes 10`：列出步行 10 分钟内可达的地点；
- 地点不存在、两点不连通时给出友好提示；
- 核心逻辑与命令行分离，业务逻辑可单元测试；
- `pip install -e .` 后可在任意目录运行；
- 附带 README 和测试。

## 15.2 为什么选这些结构

| 需求 | 选用的结构 | 理由 |
| --- | --- | --- |
| 表示地点和道路 | 邻接表 + 带权无向图 | 稀疏图省空间，遍历邻居快 |
| 快速判断地点是否存在 | 哈希表（字典） | O(1) 查找 |
| 每次取距离最近的节点 | 小顶堆（`heapq`） | Dijkstra 的核心 |
| 记录最短距离和前驱 | 字典 | 按地点名 O(1) 读写 |
| 还原路线 | 前驱字典反向追溯 | 不需要额外图结构 |

**如果用邻接矩阵**：10 个地点还行，1000 个地点就是 100 万个格子，绝大多数为 0。**如果用列表存边再每次扫描**：取最近节点变成 O(V)，Dijkstra 退化成 O(V²)。选对结构，代码自然简洁高效。

## 15.3 项目结构

```text
campus-nav/
├── pyproject.toml
├── README.md
├── src/
│   └── campus_nav/
│       ├── __init__.py
│       ├── graph.py        # 图结构与 Dijkstra
│       ├── data.py         # 校园示例数据
│       ├── service.py      # 业务逻辑：路线、附近地点
│       └── cli.py          # 命令行入口
└── tests/
    └── test_navigation.py
```

分层原则：`graph` 只管图算法，`service` 管业务规则，`cli` 只管参数和打印。这样 `graph` 和 `service` 都能脱离命令行测试。

## 15.4 图与 Dijkstra

```python
# src/campus_nav/graph.py
import heapq


class CampusGraph:
    def __init__(self):
        self.adj = {}   # 地点 -> [(邻居, 步行分钟数), ...]

    def add_place(self, name):
        self.adj.setdefault(name, [])

    def add_path(self, a, b, minutes):
        if minutes <= 0:
            raise ValueError("步行时间必须为正数")
        self.add_place(a)
        self.add_place(b)
        self.adj[a].append((b, minutes))
        self.adj[b].append((a, minutes))

    def places(self):
        return list(self.adj)

    def neighbors(self, place):
        return list(self.adj.get(place, []))

    def _dijkstra(self, start):
        if start not in self.adj:
            raise KeyError(f"地点不存在：{start}")

        dist = {place: float("inf") for place in self.adj}
        prev = {place: None for place in self.adj}
        dist[start] = 0
        heap = [(0, start)]

        while heap:
            current_dist, u = heapq.heappop(heap)
            if current_dist > dist[u]:
                continue          # 过期记录，跳过
            for v, weight in self.adj[u]:
                new_dist = current_dist + weight
                if new_dist < dist[v]:
                    dist[v] = new_dist
                    prev[v] = u
                    heapq.heappush(heap, (new_dist, v))

        return dist, prev

    def shortest_path(self, start, end):
        """返回 (最短耗时, 路线列表)；不连通时返回 (None, None)。"""
        dist, prev = self._dijkstra(start)
        if end not in dist:
            raise KeyError(f"地点不存在：{end}")
        if dist[end] == float("inf"):
            return None, None

        path = []
        node = end
        while node is not None:
            path.append(node)
            node = prev[node]
        path.reverse()
        return dist[end], path

    def distances_from(self, start):
        dist, _ = self._dijkstra(start)
        return dist
```

**Dijkstra 的关键点**：

1. 边权必须非负（步行时间天然满足）；
2. 每次从堆里取当前距离最小的节点；
3. `if current_dist > dist[u]: continue` 用来跳过堆里的过期记录；
4. 前驱字典 `prev` 让路线可以反向还原；
5. 复杂度 O((V + E) log V)。

## 15.5 校园数据

```python
# src/campus_nav/data.py
from .graph import CampusGraph

PLACES = [
    "校门", "图书馆", "行政楼", "教学楼A", "教学楼B",
    "实验楼", "食堂", "体育馆", "宿舍区", "湖心亭",
]

PATHS = [
    ("校门", "图书馆", 8),
    ("校门", "行政楼", 5),
    ("行政楼", "教学楼A", 4),
    ("行政楼", "教学楼B", 6),
    ("图书馆", "教学楼A", 3),
    ("图书馆", "湖心亭", 6),
    ("图书馆", "食堂", 10),
    ("教学楼A", "教学楼B", 5),
    ("教学楼A", "食堂", 7),
    ("教学楼B", "实验楼", 6),
    ("湖心亭", "食堂", 4),
    ("实验楼", "体育馆", 5),
    ("食堂", "体育馆", 9),
    ("食堂", "宿舍区", 6),
    ("宿舍区", "体育馆", 7),
]


def build_campus():
    graph = CampusGraph()
    for place in PLACES:
        graph.add_place(place)
    for a, b, minutes in PATHS:
        graph.add_path(a, b, minutes)
    return graph
```

**示例数据说明**：地点和耗时为教学用虚构数据，目的是让算法有东西可跑。真实项目可以改成从 JSON 或数据库加载，`graph` 层不需要改。

## 15.6 业务逻辑

```python
# src/campus_nav/service.py
from .graph import CampusGraph


class NavigationService:
    def __init__(self, graph: CampusGraph):
        self.graph = graph

    def list_places(self):
        return sorted(self.graph.places())

    def route(self, start, end):
        return self.graph.shortest_path(start, end)

    def nearby(self, place, max_minutes):
        if place not in self.graph.adj:
            raise KeyError(f"地点不存在：{place}")
        distances = self.graph.distances_from(place)
        result = []
        for target, minutes in distances.items():
            if target == place:
                continue
            if minutes <= max_minutes:
                result.append((target, minutes))
        return sorted(result, key=lambda item: (item[1], item[0]))
```

`nearby` 只调用一次 Dijkstra，就得到该地点到所有地点的最短距离，避免对每个目标重复计算。

## 15.7 命令行入口

```python
# src/campus_nav/cli.py
import argparse

from .data import build_campus
from .service import NavigationService


def build_parser():
    parser = argparse.ArgumentParser(
        prog="campus-nav",
        description="校园地点最短路径导航",
    )
    sub = parser.add_subparsers(dest="command", required=True)

    sub.add_parser("places", help="列出所有地点")

    route = sub.add_parser("route", help="查询最短路线")
    route.add_argument("start", help="起点")
    route.add_argument("end", help="终点")

    near = sub.add_parser("near", help="查询附近地点")
    near.add_argument("place", help="中心地点")
    near.add_argument("--minutes", type=int, default=10, help="步行时间上限")

    return parser


def main():
    args = build_parser().parse_args()
    service = NavigationService(build_campus())

    if args.command == "places":
        for place in service.list_places():
            print(place)
        return

    try:
        if args.command == "route":
            distance, path = service.route(args.start, args.end)
            if distance is None:
                print(f"{args.start} 与 {args.end} 之间不连通")
                return
            print(f"最短耗时：{distance} 分钟")
            print("路线：" + " -> ".join(path))
        elif args.command == "near":
            results = service.nearby(args.place, args.minutes)
            if not results:
                print(f"{args.place} 附近 {args.minutes} 分钟内没有其他地点")
                return
            print(f"{args.place} 步行 {args.minutes} 分钟内可达：")
            for place, minutes in results:
                print(f"  {place:<8} {minutes} 分钟")
    except KeyError as error:
        print(f"错误：{error.args[0]}")


if __name__ == "__main__":
    main()
```

## 15.8 运行效果

```bash
campus-nav places
campus-nav route 校门 体育馆
campus-nav near 图书馆 --minutes 10
```

输出示例：

```text
$ campus-nav route 校门 体育馆
最短耗时：22 分钟
路线：校门 -> 行政楼 -> 教学楼B -> 实验楼 -> 体育馆

$ campus-nav near 图书馆 --minutes 10
图书馆 步行 10 分钟内可达：
  教学楼A  3 分钟
  湖心亭   6 分钟
  行政楼   7 分钟
  教学楼B  8 分钟
  校门     8 分钟
  食堂     10 分钟
```

**手工验证路线**：校门→行政楼 5，行政楼→教学楼B 6，教学楼B→实验楼 6，实验楼→体育馆 5，合计 22 分钟。另一条 校门→图书馆→教学楼A→食堂→体育馆 是 8+3+7+9=27 分钟，Dijkstra 正确选了更短的。

## 15.9 测试

```python
# tests/test_navigation.py
import pytest

from campus_nav.data import build_campus
from campus_nav.graph import CampusGraph
from campus_nav.service import NavigationService


@pytest.fixture
def service():
    return NavigationService(build_campus())


def test_shortest_route(service):
    distance, path = service.route("校门", "体育馆")
    assert distance == 22
    assert path[0] == "校门"
    assert path[-1] == "体育馆"


def test_same_start_and_end(service):
    distance, path = service.route("图书馆", "图书馆")
    assert distance == 0
    assert path == ["图书馆"]


def test_reverse_distance_equal(service):
    forward, _ = service.route("校门", "体育馆")
    backward, _ = service.route("体育馆", "校门")
    assert forward == backward


def test_unknown_place(service):
    with pytest.raises(KeyError):
        service.route("不存在的地点", "图书馆")


def test_nearby(service):
    result = dict(service.nearby("图书馆", 10))
    assert result["教学楼A"] == 3
    assert result["食堂"] == 10
    assert "体育馆" not in result


def test_unreachable():
    graph = CampusGraph()
    graph.add_place("孤岛A")
    graph.add_place("孤岛B")
    distance, path = graph.shortest_path("孤岛A", "孤岛B")
    assert distance is None
    assert path is None


def test_invalid_weight():
    graph = CampusGraph()
    with pytest.raises(ValueError):
        graph.add_path("A", "B", 0)
```

运行：

```bash
pytest -q
```

## 15.10 打包

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "campus-nav"
version = "0.1.0"
description = "校园地点最短路径导航"
requires-python = ">=3.10"
dependencies = []

[project.scripts]
campus-nav = "campus_nav.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

安装：

```bash
pip install -e .
```

之后在任何目录都能运行 `campus-nav`。

## 15.11 README 交付清单

- [ ] 一句话说明项目用途
- [ ] 环境要求（Python 3.10+）
- [ ] 安装命令（`pip install -e .`）
- [ ] 3 条常用命令示例
- [ ] 地点与道路数据在哪里、如何替换
- [ ] 如何运行测试（`pytest -q`）
- [ ] 目录结构说明
- [ ] 已知限制（如只支持无向图、边权必须为正）

README 片段：

````markdown
# campus-nav

一个校园地点最短路径导航工具，基于邻接表和 Dijkstra 算法。

## 安装

```bash
pip install -e .
```

## 使用

```bash
campus-nav places
campus-nav route 校门 体育馆
campus-nav near 图书馆 --minutes 10
```

## 测试

```bash
pytest -q
```
````

## 15.12 验收标准

1. `places`、`route`、`near` 三个命令都能正常工作；
2. 路线输出包含总耗时和完整路径，且人工核对正确；
3. 起点等于终点时返回 0 分钟和单点路线；
4. 地点不存在、两点不连通时都有友好提示，不抛裸异常；
5. `pytest` 全部通过，覆盖最短路、同点、反向往返、未知地点、不可达、非法权重；
6. `pip install -e .` 后能在任意目录运行；
7. 能向别人解释为什么用邻接表、为什么 Dijkstra 需要堆、复杂度是多少。

## 15.13 扩展方向

- **多出口 / 多目标**：求到最近食堂、最近打印店；
- **换乘惩罚**：不同交通工具之间加固定耗时；
- **无障碍路线**：给边加「是否台阶」属性，过滤后重算；
- **备选路线**：求第二短路径，避免施工封路；
- **数据外部化**：从 JSON 读取地点和道路；
- **可视化**：用网页或 `networkx` + `matplotlib` 画出地图；
- **A\* 算法**：用直线距离做启发式，更快找到目标。

## 实战复盘：一个项目是怎么拼起来的

| 步骤 | 做的事 | 对应章节 |
| --- | --- | --- |
| 1. 需求 | 三个命令、错误提示、可测试 | 本章 15.1 |
| 2. 选结构 | 邻接表、字典、堆 | 第 7、10、11 章 |
| 3. 建模 | 地点是顶点，道路是带权无向边 | 第 11 章 |
| 4. 算法 | Dijkstra + 前驱还原路径 | 第 12 章思想 + 本章 15.4 |
| 5. 分层 | graph / data / service / cli | Python 课程第 12 章 |
| 6. 测试 | 覆盖正常、边界、异常 | Python 课程第 14 章 |
| 7. 打包文档 | pyproject + README | 本章 15.10~15.11 |

**四个最容易踩的坑**：

1. **忘记双向加边**：只写 `adj[a].append(b)`，结果只能单向走。无向图必须两边都加。
2. **堆里存过期记录不跳过**：一个节点可能被多次压入堆，取出时要用 `if d > dist[u]: continue` 过滤。
3. **边权为负**：Dijkstra 只适用于非负权。真实场景里如果有「下坡加速」之类会产生负权，就要改用 Bellman-Ford。
4. **只测「正常路线」**：不测同点、未知地点、不可达，上线后一个输入错误就让程序崩。边界测试比正常测试更重要。

**如果重新做一次，我会怎么排顺序**：

1. 先写 `CampusGraph` 和 3 条边的迷你数据，用脚本验证最短路；
2. 再补全示例数据，手工核对几条路线；
3. 写 `NavigationService`，让测试先通过；
4. 最后写 `cli`，只做参数解析和打印；
5. 全部跑通后再补 README、打包和扩展。

**交付前的自检**：把项目发给一个没看过代码的同学，只给他 README，看他能否在 5 分钟内装好并查出一条路线。能，才算真正交付。

## 15.14 本章小结

- 图 + Dijkstra + 堆是路径规划的标准组合；
- 邻接表适合稀疏路网，哈希表负责快速定位，堆负责每次取最近节点；
- Dijkstra 复杂度 O((V + E) log V)，要求边权非负；
- 分层让算法、业务、界面各自独立，便于测试和替换；
- 边界情况（同点、未知地点、不可达、非法权重）必须显式处理；
- 会写代码只是及格，能安装、能测试、能讲清楚，才算交付。

完成这一章，你已经具备「为现实问题建模、选择结构、实现算法并交付工具」的完整能力。接下来可以去刷 LeetCode 巩固，或进入操作系统、计算机网络等更底层的课程。
