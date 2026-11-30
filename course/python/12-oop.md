---
title: 第 12 章 面向对象编程
slug: python-12-oop
order: 12
estimated_hours: 8
tags: [面向对象, 类, 继承]
---

# 第 12 章 面向对象编程

> 本章目标：用类和对象组织复杂程序，掌握封装、继承、多态与常见魔术方法。
>
> **打个比方**：类像饼干模具，对象像压出来的一块块饼干。模具决定形状，每块饼干又可以有自己的花纹（属性）。
>
> 面向对象不是为了「显得高级」，而是当程序里出现「用户、订单、商品」这些角色时，能把数据和操作它们的方法放在一起。

## 12.1 类与对象

类是模板，对象是按模板创建的实例：

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        return f"{self.name}：汪汪！"


dog = Dog("旺财", 3)
print(dog.name)      # 旺财
print(dog.bark())    # 旺财：汪汪！
```

- `__init__` 是构造方法，创建对象时自动调用；
- `self` 指向当前实例，必须是方法的第一个参数；
- 实例属性在 `__init__` 中用 `self.xxx` 定义。

## 12.2 实例属性与类属性

```python
class Dog:
    species = "犬科"          # 类属性，所有实例共享

    def __init__(self, name):
        self.name = name       # 实例属性，每个对象独立


a = Dog("旺财")
b = Dog("大黄")
print(a.species, b.species)    # 犬科 犬科
print(a.name, b.name)          # 旺财 大黄
```

不要在类属性里放可变对象：

```python
class Bad:
    items = []        # 所有实例共享同一个列表

class Good:
    def __init__(self):
        self.items = []
```

## 12.3 方法、属性与封装

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self._balance = balance       # 约定：下划线表示内部使用

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("存款金额必须为正")
        self._balance += amount

    def withdraw(self, amount):
        if amount > self._balance:
            raise ValueError("余额不足")
        self._balance -= amount

    @property
    def balance(self):
        return self._balance


account = BankAccount("Alice", 100)
account.deposit(50)
print(account.balance)      # 150
account.withdraw(30)
print(account.balance)      # 120
```

`@property` 让方法像属性一样访问，同时可以在内部做校验。

## 12.4 继承与多态

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."


class Dog(Animal):
    def speak(self):
        return f"{self.name}：汪汪"


class Cat(Animal):
    def speak(self):
        return f"{self.name}：喵喵"


animals = [Dog("旺财"), Cat("咪咪")]
for animal in animals:
    print(animal.speak())
```

子类重写父类方法即**多态**：同一接口，不同表现。

调用父类方法：

```python
class Puppy(Dog):
    def __init__(self, name):
        super().__init__(name)
        self.age = 1
```

## 12.5 魔术方法

魔术方法让对象支持内置操作：

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"《{self.title}》"

    def __repr__(self):
        return f"Book({self.title!r}, {self.pages})"

    def __len__(self):
        return self.pages

    def __eq__(self, other):
        return isinstance(other, Book) and self.title == other.title


book = Book("Python 入门", 320)
print(book)             # 《Python 入门》
print(len(book))        # 320
print(book == Book("Python 入门", 100))   # True
```

常用魔术方法：

| 方法 | 触发场景 |
| --- | --- |
| `__init__` | 创建对象 |
| `__str__` | `print(obj)`、`str(obj)` |
| `__repr__` | 调试输出、容器展示 |
| `__eq__` | `==` |
| `__len__` | `len(obj)` |
| `__iter__` | `for ... in obj` |
| `__getitem__` | `obj[key]` |

## 12.6 dataclass

保存数据的类可以用 `@dataclass` 自动生成 `__init__`、`__repr__`、`__eq__`：

```python
from dataclasses import dataclass


@dataclass
class Point:
    x: int
    y: int


p = Point(1, 2)
print(p)             # Point(x=1, y=2)
print(p == Point(1, 2))   # True
```

适合配置、数据传输对象；需要复杂行为时再手写类。

## 12.7 组合优于继承

```python
class Engine:
    def start(self):
        return "引擎启动"


class Car:
    def __init__(self):
        self.engine = Engine()      # 组合：Car 拥有一个 Engine

    def start(self):
        return self.engine.start()
```

继承表达「is-a」，组合表达「has-a」。优先用组合，耦合更低。

## 12.8 常见错误

| 错误 | 说明 |
| --- | --- |
| 忘记写 `self` | 方法调用时报参数错误 |
| 类属性放可变对象 | 所有实例共享，互相污染 |
| `__init__` 写成 `__int__` | 构造方法不会执行 |
| 继承过深 | 难维护，优先组合 |
| 直接改 `_balance` | 绕过校验，破坏封装 |

## 实战案例：图书馆借阅系统

**需求**：管理书籍，支持添加、借出、归还、查询可借书籍；借已借出的书或借不存在的书要给出明确错误。

```python
from dataclasses import dataclass


@dataclass
class Book:
    title: str
    author: str
    borrowed: bool = False


class Library:
    def __init__(self):
        self.books = []

    def add(self, book):
        self.books.append(book)

    def borrow(self, title):
        for book in self.books:
            if book.title == title:
                if book.borrowed:
                    raise ValueError("这本书已被借出")
                book.borrowed = True
                return book
        raise ValueError("没有这本书")

    def return_book(self, title):
        for book in self.books:
            if book.title == title:
                book.borrowed = False
                return
        raise ValueError("没有这本书")

    def available(self):
        return [book.title for book in self.books if not book.borrowed]


library = Library()
library.add(Book("Python 入门", "张三"))
library.add(Book("数据结构", "李四"))

library.borrow("Python 入门")
print("可借：", library.available())
```

输出：

```text
可借： ['数据结构']
```

**为什么这样设计**：

- `Book` 只负责「一本书长什么样」，用 `dataclass` 省掉重复的初始化代码；
- `Library` 负责「一堆书的管理规则」，书的状态变化都走它的方法；
- 非法操作抛异常，调用方必须处理，而不是悄悄返回一个错误结果。

**小挑战**：增加 `EBook(Book)` 子类，多一个 `file_size` 属性，并让 `available()` 输出「书名（电子版）」。

## 12.9 本章小结

- 类封装数据与行为，`__init__` 初始化实例；
- 区分类属性与实例属性，可变对象放实例属性；
- `@property` 提供受控访问；
- 继承 + 重写实现多态，`super()` 调用父类；
- 魔术方法让对象融入 Python 语法；
- 简单数据类用 `@dataclass`，优先组合而非深继承。

## 12.10 练习

1. 写 `BankAccount` 类，支持存款、取款、查询余额，取款超额抛异常。
2. 写 `Book` 和 `Library` 类，支持添加、借出、归还、按书名查找。
3. 写 `Shape` 基类及 `Circle`、`Rectangle` 子类，各自实现 `area()`。
4. 用 `@dataclass` 定义 `Student`（姓名、成绩列表），并添加计算平均分的方法。
5. 给 `Book` 实现 `__str__`、`__len__`、`__eq__`。
6. 用组合实现 `Car` 与 `Engine`，并说明为什么不用继承。

## 参考答案

1.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self._balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("金额必须为正")
        self._balance += amount

    def withdraw(self, amount):
        if amount > self._balance:
            raise ValueError("余额不足")
        self._balance -= amount

    @property
    def balance(self):
        return self._balance
```

2.

```python
class Book:
    def __init__(self, title):
        self.title = title
        self.borrowed = False


class Library:
    def __init__(self):
        self.books = {}

    def add(self, book):
        self.books[book.title] = book

    def borrow(self, title):
        book = self.books[title]
        if book.borrowed:
            raise ValueError("已被借出")
        book.borrowed = True

    def return_book(self, title):
        self.books[title].borrowed = False

    def find(self, title):
        return self.books.get(title)
```

3.

```python
import math


class Shape:
    def area(self):
        raise NotImplementedError


class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return math.pi * self.r ** 2


class Rectangle(Shape):
    def __init__(self, w, h):
        self.w = w
        self.h = h

    def area(self):
        return self.w * self.h
```

4.

```python
from dataclasses import dataclass, field


@dataclass
class Student:
    name: str
    scores: list[int] = field(default_factory=list)

    def average(self):
        return sum(self.scores) / len(self.scores) if self.scores else 0
```

5.

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"《{self.title}》"

    def __len__(self):
        return self.pages

    def __eq__(self, other):
        return isinstance(other, Book) and self.title == other.title
```

6.

```python
class Engine:
    def start(self):
        return "引擎启动"


class Car:
    def __init__(self):
        self.engine = Engine()

    def start(self):
        return self.engine.start()
```

汽车「拥有」引擎，而不是「是一种」引擎，所以用组合更符合语义，也更灵活（可替换不同引擎）。
