---
title: 第 3 章 数组与动态数组
slug: data-structures-03-arrays
order: 3
estimated_hours: 6
tags: [线性结构, 数组, 扩容]
---

# 第 3 章 数组与动态数组

> 本章目标：理解数组为什么能「一步跳到任意位置」，亲手实现一个会自动扩容的动态数组，并用它做一个通讯录。
>
> **打个比方**：数组像一排连号的储物柜。柜子编号 0、1、2……连续排列，只要知道编号，走几步就能直接打开。而链表像一群人，每人手里写着下一个人在哪，想找第 5 个人必须一个个问过去。这一章先看储物柜，下一章再看人群。
>
> 数组是最基础的结构，Python 的 `list`、字符串、`range` 底层都和它有关。

## 3.1 数组的本质：连续内存

数组把元素放在**一段连续的内存**里，每个元素占同样大小的空间。第一个元素的地址叫**基地址**，第 i 个元素的地址可以算出来：

```text
地址(i) = 基地址 + i × 每个元素的大小
```

这就是数组能 O(1) 随机访问的原因：不需要从头找，直接算地址。

用 Python 的 `list` 感受一下下标访问：

```python
numbers = [10, 20, 30, 40, 50]
print(numbers[0])    # 10
print(numbers[4])    # 50
print(numbers[-1])   # 50，负下标从末尾数
```

> 严格说，Python 的 `list` 存的是元素的引用（指针），不是元素本身，但「连续存放 + 下标计算」的思路是一样的。

## 3.2 数组的三种基本操作

| 操作 | 复杂度 | 原因 |
| --- | --- | --- |
| 按下标访问 `a[i]` | O(1) | 地址直接算出来 |
| 尾部追加 `append` | 均摊 O(1) | 有空间就直接放 |
| 中间插入 / 删除 | O(n) | 后面的元素要整体挪动 |

插入为什么慢？看下面这次插入：

```text
原数组：[10, 20, 30, 40, _]
在下标 1 插入 15：
  → 40 右移一格
  → 30 右移一格
  → 20 右移一格
  → 放入 15
结果：[10, 15, 20, 30, 40]
```

插入位置越靠前，需要挪动的元素越多，最坏 O(n)。

## 3.3 手写动态数组

Python 的 `list` 会自动扩容，但它是怎么做到的？我们自己实现一个 `DynamicArray`，把「扩容」这件事摊开来看。

核心思路：

1. 内部维护一个固定容量的底层列表 `_data`；
2. 再维护一个「实际用了多少格」的 `_size`；
3. 存满了就申请一个**两倍大**的新空间，把旧数据搬过去；
4. 删除元素时，把后面的元素往前挪。

```python
class DynamicArray:
    def __init__(self, capacity=2):
        if capacity <= 0:
            raise ValueError("容量必须为正数")
        self._capacity = capacity
        self._size = 0
        self._data = [None] * capacity

    def __len__(self):
        return self._size

    def __getitem__(self, index):
        if not 0 <= index < self._size:
            raise IndexError("索引越界")
        return self._data[index]

    def __setitem__(self, index, value):
        if not 0 <= index < self._size:
            raise IndexError("索引越界")
        self._data[index] = value

    def append(self, value):
        if self._size == self._capacity:
            self._resize(self._capacity * 2)
        self._data[self._size] = value
        self._size += 1

    def insert(self, index, value):
        if not 0 <= index <= self._size:
            raise IndexError("索引越界")
        if self._size == self._capacity:
            self._resize(self._capacity * 2)
        for i in range(self._size, index, -1):
            self._data[i] = self._data[i - 1]
        self._data[index] = value
        self._size += 1

    def pop(self, index=-1):
        if self._size == 0:
            raise IndexError("数组为空")
        if index < 0:
            index += self._size
        if not 0 <= index < self._size:
            raise IndexError("索引越界")
        value = self._data[index]
        for i in range(index, self._size - 1):
            self._data[i] = self._data[i + 1]
        self._data[self._size - 1] = None
        self._size -= 1
        return value

    def _resize(self, new_capacity):
        new_data = [None] * new_capacity
        for i in range(self._size):
            new_data[i] = self._data[i]
        self._data = new_data
        self._capacity = new_capacity

    def __repr__(self):
        items = ", ".join(repr(self._data[i]) for i in range(self._size))
        return f"DynamicArray([{items}])"


arr = DynamicArray()
for x in [1, 2, 3]:
    arr.append(x)
print(arr)            # DynamicArray([1, 2, 3])
arr.insert(1, 99)
print(arr)            # DynamicArray([1, 99, 2, 3])
print(arr.pop())      # 3
print(arr)            # DynamicArray([1, 99, 2])
```

## 3.4 扩容与均摊复杂度

每次满了就「翻倍」，这是关键设计。假设从容量 2 开始，append 16 个元素：

| 当前容量 | 触发扩容的 append | 搬运元素数 |
| --- | --- | --- |
| 2 | 第 3 次 | 2 |
| 4 | 第 5 次 | 4 |
| 8 | 第 9 次 | 8 |
| 16 | 第 17 次 | 16 |

搬运总数是 `2 + 4 + 8 + 16 + … < 2n`。也就是说，n 次 append 的总搬运次数不超过 2n 次，均摊到每次约 2 次——这就是第 2 章说的**均摊 O(1)**。

如果每次只扩容 1 格，那么每次 append 都要搬 n 个元素，总成本变成 O(n²)。**扩容倍数决定了均摊效率**，这也是 Python 官方实现每次大约扩 1.125 倍并加常数、Java 的 `ArrayList` 扩 1.5 倍的原因——在空间浪费和拷贝成本之间取平衡。

## 3.5 二维数组

数组可以嵌套，形成二维表格。游戏棋盘、矩阵、座位表都用它：

```python
# 3 行 4 列的座位表，0 表示空位，1 表示已选
seats = [
    [0, 0, 0, 0],
    [0, 1, 0, 0],
    [0, 0, 0, 1],
]

print(seats[1][1])   # 1
seats[0][2] = 1      # 选中第 1 行第 3 个座位

for row in seats:
    print(row)
```

**常见坑**：用 `[[0] * 4] * 3` 创建二维数组，三行会指向同一个列表，改一行全变。正确写法是推导式：

```python
# 错误：三行是同一个对象
bad = [[0] * 4] * 3
bad[0][0] = 1
print(bad)    # [[1, 0, 0, 0], [1, 0, 0, 0], [1, 0, 0, 0]]

# 正确：每行独立创建
good = [[0] * 4 for _ in range(3)]
good[0][0] = 1
print(good)   # [[1, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
```

## 3.6 数组的优缺点

| 优点 | 缺点 |
| --- | --- |
| 下标访问 O(1) | 中间插入删除 O(n) |
| 内存连续，缓存友好，遍历快 | 需要提前预估容量（静态数组） |
| 实现简单，几乎所有语言原生支持 | 扩容有拷贝成本 |

**适用场景**：频繁按下标读取、很少在中间增删，比如成绩表、像素数据、查找表。

## 实战案例：用动态数组做通讯录

**需求**：实现一个通讯录，支持添加联系人、按姓名查找、按姓名删除、列出全部联系人。底层用我们刚写的 `DynamicArray` 存联系人，不允许直接用 Python 的 `list` 做主体存储。

**思路**：每个联系人用字典表示；查找和删除都需要从头遍历——这正是数组的短板，但也说明了一个事实：**数组适合「读多写少、按下标访问」**。等第 7 章学了哈希表，我们会把这个通讯录升级成 O(1) 查找。

```python
class DynamicArray:
    """为方便单文件运行，这里重复放一份最简版。"""
    def __init__(self, capacity=2):
        self._capacity = capacity
        self._size = 0
        self._data = [None] * capacity

    def __len__(self):
        return self._size

    def __getitem__(self, index):
        if not 0 <= index < self._size:
            raise IndexError("索引越界")
        return self._data[index]

    def append(self, value):
        if self._size == self._capacity:
            self._resize(self._capacity * 2)
        self._data[self._size] = value
        self._size += 1

    def remove_at(self, index):
        for i in range(index, self._size - 1):
            self._data[i] = self._data[i + 1]
        self._data[self._size - 1] = None
        self._size -= 1

    def _resize(self, new_capacity):
        new_data = [None] * new_capacity
        for i in range(self._size):
            new_data[i] = self._data[i]
        self._data = new_data
        self._capacity = new_capacity


class ContactBook:
    def __init__(self):
        self._contacts = DynamicArray()

    def add(self, name, phone):
        self._contacts.append({"name": name, "phone": phone})
        print(f"已添加：{name}")

    def find(self, name):
        for i in range(len(self._contacts)):
            contact = self._contacts[i]
            if contact["name"] == name:
                return i, contact
        return -1, None

    def remove(self, name):
        index, _ = self.find(name)
        if index == -1:
            print(f"未找到：{name}")
            return
        self._contacts.remove_at(index)
        print(f"已删除：{name}")

    def show_all(self):
        if len(self._contacts) == 0:
            print("通讯录为空")
            return
        print(f"共 {len(self._contacts)} 位联系人：")
        for i in range(len(self._contacts)):
            contact = self._contacts[i]
            print(f"  {i + 1}. {contact['name']}  {contact['phone']}")


book = ContactBook()
book.add("张三", "13800000001")
book.add("李四", "13900000002")
book.add("王五", "13700000003")

book.show_all()

index, contact = book.find("李四")
print(f"查找李四：下标 {index}，电话 {contact['phone']}")

book.remove("张三")
book.show_all()
```

**运行结果**：

```text
已添加：张三
已添加：李四
已添加：王五
共 3 位联系人：
  1. 张三  13800000001
  2. 李四  13900000002
  3. 王五  13700000003
查找李四：下标 1，电话 13900000002
已删除：张三
共 2 位联系人：
  1. 李四  13900000002
  2. 王五  13700000003
```

**知识点复盘**：

| 操作 | 实现方式 | 复杂度 |
| --- | --- | --- |
| 添加 | 追加到末尾 | 均摊 O(1) |
| 查找 | 从头遍历比较 | O(n) |
| 删除 | 先查 O(n)，再挪动 O(n) | O(n) |
| 显示 | 遍历一遍 | O(n) |

**小挑战**：把 `find` 改成按电话号码查找，再想想：如果通讯录有 1 万条，用户最常做的是「按姓名查找」，你会怎么改结构？（提示：字典）

## 3.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 用 `[[0] * n] * m` 建二维数组 | 改一格全变 | 用 `[[0] * n for _ in range(m)]` |
| 删除时下标越界 | `IndexError` | 先判断下标范围 |
| 删除后忘记更新 `_size` | 长度不对、残留数据 | 删除后 `_size -= 1` |
| 扩容扩容 1 格 | 大量拷贝，退化成 O(n²) | 按倍数扩容 |
| 认为 `insert(0, x)` 很快 | 数据多时明显卡 | 头部频繁插入考虑 `deque` 或链表 |
| 遍历时删除元素 | 漏掉元素 | 倒序删除或遍历副本 |

## 3.8 本章小结

- 数组靠连续内存和地址计算实现 O(1) 下标访问；
- 中间插入删除要挪动元素，O(n)；
- 动态数组通过「按倍数扩容 + 拷贝」实现均摊 O(1) 的尾部追加；
- 二维数组要用推导式创建，避免共享行对象；
- 数组适合读多写少、按下标访问的场景。

## 3.9 练习

1. 给 `DynamicArray` 增加 `index_of(value)` 方法，返回第一个匹配值的下标，找不到返回 -1。
2. 给 `DynamicArray` 增加 `extend(iterable)` 方法，一次性追加多个元素，思考如何避免多次扩容。
3. 写函数 `reverse_in_place(arr)`，不借助额外数组，原地反转数组，并说明复杂度。
4. 用二维数组打印一个 5×5 的乘法表。
5. 思考：为什么 Python 的 `list.insert(0, x)` 很慢？有什么替代方案？
6. 实现 `DynamicArray.pop(index)`，要求正确处理负下标和越界。

## 参考答案

1.

```python
def index_of(self, value):
    for i in range(self._size):
        if self._data[i] == value:
            return i
    return -1
```

2.

```python
def extend(self, iterable):
    items = list(iterable)
    needed = self._size + len(items)
    if needed > self._capacity:
        new_capacity = self._capacity
        while new_capacity < needed:
            new_capacity *= 2
        self._resize(new_capacity)
    for item in items:
        self._data[self._size] = item
        self._size += 1
```

3.

```python
def reverse_in_place(arr):
    left, right = 0, len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
```

时间 O(n)，空间 O(1)。

4.

```python
for i in range(1, 6):
    row = []
    for j in range(1, 6):
        row.append(i * j)
    print(row)
```

5. `insert(0, x)` 要把所有元素后移一位，O(n)。头部频繁插入可以用 `collections.deque` 的 `appendleft`（O(1)），或用链表。

6.

```python
def pop(self, index=-1):
    if self._size == 0:
        raise IndexError("数组为空")
    if index < 0:
        index += self._size
    if not 0 <= index < self._size:
        raise IndexError("索引越界")
    value = self._data[index]
    for i in range(index, self._size - 1):
        self._data[i] = self._data[i + 1]
    self._data[self._size - 1] = None
    self._size -= 1
    return value
```
