---
title: 第 12 章 图的遍历
slug: data-structures-12-graph-traversal
order: 12
estimated_hours: 8
tags: [图, BFS, DFS, 最短路径]
---

# 第 12 章 图的遍历

> 本章目标：掌握广度优先（BFS）和深度优先（DFS）两种遍历方式，理解它们各自适合的问题，并用 BFS 求迷宫最短路径。
>
> **打个比方**：BFS 像往水里扔一颗石子，波纹一圈一圈向外扩散——先访问离起点最近的一层，再访问下一层。DFS 像走迷宫时「一条路走到黑」，撞墙了再退回上一个岔口换条路。
>
> BFS 擅长「最短」，DFS 擅长「走遍」和「深入」。这两个模板是图论题的地基。

## 12.1 遍历要解决什么

图的遍历要回答两类问题：

1. **可达性**：从起点能不能到某个点？图里有几个互不相连的部分？
2. **顺序与路径**：按什么顺序访问？从 A 到 B 的最短路径是什么？

树是图的特例，我们在第 8 章已经用「队列做层序、递归做前中后序」遍历过树。图更麻烦的地方在于**可能有环**，所以必须记录「访问过」，否则会无限绕圈。

## 12.2 BFS：用队列一层层扩散

BFS（Breadth-First Search）的核心：

1. 起点入队，标记已访问；
2. 从队头取出一个节点，访问它；
3. 把它所有**未访问**的邻居入队并标记；
4. 重复直到队列为空。

```python
from collections import deque


def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor, _ in graph.neighbors(node):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order
```

关键细节：**入队时就标记已访问**，而不是出队时。否则同一个节点可能被多个邻居重复入队。

BFS 的访问顺序是「按距离分层」：先访问距离 1 的所有节点，再距离 2，依此类推。所以 BFS 第一次到达某个节点时，走的一定是**边数最少**的路径。

## 12.3 DFS：用栈或递归深入

DFS（Depth-First Search）的核心是「能往前就往前，不能就回退」：

```python
def dfs_recursive(graph, node, visited=None, order=None):
    if visited is None:
        visited = set()
    if order is None:
        order = []

    visited.add(node)
    order.append(node)
    for neighbor, _ in graph.neighbors(node):
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited, order)
    return order
```

递归写法最直观，但图很大时可能超过递归深度。改用显式栈：

```python
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        # 逆序压栈，保证弹出顺序和递归写法一致
        for neighbor, _ in reversed(graph.neighbors(node)):
            if neighbor not in visited:
                stack.append(neighbor)
    return order
```

注意迭代版是「出栈时才标记」。因为同一个节点可能被多次压栈，出栈时跳过已访问的即可。

## 12.4 两种遍历对比

| 对比项 | BFS | DFS |
| --- | --- | --- |
| 辅助结构 | 队列 | 栈 / 递归 |
| 访问顺序 | 按层扩散 | 一条路走到底 |
| 第一次到达 | 最短路径（无权图） | 不保证最短 |
| 空间 | 最宽一层的节点数 | 最深路径长度 |
| 适合 | 最短路径、层序、社交几度好友 | 连通性、拓扑排序、找所有路径、回溯 |

两者时间复杂度都是 **O(V + E)**（V 是顶点数，E 是边数），因为每个顶点访问一次、每条边检查两次（无向图）。

## 12.5 连通分量

从任一未访问顶点出发做一次遍历，能访问到的所有顶点构成一个**连通分量**。重复直到所有顶点都被访问，就得到全部分量。

```python
def connected_components(graph):
    visited = set()
    components = []

    for vertex in graph.vertices():
        if vertex in visited:
            continue
        component = []
        stack = [vertex]
        while stack:
            node = stack.pop()
            if node in visited:
                continue
            visited.add(node)
            component.append(node)
            for neighbor, _ in graph.neighbors(node):
                if neighbor not in visited:
                    stack.append(neighbor)
        components.append(component)

    return components
```

孤立顶点（没有边）会单独成为一个只含自己的分量。

## 实战案例：迷宫最短路径

**需求**：给定一个 0/1 网格（0 可走，1 是墙），从起点走到终点，只能上下左右移动，求最少步数并打印路线。

**思路**：无权网格就是一张图，每个格子是顶点，相邻可走格子之间有边。BFS 第一次到达终点时走过的就是最短路径。为了还原路线，用 `parent` 字典记录「我是从哪个格子来的」。

```python
from collections import deque

maze = [
    [0, 0, 0, 1, 0],
    [1, 1, 0, 1, 0],
    [0, 0, 0, 0, 0],
    [0, 1, 1, 1, 0],
    [0, 0, 0, 1, 0],
]

START = (0, 0)
END = (4, 4)
DIRECTIONS = [(-1, 0), (1, 0), (0, -1), (0, 1)]   # 上、下、左、右


def shortest_path(grid, start, end):
    rows = len(grid)
    cols = len(grid[0])

    if grid[start[0]][start[1]] == 1 or grid[end[0]][end[1]] == 1:
        return None

    queue = deque([start])
    visited = {start}
    parent = {start: None}

    while queue:
        r, c = queue.popleft()
        if (r, c) == end:
            break
        for dr, dc in DIRECTIONS:
            nr, nc = r + dr, c + dc
            if not (0 <= nr < rows and 0 <= nc < cols):
                continue
            if grid[nr][nc] == 1 or (nr, nc) in visited:
                continue
            visited.add((nr, nc))
            parent[(nr, nc)] = (r, c)
            queue.append((nr, nc))

    if end not in visited:
        return None

    path = []
    current = end
    while current is not None:
        path.append(current)
        current = parent[current]
    path.reverse()
    return path


def render(grid, path):
    path_set = set(path)
    for r in range(len(grid)):
        line = []
        for c in range(len(grid[0])):
            if (r, c) == START:
                line.append("S")
            elif (r, c) == END:
                line.append("E")
            elif (r, c) in path_set:
                line.append("*")
            elif grid[r][c] == 1:
                line.append("#")
            else:
                line.append(".")
        print(" ".join(line))


path = shortest_path(maze, START, END)
if path is None:
    print("没有可行路径")
else:
    print(f"最短路径长度：{len(path) - 1} 步")
    print("路线：", " -> ".join(str(p) for p in path))
    print()
    render(maze, path)
```

**运行结果**：

```text
最短路径长度：8 步
路线： (0, 0) -> (0, 1) -> (0, 2) -> (1, 2) -> (2, 2) -> (2, 3) -> (2, 4) -> (3, 4) -> (4, 4)

S * * # .
# # * # .
. . * * *
. # # # *
. . . # E
```

**知识点复盘**：

| 细节 | 为什么这样写 |
| --- | --- |
| 用 BFS 而不是 DFS | BFS 第一次到终点就是最短 |
| 入队时标记 `visited` | 防止同一格被重复入队 |
| `parent` 记录来源 | 从终点反推完整路线 |
| 边界和墙都跳过 | 保证只在合法格子内移动 |
| 复杂度 | 时间 O(行×列)，空间 O(行×列) |

**小挑战**：再加一个出口，求从起点到「任意一个出口」的最短路径；或者给不同地形加权重（草地 1、泥地 3），这时 BFS 就不够用了，需要第 15 章的 Dijkstra。

## 12.6 环检测与拓扑排序（了解）

**无向图找环**：DFS 时如果遇到一个已访问、且不是父节点的邻居，说明有环。

```python
def has_cycle_undirected(graph):
    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for neighbor, _ in graph.neighbors(node):
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                return True
        return False

    for vertex in graph.vertices():
        if vertex not in visited and dfs(vertex, None):
            return True
    return False
```

**有向图拓扑排序**：把「先修课 → 后续课」排成一个可行顺序。常用 Kahn 算法：每次取入度为 0 的节点，删掉它的出边，重复。

```python
from collections import deque


def topological_sort(graph):
    in_degree = {v: 0 for v in graph.vertices()}
    for u in graph.vertices():
        for v, _ in graph.neighbors(u):
            in_degree[v] += 1

    queue = deque([v for v, d in in_degree.items() if d == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor, _ in graph.neighbors(node):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == len(in_degree) else None
```

返回 `None` 表示有环，无法排序。

## 12.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 不记录 visited | 有环时死循环 | 入队/入栈时标记 |
| BFS 出队时才标记 | 节点重复入队，效率变差 | 入队时立即标记 |
| DFS 递归太深 | `RecursionError` | 改显式栈 |
| 用 DFS 求无权最短路 | 路径不一定最短 | 无权最短用 BFS |
| 忘记处理孤立顶点 | 连通分量漏算 | 外层遍历所有顶点 |
| 拓扑排序不检查环 | 结果少节点却不报错 | 比较输出长度和顶点数 |

## 12.8 本章小结

- BFS 用队列按层扩散，DFS 用栈或递归深入；
- 两种遍历都要记录 `visited`，防止环导致死循环；
- 无权图最短路径用 BFS，配合 `parent` 还原路线；
- 连通分量通过多次遍历未访问顶点得到；
- 环检测和拓扑排序建立在 DFS / 入度统计之上；
- BFS、DFS 时间复杂度都是 O(V + E)。

## 12.9 练习

1. 实现 BFS，输出从起点开始的访问顺序。
2. 实现 DFS（递归和迭代各一版），输出访问顺序。
3. 求无向图的连通分量个数。
4. 求无权图中从 A 到 B 的最短路径（边数最少）。
5. 统计网格中「岛屿」的数量（1 代表陆地，上下左右相连算同一座岛）。
6. 判断一个有向图是否存在环。

## 参考答案

1. 见本章 12.2 的 `bfs`。

2. 见本章 12.3 的 `dfs_recursive` 和 `dfs_iterative`。

3.

```python
def count_components(graph):
    return len(connected_components(graph))
```

4.

```python
def shortest_path_edges(graph, start, end):
    from collections import deque

    queue = deque([start])
    distance = {start: 0}
    parent = {start: None}

    while queue:
        node = queue.popleft()
        if node == end:
            break
        for neighbor, _ in graph.neighbors(node):
            if neighbor not in distance:
                distance[neighbor] = distance[node] + 1
                parent[neighbor] = node
                queue.append(neighbor)

    if end not in distance:
        return None
    path = []
    current = end
    while current is not None:
        path.append(current)
        current = parent[current]
    return list(reversed(path))
```

5.

```python
def count_islands(grid):
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])
    visited = set()

    def dfs(r, c):
        if not (0 <= r < rows and 0 <= c < cols):
            return
        if grid[r][c] == 0 or (r, c) in visited:
            return
        visited.add((r, c))
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    islands = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in visited:
                islands += 1
                dfs(r, c)
    return islands


grid = [
    [1, 1, 0, 0],
    [1, 0, 0, 1],
    [0, 0, 1, 1],
]
print(count_islands(grid))  # 2
```

6. 用 DFS 三色标记：0 未访问、1 正在访问、2 已完成。DFS 时如果遇到状态为 1 的邻居，说明存在环。

```python
def has_cycle_directed(graph):
    state = {v: 0 for v in graph.vertices()}

    def dfs(node):
        state[node] = 1
        for neighbor, _ in graph.neighbors(node):
            if state[neighbor] == 1:
                return True
            if state[neighbor] == 0 and dfs(neighbor):
                return True
        state[node] = 2
        return False

    return any(state[v] == 0 and dfs(v) for v in graph.vertices())
```
