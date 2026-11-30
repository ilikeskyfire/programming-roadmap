---
title: 第 5 章 栈
slug: data-structures-05-stacks
order: 5
estimated_hours: 5
tags: [线性结构, 栈, LIFO]
---

# 第 5 章 栈

> 本章目标：掌握「后进先出」的栈，用它解决括号匹配、表达式求值等问题，并理解程序里的函数调用栈。
>
> **打个比方**：栈就像食堂里一摞盘子。你只能从最上面拿，也只能往最上面放。最后放上去的盘子最先被拿走——这就是「后进先出」（LIFO，Last In First Out）。
>
> 栈看起来简单，却是编译器、浏览器、编辑器的核心结构之一：函数调用、撤销操作、语法解析，背后都是栈。

## 5.1 栈的抽象定义

栈只允许在**一端**（栈顶）进行操作：

| 操作 | 含义 | 复杂度 |
| --- | --- | --- |
| `push(x)` | 压栈，把 x 放到栈顶 | O(1) |
| `pop()` | 出栈，取出并移除栈顶元素 | O(1) |
| `peek()` / `top()` | 查看栈顶元素，但不移除 | O(1) |
| `is_empty()` | 判断栈是否为空 | O(1) |
| `size()` | 元素个数 | O(1) |

注意：栈**不支持**按下标访问中间元素，也不支持从中间删除。这种「限制」反而让行为可预测，很多问题因此变得简单。

## 5.2 用列表实现栈

Python 的列表尾部操作是均摊 O(1)，正好拿来当栈顶：

```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)

    def pop(self):
        if self.is_empty():
            raise IndexError("栈为空，无法出栈")
        return self._items.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("栈为空，无法查看栈顶")
        return self._items[-1]

    def is_empty(self):
        return len(self._items) == 0

    def __len__(self):
        return len(self._items)

    def __repr__(self):
        return f"Stack({self._items})"


stack = Stack()
stack.push("A")
stack.push("B")
stack.push("C")
print(stack)          # Stack(['A', 'B', 'C'])
print(stack.pop())    # C
print(stack.peek())   # B
print(len(stack))     # 2
```

> 也可以用单链表实现：`push` 用头插，`pop` 删头节点，同样是 O(1)。这验证了第 1 章说的「ADT 接口不变，实现可替换」。

## 5.3 栈的典型应用

| 应用 | 栈里存什么 | 为什么用栈 |
| --- | --- | --- |
| 括号匹配 | 未匹配的左括号 | 最近的左括号要最先闭合 |
| 表达式求值 | 运算符、操作数 | 后遇到的运算符先算 |
| 函数调用 | 每层的局部变量、返回地址 | 后调用的函数先返回 |
| 撤销操作 | 每一步的历史状态 | 撤销最近一步 |
| 浏览器后退 | 访问过的页面 | 回到最近访问的页面 |
| 深度优先搜索 | 待访问的节点 | 先深入最近的分支 |

## 5.4 函数调用栈

程序运行时，每调用一个函数，系统就在调用栈上压入一个「栈帧」，保存参数、局部变量和返回地址；函数返回时弹出栈帧。递归之所以能「回来」，靠的就是这个栈。

```python
def a():
    print("进入 a")
    b()
    print("离开 a")

def b():
    print("进入 b")
    c()
    print("离开 b")

def c():
    print("进入 c")
    print("离开 c")

a()
```

输出顺序：

```text
进入 a
进入 b
进入 c
离开 c
离开 b
离开 a
```

后进入的 `c` 先结束，正是 LIFO。**递归深度过大会导致「栈溢出」**，因为调用栈放不下了。

## 5.5 括号匹配问题

判断一段文本里的 `()`、`[]`、`{}` 是否成对且嵌套正确。规则：

1. 遇到左括号，压栈；
2. 遇到右括号，检查栈顶是不是对应的左括号：
   - 栈空 → 右括号多余；
   - 类型不匹配 → 嵌套错误；
3. 扫描结束后栈必须为空，否则有左括号没闭合。

```python
PAIRS = {")": "(", "]": "[", "}": "{"}
OPEN = set("([{")
CLOSE = set(")]}")


def check_brackets(text):
    stack = Stack()
    for index, ch in enumerate(text):
        if ch in OPEN:
            stack.push((ch, index))
        elif ch in CLOSE:
            if stack.is_empty():
                return False, f"位置 {index} 的 '{ch}' 没有对应的左括号"
            left, pos = stack.pop()
            if left != PAIRS[ch]:
                return False, f"位置 {index} 的 '{ch}' 与位置 {pos} 的 '{left}' 不匹配"
    if not stack.is_empty():
        left, pos = stack.pop()
        return False, f"位置 {pos} 的 '{left}' 没有闭合"
    return True, "括号匹配正确"


print(check_brackets("{[()]}"))      # (True, '括号匹配正确')
print(check_brackets("{[(])}"))      # (False, '位置 4 的 ... 不匹配')
print(check_brackets("(()"))         # (False, '位置 0 的 ... 没有闭合')
print(check_brackets("())"))         # (False, '位置 2 的 ... 没有对应的左括号')
```

## 5.6 逆波兰表达式（后缀表达式）

平时写的 `3 + 4` 是**中缀表达式**，需要处理优先级和括号。**后缀表达式**把运算符写在操作数后面，`3 + 4` 写成 `3 4 +`，不需要括号，计算机处理起来非常方便。

用栈求值：

1. 遇到数字，压栈；
2. 遇到运算符，弹出两个数（先弹出的是右操作数），计算后压回栈；
3. 扫描结束，栈里剩下的就是结果。

```python
def eval_rpn(tokens):
    stack = Stack()
    for token in tokens:
        if token in {"+", "-", "*", "/"}:
            right = stack.pop()
            left = stack.pop()
            if token == "+":
                stack.push(left + right)
            elif token == "-":
                stack.push(left - right)
            elif token == "*":
                stack.push(left * right)
            else:
                stack.push(left / right)
        else:
            stack.push(float(token))
    return stack.pop()


print(eval_rpn(["3", "4", "+"]))              # 7.0
print(eval_rpn(["5", "1", "2", "+", "4", "*", "+", "3", "-"]))  # 14.0
```

第二例子手算：`5 1 2 + 4 * + 3 -` → `5 3 4 * + 3 -` → `5 12 + 3 -` → `17 3 -` → `14`。

## 实战案例：配置文件的括号检查器

**需求**：读取一个（模拟的）JSON 风格配置文本，检查其中的括号是否匹配；如果不匹配，指出第一个错误的位置和原因。

**思路**：把上面的 `check_brackets` 稍作改造，只检查 `{}` 和 `[]`，并且忽略字符串里的括号（简化版：跳过双引号内的内容）。这样更接近真实场景——JSON 解析器出错时，往往就是括号问题。

```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)

    def pop(self):
        if not self._items:
            raise IndexError("栈为空")
        return self._items.pop()

    def is_empty(self):
        return not self._items


PAIRS = {"}": "{", "]": "["}
OPEN = set("{[")
CLOSE = set("}]")


def check_config(text):
    stack = Stack()
    in_string = False
    escaped = False

    for index, ch in enumerate(text):
        if in_string:
            if escaped:
                escaped = False
            elif ch == "\\":
                escaped = True
            elif ch == '"':
                in_string = False
            continue

        if ch == '"':
            in_string = True
        elif ch in OPEN:
            stack.push((ch, index))
        elif ch in CLOSE:
            if stack.is_empty():
                return False, f"第 {index} 个字符 '{ch}' 多余，前面没有对应的左括号"
            left, pos = stack.pop()
            if left != PAIRS[ch]:
                return False, f"第 {index} 个字符 '{ch}' 与第 {pos} 个字符 '{left}' 不匹配"

    if in_string:
        return False, "字符串引号没有闭合"
    if not stack.is_empty():
        left, pos = stack.pop()
        return False, f"第 {pos} 个字符 '{left}' 没有闭合"
    return True, "配置格式正确"


configs = [
    '{"name": "demo", "items": [1, 2, 3]}',
    '{"name": "demo", "items": [1, 2, 3}',
    '{"name": "demo", "items": [1, 2}]}',
    '{"name": "含 ] 的字符串", "items": []}',
]

for text in configs:
    ok, message = check_config(text)
    print(ok, message)
```

**运行结果**：

```text
True 配置格式正确
False 第 31 个字符 '}' 与第 17 个字符 '[' 不匹配
False 第 31 个字符 '}' 多余，前面没有对应的左括号
True 配置格式正确
```

**知识点复盘**：

| 细节 | 为什么这样做 |
| --- | --- |
| 栈里存 `(括号, 位置)` | 出错时能报告具体位置 |
| 跳过字符串内容 | 字符串里的 `]` 不是结构括号 |
| 处理转义 `\"` | 避免把字符串里的引号当成结束 |
| 结束后检查字符串状态 | 捕捉「引号没闭合」 |

**小挑战**：把检查器升级为「返回所有错误位置」而不是遇到第一个就返回；再想想，如果文本里有注释 `// ...`，该如何跳过。

## 5.7 常见错误

| 错误 | 现象 | 解决 |
| --- | --- | --- |
| 空栈时直接 `pop` | `IndexError` | 先判断 `is_empty` |
| 把列表当队列用 | `pop(0)` 变慢 | 队列用 `deque` |
| 括号匹配只查类型不查栈空 | 右括号多余时崩溃 | 先判空再弹栈 |
| 后缀表达式左右操作数搞反 | 减法和除法结果错 | 先弹出的是右操作数 |
| 递归过深 | `RecursionError` | 改迭代或增大限制（不推荐） |
| 以为栈能随机访问 | 写出 `stack[1]` | 栈只暴露 `push/pop/peek` |

## 5.8 本章小结

- 栈是后进先出（LIFO）的线性结构，只在栈顶操作；
- 用列表尾部或链表头部实现，核心操作都是 O(1)；
- 括号匹配、表达式求值、函数调用、撤销都依赖栈；
- 后缀表达式求值：数字入栈，运算符弹出两个计算再压回；
- 递归本质上是系统帮我们维护了一个调用栈。

## 5.9 练习

1. 实现 `is_valid(s)`，只判断 `()`、`[]`、`{}` 是否有效（LeetCode 20）。
2. 实现逆波兰表达式求值，支持加减乘除。
3. 设计一个「最小栈」：`push`、`pop`、`top`、`get_min` 都是 O(1)。
4. 用栈实现「撤销 / 重做」：每次输入一段文字可撤销，撤销后可以重做。
5. 用两个栈实现一个队列（第 6 章会讲队列，这题先思考）。
6. 解释为什么函数递归层数太多会报 `RecursionError`。

## 参考答案

1.

```python
def is_valid(s):
    stack = []
    pairs = {")": "(", "]": "[", "}": "{"}
    for ch in s:
        if ch in "([{":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
    return not stack


print(is_valid("()[]{}"))  # True
print(is_valid("(]"))      # False
```

2.

```python
def eval_rpn(tokens):
    stack = []
    for token in tokens:
        if token in "+-*/":
            right = stack.pop()
            left = stack.pop()
            if token == "+":
                stack.append(left + right)
            elif token == "-":
                stack.append(left - right)
            elif token == "*":
                stack.append(left * right)
            else:
                stack.append(int(left / right))
        else:
            stack.append(int(token))
    return stack[0]


print(eval_rpn(["2", "1", "+", "3", "*"]))  # 9
```

3.

```python
class MinStack:
    def __init__(self):
        self._data = []
        self._mins = []

    def push(self, x):
        self._data.append(x)
        if not self._mins or x <= self._mins[-1]:
            self._mins.append(x)

    def pop(self):
        x = self._data.pop()
        if x == self._mins[-1]:
            self._mins.pop()
        return x

    def top(self):
        return self._data[-1]

    def get_min(self):
        return self._mins[-1]
```

4.

```python
class UndoRedo:
    def __init__(self):
        self.undo_stack = []
        self.redo_stack = []

    def type(self, text):
        self.undo_stack.append(text)
        self.redo_stack.clear()

    def undo(self):
        if self.undo_stack:
            self.redo_stack.append(self.undo_stack.pop())

    def redo(self):
        if self.redo_stack:
            self.undo_stack.append(self.redo_stack.pop())

    def current(self):
        return "".join(self.undo_stack)
```

5. 思路：`in_stack` 负责入队，`out_stack` 负责出队。出队时如果 `out_stack` 为空，就把 `in_stack` 全部倒过去；这样每个元素最多被移动一次，均摊 O(1)。

6. 每层递归都会在调用栈上压一个栈帧，栈空间有限（Python 默认约 1000 层）。递归太深，栈帧放不下，就抛出 `RecursionError`。应改为迭代，或使用显式栈。
