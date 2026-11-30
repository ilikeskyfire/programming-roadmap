---
title: 第 11 章 图
slug: data-structures-11-graphs
order: 11
estimated_hours: 6
tags: [图, 邻接表, 邻接矩阵]
---

# 第 11 章 图

> 本章目标：认识「多对多」的图结构，理解邻接矩阵与邻接表的取舍，手写一个带权图，并用它给地铁线路建模。
>
> **打个比方**：前面学的树是「一夫一妻制」，每个节点只能有一个上级。图则是「社交网络」——每个人可以和任意多个人互为好友，关系可以是单向的关注，也可以是双向的好友，还可以有亲密度权重。
>
> 地图导航、社交推荐、任务依赖、网络路由，底层都是图。学完本章，你就有了为现实关系建模的工具。

## 11.1 图的基本术语

```text
无向图：                有向图：
  A —— B                A ──→ B
  |  \  |                ↑     │
  C —— D                C ←── D
```

| 术语 | 含义 |
| --- | --- |
| 顶点（vertex） | 图中的一个节点，比如一个城市 |
| 边（edge） | 两个顶点之间的连接，比如一条路 |
| 无向图 | 边没有方向，A-B 双向可达 |
| 有向图 | 边有方向，A→B 只表示 A 能到 B |
| 权重（weight） | 边上的数值，比如距离、耗时、费用 |
| 度（degree） | 与该顶点相连的边数；有向图分入度和出度 |
| 路径（path） | 从一个顶点走到另一个顶点经过的顶点序列 |
| 环（cycle） | 起点和终点相同的路径 |
| 连通图 | 任意两个顶点之间都有路径 |
| 子图 | 从原图取一部分顶点和边组成的图 |

树其实是图的特例：**连通、无环**的无向图就是树。

## 11.2 两种表示方法

### 邻接矩阵

用一个 n×n 的二维数组，`matrix[i][j]` 表示顶点 i 到 j 是否有边（或边的权重）。

```text
    A  B  C  D
A [ 0  1  1  0 ]
B [ 1  0  0  1 ]
C [ 1  0  0  1 ]
D [ 0  1  1  0 ]
```

- 优点：判断两点是否相邻 O(1)；
- 缺点：空间 O(n²)，稀疏图（边很少）浪费严重。

### 邻接表

每个顶点维护一个列表，存它所有的邻居。

```text
A: [B, C]
B: [A, D]
C: [A, D]
D: [B, C]
```

- 优点：空间 O(n + e)，遍历邻居快；
- 缺点：判断两点是否相邻要看列表，O(度数)。

| 对比项 | 邻接矩阵 | 邻接表 |
| --- | --- | --- |
| 空间 | O(n²) | O(n + e) |
| 查边 | O(1) | O(度数) |
| 遍历邻居 | O(n) | O(度数) |
| 适合 | 稠密图、频繁查边 | 稀疏图、频繁遍历邻居 |

现实中的路网、社交网络大多是稀疏图，所以**邻接表更常用**。

## 11.3 手写带权图（邻接表）

```python
class Graph:
    def __init__(self, directed=False):
        self.directed = directed
        self.adj = {}    # 顶点 -> [(邻居, 权重), ...]

    def add_vertex(self, vertex):
        self.adj.setdefault(vertex, [])

    def add_edge(self, u, v, weight=1):
        self.add_vertex(u)
        self.add_vertex(v)
        self.adj[u].append((v, weight))
        if not self.directed:
            self.adj[v].append((u, weight))

    def neighbors(self, vertex):
        return self.adj.get(vertex, [])

    def vertices(self):
        return list(self.adj.keys())

    def edge_count(self):
        total = sum(len(neighbors) for neighbors in self.adj.values())
        return total if self.directed else total // 2

    def degree(self, vertex):
        """无向图返回度；有向图返回 (入度, 出度)。"""
        if not self.directed:
            return len(self.adj.get(vertex, []))
        out_degree = len(self.adj.get(vertex, []))
        in_degree = sum(
            1 for neighbors in self.adj.values()
            for neighbor, _ in neighbors
            if neighbor == vertex
        )
        return in_degree, out_degree

    def __repr__(self):
        lines = []
        for vertex, neighbors in self.adj.items():
            lines.append(f"{vertex}: {neighbors}")
        return "\n".join(lines)


g = Graph()
g.add_edge("A", "B", 2)
g.add_edge("A", "C", 5)
g.add_edge("B", "D", 1)

print(g)
print("顶点数：", len(g.vertices()))
print("边数：", g.edge_count())
print("A 的邻居：", g.neighbors("A"))
print("A 的度：", g.degree("A"))
```

输出：

```text
A: [('B', 2), ('C', 5)]
B: [('A', 2), ('D', 1)]
C: [('A', 5)]
D: [('B', 1)]
顶点数： 4
边数： 3
A 的邻居： [('B', 2), ('C', 5)]
A 的度： 2
```

## 11.4 有向图的入度与出度

```python
dg = Graph(directed=True)
dg.add_edge("先修课A", "课程B")
dg.add_edge("先修课A", "课程C")
dg.add_edge("课程B", "课程D")

print(dg)
print("课程B 的 (入度, 出度)：", dg.degree("课程B"))  # (1, 1)
print("先修课A 的 (入度, 出度)：", dg.degree("先修课A"))  # (0, 2)
```

入度表示「有多少门课依赖我」，出度表示「我要先修多少门课」。第 12 章会用它做拓扑排序。

## 实战案例：地铁线路建模

**需求**：把一个小型地铁网络建成带权无向图：

- 顶点是站点；
- 边是相邻站点，权重是乘车分钟数；
- 支持查看某站直达哪些站、找出换乘站（连接 3 条及以上边的站）、统计站点和线路规模。

**说明**：以下站点和耗时为教学示例，不代表真实线路。

```python
class Graph:
    def __init__(self, directed=False):
        self.directed = directed
        self.adj = {}

    def add_vertex(self, vertex):
        self.adj.setdefault(vertex, [])

    def add_edge(self, u, v, weight=1):
        self.add_vertex(u)
        self.add_vertex(v)
        self.adj[u].append((v, weight))
        if not self.directed:
            self.adj[v].append((u, weight))

    def neighbors(self, vertex):
        return self.adj.get(vertex, [])

    def degree(self, vertex):
        return len(self.adj.get(vertex, []))

    def vertices(self):
        return list(self.adj.keys())

    def edge_count(self):
        total = sum(len(neighbors) for neighbors in self.adj.values())
        return total if self.directed else total // 2


def build_metro():
    metro = Graph(directed=False)
    routes = [
        ("动物园", "西直门", 3),
        ("西直门", "国家图书馆", 4),
        ("国家图书馆", "海淀黄庄", 5),
        ("海淀黄庄", "中关村", 3),
        ("海淀黄庄", "知春路", 3),
        ("知春路", "五道口", 3),
        ("五道口", "西二旗", 7),
        ("西直门", "知春路", 6),
        ("西直门", "复兴门", 5),
        ("复兴门", "建国门", 6),
        ("建国门", "国贸", 4),
        ("国贸", "东直门", 5),
    ]
    for a, b, minutes in routes:
        metro.add_edge(a, b, minutes)
    return metro


metro = build_metro()

print("站点总数：", len(metro.vertices()))
print("相邻关系总数：", metro.edge_count())
print()

print("西直门直达：")
for station, minutes in metro.neighbors("西直门"):
    print(f"  {station}（{minutes} 分钟）")

print("\n换乘站（连接 3 条及以上）：")
for station in metro.vertices():
    if metro.degree(station) >= 3:
        print(f"  {station}：度 {metro.degree(station)}")

print("\n各站度数：")
for station in sorted(metro.vertices(), key=lambda s: (-metro.degree(s), s)):
    print(f"  {station:<8} {metro.degree(station)}")
```

**运行结果**：

```text
站点总数： 12
相邻关系总数： 12

西直门直达：
  动物园（3 分钟）
  国家图书馆（4 分钟）
  知春路（6 分钟）
  复兴门（5 分钟）

换乘站（连接 3 条及以上）：
  西直门：度 4
  海淀黄庄：度 3
  知春路：度 3

各站度数：
  西直门     4
  海淀黄庄   3
  知春路     3
  国家图书馆 2
  五道口     2
  复兴门     2
  建国门     2
  国贸       2
  动物园     1
  中关村     1
  西二旗     1
  东直门     1
```

**知识点复盘**：

| 需求 | 用到的图概念 | 复杂度 |
| --- | --- | --- |
| 直达站点 | 邻接表的邻居列表 | O(度数) |
| 换乘站 | 无向图度 ≥ 3 | O(n + e) |
| 站点总数 | 顶点集合大小 | O(1) |
| 相邻关系数 | 无向图边数 = 总度数 ÷ 2 | O(n + e) |

如果改用邻接矩阵，12 个站点要 144 个格子，其中绝大多数是 0；而邻接表只存了 24 条有向记录（12 条无向边 × 2），省得多。

**小挑战**：给每条边增加「线路名」字段，比如 `("西直门", "知春路", 6, "13号线")`，统计每条线路有多少站、总耗时是多少。

## 11.5 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 无向图只加了一条边 | 反向不可达 | 两个方向都加 |
| 有向图误当无向图 | 路径多出反向 | 明确 `directed` 参数 |
| 邻接表存顶点下标 vs 名字混用 | 对不上号 | 统一用名字或统一映射成 id |
| 忘记处理孤立顶点 | 遍历漏站 | 先 `add_vertex` 再建边 |
| 计算无向边数时忘记除以 2 | 边数翻倍 | 总度数 ÷ 2 |
| 稠密图硬用邻接表 | 查边慢 | 按稠密程度选表示法 |

## 11.6 本章小结

- 图是顶点和边的集合，能表示多对多关系；
- 有向 / 无向、带权 / 无权是四个常见维度；
- 邻接矩阵查边 O(1) 但空间 O(n²)，邻接表省空间且遍历邻居快；
- 无向边要双向添加；有向图要区分入度出度；
- 树是连通无环的无向图；
- 地铁、社交、依赖关系都能建成图。

## 11.7 练习

1. 用邻接表实现无向图，支持添加顶点、添加边、查询邻居。
2. 统计有向图中每个顶点的入度和出度。
3. 求无向图的边数（已知各顶点度数）。
4. 找出图中的孤立顶点（度为 0）。
5. 把邻接矩阵转换成邻接表。
6. 思考：什么情况下邻接矩阵反而比邻接表更合适？

## 参考答案

1. 见本章 11.3 的 `Graph`。

2.

```python
def all_degrees(graph):
    result = {}
    for vertex in graph.vertices():
        result[vertex] = graph.degree(vertex)
    return result


dg = Graph(directed=True)
dg.add_edge("A", "B")
dg.add_edge("A", "C")
dg.add_edge("B", "C")
print(all_degrees(dg))   # {'A': (0, 2), 'B': (1, 1), 'C': (2, 0)}
```

3. 无向图边数 = 所有顶点度数之和 ÷ 2。

```python
def count_edges(graph):
    return sum(graph.degree(v) for v in graph.vertices()) // 2
```

4.

```python
def isolated_vertices(graph):
    return [v for v in graph.vertices() if graph.degree(v) == 0]


g = Graph()
g.add_vertex("孤岛")
g.add_edge("A", "B")
print(isolated_vertices(g))   # ['孤岛']
```

5.

```python
def matrix_to_list(matrix, labels):
    graph = Graph(directed=False)
    for label in labels:
        graph.add_vertex(label)
    for i in range(len(matrix)):
        for j in range(i + 1, len(matrix)):
            if matrix[i][j] != 0:
                graph.add_edge(labels[i], labels[j], matrix[i][j])
    return graph


matrix = [
    [0, 1, 0],
    [1, 0, 2],
    [0, 2, 0],
]
print(matrix_to_list(matrix, ["A", "B", "C"]))
```

6. 稠密图（边数接近 n²）、需要频繁判断「两点是否直接相连」、或者需要矩阵运算（如 Floyd 算法）时，邻接矩阵更合适；它实现简单，缓存也友好。
