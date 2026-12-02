# Python

## 一.函数

函数是一段可重复使用的代码块，用于执行特定任务。

### 1.快速体验

演示：快速体验函数的开发及应用

```python
def func():
	print("欢迎来到河北大学！请出示您的健康码以及72小时核酸证明，并配合测量体温！")
	print("体温测量中，您的体温是：114514.1919810度，体温异常请出去！")
```

### 2.函数定义

演示函数的定义语法

定义一个函数，输出相关信息

```python
def say_hi():
    print("Hi 我是逆蝶，学Python来码动未来")
```

调用函数，让定义的函数开始工作

```python
say_hi()
```

### 3.函数基础定义练习案例

演示函数基础定义练习案例：自动查核酸

定义函数

```python
def check():
    # 编写函数体输出信息
    print("欢迎来到河北大学！请出示您的健康码以及72小时核酸证明！")
```

调用函数

```python
check()
```

### 4.函数的参数

演示函数使用参数

定义2数相加的函数，通过参数接收被计算的2个数字

```python
def add(x, y, z):
    result = x + y + z
    print(f"{x} + {y} + {z}的计算结果是：{result}")
```

调用函数，传入被计算的2个数字

```python
add(5, 6, 7)
```

### 5.函数的参数练习案例

演示函数的参数练习案例：升级自动查核酸

定义函数，接收1个形式参数，数字类型，表示体温

```python
def check(num):
    # 在函数体内进行判断体温
    print("欢迎来到河北大学！请出示您的健康码以及72小时核酸证明，并配合测量体温！")
    if num <= 37.5:
        print(f"体温测量中，您的体温是：{num}度，体温正常请进！")
    else:
        print(f"体温测量中，您的体温是：{num}度，体温异常请出去！")
```

调用函数，传入实际参数

```python
check(37.6)
```

### 6.函数的返回值定义语法

演示：定义函数返回值的语法格式

定义一个函数，完成2数相加功能

```python
def add(a, b):
    result = a + b
    # 通过返回值，将相加的结果返回给调用者
    return result
    # 返回结果后，还想输出一句话
    print("我完事了")
```

函数的返回值，可以通过变量去接收

```python
r = add(5, 6)
print(r)
```

### 7.None

演示特殊字面量：None

无return语句的函数返回值

```python
def say_hi():
    print("你好呀")

result = say_hi()
print(f"无返回值函数，返回的内容是：{result}")
print(f"无返回值函数，返回的内容类型是：{type(result)}")
```

主动返回None的函数

```python
def say_hi2():
    print("你好呀")
    return None

result = say_hi2()
print(f"无返回值函数，返回的内容是：{result}")
print(f"无返回值函数，返回的内容类型是：{type(result)}")
```

None用于if判断

```python
def check_age(age):
    if age > 18:
        return "SUCCESS"
    else:
        return None

result = check_age(16)
if not result:
    # 进入if表示result是None值 也就是False
    print("未成年，不可以进入")
```

None用于声明无初始内容的变量

```python
name = None
```

### 8.函数进行文档说明

演示对函数进行文档说明（注释方法）

定义函数，进行文档说明

```python
def add(x, y):
    """
    add函数可以接收2个参数，进行2数相加的功能.
    
    :param x: 形参x表示相加的其中一个数字
    :param y: 形参y表示相加的另一个数字
    :return: 返回值是2数相加的结果
    """
    result = x + y
    print(f"2数相加的结果是：{result}")
    return result

add(5, 6)
```

### 9.函数的嵌套调用

演示嵌套调用函数(递归思想）

```python
#定义函数func_b

def func_b():
    print("其二：....")

#定义函数func_a，并在内部调用func_b

def func_a():
    print("琪一：....")

#嵌套调用func_b

func_b()

print("其三：....")

#调用函数func_a

func_a()
```

### 10.变量作用域

演示在函数使用的时候，定义的变量作用域

演示局部变量

```python
def test_a():

	num = 100

	print(num)

test_a()

#出了函数体，局部变量就无法使用了

print(num)
```

演示全局变量

```python
num = 200

def test_a():
    print(f"test_a: {num}")

def test_b():
    print(f"test_b: {num}")

test_a()
test_b()
print(num)
```

在函数内修改全局变量

```python
num = 200

def test_a():
    print(f"test_a: {num}")

def test_b():
    num = 500       # 局部变量
    print(f"test_b: {num}")

test_a()
test_b()
print(num)
```

global关键字，在函数内声明变量为全局变量

```python
num = 200

def test_a():
    print(f"test_a: {num}")

def test_b():
    global num      # 设置内部定义的变量为全局变量
    num = 500
    print(f"test_b: {num}")

test_a()
test_b()
print(num)
```

### 11.函数综合案例开发

写一个程序，用于银行系统，用户可以自行查询余额，存取款。

```python
# 定义全局变量money name
money = 5000000
name = None
# 要求客户输入姓名
name = input("请输入您的姓名：")
# 定义查询函数
def query(show_header):
    if show_header:
        print("-------------查询余额------------")
    print(f"{name}，您好，您的余额剩余：{money}元")


# 定义存款函数
def saving(num):
    global money    # money在函数内部定义为全局变量
    money += num
    print("-------------存款------------")
    print(f"{name}，您好，您存款{num}元成功。")

    # 调用query函数查询余额
    query(False)

# 定义取款函数
def get_money(num):
    global money
    money -= num
    print("-------------取款------------")
    print(f"{name}，您好，您取款{num}元成功。")

    # 调用query函数查询余额
    query(False)
# 定义主菜单函数
def main():
    print("-------------主菜单------------")
    print(f"{name}，您好，欢迎来到河大校园ATM。请选择操作：")
    print("查询余额\t[输入1]")
    print("存款\t\t[输入2]")
    print("取款\t\t[输入3]")    # 通过\t制表符对齐输出
    print("退出\t\t[输入4]")
    return input("请输入您的选择：")

# 设置无限循环，确保程序不退出
while True:
    keyboard_input = main()
    if keyboard_input == "1":
        query(True)
        continue    # 通过continue继续下一次循环，一进来就是回到了主菜单
    elif keyboard_input == "2":
        num = int(input("您想要存多少钱？请输入："))
        saving(num)
        continue
    elif keyboard_input == "3":
        num = int(input("您想要取多少钱？请输入："))
        get_money(num)
        continue
    else:
        print("程序退出啦")
        break       # 通过break退出循环
```

### 12.函数进阶

#### (1)函数的多返回值

演示函数的多返回值示例

```python
# 演示使用多个变量，接收多个返回值
def test_return():
    return 1, "hello", True

x, y, z = test_return()
print(x)
print(y)
print(z)
```

#### (2)函数参数的多种使用形式

```python
def user_info(name, age, gender):
    print(f"姓名是:{name}, 年龄是:{age}, 性别是:{gender}")
```

位置参数 - 默认使用形式

```python
user_info('小明', 20, '男')
```

关键字参数

```python
user_info(name='小王', age=11, gender='女')
user_info(age=10, gender='女', name='潇潇')    # 可以不按照参数的定义顺序传参
user_info('甜甜', gender='女', age=9)
```

缺省参数（默认值）

```python
def user_info(name, age, gender):
    print(f"姓名是:{name}, 年龄是:{age}, 性别是:{gender}")

user_info('小天', 13, '男')
```

不定长 - 位置不定长, *号

不定长定义的形式参数会作为元组存在，接收不定长数量的参数传入

```python
def user_info(*args):
    print(f"args参数的类型是：{type(args)}，内容是:{args}")

user_info(1, 2, 3, '小明', '男孩')
```

不定长 - 关键字不定长, **号

```python
def user_info(**kwargs):
    print(f"args参数的类型是：{type(kwargs)}，内容是:{kwargs}")
user_info(name='小王', age=11, gender='男孩')
```

#无敌传参：func(*args,**kwargs)

#### (3)函数作为参数传递

函数名本质是指向一段内存

```python
# 定义一个函数，接收另一个函数作为传入参数
def test_func(compute):
    result = compute(1, 2)  # 确定compute是函数
    print(f"compute参数的类型是:{type(compute)}")
    print(f"计算结果：{result}")

# 定义一个函数，准备作为参数传入另一个函数
def compute(x, y):
    return x + y
# 调用，并传入函数
test_func(compute)）
```

#### (4)lambda匿名函数

不需要函数名，节省内存

公式：lambda  变量：返回值

```python
# 定义一个函数，接受其它函数输入
def test_func(compute):
    result = compute(1, 2)
    print(f"结果是:{result}")
# 通过lambda匿名函数的形式，将匿名函数作为参数传入
def add(x, y):
    return x + y
test_func(add)
test_func(lambda x, y: x + y)
```

## 二.面向对象

面向对象编程（OOP）是一种以 对象 为核心的编程范式，它将数据和操作数据的方法封装在一起，通过 类 和 对象 来组织代码。

### 1.成员方法

演示面向对象类中的成员方法定义和使用

```python
# 定义一个带有成员方法的类
class Student:
    name = None     # 学生的姓名

    def say_hi(self):
        print(f"大家好呀，我是{self.name}，欢迎大家多多关照")


    def say_hi2(self, msg):
        print(f"大家好，我是：{self.name}，{msg}")


stu = Student()
stu.name = "奶龙"
stu.say_hi2("太唐了")

stu2 = Student()
stu2.name = "cxk"
stu2.say_hi2("2,3,4,56")
```

### 2.类和对象

演示类和对象的关系，即面向对象的编程套路（思想）

```python
# 设计一个闹钟类
class Clock:
    id = None       # 序列化
    price = None    # 价格


    def ring(self):
        import winsound
        winsound.Beep(2000, 3000)

# 构建2个闹钟对象并让其工作
clock1 = Clock()
clock1.id = "003032"
clock1.price = 19.99
print(f"闹钟ID：{clock1.id}，价格：{clock1.price}")
# clock1.ring()

clock2 = Clock()
clock2.id = "003033"
clock2.price = 21.99
print(f"闹钟ID：{clock2.id}，价格：{clock2.price}")
clock2.ring()
```

### 3.构造方法

演示类的构造方法

```python
# 演示使用构造方法对成员变量进行赋值
# 构造方法的名称：__init__

class Student:

    def __init__(self, name, age ,tel):
        self.name = name
        self.age = age
        self.tel = tel
        print("Student类创建了一个类对象")

stu = Student("柴油格", 31, "18500006666")
print(stu.name)
print(stu.age)
print(stu.tel)
```

### 4.其他内置方法

在 Python 中，魔法方法（Magic Methods）（也称为 特殊方法（Special Methods） 或 双下方法（Dunder Methods））是以双下划线 __ 开头和结尾的方法，用于定义类的行为。它们允许自定义对象在特定操作（如算术运算、比较、迭代等）时的表现。

#### (1)对象初始化与表示

| 方法                  | 作用                                        | 调用方式                   |
| :-------------------- | :------------------------------------------ | :------------------------- |
| `__init__(self, ...)` | **初始化对象**，构造函数                    | `obj = ClassName(args)`    |
| `__new__(cls, ...)`   | **创建对象实例**（先于 `__init__` 执行）    | `obj = ClassName(args)`    |
| `__del__(self)`       | **析构方法**，对象被销毁时调用              | `del obj`                  |
| `__repr__(self)`      | **官方字符串表示**（供解释器使用）          | `repr(obj)`                |
| `__str__(self)`       | **用户友好字符串表示**（供 `print()` 使用） | `str(obj)` 或 `print(obj)` |

演示

```python
class Person:
    def __init__(self, name):
        self.name = name
    

    def __repr__(self):
        return f"Person('{self.name}')"
    
    def __str__(self):
        return f"Person: {self.name}"

p = Person("Alice")
print(repr(p))  # 输出: Person('Alice')
print(p)        # 输出: Person: Alice
```

#### (2)比较操作（Comparison Methods）

| 方法                  | 作用                | 调用方式       |
| :-------------------- | :------------------ | :------------- |
| `__eq__(self, other)` | **等于 (`==`)**     | `obj1 == obj2` |
| `__ne__(self, other)` | **不等于 (`!=`)**   | `obj1 != obj2` |
| `__lt__(self, other)` | **小于 (`<`)**      | `obj1 < obj2`  |
| `__le__(self, other)` | **小于等于 (`<=`)** | `obj1 <= obj2` |
| `__gt__(self, other)` | **大于 (`>`)**      | `obj1 > obj2`  |
| `__ge__(self, other)` | **大于等于 (`>=`)** | `obj1 >= obj2` |

演示

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __lt__(self, other):
        return (self.x ** 2 + self.y ** 2) < (other.x ** 2 + other.y ** 2)

p1 = Point(1, 2)
p2 = Point(3, 4)
print(p1 == p2)  # False
print(p1 < p2)   # True
```

#### (3)算术运算（Arithmetic Operations）

| 方法                        | 作用               | 调用方式       |
| :-------------------------- | :----------------- | :------------- |
| `__add__(self, other)`      | **加法 (`+`)**     | `obj1 + obj2`  |
| `__sub__(self, other)`      | **减法 (`-`)**     | `obj1 - obj2`  |
| `__mul__(self, other)`      | **乘法 (`\*`)**    | `obj1 * obj2`  |
| `__truediv__(self, other)`  | **除法 (`/`)**     | `obj1 / obj2`  |
| `__floordiv__(self, other)` | **整除 (`//`)**    | `obj1 // obj2` |
| `__mod__(self, other)`      | **取模 (`%`)**     | `obj1 % obj2`  |
| `__pow__(self, other)`      | **幂运算 (`\**`)** | `obj1 ** obj2` |

演示

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1 + v2)  # 输出: Vector(4, 6)
```

#### (4)**容器类型（Container Methods）**

| 方法                            | 作用                | 调用方式           |
| :------------------------------ | :------------------ | :----------------- |
| `__len__(self)`                 | **返回长度**        | `len(obj)`         |
| `__getitem__(self, key)`        | **索引访问**        | `obj[key]`         |
| `__setitem__(self, key, value)` | **索引赋值**        | `obj[key] = value` |
| `__delitem__(self, key)`        | **删除元素**        | `del obj[key]`     |
| `__contains__(self, item)`      | **成员检查 (`in`)** | `item in obj`      |

演示

```
class MyList:
    def __init__(self, items):
        self.items = items
    
    def __len__(self):
        return len(self.items)
    
    def __getitem__(self, index):
        return self.items[index]
    
    def __contains__(self, item):
        return item in self.items

lst = MyList([1, 2, 3])
print(len(lst))   # 3
print(lst[1])     # 2
print(3 in lst)   # True
```

#### (5)**上下文管理（Context Manager）**

| 方法                                        | 作用                     | 调用方式         |
| :------------------------------------------ | :----------------------- | :--------------- |
| `__enter__(self)`                           | **进入 `with` 块时调用** | `with obj as x:` |
| `__exit__(self, exc_type, exc_val, exc_tb)` | **退出 `with` 块时调用** | `with obj as x:` |

演示

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.time()
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        print(f"Time taken: {time.time() - self.start:.2f}s")

with Timer():
    sum(range(1000000))  # 计算时间
```

#### (6)**可调用对象（Callable Objects）**

| 方法                  | 作用             | 调用方式    |
| :-------------------- | :--------------- | :---------- |
| `__call__(self, ...)` | **使对象可调用** | `obj(args)` |

演示

```python
class Adder:
    def __call__(self, a, b):
        return a + b

add = Adder()
print(add(3, 5))  # 8
```

### 5.**封装（Encapsulation）**

- **定义**：隐藏对象的内部细节，仅暴露必要的接口。
- **作用**：
  - 提高安全性（如私有属性 `__private_var`）。
  - 简化使用（用户只需知道方法，无需了解实现）。

```python
# 定义一个类，内含私有成员变量和私有成员方法
class Phone:
    __current_voltage = 0.5        # 当前手机运行电压


    def __keep_single_core(self):
        print("让CPU以单核模式运行")


    def call_by_5g(self):
        if self.__current_voltage >= 1:
            print("5g通话已开启")
        else:
            self.__keep_single_core()
            print("电量不足，无法使用5g通话，并已设置为单核运行进行省电。")


phone = Phone()
phone.call_by_5g()
```

### 6.继承**（Inheritance）**

- **定义**：子类可以继承父类的属性和方法，并可以扩展或重写。
- **作用**：提高代码复用性。

#### 单继承

```python
class Phone:
    IMEI = None     # 序列号
    producer = "ITCAST" # 厂商


    def call_by_4g(self):
        print("4g通话")


class Phone2022(Phone):
    face_id = "10001"       # 面部识别ID


    def call_by_5g(self):
        print("2022年新功能：5g通话")


phone = Phone2022()
print(phone.producer)
phone.call_by_4g()
phone.call_by_5g()
```

#### 多继承

```python
class NFCReader:
    nfc_type = "第五代"
    producer = "HM"

    def read_card(self):
        print("NFC读卡")

    def write_card(self):
        print("NFC写卡")


class RemoteControl:
    rc_type = "红外遥控"

    def control(self):
        print("红外遥控开启了")


class MyPhone(Phone, NFCReader, RemoteControl):
    pass


phone = MyPhone()
phone.call_by_4g()
phone.read_card()
phone.write_card()
phone.control()

print(phone.producer)
```

#### 父类成员的复写与调用

##### (1)**复写（Override）父类方法**

子类可以定义与父类 同名的方法 来覆盖父类的实现。

```python
class Animal:
    def speak(self):
        print("动物发出声音")

class Dog(Animal):
    def speak(self):  # 复写父类方法
        print("汪汪汪！")

dog = Dog()
dog.speak()  # 输出: "汪汪汪！"（调用子类方法）
```

**关键点**

- 子类方法 **完全替换** 父类方法。
- 如果子类没有定义该方法，则调用父类的方法。

##### (2)**调用父类方法（`super()`）**

子类可以通过 super() 显式调用父类的方法，常用于 扩展父类功能 而非完全替换。

语法：super().父类方法名(参数)

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # 调用父类的 __init__
        self.breed = breed  # 子类新增属性

dog = Dog("阿黄", "金毛")
print(dog.name)   # 输出: "阿黄"（来自父类）
print(dog.breed)  # 输出: "金毛"（子类新增）


```

### 7.多态

多态是面向对象编程(OOP)的三大核心特性之一，指同一操作作用于不同的对象时，可以产生不同的执行结果。
简单说就是"一个接口，多种实现"。

```python
class Animal:
    def speak(self):
        pass


class Dog(Animal):
    def speak(self):
        print("汪汪汪")


class Cat(Animal):
    def speak(self):
        print("喵喵喵")


def make_noise(animal: Animal):
    """制造点噪音，需要传入Animal对象"""
    animal.speak()


# 演示多态，使用2个子类对象来调用函数
dog = Dog()
cat = Cat()

make_noise(dog)
make_noise(cat)
```

### 8.抽象类

**定义：**在 Python 中，抽象类是一种不能被实例化的类，它主要用于定义接口和规范子类应该实现的方法。抽象类通过定义抽象方法（没有具体实现的方法）来强制其子类实现这些方法。

**抽象类是包含至少一个纯虚函数的类，**

**虚函数(virtual function)** 的核心特性就是允许在派生类中重新定义（重写）基类的函数实现

它不能被实例化（不能创建对象），主要用于作为基类为派生类提供接口规范。

```python
class AC:
    def cool_wind(self):
        """制冷"""
        pass

    def hot_wind(self):
        """制热"""
        pass

    def swing_l_r(self):
        """左右摆风"""
        pass


class Midea_AC(AC):
    def cool_wind(self):
        print("美的空调制冷")

    def hot_wind(self):
        print("美的空调制热")

    def swing_l_r(self):
        print("美的空调左右摆风")


class GREE_AC(AC):
    def cool_wind(self):
        print("格力空调制冷")

    def hot_wind(self):
        print("格力空调制热")

    def swing_l_r(self):
        print("格力空调左右摆风")


def make_cool(ac: AC):
    ac.cool_wind()


midea_ac = Midea_AC()
gree_ac = GREE_AC()


make_cool(midea_ac)
make_cool(gree_ac)
```

## 多线程

### Python多线程

多线程类似于同时执行多个不同程序，多线程运行有如下优点：

- 使用线程可以把占据长时间的程序中的任务放到后台去处理。
- 用户界面可以更加吸引人，这样比如用户点击了一个按钮去触发某些事件的处理，可以弹出一个进度条来显示处理的进度
- 程序的运行速度可能加快
- 在一些等待的任务实现上如用户输入、文件读写和网络收发数据等，线程就比较有用了。在这种情况下我们可以释放一些珍贵的资源如内存占用等等。

线程在执行过程中与进程还是有区别的。每个独立的进程有一个程序运行的入口、顺序执行序列和程序的出口。但是线程不能够独立执行，必须依存在应用程序中，由应用程序提供多个线程执行控制。
每个线程都有他自己的一组CPU寄存器，称为线程的上下文，该上下文反映了线程上次运行该线程的CPU寄存器的状态。
指令指针和堆栈指针寄存器是线程上下文中两个最重要的寄存器，线程总是在进程得到上下文中运行的，这些地址都用于标志拥有线程的进程地址空间中的内存。

- 线程可以被抢占（中断）。
- 在其他线程正在运行时，线程可以暂时搁置（也称为睡眠） -- 这就是线程的退让。

Python中使用线程有两种方式：函数或者用类来包装线程对象。
函数式：调用_thread模块中的start_new_thread()函数来产生新线程。语法如下:

```python
_thread.start_new_thread ( function, args[, kwargs] )
```

注：原 Python 2 中 thread 模块在Python 3 已改名为 _thread
参数说明:
function - 线程函数。
args - 传递给线程函数的参数,他必须是个tuple类型。
kwargs - 可选参数。

```python
import _thread
import time 

#为线程定义一个函数

def print_time(threadName, delay):
    count = 0
    while count < 5:
        time.sleep(delay)
        count += 1
        print("%s: %s" % (threadName, time.ctime(time.time())))

#创建两个线程

try:
    _thread.start_new_thread(print_time, ("Thread-1", 2,))
    _thread.start_new_thread(print_time, ("Thread-2", 4,))
except:
    print("Error: unable to start thread")

while 1:
    pass
```

使用threading模块写法：

```python
import threading
import time

# 为线程定义一个函数
def print_time(thread_name, delay):
     count = 0
     while count < 5:
         time.sleep(delay)
         count += 1
         print(f"{thread_name}: {time.ctime(time.time())}")

 try:
     # 创建并启动线程
     t1 = threading.Thread(target=print_time, args=("Thread-1", 2))
     t2 = threading.Thread(target=print_time, args=("Thread-2", 4))
     t1.start()
     t2.start()
     # 等待线程结束
     t1.join()
     t2.join()

 except Exception as e:
     print(f"Error: unable to start thread - {e}")
```

### 线程模块

Python通过两个标准库_thread和threading提供对线程的支持。__thread提供了低级别的、原始的线程以及一个简单的锁。

threading 模块提供的其他方法：

- threading.currentThread(): 返回当前的线程变量。
- threading.enumerate(): 返回一个包含正在运行的线程的list。正在运行指线程启动后、结束前，不包括启动前和终止后的线程。
- threading.activeCount(): 返回正在运行的线程数量，与len(threading.enumerate())有相同的结果。

除了使用方法外，线程模块同样提供了Thread类来处理线程，Thread类提供了以下方法:

- run(): 用以表示线程活动的方法。
- start():启动线程活动。
- join([time]): 等待至线程中止。这阻塞调用线程直至线程的join() 方法被调用中止-正常退出或者抛出未处理的异常-或者是可选的超时发生。
- isAlive(): 返回线程是否活动的。
- getName(): 返回线程名。
- setName(): 设置线程名。

### 使用Threading模块创建线程

使用Threading模块创建线程，直接从threading.Thread继承，然后重写__init__方法和run方法：

```python
import threading
import time

exitFlag = 0


class myThread(threading.Thread):  # 继承父类threading.Thread
    def __init__(self, threadID, name, counter):
        threading.Thread.__init__(self)
        self.threadID = threadID
        self.name = name
        self.counter = counter

    def run(self):  # 把要执行的代码写到run函数里面 线程在创建后会直接运行run函数
        print("Starting " + self.name)
        print_time(self.name, self.counter, 5)
        print("Exiting " + self.name)


def print_time(threadName, delay, counter):
    while counter:
        if exitFlag:
            (threading.Thread).exit()
        time.sleep(delay)
        print("%s: %s" % (threadName, time.ctime(time.time())))
        counter -= 1


# 创建新线程
thread1 = myThread(1, "Thread-1", 1)
thread2 = myThread(2, "Thread-2", 2)

# 开启线程
thread1.start()
thread2.start()

print("Exiting Main Thread")
```

### 线程同步

如果多个线程共同对某个数据修改，则可能出现不可预料的结果，
为了保证数据的正确性，需要对多个线程进行同步。

使用Thread对象的Lock和Rlock可以实现简单的线程同步，
这两个对象都有acquire方法和release方法，对于那些需要每次只允许一个线程操作的数据，
可以将其操作放到acquire和release方法之间。如下：

多线程的优势在于可以同时运行多个任务（至少感觉起来是这样）。
但是当线程需要共享数据时，可能存在数据不同步的问题。

考虑这样一种情况：一个列表里所有元素都是0，线程"set"从后向前把所有元素改成1，
而线程"print"负责从前往后读取列表并打印。

那么，可能线程"set"开始改的时候，线程"print"便来打印列表了，输出就成了一半0一半1，
这就是数据的不同步。为了避免这种情况，引入了锁的概念。

锁有两种状态——锁定和未锁定。每当一个线程比如"set"要访问共享数据时，必须先获得锁定；
如果已经有别的线程比如"print"获得锁定了，那么就让线程"set"暂停，也就是同步阻塞；
等到线程"print"访问完毕，释放锁以后，再让线程"set"继续。

经过这样的处理，打印列表时要么全部输出0，要么全部输出1，不会再出现一半0一半1的尴尬场面。

```python
import threading
import time


class myThread(threading.Thread):
    def __init__(self, threadID, name, counter):
        threading.Thread.__init__(self)
        self.threadID = threadID
        self.name = name
        self.counter = counter

    def run(self):
        print("Starting " + self.name)
        # 获得锁，成功获得锁定后返回True
        # 可选的timeout参数不填时将一直阻塞直到获得锁定
        # 否则超时后将返回False
        threadLock.acquire()
        print_time(self.name, self.counter, 3)
        # 释放锁
        threadLock.release()


def print_time(threadName, delay, counter):
    while counter:
        time.sleep(delay)
        print("%s: %s" % (threadName, time.ctime(time.time())))
        counter -= 1


threadLock = threading.Lock()
threads = []

# 创建新线程
thread1 = myThread(1, "Thread-1", 1)
thread2 = myThread(2, "Thread-2", 2)

# 开启新线程
thread1.start()
thread2.start()

# 添加线程到线程列表
threads.append(thread1)
threads.append(thread2)

# 等待所有线程完成
for t in threads:
    t.join()
print("Exiting Main Thread")
```

### 线程优先级队列（ queue）

Python的queue模块中提供了同步的、线程安全的队列类，
包括FIFO（先入先出)队列queue，LIFO（后入先出）队列LifoQueue，和优先级队列PriorityQueue。
这些队列都实现了锁原语，能够在多线程中直接使用。可以使用队列来实现线程间的同步。
queue模块中的常用方法:

- queue.qsize() 返回队列的大小
- queue.empty() 如果队列为空，返回True,反之False
- queue.full() 如果队列满了，返回True,反之False
- queue.full 与 maxsize 大小对应
- queue.get([block[, timeout]])获取队列，timeout等待时间
- queue.get_nowait() 相当queue.get(False)
- queue.put(item, block=True, timeout=None) 写入队列，timeout等待时间
- queue.put_nowait(item) 相当 queue.put(item, False)
- queue.task_done() 在完成一项工作之后，queue.task_done()函数向任务已经完成的队列发送一个信号
- queue.join() 实际上意味着等到队列为空，再执行别的操作

注：Python 2中为Queue

```python
import queue
import threading
import time

exitFlag = 0

class myThread(threading.Thread):
    def __init__(self, threadID, name, q):
        threading.Thread.__init__(self)
        self.threadID = threadID
        self.name = name
        self.q = q

    def run(self):
        print("Starting " + self.name)
        process_data(self.name, self.q)
        print("Exiting " + self.name)


def process_data(threadName, q):
    while not exitFlag:
        queueLock.acquire()
        if not workQueue.empty():
            data = q.get()
            queueLock.release()
            print("%s processing %s" % (threadName, data))
        else:
            queueLock.release()
        time.sleep(1)


threadList = ["Thread-1", "Thread-2", "Thread-3"]
nameList = ["One", "Two", "Three", "Four", "Five"]
queueLock = threading.Lock()
workQueue = queue.Queue(10)
threads = []
threadID = 1

# 创建新线程
for tName in threadList:
    thread = myThread(threadID, tName, workQueue)
    thread.start()
    threads.append(thread)
    threadID += 1

# 填充队列
queueLock.acquire()
for word in nameList:
    workQueue.put(word)
queueLock.release()

# 等待队列清空
while not workQueue.empty():
    pass

# 通知线程是时候退出
exitFlag = 1

# 等待所有线程完成
for t in threads:
    t.join()
print("Exiting Main Thread")
```

# Python 日期时间(datetime)

在本文中，您将通过示例学习如何在Python中操作日期和时间。

Python有一个名为**datetime**的模块，用于处理日期和时间。在深入学习之前，让我们创建一些与日期和时间相关的简单程序。

### 示例1：获取当前日期和时间

```
import datetime

datetime_object = datetime.datetime.now()
print(datetime_object)
```

当您运行程序时，输出将类似于：

```
2020-04-13 17:09:49.015911
```

这里，我们使用import datetime语句导入了**datetime**模块。

datetime模块中定义的一个类是datetime类。然后，我们使用now()方法创建一个包含当前本地日期和时间的datetime对象。

### 示例2：获取当前日期

```
import datetime

date_object = datetime.date.today()
print(date_object)
```

当您运行程序时，输出将类似于：

```
2020-04-13
```

在这个程序中，我们使用了date类中定义的today()方法来获取一个包含当前本地日期的date对象。

**datetime里面有什么？**

我们可以使用[dir()](https://www.cainiaojc.com/python/python-methods-built-in-dir.html)函数来获取包含模块所有属性的列表。

```
import datetime

print(dir(datetime))
```

运行该程序时，输出为：

```
['MAXYEAR', 'MINYEAR', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', '_divide_and_round', 'date', 'datetime', 'datetime_CAPI', 'time', 'timedelta', 'timezone', 'tzinfo']
```

datetime模块中常用的类是：

- date类
- time类
- datetime类
- timedelta类

## datetime.date类

您可以从date类示例化date对象。date对象表示日期(年、月和日)。

### 示例3：表示日期的Date对象

```
import datetime

d = datetime.date(2019, 4, 13)
print(d)
```

运行该程序时，输出为：

```
2019-04-13
```

如果您想知道，上面示例中的date()是date类的构造函数。构造函数有三个参数:年、月和日。

变量a是一个date对象。

我们只能从datetime模块中导入date类。就是这样：

```
from datetime import date

a = date(2019, 4, 13)
print(a)
```

### 示例4：获取当前日期

您可以使用一个名为today()的类方法来创建一个包含当前日期的date对象。方法如下:

```
from datetime import date

today = date.today()

print("当前日期 =", today)
```

### 示例5：从时间戳获取日期

我们还可以从时间戳创建日期对象。Unix时间戳是特定日期到UTC的1970年1月1日之间的秒数。可以使用fromtimestamp()方法将时间戳转换为日期。

```
from datetime import date

timestamp = date.fromtimestamp(1576244364)
print("日期 =", timestamp)
```

运行该程序时，输出为：

```
日期 = 2019-12-13
```

### 示例6：打印今天的年，月和日

我们可以轻松地从日期对象获取年，月，日，星期几等。就是这样：

```
from datetime import date

# 今天的日期对象
today = date.today() 

print("当前年:", today.year)
print("当前月:", today.month)
print("当前日:", today.day)
```

## datetime.time

从time类示例化的时间对象表示本地时间。

### 示例7：表示时间的时间对象

```
from datetime import time

# time(hour = 0, minute = 0, second = 0)
a = time()
print("a =", a)

# time(hour, minute and second)
b = time(11, 34, 56)
print("b =", b)

# time(hour, minute and second)
c = time(hour = 11, minute = 34, second = 56)
print("c =", c)

# time(hour, minute, second, microsecond)
d = time(11, 34, 56, 234566)
print("d =", d)
```

运行该程序时，输出为：

```
a = 00:00:00
b = 11:34:56
c = 11:34:56
d = 11:34:56.234566
```

### 示例8：打印时，分，秒和微秒

创建time对象后，您可以轻松打印其属性，例如小时，分钟等。

```
from datetime import time

a = time(11, 34, 56)

print("小时=", a.hour)
print("分钟=", a.minute)
print("秒=", a.second)
print("微秒=", a.microsecond)
```

运行示例时，输出将是：

```
小时= 11
分钟= 34
秒= 56
微秒= 0
```

注意，我们还没有传递微秒参数。因此，将打印其默认值0。

## datetime.datetime

datetime模块有一个名为的dateclass类，可以包含来自**date**和**time**对象的信息。

### 示例9：Python datetime对象

```
from datetime import datetime

#datetime(year, month, day)
a = datetime(2019, 11, 28)
print(a)

# datetime(year, month, day, hour, minute, second, microsecond)
b = datetime(2019, 11, 28, 23, 55, 59, 342380)
print(b)
```

运行该程序时，输出为：

```
2019-11-28 00:00:00
2019-11-28 23:55:59.342380
```

datetime()构造函数中的前三个参数year、month和day是必需的。

### 示例10：打印年，月，时，分和时间戳

```
from datetime import datetime

a = datetime(2019, 12, 28, 23, 55, 59, 342380)
print("年 =", a.year)
print("月 =", a.month)
print("日 =", a.day)
print("时 =", a.hour)
print("份 =", a.minute)
print("时间戳 =", a.timestamp())
```

运行该程序时，输出为：

```
年 = 2019
月 = 12
日 = 28
时 = 23
份 = 55
时间戳 = 1577548559.34238
```

## datetime.timedelta

timedelta对象表示两个日期或时间之间的时差。

### 示例11：两个日期和时间之间的时差

```
from datetime import datetime, date

t1 = date(year = 2018, month = 7, day = 12)
t2 = date(year = 2017, month = 12, day = 23)
t3 = t1 - t2
print("t3 =", t3)

t4 = datetime(year = 2018, month = 7, day = 12, hour = 7, minute = 9, second = 33)
t5 = datetime(year = 2019, month = 6, day = 10, hour = 5, minute = 55, second = 13)
t6 = t4 - t5
print("t6 =", t6)

print("type of t3 =", type(t3)) 
print("type of t6 =", type(t6))
```

运行该程序时，输出为：

```
t3 = 201 days, 0:00:00
t6 = -333 days, 1:14:20
type of t3 = <class 'datetime.timedelta'>
type of t6 = <class 'datetime.timedelta'>
```

注意，t3和t6都是<class 'datetime.timedelta'>类型。

### 示例12：两个timedelta对象之间的时间差

```
from datetime import timedelta

t1 = timedelta(weeks = 2, days = 5, hours = 1, seconds = 33)
t2 = timedelta(days = 4, hours = 11, minutes = 4, seconds = 54)
t3 = t1 - t2

print("t3 =", t3)
```

运行该程序时，输出为：

```
t3 = 14 days, 13:55:39
```

在这里，我们创建了两个timedelta对象t1和t2，它们直接相差的天数被打印在屏幕上。

### 示例13：打印负timedelta对象

```
from datetime import timedelta

t1 = timedelta(seconds = 33)
t2 = timedelta(seconds = 54)
t3 = t1 - t2

print("t3 =", t3)
print("t3 =", abs(t3))
```

运行该程序时，输出为：

```
t3 = -1 day, 23:59:39
t3 = 0:00:21
```

### 示例14：持续时间（以秒为单位）

您可以使用total_seconds()方法获得timedelta对象中的总秒数。

```
from datetime import timedelta

t = timedelta(days = 5, hours = 1, seconds = 33, microseconds = 233423)
print("total seconds =", t.total_seconds())
```

运行该程序时，输出为：

```
total seconds = 435633.233423
```

您还可以使用+运算符找到两个日期和时间的总和。同样，您可以将timedelta对象乘以整数和浮点数。

## Python格式日期时间

日期和时间的表示方式在不同的地方，组织等中可能有所不同。在美国，使用mm / dd / yyyy更为常见，而在英国使用dd / mm / yyyy更为常见。

Python有strftime()和strptime()方法来处理这个问题。

### Python strftime()-字符串的日期时间对象

strftime()方法是在date、datetime和time类下面定义的。该方法根据给定的日期、日期时间或时间对象创建格式化的字符串。

### 示例15：使用strftime()格式化日期

```
from datetime import datetime

# current date and time
now = datetime.now()

t = now.strftime("%H:%M:%S")
print("time:", t)

s1 = now.strftime("%m/%d/%Y, %H:%M:%S")
# mm/dd/YY H:M:S format
print("s1:", s1)

s2 = now.strftime("%d/%m/%Y, %H:%M:%S")
# dd/mm/YY H:M:S format
print("s2:", s2)
```

当您运行程序时，输出将类似于：

```
time: 04:34:52
s1: 12/26/2018, 04:34:52
s2: 26/12/2018, 04:34:52
```

这里%Y，%m，%d，%H等都是格式代码。strftime()方法采用一个或多个格式代码，并根据该代码返回格式化的字符串。

在上面的程序中，t，s1和s2是字符串。

- %Y -年[0001，...，2018，2019，...，9999]
- %m -月[01，02，...，11，12]
- %d -天[01，02，...，30，31]
- %H -小时[00，01，...，22，23
- %M -分钟[00，01，...，58，59]
- %S -秒[00，01，...，58，59]

要了解有关strftime()代码并设置其格式的更多信息，请访问：[Python strftime()](https://www.cainiaojc.com/python/python-datetime-strftime.html)。

### Python strptime()-日期时间的字符串

strptime()方法从一个给定的字符串(表示日期和时间)创建一个datetime对象。

### 示例16：strptime()

```
from datetime import datetime

date_string = "21 June, 2018"
print("date_string =", date_string)

date_object = datetime.strptime(date_string, "%d %B, %Y")
print("date_object =", date_object)
```

运行该程序时，输出为：

```
date_string = 21 June, 2018
date_object = 2018-06-21 00:00:00
```

strptime()方法有两个参数：

1. 表示日期和时间的字符串
2. 等同于第一个参数的格式代码

顺便说一下，%d、%B和%Y格式代码分别用于日、月(全称)和年。

访问[Python strptime()](https://www.cainiaojc.com/python/python-datetime-strptime.html)了解更多信息。

## 在Python中处理时区

假设您正在处理一个项目，需要根据其时区显示日期和时间。我们建议您使用第三方的[pytZ模块](http://pytz.sourceforge.net/)，而不是自己处理时区。

```
from datetime import datetime
import pytz

local = datetime.now()
print("Local:", local.strftime("%m/%d/%Y, %H:%M:%S"))


tz_NY = pytz.timezone('America/New_York') 
datetime_NY = datetime.now(tz_NY)
print("NY:", datetime_NY.strftime("%m/%d/%Y, %H:%M:%S"))

tz_London = pytz.timezone('Europe/London')
datetime_London = datetime.now(tz_London)
print("London:", datetime_London.strftime("%m/%d/%Y, %H:%M:%S"))
```

当您运行程序时，输出将类似于：

```
Local time: 2018-12-20 13:10:44.260462
America/New_York time: 2018-12-20 13:10:44.260462
Europe/London time: 2018-12-20 13:10:44.260462
```

在这里，datetime_NY和datetime_London是包含各自时区的当前日期和时间的datetime对象。

# Python strftime()

在本文中，您将学习如何将date、time和datetime对象转换为它的等效字符串(通过示例)

strftime()方法使用[date](https://www.cainiaojc.com/python/python-datetime.html#date)，[time](https://www.cainiaojc.com/python/python-datetime.html#time)或[datetime](https://www.cainiaojc.com/python/python-datetime.html#datetime)对象返回表示日期和时间的字符串。

## 示例1：使用strftime()将日期时间转换为字符串

下面的程序将datetime包含当前日期和时间的对象转换 为不同格式的字符串。

```
from datetime import datetime

now = datetime.now() # 当前的日期和时间

year = now.strftime("%Y")
print("年:", year)

month = now.strftime("%m")
print("月:", month)

day = now.strftime("%d")
print("日:", day)

time = now.strftime("%H:%M:%S")
print("时间:", time)

date_time = now.strftime("%m/%d/%Y, %H:%M:%S")
print("日期和时间:",date_time)
```

当您运行程序时，输出将如下所示：

```
年: 2020
月: 04
日: 13
时间: 17:35:22
日期和时间: 04/13/2020, 17:35:22
```

在这里，year，day，time和date_time是字符串，而now是一个datetime对象。

## strftime()如何工作？

在上述程序中，%Y，%m，%d等是格式码。strftime()方法采用一个或多个格式代码作为参数，并基于该方法返回格式化的字符串。

1. 我们datetime从datetime模块导入了类。这是因为datetime类的对象可以访问strftime()方法。
   ![在Python中导入datetime模块](https://www.cainiaojc.com/run/images/import-datetime.jpg)
    
2. datetime包含当前日期和时间的对象存储在now变量中。
   ![包含当前日期和时间的datetime对象](https://www.cainiaojc.com/run/images/current-date-time.jpg)
    
3. strftime()方法可用于创建格式化的字符串。
   ![Python strftime()示例](https://www.cainiaojc.com/run/images/python-strftime-format-1.jpg)
    
4. 您传递给strftime()方法的字符串可能包含多个格式代码。
   ![Python strftime()示例](https://www.cainiaojc.com/run/images/python-strftime-format-2.jpg)
    

## 示例2：根据时间戳创建字符串

```
from datetime import datetime

timestamp = 1578797322
date_time = datetime.fromtimestamp(timestamp)

print("日期时间对象:", date_time)

d = date_time.strftime("%m/%d/%Y, %H:%M:%S")
print("输出 2:", d)	

d = date_time.strftime("%d %b, %Y")
print("输出 3:", d)

d = date_time.strftime("%d %B, %Y")
print("输出 4:", d)

d = date_time.strftime("%I%p")
print("输出 5:", d)
```

运行该程序时，输出为：

```
日期时间对象: 2020-01-12 10:48:42
输出 2: 01/12/2020, 10:48:42
输出 3: 12 Jan, 2020
输出 4: 12 January, 2020
输出 5: 10AM
```

## 格式代码清单

下表显示了您可以传递给该strftime()方法的所有代码。

| **指令** | **含义**                                                     | **例如**                 |
| -------- | ------------------------------------------------------------ | ------------------------ |
| %a       | 工作日名称的缩写。                                           | Sun, Mon, ...            |
| %A       | 工作日全名。                                                 | Sunday, Monday, ..       |
| %w       | 工作日为十进制数字。                                         | 0，1，...，6             |
| %d       | 月份中的一天，以零填充的十进制数表示。                       | 01，02，...，31          |
| %-d      | 以十进制数表示的月份中的一天。                               | 1，2，...，30            |
| %b       | 月份的缩写。                                                 | Jan, Feb, ..., Dec       |
| %B       | 完整的月份名称。                                             | January, February, ...   |
| %m       | 月份为零填充的十进制数字。                                   | 01、02，...，12          |
| %-m      | 以十进制数表示的月份。                                       | 1，2，...，12            |
| %y       | 无世纪的年份，为零填充的十进制数字。                         | 00、01，...，99          |
| %-y      | 没有世纪的年份作为十进制数字。                               | 0，1，...，99            |
| %Y       | 以世纪作为十进制数字的年份。                                 | 2013、2019等             |
| %H       | 小时（24小时制），为补零的十进制数字。                       | 00、01，...，23          |
| %-H      | 小时（24小时制）为十进制数字。                               | 0，1，...，23            |
| %I       | 小时（12小时制），为零填充的十进制数字。                     | 01、02，...，12          |
| %-I      | 小时（12小时制）为十进制数字。                               | 1 2 2                    |
| %p       | 语言环境的上午或下午。                                       | AM,PM                    |
| %M       | 分钟，为零填充的十进制数字。                                 | 00、01，...，59          |
| %-M      | 以十进制数字表示。                                           | 0，1，...，59            |
| %S       | 第二个为零填充的十进制数。                                   | 00、01，...，59          |
| %-S      | 第二个十进制数字。                                           | 0，1，...，59            |
| %f       | 微秒，十进制数，在左侧补零。                                 | 000000-999999            |
| %z       | UTC偏移量，格式为+ HHMM或-HHMM。                             |                          |
| %Z       | 时区名称。                                                   |                          |
| %j       | 一年中的一天，以零填充的十进制数字表示。                     | 001，002，...，366       |
| %-j      | 一年中的天，以十进制数字表示。                               | 1，2，...，366           |
| %U       | 一年中的第几周（星期日为一周的第一天）。在第一个星期日之前的新的一年中的所有天都被视为在第0周。 | 00、01，...，53          |
| %W       | 一年中的第几周（星期一为一周中的第一天）。第一个星期一之前的新的一年中的所有天均视为在第0周。 | 00、01，...，53          |
| %c       | 语言环境的适当日期和时间表示。                               | Mon Sep 30 07:06:05 2019 |
| %x       | 语言环境的适当日期表示形式。                                 | 13/9/30                  |
| %X       | 语言环境的适当时间表示形式。                                 | 07:06:05                 |
| %%       | 文字“％”字符。                                               | ％                       |

## 示例3：语言环境的适当日期和时间

```
from datetime import datetime

timestamp = 1578797322
date_time = datetime.fromtimestamp(timestamp)

d = date_time.strftime("%c")
print("输出 1:", d)	

d = date_time.strftime("%x")
print("输出 2:", d)

d = date_time.strftime("%X")
print("输出 3:", d)
```

运行该程序时，输出为：

```
输出 1: Sun Jan 12 10:48:42 2020
输出 2: 01/12/20
输出 3: 10:48:42
```

格式代码%c，%x以及%X用于语言环境的适当的日期和时间表示。

我们还建议您检查[Python strptime()](https://www.cainiaojc.com/python/python-datetime-strptime.html)。strptime()方法从字符串创建datetime对象。

# Python strptime()

在本文中，您将学习如何从字符串创建datetime对象(在示例的帮助下)。

strptime()方法从给定的字符串创建[datetime](https://www.cainiaojc.com/python/python-datetime.html#datetime)对象。

**注意：**您不能从每个字符串创建datetime对象。该字符串必须采用某种格式。

## 示例1：日期时间对象的字符串

```
from datetime import datetime

date_string = "21 June, 2018"

print("date_string =", date_string)
print("date_string数据类型 =", type(date_string))

date_object = datetime.strptime(date_string, "%d %B, %Y")

print("date_object =", date_object)
print("date_object数据类型  =", type(date_object))
```

运行该程序时，输出为：

```
date_string = 21 June, 2018
date_string 数据类型 = <class 'str'>
date_object = 2018-06-21 00:00:00
date_object 数据类型  = <class 'datetime.datetime'>
```

### strptime()如何工作？

strptime()类方法有两个参数：

- 字符串（将转换为日期时间）
- 格式代码

根据使用的字符串和格式代码，该方法返回其等效datetime对象。

在上面的示例中：

![strptime()如何在Python中工作？](https://www.cainiaojc.com/run/images/python-strptime.jpg)

这里，

- %d-表示每月的一天。**示例：** 01，02，...，31
- %B-月份的全名。**例如：**January, February等
- %Y-年份以四位数表示。**例如：** 2018、2019等

## 示例2：日期时间对象的字符串

```
from datetime import datetime

dt_string = "12/11/2019 09:15:32"

# 日期为dd / mm / yyyy格式
dt_object1 = datetime.strptime(dt_string, "%d/%m/%Y %H:%M:%S")
print("dt_object1 =", dt_object1)

# 日期为mm / dd / yyyy格式
dt_object2 = datetime.strptime(dt_string, "%m/%d/%Y %H:%M:%S")
print("dt_object2 =", dt_object2)
```

运行该程序时，输出为：

```
dt_object1 = 2019-11-12 09:15:32
dt_object2 = 2019-12-11 09:15:32
```

## 格式代码清单

下表显示了您可以使用的所有格式代码。

| **指令** | **含义**                                                     | **实例**                 |
| -------- | ------------------------------------------------------------ | ------------------------ |
| %a       | 工作日名称的缩写。                                           | Sun, Mon, ...            |
| %A       | 工作日全名。                                                 | Sunday, Monday, ...      |
| %w       | 工作日为十进制数字。                                         | 0，1，...，6             |
| %d       | 月份中的一天，以零填充的十进制数表示。                       | 01，02，...，31          |
| %-d      | 以十进制数表示的月份中的一天。                               | 1，2，...，30            |
| %b       | 月份的缩写。                                                 | Jan, Feb, ..., Dec       |
| %B       | 完整的月份名称。                                             | January, February, ...   |
| %m       | 月份为零填充的十进制数字。                                   | 01、02，...，12          |
| %-m      | 以十进制数表示的月份。                                       | 1，2，...，12            |
| %y       | 无世纪的年份，为零填充的十进制数字。                         | 00、01，...，99          |
| %-y      | 没有世纪的年份作为十进制数字。                               | 0，1，...，99            |
| %Y       | 以世纪作为十进制数字的年份。                                 | 2013、2019等             |
| %H       | 小时（24小时制），为补零的十进制数字。                       | 00、01，...，23          |
| %-H      | 小时（24小时制）为十进制数字。                               | 0，1，...，23            |
| %I       | 小时（12小时制），为零填充的十进制数字。                     | 01、02，...，12          |
| %-I      | 小时（12小时制）为十进制数字。                               | 1 2 2                    |
| %p       | 语言环境的上午或下午。                                       | AM,PM                    |
| %M       | 分钟，为零填充的十进制数字。                                 | 00、01，...，59          |
| %-M      | 以十进制数字表示。                                           | 0，1，...，59            |
| %S       | 第二个为零填充的十进制数。                                   | 00、01，...，59          |
| %-S      | 第二个十进制数字。                                           | 0，1，...，59            |
| %f       | 微秒，十进制数，在左侧补零。                                 | 000000-999999            |
| %z       | UTC偏移量，格式为+ HHMM或-HHMM。                             |                          |
| %Z       | 时区名称。                                                   |                          |
| %j       | 一年中的一天，以零填充的十进制数字表示。                     | 001，002，...，366       |
| %-j      | 一年中的天，以十进制数字表示。                               | 1，2，...，366           |
| %U       | 一年中的第几周（星期日为一周的第一天）。在第一个星期日之前的新的一年中的所有天都被视为在第0周。 | 00、01，...，53          |
| %W       | 一年中的第几周（星期一为一周中的第一天）。第一个星期一之前的新的一年中的所有天均视为在第0周。 | 00、01，...，53          |
| %c       | 语言环境的适当日期和时间表示。                               | Mon Sep 30 07:06:05 2013 |
| %x       | 语言环境的适当日期表示形式。                                 | 13/9/30                  |
| %X       | 语言环境的适当时间表示形式。                                 | 07:06:05                 |
| %%       | 文字“％”字符。                                               | ％                       |

### strptime()中的ValueError

如果传递给的字符串（第一个参数）和格式代码（第二个参数）strptime()不匹配，则会得到ValueError。例如：

```
from datetime import datetime

date_string = "12/11/2018"
date_object = datetime.strptime(date_string, "%d %m %Y")

print("date_object =", date_object)
```

如果您运行此程序，则会出现错误。

```
ValueError: time data '12/11/2018' does not match format '%d %m %Y'
```

# Python 当前日期和时间

在本文中，您将学习如何用Python获取今天的日期和当前的日期和时间。我们还将使用strftime()方法以不同的格式格式化日期和时间。

您可以采取多种方式来获取当前日期。我们将使用[datetime](https://www.cainiaojc.com/python/python-datetime.html)模块的date类来完成此任务。

## 示例1：Python获取今天的日期

示例

```
from datetime import date

today = date.today()
print("今天的日期:", today)
```

输出结果:

```
今天的日期: 2020-04-13
```

在这里，我们从datetime模块中导入了date类。然后，我们使用该date.today()方法来获取当前的本地日期。

顺便说一句，date.today()返回一个date对象，该对象在上述程序中分配给了Today变量。现在，您可以使用[strftime()](https://www.cainiaojc.com/python/python-datetime-strftime.html)方法创建一个以不同格式表示日期的字符串。

## 示例2：当前日期以不同的格式

示例

```
from datetime import date

today = date.today()

# dd/mm/YY
d1 = today.strftime("%d/%m/%Y")
print("d1 =", d1)

# 文字的月、日、年	
d2 = today.strftime("%B %d, %Y")
print("d2 =", d2)

# mm/dd/y
d3 = today.strftime("%m/%d/%y")
print("d3 =", d3)

# 月份缩写，日期和年份	
d4 = today.strftime("%b-%d-%Y")
print("d4 =", d4)
```

当您运行程序时，输出将类似于：

```
d1 = 16/09/2019
d2 = September 16, 2019
d3 = 09/16/19
d4 = Sep-16-2019
```

如果需要获取当前日期和时间，则可以使用datetime模块的datetime类。

## 示例3：获取当前日期和时间

示例

```
from datetime import datetime

# 包含当前日期和时间的datetime对象
now = datetime.now()
 
print("now =", now)

# dd/mm/YY H:M:S
dt_string = now.strftime("%d/%m/%Y %H:%M:%S")
print("date and time =", dt_string)
```

在这里，我们习惯于datetime.now()获取当前日期和时间。然后，我们用来strftime()创建一个以其他格式表示日期和时间的字符串。

# Python 获取当前时间

在本文中，您将学习获取语言环境的当前时间以及Python中的不同时区。

您可以采用多种方法获取Python当前时间。

## 示例1：使用datetime对象的当前时间

```
from datetime import datetime

now = datetime.now()

current_time = now.strftime("%H:%M:%S")
print("当前时间 =", current_time)
```

在上面的示例中，我们从[datetime](https://www.cainiaojc.com/python/python-datetime.html)模块导入了datetime类。然后，我们使用now()方法来获取datetime包含当前日期和时间的对象。

然后使用[datetime.strftime()](https://www.cainiaojc.com/python/python-datetime-strftime.html)方法创建一个表示当前时间的字符串。

如果您需要创建一个包含当前时间的time对象，则可以执行以下操作。

```
from datetime import datetime

now = datetime.now().time() # time object

print("now =", now)
print("type(now) =", type(now))
```

## 示例2：使用时间模块的当前时间

您还可以使用时间模块获取当前时间。

```
import time

t = time.localtime()
current_time = time.strftime("%H:%M:%S", t)
print(current_time)
```

## 示例3：时区的当前时间

如果需要查找某个时区的当前时间，可以使用[pytZ模块](http://pytz.sourceforge.net/)。

```
from datetime import datetime
import pytz

tz_NY = pytz.timezone('America/New_York') 
datetime_NY = datetime.now(tz_NY)
print("纽约时间:", datetime_NY.strftime("%H:%M:%S"))

tz_London = pytz.timezone('Europe/London')
datetime_London = datetime.now(tz_London)
print("伦敦时间:", datetime_London.strftime("%H:%M:%S"))
```

# Python 时间戳( timestamp)

在本文中，您将学习如何将时间戳转换为datetime对象，将datetime对象转换为时间戳(通过示例)。

将日期和时间作为时间戳存储在数据库中是很常见的。Unix时间戳是UTC特定日期到1970年1月1日之间的秒数。

## 示例1：Python时间戳到日期时间

```
from datetime import datetime

timestamp = 1545730073
dt_object = datetime.fromtimestamp(timestamp)

print("dt_object =", dt_object)
print("type(dt_object) =", type(dt_object))
```

运行该程序时，输出为：

```
dt_object = 2018-12-25 09:27:53
type(dt_object) = <class 'datetime.datetime'>
```

在这里，我们从[datetime](https://www.cainiaojc.com/python/python-datetime.html)模块导入了datetime类。然后，我们使用了datetime.fromtimestamp()类方法，该方法返回本地日期和时间（datetime对象）。该对象存储在dt_object变量中。

**注意：**您可以使用[strftime()](https://www.cainiaojc.com/python/python-datetime-strftime.html)方法轻松地从datetime对象创建表示日期和时间的字符串。

## 示例2：Python日期时间到时间戳

您可以使用datetime.timestamp()方法从datetime对象获取时间戳。

```
from datetime import datetime

# 当前日期和时间
now = datetime.now()

timestamp = datetime.timestamp(now)
print("时间戳 =", timestamp)
```

# Python time 模块

在本文中，我们将详细讨论time模块。我们将通过实例学习使用time模块中定义的不同的与时间相关的函数。

Python有一个命名time为处理与时间有关的任务的模块。要使用模块中定义的函数，我们需要首先导入模块。就是这样：

```
import time
```

这里是常用的时间相关函数。

### Python time.time()

time()函数返回自纪元以来经过的秒数。

对于Unix系统，January 1, 1970, 00:00:00在**UTC**是历元（其中，时间开始点）。

```
import time
seconds = time.time()
print("Seconds since epoch =", seconds)
```

### Python time.ctime()

time.ctime()以历元以来的秒为参数，返回一个表示本地时间的字符串。

```
import time

# 自纪元以来经过的秒数
seconds = 1545925769.9618232
local_time = time.ctime(seconds)
print("Local time:", local_time)
```

如果您运行该程序，则输出将类似于：

```
Local time: Thu Dec 27 15:49:29 2018
```

### Python time.sleep()

sleep()函数在给定的秒数内暂停（延迟）当前线程的执行。

```
import time

print("这是立即打印。")
time.sleep(2.4)
print("这是2.4秒后打印的。")
```

要了解更多信息，请访问：[Python sleep()](https://www.cainiaojc.com/python/python-time-sleep.html)。

在讨论其他与时间相关的函数之前，让我们简要地探讨一下time.struct_time类。

## time.struct_time类

时间模块中的几个函数（例如gmtime()，asctime()等）将time.struct_time对象作为参数或将其返回。

这是一个time.struct_time对象的实例。

```
time.struct_time(tm_year=2018, tm_mon=12, tm_mday=27, 
                    tm_hour=6, tm_min=35, tm_sec=17, 
                    tm_wday=3, tm_yday=361, tm_isdst=0)
```

| 索引 | 属性     | 属性值                      |
| :--- | :------- | :-------------------------- |
| 0    | tm_year  | 0000，....，2018，...，9999 |
| 1    | tm_mon   | 1，2，...，12               |
| 2    | tm_mday  | 1，2，...，31               |
| 3    | tm_hour  | 0，1，...，23               |
| 4    | tm_min   | 0，1，...，59               |
| 5    | tm_sec   | 0，1，...，61               |
| 6    | tm_wday  | 0, 1, ..., 6; Monday 为 0   |
| 7    | tm_yday  | 1，2，...，366              |
| 8    | tm_isdst | 0、1或-1                    |

可以使用索引和属性访问time.struct_time对象的值（元素）。

### Python time.localtime()

localtime()函数将自epoch以来经过的秒数作为参数，并以**localtime**返回struct_time。

```
import time

result = time.localtime(1545925769)
print("result:", result)
print("\nyear:", result.tm_year)
print("tm_hour:", result.tm_hour)
```

当您运行程序时，输出将类似于：

```
result: time.struct_time(tm_year=2018, tm_mon=12, tm_mday=27, tm_hour=15, tm_min=49, tm_sec=29, tm_wday=3, tm_yday=361, tm_isdst=0)

year: 2018
tm_hour: 15
```

如果没有参数或None传递给localtime()，time()则使用的返回值。

### Python time.gmtime()

该gmtime()函数将自epoch以来经过的秒数作为参数，并struct_time以**UTC**返回。

```
import time

result = time.gmtime(1545925769)
print("result:", result)
print("\nyear:", result.tm_year)
print("tm_hour:", result.tm_hour)
```

运行该程序时，输出为：

```
result = time.struct_time(tm_year=2018, tm_mon=12, tm_mday=28, tm_hour=8, tm_min=44, tm_sec=4, tm_wday=4, tm_yday=362, tm_isdst=0)

year = 2018
tm_hour = 8
```

如果没有参数或None传递给gmtime()，time()则使用的返回值。

### Python time.mktime()

mktime()函数将struct_time（或包含9个元素的元组对应于struct_time）作为参数，并返回自当地时间的纪元以来经过的秒数。基本上，它是localtime()的反函数。

```
import time

t = (2018, 12, 28, 8, 44, 4, 4, 362, 0)

local_time = time.mktime(t)
print("Local time:", local_time)
```

下面的示例显示mktime()和localtime()的关系。

```
import time

seconds = 1545925769

# returns struct_time
t = time.localtime(seconds)
print("t1: ", t)

# returns seconds from struct_time
s = time.mktime(t)
print("\s:", seconds)
```

当您运行程序时，输出将类似于：

```
t1:  time.struct_time(tm_year=2018, tm_mon=12, tm_mday=27, tm_hour=15, tm_min=49, tm_sec=29, tm_wday=3, tm_yday=361, tm_isdst=0)

s: 1545925769.0
```

### Python time.asctime()

该asctime()函数将struct_time（或包含9个元素的元组对应于struct_time）作为参数，并返回表示它的字符串。这是一个实例：

```
import time

t = (2018, 12, 28, 8, 44, 4, 4, 362, 0)

result = time.asctime(t)
print("Result:", result)
```

运行该程序时，输出为：

```
Result: Fri Dec 28 08:44:04 2018
```

### Python time.strftime()

该strftime()函数以struct_time（或与其对应的元组）作为参数，并根据所使用的格式代码返回表示它的字符串。例如，

```
import time

named_tuple = time.localtime() # get struct_time
time_string = time.strftime("%m/%d/%Y, %H:%M:%S", named_tuple)

print(time_string)
```

当您运行程序时，输出将类似于：

```
12/28/2018, 09:47:41
```

这里%Y，%m，%d，%H等都是格式代码。

- %Y -年[0001，...，2018，2019，...，9999]
- %m -月[01，02，...，11，12]
- %d -天[01，02，...，30，31]
- %H -小时[00，01，...，22，23
- %M -分钟[00，01，...，58，59]
- %S -秒[00，01，...，58，61]

要了解更多信息，请访问：[time.strftime()](https://docs.python.org/3/library/time.html#time.strftime)。

### Python time.strptime()

该strptime()函数解析表示时间的字符串并返回struct_time。

```
import time

time_string = "21 June, 2018"
result = time.strptime(time_string, "%d %B, %Y")

print(result)
```

运行该程序时，输出为：

```
time.struct_time(tm_year=2018, tm_mon=6, tm_mday=21, tm_hour=0, tm_min=0, tm_sec=0, tm_wday=3, tm_yday=172, tm_isdst=-1)
```

# Python sleep()

sleep()函数在给定的秒数内挂起(等待)当前线程的执行。

Python有一个名为[time](https://www.cainiaojc.com/python/python-time.html)的模块，该模块提供了一些有用的功能来处理与时间有关的任务。其中一种常用的函数是sleep()。

sleep()函数将当前线程的执行暂停给定的秒数。

## 示例1：Python sleep()

```
import time

print("立即打印")
time.sleep(2.4)
print("2.4秒后打印")
```

该程序的工作原理如下：

- "立即打印" 被输出
- 暂停（延迟）执行2.4秒后。
- 打印输出"2.4秒后打印" 。

从上面的示例中可以看到，sleep()以浮点数作为参数。

**在Python 3.5之前**，实际的暂停时间可能小于为time()函数指定的参数。

**从Python 3.5开始**，暂停时间将至少为指定的秒数。

## 示例2：Python创建数字时钟

```
import time

while True:
  localtime = time.localtime()
  result = time.strftime("%I:%M:%S %p", localtime)
  print(result)
  time.sleep(1)
```

在上面的程序中，我们计算并打印了无限[while循环](https://www.cainiaojc.com/python/python-while-loop.html)内的当前本地时间 。然后，程序等待1秒钟。同样，将计算并打印当前的本地时间。这个过程继续进行。

当您运行程序时，输出将类似于：

```
02:10:50 PM
02:10:51 PM
02:10:52 PM
02:10:53 PM
02:10:54 PM
... .. ...
```

这是上述程序的稍作修改的更好的版本。

```
import time

while True:
  localtime = time.localtime()
  result = time.strftime("%I:%M:%S %p", localtime)
  print(result, end="", flush=True)
  print("\r", end="", flush=True)
  time.sleep(1)
```

## Python中的多线程

在讨论sleep()多线程程序之前，让我们谈谈进程和线程。

计算机程序是指令的集合。进程就是这些指令的执行。

线程是进程的子集。一个进程可以具有一个或多个线程。

### 示例3：Python多线程

本文上面的所有程序都是单线程程序。这是一个多线程Python程序的示例。

```
import threading 
  
def print_hello_three_times():
  for i in range(3):
    print("Hello")
  
def print_hi_three_times(): 
    for i in range(3): 
      print("Hi") 

t1 = threading.Thread(target=print_hello_three_times)  
t2 = threading.Thread(target=print_hi_three_times)  

t1.start()
t2.start()
```

当您运行程序时，输出将类似于：

```
Hello
Hello
Hi
Hello
Hi
Hi
```

上面的程序有两个线程t1和t2。这些线程使用t1.start()和t2.start()语句运行。

请注意，t1和t2同时运行，您可能会获得不同的输出。

## 多线程程序中的time.sleep()

sleep()函数将当前线程的执行暂停给定的秒数。

如果是单线程程序，sleep()会中止线程和进程的执行。 但是，该函数在多线程程序中挂起线程而不是整个进程。

### 示例4：多线程程序中的sleep()

```
import threading 
import time
  
def print_hello():
  for i in range(4):
    time.sleep(0.5)
    print("Hello")
  
def print_hi(): 
    for i in range(4): 
      time.sleep(0.7)
      print("Hi") 

t1 = threading.Thread(target=print_hello)  
t2 = threading.Thread(target=print_hi)  
t1.start()
t2.start()
```

上面的程序有两个线程。我们已经使用了这两个线程time.sleep(0.5)和time.sleep(0.75)其暂停执行的时间分别为0.5秒和0.7秒。