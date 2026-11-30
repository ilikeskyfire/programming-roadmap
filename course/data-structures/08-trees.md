---
title: 第 8 章 树与二叉树
slug: data-structures-08-trees
order: 8
estimated_hours: 6
tags: [树, 二叉树, 遍历]
---

# 第 8 章 树与二叉树

> 本章目标：认识树这种「一对多」结构，掌握二叉树的四种遍历方式，并用树表示和打印文件目录。
>
> **打个比方**：树就像公司的组织架构。总经理在最上面，下面几个部门经理，每个经理再管若干员工。每个节点只有一个「上级」（根节点除外），但可以有多个「下级」。**没有环、层层向下**，就是树和图的根本区别。
>
> 二叉树是树里最简单也最重要的一种：每个节点最多两个孩子。堆、二叉搜索树、数据库索引，都建立在它之上。

## 8.1 树的术语

```text
            A          ← 根节点（root），没有父节点
          /   \
         B     C       ← 内部节点，既有父也有子
        / \     \
       D   E     F     ← 叶子节点（leaf），没有子节点
```

| 术语 | 含义 |
| --- | --- |
| 根节点（root） | 最顶层、没有父节点的节点 |
| 叶子节点（leaf） | 没有子节点的节点 |
| 父节点 / 子节点 | 上下相邻的两个节点 |
| 兄弟节点 | 同一个父节点的节点 |
| 深度（depth） | 从根到该节点的边数 |
| 高度（height） | 从该节点到最远叶子的边数（也有教材用节点数计） |
| 度（degree） | 一个节点拥有的子节点数 |
| 子树 | 某个节点及其所有后代组成的树 |

**树的关键性质**：n 个节点的树有 n-1 条边；任意两个节点之间有且只有一条路径（没有环）。

## 8.2 二叉树

**二叉树**要求每个节点最多有两个孩子，分别叫左孩子和右孩子。左和右是有区别的，不能随意交换。

两种特殊的二叉树：

- **满二叉树**：每一层都填满；
- **完全二叉树**：除了最后一层，其他层都填满，且最后一层的节点都靠左排列。

完全二叉树很重要：堆（第 10 章）就是用它，并且可以直接用数组存储。

## 8.3 二叉树节点

```python
class TreeNode:
    def __init__(self, value, left=None, right=None):
        self.value = value
        self.left = left
        self.right = right
```

用代码搭出 8.1 中的树：

```python
root = TreeNode("A")
root.left = TreeNode("B")
root.right = TreeNode("C")
root.left.left = TreeNode("D")
root.left.right = TreeNode("E")
root.right.right = TreeNode("F")
```

## 8.4 四种遍历方式

遍历就是「按某种顺序访问每个节点一次」。二叉树有四种基本顺序：

| 遍历 | 顺序 | 用途 |
| --- | --- | --- |
| 前序（preorder） | 根 → 左 → 右 | 复制树、打印目录结构 |
| 中序（inorder） | 左 → 根 → 右 | 二叉搜索树得到有序序列 |
| 后序（postorder） | 左 → 右 → 根 | 释放内存、计算子树结果 |
| 层序（level order） | 一层一层，从左到右 | 按层级处理、找最短路径 |

前三种用递归实现最简洁：

```python
def preorder(node):
    if node is None:
        return []
    return [node.value] + preorder(node.left) + preorder(node.right)


def inorder(node):
    if node is None:
        return []
    return inorder(node.left) + [node.value] + inorder(node.right)


def postorder(node):
    if node is None:
        return []
    return postorder(node.left) + postorder(node.right) + [node.value]


print("前序：", preorder(root))   # ['A', 'B', 'D', 'E', 'C', 'F']
print("中序：", inorder(root))    # ['D', 'B', 'E', 'A', 'C', 'F']
print("后序：", postorder(root))  # ['D', 'E', 'B', 'F', 'C', 'A']
```

层序遍历需要借助**队列**（第 6 章学的结构）：

```python
from collections import deque


def level_order(root):
    if root is None:
        return []
    result = []
    queue = deque([root])
    while queue:
        node = queue.popleft()
        result.append(node.value)
        if node.left is not None:
            queue.append(node.left)
        if node.right is not None:
            queue.append(node.right)
    return result


print("层序：", level_order(root))  # ['A', 'B', 'C', 'D', 'E', 'F']
```

想按「每一层一组」输出，可以在每轮记录当前队列长度：

```python
def level_order_groups(root):
    if root is None:
        return []
    result = []
    queue = deque([root])
    while queue:
        level_size = len(queue)
        level = []
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.value)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
        result.append(level)
    return result


print(level_order_groups(root))
# [['A'], ['B', 'C'], ['D', 'E', 'F']]
```

## 8.5 树的高度与节点数

递归定义让这些计算非常自然：

- 树的高度 = 1 + max(左子树高度, 右子树高度)；
- 节点总数 = 1 + 左子树节点数 + 右子树节点数；
- 叶子数 = 左叶子数 + 右叶子数（自身是叶子时返回 1）。

```python
def height(node):
    if node is None:
        return 0
    return 1 + max(height(node.left), height(node.right))


def count_nodes(node):
    if node is None:
        return 0
    return 1 + count_nodes(node.left) + count_nodes(node.right)


def count_leaves(node):
    if node is None:
        return 0
    if node.left is None and node.right is None:
        return 1
    return count_leaves(node.left) + count_leaves(node.right)


print("高度：", height(root))         # 3
print("节点数：", count_nodes(root))  # 6
print("叶子数：", count_leaves(root)) # 3（D、E、F）
```

每个节点访问一次，复杂度都是 O(n)；递归深度等于树高，空间 O(h)。

## 8.6 完全二叉树的数组存储

完全二叉树可以不用指针，直接用数组按下标存：

```text
节点 i 的左孩子：2i + 1
节点 i 的右孩子：2i + 2
节点 i 的父节点：(i - 1) // 2
```

```text
        A(0)
       /    \
    B(1)    C(2)
    /  \      \
 D(3) E(4)   F(5)

数组：['A', 'B', 'C', 'D', 'E', 'F']
```

这种存储方式没有指针开销，按下标计算父子关系也很快，堆（第 10 章）正是靠它实现。

## 实战案例：文件目录树

**需求**：用树表示一个项目目录，递归打印成带缩进的树形结构，并统计文件数和文件夹数。

**思路**：目录天然是树——文件夹是内部节点，文件是叶子。Python 里可以用嵌套字典表示：键是名字，值是子字典；文件对应的值为 `None`。

```python
tree = {
    "project": {
        "README.md": None,
        "src": {
            "main.py": None,
            "utils": {
                "math.py": None,
                "text.py": None,
            },
        },
        "tests": {
            "test_main.py": None,
        },
    }
}


def print_tree(node, prefix=""):
    """递归打印目录树，用 ├── / └── 表示层级。"""
    entries = list(node.items())
    for i, (name, children) in enumerate(entries):
        is_last = i == len(entries) - 1
        connector = "└── " if is_last else "├── "
        print(prefix + connector + name)
        if children is not None:
            extension = "    " if is_last else "│   "
            print_tree(children, prefix + extension)


def count_items(node):
    """返回 (文件数, 文件夹数)。"""
    files = 0
    folders = 0
    for _, children in node.items():
        if children is None:
            files += 1
        else:
            folders += 1
            sub_files, sub_folders = count_items(children)
            files += sub_files
            folders += sub_folders
    return files, folders


print_tree(tree)
files, folders = count_items(tree["project"])
print(f"\n共 {folders} 个文件夹，{files} 个文件")
```

**运行结果**：

```text
└── project
    ├── README.md
    ├── src
    │   ├── main.py
    │   └── utils
    │       ├── math.py
    │       └── text.py
    └── tests
        └── test_main.py

共 3 个文件夹，5 个文件
```

这里统计的是根目录 `project` 内部的内容：3 个文件夹（src、utils、tests）和 5 个文件。如果想把根目录本身也算进去，在调用处把文件夹数加 1 即可。

**知识点复盘**：

| 操作 | 思路 | 复杂度 |
| --- | --- | --- |
| 打印树 | 前序遍历，进入子目录时增加缩进 | O(节点数) |
| 统计文件 | 叶子返回 1 | O(节点数) |
| 统计文件夹 | 有子节点就 +1 并递归 | O(节点数) |
| 表示方式 | 嵌套字典，天然对应树的层级 | 无指针开销 |

**小挑战**：给打印函数加上「只显示 `.py` 文件」的过滤；再写一个函数，返回从根到某个文件的最短路径。

## 8.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 忘记判断 `node is None` | `AttributeError` | 递归第一行先处理空节点 |
| 把层序遍历写成递归 | 顺序错乱 | 层序用队列迭代 |
| 混淆高度和深度 | 数字差 1 | 明确以边计还是以节点计 |
| 认为二叉树就是二叉搜索树 | 查找时用错性质 | BST 要求左小右大（第 9 章） |
| 递归太深 | `RecursionError` | 树退化成链表时改迭代 |
| 修改树时忘记接回返回值 | 子树丢失 | `node.left = insert(node.left, ...)` |

## 8.8 本章小结

- 树是一对多层级结构，n 个节点有 n-1 条边，没有环；
- 二叉树每个节点最多两个子节点，分左右；
- 前序、中序、后序用递归，层序用队列；
- 树的高度、节点数、叶子数都能用递归一行行写出来；
- 完全二叉树可用数组存储，父子下标可算；
- 目录结构是树最直观的现实映射。

## 8.9 练习

1. 用递归实现二叉树的前序、中序、后序遍历。
2. 求二叉树的最大深度。
3. 统计二叉树的叶子节点数。
4. 翻转二叉树（左右子树交换）。
5. 判断两棵二叉树是否完全相同。
6. 用层序遍历按层输出节点值。

## 参考答案

1. 见本章 8.4 的 `preorder`、`inorder`、`postorder`。

2.

```python
def max_depth(node):
    if node is None:
        return 0
    return 1 + max(max_depth(node.left), max_depth(node.right))
```

3.

```python
def count_leaves(node):
    if node is None:
        return 0
    if node.left is None and node.right is None:
        return 1
    return count_leaves(node.left) + count_leaves(node.right)
```

4.

```python
def invert_tree(node):
    if node is None:
        return None
    node.left, node.right = invert_tree(node.right), invert_tree(node.left)
    return node
```

5.

```python
def is_same(a, b):
    if a is None and b is None:
        return True
    if a is None or b is None:
        return False
    return (
        a.value == b.value
        and is_same(a.left, b.left)
        and is_same(a.right, b.right)
    )
```

6.

```python
from collections import deque


def level_order_groups(root):
    if root is None:
        return []
    result = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.value)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result
```
