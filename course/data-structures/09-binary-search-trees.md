---
title: 第 9 章 二叉搜索树与平衡树入门
slug: data-structures-09-binary-search-trees
order: 9
estimated_hours: 8
tags: [树, 二叉搜索树, AVL]
---

# 第 9 章 二叉搜索树与平衡树入门

> 本章目标：掌握二叉搜索树「左小右大」的性质，实现查找、插入、删除和范围查询，并理解它为什么会退化成链表、平衡树如何补救。
>
> **打个比方**：二叉搜索树像一本会自动分栏的字典。查一个词时，先看中间，比它小就翻左半本，比它大就翻右半本，每次排除一半。但如果每次插入都往同一侧挤，这本字典就变成了一条长长的清单，翻起来又慢回去了——这就是「不平衡」。
>
> 二叉搜索树是 `set`、`map`、数据库索引的思想源头，也是面试高频考点。

## 9.1 二叉搜索树的性质

**二叉搜索树（BST，Binary Search Tree）** 满足：

- 左子树所有节点的键都**小于**根节点的键；
- 右子树所有节点的键都**大于**根节点的键；
- 左右子树本身也都是二叉搜索树。

```text
          8
        /   \
       3     10
      / \      \
     1   6      14
        / \     /
       4   7   13
```

关键推论：**中序遍历 BST，得到的键序列一定是从小到大有序的。** 这是判断一棵树是不是 BST 的常用方法。

## 9.2 查找

从根开始，比当前节点小就往左，大就往右，相等就找到：

```python
class BSTNode:
    def __init__(self, key, value=None):
        self.key = key
        self.value = value
        self.left = None
        self.right = None


def search(root, key):
    node = root
    while node is not None:
        if key == node.key:
            return node
        node = node.left if key < node.key else node.right
    return None
```

每次比较排除一半，平均复杂度 **O(log n)**；如果树退化成一条链，最坏 **O(n)**。

## 9.3 插入

插入时沿查找路径走到空位，把新节点挂上去：

```python
def insert(root, key, value=None):
    if root is None:
        return BSTNode(key, value)
    if key < root.key:
        root.left = insert(root.left, key, value)
    elif key > root.key:
        root.right = insert(root.right, key, value)
    else:
        root.value = value      # 键已存在，更新值
    return root
```

注意 `root.left = insert(root.left, ...)`：递归返回的新子树必须接回父节点，否则插入丢失。

## 9.4 删除（最复杂的一步）

删除分三种情况：

1. **删除叶子**：直接删，父节点对应指针置 `None`；
2. **只有一个孩子**：用孩子顶替自己；
3. **有两个孩子**：找到右子树的**最小节点**（中序后继），用它替换当前键值，再递归删除那个后继。

```python
def delete(root, key):
    if root is None:
        return None
    if key < root.key:
        root.left = delete(root.left, key)
    elif key > root.key:
        root.right = delete(root.right, key)
    else:
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left
        successor = root.right
        while successor.left is not None:
            successor = successor.left
        root.key, root.value = successor.key, successor.value
        root.right = delete(root.right, successor.key)
    return root
```

为什么用右子树最小值？因为它比左子树所有节点都大、比右子树其余节点都小，替换后仍满足 BST 性质。

## 9.5 中序遍历与范围查询

```python
def inorder(root):
    if root is None:
        return []
    return inorder(root.left) + [root.key] + inorder(root.right)
```

范围查询 `[low, high]` 可以剪枝：如果当前键已经大于 high，右子树不用看；小于 low，左子树不用看。这样平均只需访问 O(log n + k) 个节点（k 为结果数），而不是全树 O(n)。

```python
def range_query(root, low, high, result=None):
    if result is None:
        result = []
    if root is None:
        return result
    if low < root.key:
        range_query(root.left, low, high, result)
    if low <= root.key <= high:
        result.append(root.key)
    if root.key < high:
        range_query(root.right, low, high, result)
    return result
```

## 9.6 退化成链表的问题

如果按 1, 2, 3, 4, 5 的顺序插入：

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
```

树变成了一条向右的链，查找、插入、删除全部退化为 **O(n)**。有序数据插入普通 BST 是最坏情况。

## 9.7 平衡树入门：AVL 与红黑树

为了让树保持「矮胖」，人们发明了**自平衡二叉搜索树**。最常见两种：

| 类型 | 平衡条件 | 特点 |
| --- | --- | --- |
| AVL 树 | 每个节点左右子树高度差不超过 1 | 查找最快，但插入删除旋转较多 |
| 红黑树 | 用颜色约束近似平衡 | 插入删除旋转少，工程上更常用（如 Java `TreeMap`、C++ `std::map`） |

**AVL 的平衡因子** = 左子树高度 − 右子树高度，只能是 -1、0、1。插入后如果变成 2 或 -2，就通过**旋转**调整：

```text
LL 型（左左）：右旋一次
      z                y
     /                / \
    y        →       x   z
   /
  x

RR 型（右右）：左旋一次
  z                    y
   \                  / \
    y        →       z   x
     \
      x

LR 型（左右）：先对左孩子左旋，再对自己右旋
RL 型（右左）：先对右孩子右旋，再对自己左旋
```

AVL 的完整实现代码量较大，本章不要求手写，但必须理解：**旋转不破坏中序顺序，只是把树压矮**。Python 标准库没有内置平衡树；需要有序容器时，可用第三方库 `sortedcontainers`，或自己实现。

## 实战案例：学生成绩查询系统

**需求**：录入学生成绩（允许同分），支持：

- 按分数精确查询学生；
- 查询某个分数区间内的所有学生；
- 输出所有成绩（从低到高）；
- 查询最低分和最高分；
- 删除某个分数。

**思路**：用分数当键、学生名单当值。同分的学生放进同一个节点的列表。BST 的中序遍历天然有序，范围查询还能剪枝。

```python
class BSTNode:
    def __init__(self, key, values):
        self.key = key
        self.values = values      # 同分学生名单
        self.left = None
        self.right = None


class ScoreTree:
    def __init__(self):
        self.root = None

    def insert(self, score, name):
        self.root = self._insert(self.root, score, name)

    def _insert(self, node, score, name):
        if node is None:
            return BSTNode(score, [name])
        if score < node.key:
            node.left = self._insert(node.left, score, name)
        elif score > node.key:
            node.right = self._insert(node.right, score, name)
        else:
            node.values.append(name)      # 同分，追加到名单
        return node

    def search(self, score):
        node = self.root
        while node is not None:
            if score == node.key:
                return node.values
            node = node.left if score < node.key else node.right
        return []

    def range_query(self, low, high):
        result = []
        self._range(self.root, low, high, result)
        return result

    def _range(self, node, low, high, result):
        if node is None:
            return
        if low < node.key:
            self._range(node.left, low, high, result)
        if low <= node.key <= high:
            result.append((node.key, node.values))
        if node.key < high:
            self._range(node.right, low, high, result)

    def inorder(self):
        result = []
        self._inorder(self.root, result)
        return result

    def _inorder(self, node, result):
        if node is None:
            return
        self._inorder(node.left, result)
        result.append((node.key, node.values))
        self._inorder(node.right, result)

    def min_score(self):
        node = self.root
        if node is None:
            return None
        while node.left is not None:
            node = node.left
        return node.key

    def max_score(self):
        node = self.root
        if node is None:
            return None
        while node.right is not None:
            node = node.right
        return node.key

    def delete(self, score):
        self.root = self._delete(self.root, score)

    def _delete(self, node, score):
        if node is None:
            return None
        if score < node.key:
            node.left = self._delete(node.left, score)
        elif score > node.key:
            node.right = self._delete(node.right, score)
        else:
            if node.left is None:
                return node.right
            if node.right is None:
                return node.left
            successor = node.right
            while successor.left is not None:
                successor = successor.left
            node.key, node.values = successor.key, successor.values
            node.right = self._delete(node.right, successor.key)
        return node


records = [
    ("张三", 92), ("李四", 78), ("王五", 85),
    ("赵六", 92), ("钱七", 60), ("孙八", 78),
    ("周九", 99), ("吴十", 85),
]

tree = ScoreTree()
for name, score in records:
    tree.insert(score, name)

print("精确查询 85：", tree.search(85))
print("区间 80~92：", tree.range_query(80, 92))
print("最低分：", tree.min_score(), "最高分：", tree.max_score())
print("全部成绩（中序）：", tree.inorder())

tree.delete(78)
print("删除 78 后：", tree.inorder())
```

**运行结果**：

```text
精确查询 85： ['王五', '吴十']
区间 80~92： [(85, ['王五', '吴十']), (92, ['张三', '赵六'])]
最低分： 60 最高分： 99
全部成绩（中序）： [(60, ['钱七']), (78, ['李四', '孙八']), (85, ['王五', '吴十']), (92, ['张三', '赵六']), (99, ['周九'])]
删除 78 后： [(60, ['钱七']), (85, ['王五', '吴十']), (92, ['张三', '赵六']), (99, ['周九'])]
```

**知识点复盘**：

| 操作 | 做法 | 平均复杂度 | 最坏 |
| --- | --- | --- | --- |
| 插入 | 沿路径找到空位 | O(log n) | O(n) |
| 精确查找 | 二分式下行 | O(log n) | O(n) |
| 范围查询 | 中序 + 剪枝 | O(log n + k) | O(n) |
| 最小值 / 最大值 | 一直往左 / 往右 | O(log n) | O(n) |
| 删除 | 分三种情况处理 | O(log n) | O(n) |

**小挑战**：把「值」改成单个学生，当同分时在节点里维护一个列表；再扩展一个「查询排名第 k 的学生」功能（提示：在节点里记录子树大小）。

## 9.8 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 插入时忘记接回子树 | 数据丢失 | `node.left = insert(...)` |
| 删除两孩子节点时直接置空 | 子树丢失 | 用中序后继替换 |
| 比较的是 value 而不是 key | 结构错乱 | 始终比较键 |
| 有序数据依次插入 | 退化成链表 | 随机化或使用平衡树 |
| 范围查询全树遍历 | 慢 | 按 low/high 剪枝 |
| 认为中序遍历结果可能无序 | 判断 BST 出错 | 中序有序是 BST 的充要条件之一 |

## 9.9 本章小结

- BST 满足左小右大，中序遍历得到有序序列；
- 查找、插入沿路径下行，平均 O(log n)；
- 删除分叶子、单孩子、双孩子三种情况，双孩子用中序后继替换；
- 有序插入会让 BST 退化成链表，最坏 O(n)；
- AVL、红黑树通过旋转保持平衡，把最坏拉回 O(log n)；
- 范围查询利用 BST 性质剪枝，不必遍历全树。

## 9.10 练习

1. 实现 BST 的插入与查找（不允许重复键时可覆盖）。
2. 实现删除，覆盖三种情况。
3. 判断一棵二叉树是否为合法的 BST。
4. 求 BST 中第 k 小的元素。
5. 在 BST 中查找最接近目标值的节点。
6. 用有序列表 `[1, 2, 3, 4, 5]` 依次插入 BST，画出结构并说明复杂度。

## 参考答案

1.

```python
def insert(root, key):
    if root is None:
        return BSTNode(key)
    if key < root.key:
        root.left = insert(root.left, key)
    elif key > root.key:
        root.right = insert(root.right, key)
    return root


def search(root, key):
    while root is not None:
        if key == root.key:
            return True
        root = root.left if key < root.key else root.right
    return False
```

2. 见本章 9.4 的 `delete`。

3.

```python
def is_valid_bst(root, low=float("-inf"), high=float("inf")):
    if root is None:
        return True
    if not (low < root.key < high):
        return False
    return (
        is_valid_bst(root.left, low, root.key)
        and is_valid_bst(root.right, root.key, high)
    )
```

4.

```python
def kth_smallest(root, k):
    stack = []
    node = root
    while stack or node is not None:
        while node is not None:
            stack.append(node)
            node = node.left
        node = stack.pop()
        k -= 1
        if k == 0:
            return node.key
        node = node.right
    return None
```

5.

```python
def closest_value(root, target):
    closest = root.key
    node = root
    while node is not None:
        if abs(node.key - target) < abs(closest - target):
            closest = node.key
        if target < node.key:
            node = node.left
        elif target > node.key:
            node = node.right
        else:
            return target
    return closest
```

6. 结构是一条向右的链 `1 -> 2 -> 3 -> 4 -> 5`，高度 5。查找、插入、删除都退化为 O(n)。解决办法：插入前打乱顺序，或使用 AVL / 红黑树等平衡结构。
