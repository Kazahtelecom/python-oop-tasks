# Задачи по ООП на Python (A–J)

Сборник из 10 практических задач по объектно-ориентированному программированию на Python с условиями, решениями и краткими пояснениями.

## Содержание

- [A. Классная точка](#a-классная-точка)
- [B. Классная точка 2.0](#b-классная-точка-20)
- [C. Не нажимай красную кнопку!](#c-не-нажимай-красную-кнопку)
- [D. Работа не волк](#d-работа-не-волк)
- [E. Классный прямоугольник](#e-классный-прямоугольник)
- [F. Классный прямоугольник 2.0](#f-классный-прямоугольник-20)
- [G. Классный прямоугольник 3.0](#g-классный-прямоугольник-30)
- [H. Шашки](#h-шашки)
- [I. Очередь](#i-очередь)
- [J. Стек](#j-стек)

---

## A. Классная точка

### Условие

Разработайте класс `Point`, который при инициализации принимает координаты точки на декартовой плоскости и сохраняет их в поля `x` и `y` соответственно.

> **Примечание:** решение должно содержать только классы и функции, без вызовов инициализации требуемых классов.

### Пример

```python
point = Point(3, 5)
print(point.x, point.y)
# Вывод: 3 5
```

### Решение

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

### Объяснение

Знакомство с базовой структурой класса: конструктор `__init__` выполняется при создании объекта и сохраняет переданные координаты в атрибуты экземпляра `self.x` и `self.y`.

---

## B. Классная точка 2.0

### Условие

Расширьте функционал класса `Point` из предыдущей задачи. Реализуйте методы:

- `move(dx, dy)` — перемещает точку на заданное расстояние по осям `x` и `y`;
- `length(other)` — определяет до переданной точки расстояние, округлённое до сотых.

### Пример

```python
first_point = Point(2, -7)
second_point = Point(7, 9)
print(first_point.length(second_point))
print(second_point.length(first_point))
# Вывод:
# 16.76
# 16.76
```

### Решение

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def move(self, dx, dy):
        self.x += dx
        self.y += dy

    def length(self, other):
        return round(((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5, 2)
```

### Объяснение

Метод `move` изменяет внутреннее состояние объекта (`self.x`, `self.y`), а `length` принимает другой экземпляр `Point` и вычисляет евклидово расстояние $\sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$ с округлением до двух знаков через `round`.

---

## C. Не нажимай красную кнопку!

### Условие

Напишите класс `RedButton`, который описывает красную кнопку. Класс должен реализовывать методы:

- `click()` — эмулирует нажатие кнопки, выводит сообщение `"Тревога!"`;
- `count()` — возвращает количество раз, которое была нажата кнопка.

### Пример

```python
first_button = RedButton()
second_button = RedButton()
for time in range(5):
    if time % 2 == 0:
        second_button.click()
    else:
        first_button.click()
print(first_button.count(), second_button.count())
# Вывод:
# Тревога! (5 раз)
# 2 3
```

### Решение

```python
class RedButton:
    def __init__(self):
        self.counter = 0

    def click(self):
        self.counter += 1
        print("Тревога!")

    def count(self):
        return self.counter
```

### Объяснение

Каждый экземпляр `RedButton` хранит собственный счётчик `self.counter`, поэтому нажатия на одну кнопку не влияют на состояние другой.

---

## D. Работа не волк

### Условие

Рассмотрим объект «Программист», который задаётся именем, должностью и количеством отработанных часов. В компании существуют 3 должности:

- `Junior` — оклад 10 тугриков в час;
- `Middle` — оклад 15 тугриков в час;
- `Senior` — оклад 20 тугриков в час по умолчанию и `+1` тугрик за каждое новое повышение.

Напишите класс `Programmer`, инициализируемый именем и должностью (начальная отработка равна нулю), с методами:

- `work(time)` — отмечает новую отработку в количестве часов `time`;
- `rise()` — повышает программиста;
- `info()` — возвращает строку в формате `<имя> <количество отработанных часов>ч. <накопленная зарплата>тгр.`.

### Пример

```python
programmer = Programmer('Васильев Иван', 'Junior')
programmer.work(750)
print(programmer.info())
programmer.rise()
programmer.work(500)
print(programmer.info())
programmer.rise()
programmer.work(250)
print(programmer.info())
programmer.rise()
programmer.work(250)
print(programmer.info())
# Вывод:
# Васильев Иван 750ч. 7500тгр.
# Васильев Иван 1250ч. 15000тгр.
# Васильев Иван 1500ч. 20000тгр.
# Васильев Иван 1750ч. 25250тгр.
```

### Решение

```python
class Programmer:
    POSITIONS = {
        "Junior": 10,
        "Middle": 15,
        "Senior": 20,
    }

    def __init__(self, name, position):
        self.name = name
        self.position = position
        self.salary = self.POSITIONS[position]
        self.hours = 0
        self.pay = 0

    def work(self, time):
        self.hours += time
        self.pay += self.salary * time

    def rise(self):
        if self.position == "Junior":
            self.position = "Middle"
            self.salary = self.POSITIONS["Middle"]
        elif self.position == "Middle":
            self.position = "Senior"
            self.salary = self.POSITIONS["Senior"]
        else:
            self.salary += 1

    def info(self):
        return f"{self.name} {self.hours}ч. {self.pay}тгр."
```

### Объяснение

Словарь `POSITIONS` задаётся как атрибут класса. В `work(time)` зарплата начисляется сразу в `self.pay`, поскольку последующие повышения изменят почасовую ставку `self.salary`.

---

## E. Классный прямоугольник

### Условие

Разработайте класс `Rectangle`, который при инициализации принимает два кортежа рациональных координат противоположных углов прямоугольника (со сторонами, параллельными осям координат). Реализуйте методы:

- `perimeter()` — возвращает периметр прямоугольника;
- `area()` — возвращает площадь прямоугольника.

Все результаты вычислений нужно округлить до сотых.

### Пример

```python
rect = Rectangle((3.2, -4.3), (7.52, 3.14))
print(rect.perimeter())  # 23.52

rect = Rectangle((7.52, -4.3), (3.2, 3.14))
print(rect.area())       # 32.14
```

### Решение

```python
class Rectangle:
    def __init__(self, first, second):
        (x1, y1), (x2, y2) = first, second
        x1, x2 = sorted((x1, x2))
        y1, y2 = sorted((y1, y2))
        self.x, self.y = x1, y1
        self.width, self.height = x2 - x1, y2 - y1

    def perimeter(self):
        return round(2 * (self.width + self.height), 2)

    def area(self):
        return round(self.width * self.height, 2)
```

### Объяснение

При инициализации координаты противоположных углов нормализуются (упорядочиваются), чтобы сразу получить положительные ширину и высоту независимо от того, какая пара углов была передана.

---

## F. Классный прямоугольник 2.0

### Условие

Расширьте класс `Rectangle` из предыдущей задачи, добавив методы:

- `get_pos()` — возвращает координаты верхнего левого угла в виде кортежа;
- `get_size()` — возвращает размеры `(width, height)` в виде кортежа;
- `move(dx, dy)` — изменяет положение на заданные значения;
- `resize(width, height)` — изменяет размер (положение верхнего левого угла остаётся неизменным).

### Пример

```python
rect = Rectangle((3.2, -4.3), (7.52, 3.14))
print(rect.get_pos(), rect.get_size())  # (3.2, 3.14) (4.32, 7.44)
rect.move(1.32, -5)
print(rect.get_pos(), rect.get_size())  # (4.52, -1.86) (4.32, 7.44)
```

### Решение

```python
class Rectangle:
    def __init__(self, first, second):
        (x1, y1), (x2, y2) = first, second
        self.x = min(x1, x2)
        self.y = max(y1, y2)
        self.width = abs(x1 - x2)
        self.height = abs(y1 - y2)

    def perimeter(self):
        return round(2 * (self.width + self.height), 2)

    def area(self):
        return round(self.width * self.height, 2)

    def get_pos(self):
        return (round(self.x, 2), round(self.y, 2))

    def get_size(self):
        return (round(self.width, 2), round(self.height, 2))

    def move(self, dx, dy):
        self.x += dx
        self.y += dy

    def resize(self, width, height):
        self.width = width
        self.height = height
```

### Объяснение

Хранение именно **верхнего левого** угла (`min(x)`, `max(y)` в декартовой системе, где ось `y` направлена вверх) делает `move` и `resize` тривиальными и независимыми друг от друга. Геттеры `get_pos` и `get_size` округляют результаты до сотых.

---

## G. Классный прямоугольник 3.0

### Условие

Доработайте класс `Rectangle`, добавив методы:

- `turn()` — поворачивает прямоугольник на 90° по часовой стрелке вокруг его центра;
- `scale(factor)` — изменяет размер в указанное количество раз относительно центра.

Все вычисления производятся с округлением до сотых.

### Пример

```python
rect = Rectangle((3.14, 2.71), (-3.14, -2.71))
rect.turn()
print(rect.get_pos(), rect.get_size())  # (-2.71, 3.14) (5.42, 6.28)

rect = Rectangle((3.14, 2.71), (-3.14, -2.71))
rect.scale(2.0)
print(rect.get_pos(), rect.get_size())  # (-6.28, 5.42) (12.56, 10.84)
```

### Решение

```python
class Rectangle:
    def __init__(self, first, second):
        (x1, y1), (x2, y2) = first, second
        self.x = min(x1, x2)
        self.y = max(y1, y2)
        self.width = abs(x1 - x2)
        self.height = abs(y1 - y2)

    def perimeter(self):
        return round(2 * (self.width + self.height), 2)

    def area(self):
        return round(self.width * self.height, 2)

    def get_pos(self):
        return (round(self.x, 2), round(self.y, 2))

    def get_size(self):
        return (round(self.width, 2), round(self.height, 2))

    def move(self, dx, dy):
        self.x += dx
        self.y += dy

    def resize(self, width, height):
        self.width = width
        self.height = height

    def turn(self):
        cx = self.x + self.width / 2
        cy = self.y - self.height / 2
        self.width, self.height = self.height, self.width
        self.x = cx - self.width / 2
        self.y = cy + self.height / 2

    def scale(self, factor):
        cx = self.x + self.width / 2
        cy = self.y - self.height / 2
        self.width = round(self.width * factor, 2)
        self.height = round(self.height * factor, 2)
        self.x = cx - self.width / 2
        self.y = cy + self.height / 2
```

### Объяснение

Оба преобразования выполняются в три шага: вычисление центра `(cx, cy)`, изменение размеров (обмен `width` и `height` при повороте или умножение на `factor` с округлением при масштабировании) и пересчёт координат верхнего левого угла от прежнего центра.

---

## H. Шашки

### Условие

Разработайте два класса: `Checkers` и `Cell`.

- `Checkers` при инициализации строит игральную доску со стандартной расстановкой шашек и реализует методы:
  - `move(f, t)` — перемещает шашку из позиции `f` в позицию `t`;
  - `get_cell(p)` — возвращает объект `Cell` в позиции `p`.
- `Cell` при инициализации принимает одно из трёх состояний: `W` (белая шашка), `B` (чёрная шашка), `X` (пустая клетка), и имеет метод `status()`.

Координаты задаются строками вида `PQ` (`P` из `ABCDEFGH`, `Q` из `12345678`).

### Пример

```python
checkers = Checkers()
checkers.move('C3', 'D4')
checkers.move('H6', 'G5')
for row in '87654321':
    for col in 'ABCDEFGH':
        print(checkers.get_cell(col + row).status(), end='')
    print()
```

### Решение

```python
class Cell:
    def __init__(self, state="X"):
        self.state = state

    def status(self):
        return self.state


class Checkers:
    def __init__(self):
        self.board = {}
        for row in "12345678":
            for col_idx, col in enumerate("ABCDEFGH"):
                pos = col + row
                if (col_idx + int(row)) % 2 == 1:
                    if row in "123":
                        self.board[pos] = Cell("W")
                    elif row in "678":
                        self.board[pos] = Cell("B")
                    else:
                        self.board[pos] = Cell("X")
                else:
                    self.board[pos] = Cell("X")

    def move(self, f, t):
        self.board[t] = self.board[f]
        self.board[f] = Cell("X")

    def get_cell(self, p):
        return self.board[p]
```

### Объяснение

Пример композиции классов: доска `Checkers` хранит словарь из 64 объектов `Cell`. Тёмные клетки определяются по нечётности `(col_idx + int(row)) % 2 == 1`: на рядах `1–3` стоят белые шашки (`W`), на `6–8` — чёрные (`B`), остальные клетки пустые (`X`).

---

## I. Очередь

### Условие

Реализуйте класс `Queue` (принцип FIFO — «первый вошёл — первый ушёл») без параметров инициализации, поддерживающий методы:

- `push(item)` — добавить элемент в конец очереди;
- `pop()` — извлечь первый элемент из очереди;
- `is_empty()` — проверить очередь на пустоту (`True` или `False`).

### Пример

```python
queue = Queue()
for item in range(10):
    queue.push(item)
while not queue.is_empty():
    print(queue.pop(), end=" ")
# Вывод: 0 1 2 3 4 5 6 7 8 9
```

### Решение

```python
from collections import deque


class Queue:
    def __init__(self):
        self.items = deque()

    def push(self, item):
        self.items.append(item)

    def pop(self):
        return self.items.popleft()

    def is_empty(self):
        return len(self.items) == 0
```

### Объяснение

Класс инкапсулирует структуру данных `collections.deque`, обеспечивая $O(1)$ для добавления в конец (`append`) и удаления из начала (`popleft`).

---

## J. Стек

### Условие

Реализуйте класс `Stack` (принцип LIFO — «последний пришёл — первый ушёл») без параметров инициализации, поддерживающий методы:

- `push(item)` — добавить элемент в конец стека;
- `pop()` — извлечь верхний (последний добавленный) элемент из стека;
- `is_empty()` — проверить стек на пустоту (`True` или `False`).

### Пример

```python
stack = Stack()
for item in range(10):
    stack.push(item)
while not stack.is_empty():
    print(stack.pop(), end=" ")
# Вывод: 9 8 7 6 5 4 3 2 1 0
```

### Решение

```python
class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        return self.items.pop()

    def is_empty(self):
        return len(self.items) == 0
```

### Объяснение

Для стека достаточно стандартного списка `list`: добавление (`append`) и извлечение с конца (`pop`) работают за амортизированное время $O(1)$.
