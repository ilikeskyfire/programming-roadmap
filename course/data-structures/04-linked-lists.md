---
title: 第 4 章 链表
slug: data-structures-04-linked-lists
order: 4
estimated_hours: 8
tags: [线性结构, 链表, 指针]
---

# 第 4 章 链表

> 本章目标：理解「节点 + 指针」的存储方式，手写单链表和双链表，并用双链表实现浏览器前进后退。
>
> **打个比方**：数组是一排连号的储物柜，链表则像一场「寻宝游戏」——你手里只有第一张纸条，上面写着下一条线索放在哪。想找第 5 条线索，必须沿着前 4 条一条条走。好处是：想在中间插一条新线索，只要改一下上一张纸条的指向，不用挪动任何东西。
>
> 链表是树、图的基础，也是面试最爱考的结构之一。

## 4.1 为什么需要链表

数组有两个硬伤：

1. 中间插入删除要挪动大量元素，O(n)；
2. 静态数组容量固定，扩容要整体拷贝。

链表用「**每个节点额外记住下一个节点在哪**」的方式解决这两个问题：插入删除只改指针，O(1)（前提是已找到位置）；节点分散在内存各处，不需要连续空间。

代价是：**不能按下标直接访问**，找第 i 个元素必须从头走 i 步，O(n)。

## 4.2 节点与单链表

一个节点至少包含两部分：

- `value`：存的数据；
- `next`：指向下一个节点的引用，最后一个节点的 `next` 是 `None`。

```python
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next


# 手动串起三个节点：1 -> 2 -> 3 -> None
n3 = Node(3)
n2 = Node(2, n3)
n1 = Node(1, n2)

current = n1
while current is not None:
    print(current.value, end=" -> ")
    current = current.next
print("None")
```

输出：`1 -> 2 -> 3 -> None`。

## 4.3 手写单链表

我们封装一个 `LinkedList`，提供常用操作：

```python
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next


class LinkedList:
    def __init__(self):
        self.head = None
        self.size = 0

    def __len__(self):
        return self.size

    def __iter__(self):
        current = self.head
        while current is not None:
            yield current.value
            current = current.next

    def __repr__(self):
        return " -> ".join(str(v) for v in self) + " -> None"

    def push_front(self, value):
        self.head = Node(value, self.head)
        self.size += 1

    def push_back(self, value):
        node = Node(value)
        if self.head is None:
            self.head = node
        else:
            current = self.head
            while current.next is not None:
                current = current.next
            current.next = node
        self.size += 1

    def insert(self, index, value):
        if not 0 <= index <= self.size:
            raise IndexError("索引越界")
        if index == 0:
            self.push_front(value)
            return
        prev = self.head
        for _ in range(index - 1):
            prev = prev.next
        prev.next = Node(value, prev.next)
        self.size += 1

    def remove_at(self, index):
        if not 0 <= index < self.size:
            raise IndexError("索引越界")
        if index == 0:
            value = self.head.value
            self.head = self.head.next
        else:
            prev = self.head
            for _ in range(index - 1):
                prev = prev.next
            value = prev.next.value
            prev.next = prev.next.next
        self.size -= 1
        return value

    def find(self, value):
        for index, current in enumerate(self):
            if current == value:
                return index
        return -1


linked = LinkedList()
linked.push_back(1)
linked.push_back(2)
linked.push_back(3)
linked.push_front(0)
print(linked)              # 0 -> 1 -> 2 -> 3 -> None
linked.insert(2, 99)
print(linked)              # 0 -> 1 -> 99 -> 2 -> 3 -> None
print(linked.remove_at(2)) # 99
print(linked)              # 0 -> 1 -> 2 -> 3 -> None
print(linked.find(2))      # 2
```

## 4.4 指针操作的关键：先接新线，再断旧线

插入节点最容易出错的地方是**顺序**。假设要在 `prev` 之后插入 `node`：

正确的顺序是「先接新线，再断旧线」：

```text
node.next = prev.next    # 1. 新节点先指向原来的下一个
prev.next = node         # 2. 再把 prev 指向新节点
```

如果反着写：

```text
prev.next = node         # 先断了旧连接
node.next = prev.next    # 此时 prev.next 已经是 node，node.next 指向自己，形成环
```

结果是链表出现环，程序可能死循环。**画图 + 先接后断**，是链表操作的基本功。

## 4.5 反转链表

反转是链表的经典题，思路是「三个指针慢慢挪」：

```python
def reverse_list(head):
    prev = None
    current = head
    while current is not None:
        next_node = current.next   # 先保存下一个，防止丢失
        current.next = prev        # 当前节点反向指
        prev = current             # prev 前进
        current = next_node        # current 前进
    return prev                    # 新头节点


linked = LinkedList()
for x in [1, 2, 3, 4, 5]:
    linked.push_back(x)
linked.head = reverse_list(linked.head)
print(linked)   # 5 -> 4 -> 3 -> 2 -> 1 -> None
```

复杂度：时间 O(n)，空间 O(1)。**必须先把 `current.next` 存下来**，否则改完指向就找不到后面了。

## 4.6 双向链表

单链表只能往前走。如果经常需要「回到上一个」，就要给节点再加一个 `prev` 指针，形成**双向链表**：

```python
class DoubleNode:
    def __init__(self, value):
        self.value = value
        self.prev = None
        self.next = None
```

双向链表插入删除时要同时维护两个方向的指针，但换来的是 O(1) 的前后移动。浏览器的「前进 / 后退」就是典型场景。

## 4.7 循环链表

把最后一个节点的 `next` 指回第一个节点，就成了**循环链表**。它适合「轮流执行」的场景，比如任务轮转、约瑟夫环。遍历时不能再用 `while current is not None`，而要判断是否回到起点：

```python
def traverse_circular(head):
    if head is None:
        return []
    values = []
    current = head
    while True:
        values.append(current.value)
        current = current.next
        if current is head:
            break
    return values
```

## 4.8 数组 vs 链表

| 对比项 | 数组 | 链表 |
| --- | --- | --- |
| 按下标访问 | O(1) | O(n) |
| 头部插入删除 | O(n) | O(1) |
| 尾部追加 | 均摊 O(1) | O(1)（有尾指针）或 O(n) |
| 内存 | 连续，缓存友好 | 分散，额外存指针 |
| 扩容 | 需要拷贝 | 不需要，按需申请节点 |
| 适合场景 | 读多写少 | 频繁在中间增删 |

没有绝对的好坏，只有适不适合。**「频繁随机访问」选数组，「频繁插入删除」选链表。**

## 实战案例：浏览器前进后退

**需求**：实现一个简化版浏览器历史，支持：

- `visit(url)`：访问新页面；
- `back()`：后退一页，返回当前页面；
- `forward()`：前进一页，返回当前页面；
- `current`：查看当前页面。

**思路**：把历史记录串成双向链表，当前页面是一个游标。后退就是 `current = current.prev`，前进就是 `current = current.next`。从当前页访问新页面时，原来的「前进」历史作废（和真实浏览器一致）。

```python
class HistoryNode:
    def __init__(self, url):
        self.url = url
        self.prev = None
        self.next = None


class BrowserHistory:
    def __init__(self, homepage):
        self.current = HistoryNode(homepage)

    def visit(self, url):
        new_node = HistoryNode(url)
        # 新访问会清空当前节点之后的所有前进历史
        self.current.next = None
        new_node.prev = self.current
        self.current = new_node

    def back(self):
        if self.current.prev is not None:
            self.current = self.current.prev
        return self.current.url

    def forward(self):
        if self.current.next is not None:
            self.current = self.current.next
        return self.current.url

    def show_history(self):
        node = self.current
        while node.prev is not None:
            node = node.prev
        urls = []
        while node is not None:
            mark = "*" if node is self.current else " "
            urls.append(f"{mark}{node.url}")
            node = node.next
        print(" <- ".join(urls))


browser = BrowserHistory("home.com")
browser.visit("news.com")
browser.visit("sports.com")
browser.visit("tech.com")
browser.show_history()      # home.com <- news.com <- sports.com <- *tech.com

print("后退：", browser.back())      # sports.com
print("后退：", browser.back())      # news.com
print("前进：", browser.forward())   # sports.com

browser.visit("music.com")          # 清空 sports.com 之后的前进历史
browser.show_history()              # home.com <- news.com <- sports.com <- *music.com
print("前进：", browser.forward())   # music.com（没有更后面的页面，停在原地）
```

**运行结果**：

```text
home.com <- news.com <- sports.com <- *tech.com
后退： sports.com
后退： news.com
前进： sports.com
home.com <- news.com <- sports.com <- *music.com
前进： music.com
```

**知识点复盘**：

| 操作 | 做法 | 复杂度 |
| --- | --- | --- |
| `visit` | 新建节点，接在当前页后面，清空前进链 | O(1) |
| `back` | 走 `prev` | O(1) |
| `forward` | 走 `next` | O(1) |
| `show_history` | 先走到最左，再往右遍历 | O(历史长度) |

如果用 Python 列表实现，`visit` 会变成 `history.insert(index+1, url)`，最坏 O(n)；用双向链表则每次访问都是 O(1)。**这就是「选对结构」的价值。**

**小挑战**：给浏览器加一个「最多保存 100 条历史」的限制，超出时从最旧的记录开始删除。思考：双向链表删除最旧节点需要保留哪个指针？

## 4.9 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 插入时先断后接 | 链表断掉或成环 | 先保存 `next`，再改指针 |
| 忘记更新 `size` | 长度不对 | 每次增删后同步 |
| 删除头节点不特殊处理 | 崩溃或删错 | 单独判断 `index == 0` |
| 遍历用 `while current.next` | 漏掉最后一个节点 | 用 `while current is not None` |
| 双向链表只改了一个方向 | 反向遍历断掉 | `prev` 和 `next` 都要维护 |
| 返回反转后的头节点忘记接回 | 原链表不变 | `head = reverse_list(head)` |

## 4.10 本章小结

- 链表由节点组成，节点存数据和下一个节点的引用；
- 按下标访问 O(n)，已知位置插入删除 O(1)；
- 指针操作牢记「先接新线、再断旧线」；
- 反转链表用三个指针，时间 O(n)、空间 O(1)；
- 双链表多一个 `prev`，适合需要前后移动的场景；
- 数组和链表各有优势，按操作特点选择。

## 4.11 练习

1. 实现 `LinkedList.reverse()` 方法，把链表原地反转。
2. 写函数 `find_middle(head)`，返回链表的中间节点（快慢指针，只遍历一次）。
3. 写函数 `has_cycle(head)`，判断链表是否有环。
4. 合并两个有序链表，返回合并后的有序链表。
5. 用链表实现一个简单的「撤销 / 重做」功能（提示：可以借助两个栈，也可以自己设计）。
6. 说明为什么「已知前驱节点」时，单链表删除是 O(1)；如果只知道要删除的节点本身呢？

## 参考答案

1.

```python
def reverse(self):
    prev = None
    current = self.head
    while current is not None:
        next_node = current.next
        current.next = prev
        prev = current
        current = next_node
    self.head = prev
```

2.

```python
def find_middle(head):
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
    return slow
```

快指针每次走两步，慢指针走一步，快指针到尾时慢指针正好在中间。

3.

```python
def has_cycle(head):
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

4.

```python
def merge_sorted(a, b):
    dummy = Node(0)
    tail = dummy
    while a is not None and b is not None:
        if a.value <= b.value:
            tail.next = a
            a = a.next
        else:
            tail.next = b
            b = b.next
        tail = tail.next
    tail.next = a if a is not None else b
    return dummy.next
```

5. 思路：用两个栈 `undo` 和 `redo`。每次操作把操作压入 `undo`；撤销时从 `undo` 弹出并压入 `redo`；重做反之。新操作发生时清空 `redo`。

6. 删除已知前驱 `prev` 的节点，只需 `prev.next = prev.next.next`，O(1)。如果只知道待删节点 `node`，单链表无法直接找到前驱，需要从头部遍历，O(n)；一种技巧是把后继节点的值复制到当前节点再删后继，但要求节点不是尾节点。

## 4.12 链表操作速查图

```text
单链表插入（在 prev 后插入 node）：
  node.next = prev.next
  prev.next = node

单链表删除（删除 prev 后面的节点）：
  prev.next = prev.next.next

反转（三指针）：
  next_node = current.next
  current.next = prev
  prev = current
  current = next_node

快慢指针找中点：
  slow 走一步，fast 走两步
```
