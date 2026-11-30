---
title: 第 13 章 进阶特性
slug: python-13-advanced-features
order: 13
estimated_hours: 8
tags: [迭代器, 生成器, 装饰器, 类型注解]
---

# 第 13 章 进阶特性

> 本章目标：理解迭代器与生成器、会写装饰器和上下文管理器，能用类型注解提升代码可读性。
>
> **打个比方**：生成器像水龙头，拧一下出一杯，不会预先接满一缸水；装饰器像给手机套个壳，不用拆机就能增加防摔功能；上下文管理器像自动门，进出自如，不用记得随手关门。
>
> 这些特性不是炫技，而是让你在处理大数据、复用逻辑、管理资源时更从容。

## 13.1 迭代器协议

`for` 循环能遍历的对象叫**可迭代对象**。它实现了 `__iter__`；迭代器还实现了 `__next__`：

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value


for n in Countdown(3):
    print(n)      # 3 2 1
```

`StopIteration` 通知循环结束。

## 13.2 生成器

用 `yield` 的函数返回生成器，逐个产出值，节省内存：

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1


for n in countdown(3):
    print(n)
```

生成器函数调用时**不会立即执行**，每次 `next()` 才运行到下一个 `yield`。

生成器表达式：

```python
squares = (x ** 2 for x in range(5))
print(sum(squares))     # 30
```

与列表推导式的区别：生成器惰性求值、只能遍历一次。

```python
gen = (x for x in range(3))
print(list(gen))     # [0, 1, 2]
print(list(gen))     # []，已耗尽
```

## 13.3 闭包

内层函数引用了外层函数的变量：

```python
def make_multiplier(n):
    def multiply(x):
        return x * n
    return multiply


double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5))     # 10
print(triple(5))     # 15
```

闭包让函数携带「配置」，是装饰器的基础。

## 13.4 装饰器

装饰器是接收函数、返回新函数的函数，用于在不修改原函数的前提下增加功能：

```python
import functools
import time


def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} 耗时 {elapsed:.4f}s")
        return result
    return wrapper


@timer
def slow_task():
    time.sleep(0.1)


slow_task()
```

`@timer` 等价于 `slow_task = timer(slow_task)`。

带参数的装饰器需要多一层函数：

```python
def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator


@repeat(3)
def hello():
    print("hi")
```

## 13.5 上下文管理器

`with` 背后的对象实现了 `__enter__` 和 `__exit__`：

```python
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print(f"耗时 {time.perf_counter() - self.start:.4f}s")
        return False      # False 表示不吞掉异常


with Timer():
    time.sleep(0.1)
```

用 `contextlib` 更简洁：

```python
from contextlib import contextmanager


@contextmanager
def tag(name):
    print(f"<{name}>")
    yield
    print(f"</{name}>")


with tag("div"):
    print("content")
```

## 13.6 类型注解

类型注解是可选的说明，帮助阅读、编辑器和检查工具，不影响运行：

```python
from typing import Optional


def greet(name: str, times: int = 1) -> str:
    return f"你好，{name}！" * times


def find_index(items: list[str], target: str) -> Optional[int]:
    if target in items:
        return items.index(target)
    return None


scores: dict[str, int] = {"Alice": 90}
```

配合 `mypy` 或编辑器做静态检查：

```bash
pip install mypy
mypy main.py
```

## 13.7 常见错误

| 错误 | 说明 |
| --- | --- |
| 生成器重复遍历 | 生成器只能消费一次 |
| 装饰器忘记 `functools.wraps` | 原函数名和文档丢失 |
| 闭包晚绑定 | 循环中创建的闭包会引用最后一个值 |
| `__exit__` 返回 `True` | 会吞掉异常，通常返回 `False` |
| 注解当成强制类型 | Python 运行时不会自动检查 |

闭包晚绑定示例：

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])   # [2, 2, 2]

funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])   # [0, 1, 2]
```

## 实战案例：日志分析管道

**需求**：逐行读取日志文件，筛出 ERROR 行，统计数量，并给整个分析过程计时。日志可能很大，不能一次性读进内存。

```python
import functools
import time
from pathlib import Path


def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} 耗时 {time.perf_counter() - start:.4f}s")
        return result
    return wrapper


def read_logs(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.strip()


def error_lines(lines):
    for line in lines:
        if " ERROR " in line:
            yield line


@timer
def analyze(path):
    errors = list(error_lines(read_logs(path)))
    print(f"错误行数：{len(errors)}")
    for line in errors[:3]:
        print(line)
    return errors


if __name__ == "__main__":
    Path("demo.log").write_text(
        "2026-11-30 INFO start\n"
        "2026-11-30 ERROR db timeout\n"
        "2026-11-30 ERROR pay failed\n",
        encoding="utf-8",
    )
    analyze("demo.log")
```

**这个案例把三个特性串起来了**：

- `read_logs` 和 `error_lines` 是生成器，日志再大也只占一行内存；
- `timer` 装饰器不改 `analyze` 的代码，就加上了计时；
- `Path.write_text` 负责准备演示数据。

**小挑战**：用 `contextlib.contextmanager` 写一个 `timer` 上下文管理器，替换装饰器版本，比较两种写法。

## 13.8 本章小结

- 迭代器实现 `__iter__` / `__next__`；
- 生成器用 `yield` 惰性产出，适合大数据流；
- 闭包让函数携带外部变量；
- 装饰器在不改原函数的情况下增强功能；
- 上下文管理器保证资源正确释放；
- 类型注解提升可读性，配合静态检查工具使用。

## 13.9 练习

1. 写生成器 `evens(limit)`，产出 0 到 limit 之间的偶数。
2. 写生成器 `fibonacci()`，无限产出斐波那契数，用 `itertools.islice` 取前 10 个。
3. 写装饰器 `log_calls`，每次调用函数时打印函数名和参数。
4. 写上下文管理器 `timer`，测量 `with` 代码块的耗时。
5. 给第 9 章的素数函数加上类型注解，并用 `mypy` 检查。
6. 用生成器表达式统计 1~1000000 中能被 7 整除的数的个数。

## 参考答案

1.

```python
def evens(limit):
    for n in range(0, limit + 1, 2):
        yield n

print(list(evens(10)))
```

2.

```python
import itertools


def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b


print(list(itertools.islice(fibonacci(), 10)))
```

3.

```python
import functools


def log_calls(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"调用 {func.__name__}，参数 {args} {kwargs}")
        return func(*args, **kwargs)
    return wrapper
```

4.

```python
import time
from contextlib import contextmanager


@contextmanager
def timer():
    start = time.perf_counter()
    yield
    print(f"耗时 {time.perf_counter() - start:.4f}s")

with timer():
    time.sleep(0.1)
```

5.

```python
def is_prime(n: int) -> bool:
    if n <= 1:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True
```

6.

```python
count = sum(1 for n in range(1, 1_000_001) if n % 7 == 0)
print(count)
```
