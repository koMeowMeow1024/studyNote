# C++

c++是一种功能强大的通用编程语言。它可以用于开发操作系统、浏览器、游戏等等。c++支持不同的编程方式，如过程式、面向对象、函数式等等。这使得c++既强大又灵活。我们的c++编程教程将指导您一步一步地学习c++编程。C++ 是一种中级语言，它是由 Bjarne Stroustrup 于 1979 年在贝尔实验室开始设计开发的。C++ 进一步扩充和完善了 C 语言，是一种面向对象的程序设计语言。C++ 可运行于多种平台上，如 Windows、MAC 操作系统以及 UNIX 的各种版本。

这里通过通俗易懂的语言来讲解 C++ 编程语言。

```c++
#include <iostream>

using namespace std;

int main(){

    cout << "Hello, world!" << endl;

    return 0;

}
```

## (一)C++ 开发环境配置

本地环境设置

如果您想要设置 C++ 语言环境，您需要确保电脑上有以下两款可用的软件，文本编辑器和 C++ 编译器。

### 一、安装GNU的C++编译器

为了在 Windows 上安装 GCC，您需要安装 MinGW。为了安装 MinGW，请访问 MinGW 的主页 www.mingw.org，进入 MinGW 下载页面，然后进行安装，

添加你安装的 MinGW 的 bin 子目录到您的 PATH 环境变量中，这样您就可以在命令行中通过简单的名称来指定这些工具。

1、在命令行（cmd）输入g++ --version查看g++版本，确认path是否生效。

2、用cmd命令提示符输入: gcc -v。如果出现如下信息说明MinGW安装正确。

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181212162343974-734108889.png)

（1）在文件夹里新建一个文本文件，把代码写进去，将文本文件后缀名改成.cpp

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181212164040068-44765887.png)

（2）同级目录下打开命令行，例如，a.cpp，输入g++ a.cpp,由于命令行中未指定可执行程序的文件名，编译器采用默认的 a.out。所以同级目录下就产生一个a.exe。

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213193345448-228515935.png)

（3）命令行输入a 敲下回车就可以运行。

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181212164146286-1573655895.png)

（4）通常我们使用 -o 选项指定可执行程序的文件名，以下示例生成一个 helloworld 的可执行文件：g++ 1.cpp -o helloworld

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213193529857-454023447.png)

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213193611913-1010386500.png)

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213193642745-1815010393.png)

### 二、Visual Studio (Graphical Interface) 编译

使用windows开发神器visio studio。这种方法比较简单，直接下载一个最新的vs安装就行。

1、打开 Visual Studio Community

2、点击 File -> New -> Project

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213193832812-401720579.png)

选择Visual C++  -->Windows控制台应用程序  -->名称（N）：项目名，位置（L）:项目存放位置，填好之后，点击确定，项目就建好了。

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213194001207-2098482347.png)

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213194407159-2109616975.png)

在源文件右击添加-->添加新建项，点击C++文件（.cpp），名称、位置填好，就可以点击确定。

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213194728299-294765118.png)

源文件就建好了

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213194925809-1863506055.png)

在源文件里写好代码

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213195016633-1025076038.png)

点击菜单上的 Debug -> Start Without Debugging (或按下 ctrl + F5) :

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213195117194-1212636334.png)

![img](https://www.cainiaojc.com/run/images/cpp/1492716-20181213195152034-1911083322.png)

运行好第一个代码

## (二)C++基本知识

### 一、C++ 变量，字面量和常量

在本教程中，我们将借助示例来学习C ++中的变量，字面量和常量。

#### C ++ 变量

在编程中，变量是用于保存数据的容器（存储区）。

为了表示存储区域，应该为每个变量赋予唯一的名称（标识符）。例如，

```c++
int age = 14;
```

在这里，age是int数据类型的变量，我们为其分配了一个整数值14。

注：int数据类型表明变量只能容纳整数。同样，如果必须存储小数和指数，则可以使用double数据类型。

在下一个教程中，我们将详细了解所有数据类型。

变量的值可以更改，因此名称为variable(变量)。

```c++
int age = 14;   // age 为 14

age = 17;       // age 为 17
```

变量命名规则

- 变量名只能是字母（A-Z，a-z）和数字（0-9）或者下划线（_）组成。
- 变量名不能以数字开头，第一个字母必须是字母或者下划线开头。。
- 变量名区分大小写。
- 变量名称不能是关键字，以免冲突。例如，int是用于表示整数的关键字。
- 变量名可以以下划线开头。但是，这不是一个好习惯。

注意：我们应该尝试给变量起有意义的名字。例如，first_name是比fn变量名更好。

#### C ++ 字面量

字面量是用于表示固定值的数据。它们可以直接在代码中使用。例如：1，2.5，'c' 等。

这里，1、2.5和“c”是字面量。为什么?你不能给这些项赋不同的值。

这是C ++编程中不同字面量的列表。

##### 1、整数字面量

整数是没有任何小数或指数部分的数字字面量（与数字关联）。C编程中有三种类型的整数字面量：

- 十进制（以10为底）
- 八进制（以8为底）
- 十六进制（以16为底）

例如：

- 十进制数: 0, -9, 22 etc
- 八进制数: 021, 077, 033 etc
- 十六进位制数: 0x7f, 0x2a, 0x521 etc

在C ++编程中，八进制以0开头，十六进制以0x开头。

##### 2、浮点字面量

浮点字面量是具有分数形式或指数形式的数字字面量。例如：

```c++
-2.0

0.0000234

-0.22E-5
```

注意： E-5 = 10-5

##### 3、字符字面量

通过将单个字符括在单引号内来创建字符字面量。例如：'a'，'m'，'F'，'2'，'}'等。

##### 4、转义符

有时，在C ++编程中必须使用不能键入或具有特殊含义的字符。例如，换行符（回车），制表符，问号等。

为了使用这些字符，使用了转义序列。

| 转义符 | 描述         |
| ------ | ------------ |
| \\b    | 退格(BS)     |
| \\f    | 换页(FF)     |
| \\n    | 换行(LF)     |
| \\r    | 回车(CR）    |
| \\t    | 水平制表(HT) |
| \\v    | 垂直制表(VT) |
| \\\\   | 反斜杠       |
| \\'    | 单引号字符   |
| \\\"   | 双引号字符   |
| \\?    | 问号字       |
| \\0    | 空字符(NULL) |

##### 5、字符串字面量

字符串字面量是用双引号引起来的一系列字符。例如：

- "good\"		字符串常量
- \"\"				 空字符串常量
- " \"				空格的字符串常量
- \"x\"			   具有单个字符的字符串常量
- \"Earth is round\\n\"		用换行符打印字符串

我们将在C ++字符串教程中详细了解字符串。

#### C ++ 常量

在C ++中，我们可以创建其值无法更改的变量。为此，我们使用const关键字来定义一个常量。这是一个实例：

```c++
const int LIGHT_SPEED = 299792458;

LIGHT_SPEED = 2500 // 错误! LIGHT_SPEED 是一个常量
```

在这里，我们使用了关键字const来声明名为LIGHT_SPEED的常量。如果尝试更改的值LIGHT_SPEED，则会抛出错误消息。

还可以使用#define预处理器指令创建常量。我们将在c++宏教程中详细学习它。

### 二.、C++ 数据类型

在本教程中，我们将借助示例学习C ++编程中的基本数据类型，例如int，float，char等。

在C ++中，数据类型是变量的声明。这确定了与变量关联的数据的类型和大小。例如，

```c++
int age = 13;
```

这里age是type的变量int。这意味着该变量只能存储2或4个字节的整数。

#### C ++基本数据类型

下表显示了基本数据类型，其含义和大小（以字节为单位）：

| 类型     | 关键字  | 大小           |
| -------- | ------- | -------------- |
| 布尔型   | bool    | 1 字节         |
| 字符型   | char    | 1 字节         |
| 整型     | int     | 2 字节或 4字节 |
| 浮点型   | float   | 4 字节         |
| 双浮点型 | double  | 8 字节         |
| 无类型   | void    | 0 字节         |
| 宽字符型 | wchar_t | 2 字节         |

现在，让我们更详细地讨论这些基本数据类型。

##### 1.C ++ int （整型）

int关键字用来表示整数。

它的大小通常为4个字节。意思是，它可以存储从-2147483648 到 214748647的值。

例如，

```c++
int salary = 85000;
```

##### 	2. C ++float和double（浮点和双浮点型）	

float和double用于存储浮点数（小数和指数）。

float的大小是4字节，double的大小是8字节。因此，double的精度是float的两倍。要了解更多，请参考c++ float和double。

例如，

```c++
cfloat area = 64.74;

double volume = 134.64534;
```

如上所述，这两种数据类型也用于指数。例如，

```c++
double distance = 45E12    // 45E12 等于 45*10^12
```

##### 3.C ++ char（字符型）

关键字char用于字符。

它的大小是1个字节。

C ++中的字符用单引号' '引起来。

例如，

```c++
char test = 'h';
```

注意：在C ++中，整数值存储在char变量中，而不是字符本身。

##### 4.C ++ wchar_t （宽字符型）

宽字符wchar_t类似于char数据类型，不同之处在于它的大小是2个字节而不是1个字节。

它用于表示比char单个字符需要更多内存来表示它们的字符。

例如，

```c++
wchar_t test = L'ם'  // 存储希伯来语字符
```

注意引号前的字母L。

注意：在C ++ 11中还引入了另外两个固定大小的字符类型char16_t和char32_t。

##### 5.C ++ bool （布尔型）

bool数据类型有两个可能的值：true或false。

布尔用于条件语句和循环（我们将在后面的章节中学习）。

例如，

```c++
bool cond = false;
```



##### 6.C ++ void（无类型）

void关键字表示不存在数据。这意味着“没有”或“没有值”。

当我们学习函数和指针时，会使用到void。

注意：我们不能声明void类型的变量。

#### C ++类型修饰符

我们可以使用类型修饰符来进一步修改一些基本数据类型。C ++中有4种类型修饰符。他们是：

- signed
- unsigned
- short
- long

我们可以使用上述修饰符修改以下数据类型：

- int
- double
- char

C ++修改的数据类型列表

| 类型               | 位            | 范围                                                    |
| ------------------ | ------------- | ------------------------------------------------------- |
| char               | 1 个字节      | -128 到 127 或者 0 到 255                               |
| unsigned char      | 1 个字节      | 0 到 255                                                |
| signed char        | 1 个字节      | -128 到 127                                             |
| int                | 4 个字节      | -2147483648 到 2147483647                               |
| unsigned int       | 4 个字节      | 0 到 4294967295                                         |
| signed int         | 4 个字节      | -2147483648 到 2147483647                               |
| short int          | 2 个字节      | -32768 到 32767                                         |
| unsigned short int | 2 个字节      | 0 到 65,535                                             |
| signed short int   | 2 个字节      | -32768 到 32767                                         |
| long int           | 4 个字节      | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| signed long int    | 8 个字节      | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| unsigned long int  | 8 个字节      | 0 到 18,446,744,073,709,551,615                         |
| float              | 4 个字节      | 4个字节（32位）内存空间，+/- 3.4e +/- 38 (~7 个数字)    |
| double             | 8 个字节      | 8 个字节（64位）内存空间，+/- 1.7e +/- 308 (~15 个数字) |
| long double        | 16个字节      | 16 个字节（128位）内存空间，可提供18-19位有效数字。     |
| wchar_t            | 2 或 4 个字节 | 1 个宽字符                                              |

让我们看一些实例。

```c++
long b = 4523232;
long int c = 2345342;
long double d = 233434.56343;
short d = 3434233; // 错误！ 超出范围
unsigned int a = -5;    //错误！ 只能存储正数或0
```

long int c = 2345342;

long double d = 233434.56343;

short d = 3434233; // 错误！ 超出范围

unsigned int a = -5;    //错误！ 只能存储正数或0

#### 派生数据类型

从基本数据类型派生的数据类型是派生类型。例如：数组，指针，函数类型，结构等。

我们将在后面的教程中了解这些派生的数据类型。

### 三、C++ 输入输出

在本教程中，我们将通过示例学习如何使用cin对象从用户获取输入，以及使用cout对象向用户显示输出。

#### C ++输出

在C ++中，cout将格式化的输出发送到标准输出设备，例如屏幕。我们将cout对象与<<运算符一起使用以显示输出。

##### 示例1：字符串输出

```c++
#include <iostream>

using namespace std;

int main() {   

// 打印双引号括起来的字符串

   cout << \"这是C ++编程\";    

   return 0;

}
```

输出结果

```c++
这是C ++编程
```

**该程序如何工作？**

我们首先包含允许显示输出的iostream头文件。

cout对象是在std命名空间内定义。要使用std命名空间，我们使用了using namespace std;语句。

每个C ++程序都以main()函数开头。 代码执行从main()函数的开头开始。

cout是一个在引号“”内打印字符串的对象。 其后是<<运算符。\nreturn 0;是main()函数的“退出状态”。程序以这个语句结束，但是，这个语句不是强制性的。

##### 示例2：数字和字符输出

要打印数字和字符变量，我们使用相同的cout对象，但不使用引号。

```c++
#include <iostream>

using namespace std;

int main() {    

	int num1 = 70;

	double num2 = 256.783;    
    
	char ch = 'A';    

	cout << num1 << endl;    // 打印整数    
	
	cout << num2 << endl;    // 打印双浮点数    

	cout << "character: " << ch << endl;    // 打印字符串    

	return 0;

}
```

输出结果

```c++
70

256.783

character: A
```

**注意：**

endl的作用是换行 可以插入到输出流中,效果为在输出结果中插入换行符'\\n'。这就是每个输出都显示在新行中的原因。

如果我们想在单个语句中打印不同的变量，字符串等，则可以多次使用<<运算符。例如：

```c++
cout << "character: " << ch << endl;
```

#### C ++输入

在C ++中，cin从标准输入设备（例如键盘）获取格式化的输入。 我们使用cin对象和>>运算符进行输入。

##### 示例3：整数输入/输出

```c++
#include <iostream>

using namespace std;

int main() {

    int num;

    cout << "输入一个整数: "; 

    cin >> num;   // 接受输入 

    cout << "这个数字是: "<< num;

    return 0;

}
```

**输出结果**

```c++
输入一个整数: 70

这个数字是: 70
```

在程序中，我们使用了

```c++
cin >> num;
```

接受用户的输入。输入存储在num变量中。我们使用>>运算符和cin进行输入。

**注意**：如果不包含该using namespace std;语句，则需要使用std::cin代替cin。

#### C ++接受多个输入

示例

```c++
#include <iostream>

using namespace std;

int main() {    

	char a;

	int num;

	cout << "输入一个字符和一个整数: ";
	
	cin >> a >> num;

	cout << "字符: " << a << endl;

	cout << "数字: " << num;

	return 0;

}
```

**输出结果**

```c++
输入一个字符和一个整数: F

23

字符: F

数字: 23
```

### 四、C++ 类型转换

在本教程中，我们将借助示例学习C ++类型转换的基础知识。

C ++允许我们将一种类型的数据转换为另一种类型的数据。这称为类型转换。

C ++中有两种类型的类型转换。

1. 隐式转换
2. 显式转换（也称为强制类型转换）

相关转换：将 C ++字符串转换为int  C ++ String转换为float / double

#### 隐式类型转换

由编译器自动完成的类型转换称为隐式类型转换。这种类型的转换也称为自动转换。

让我们看一下隐式类型转换的两个实例。

示例1：从int转换为double

```c++
// 隐式类型转换的工作方式

#include <iostream>

using namespace std;

int main() {

   // 为num_int分配一个int值

   int num_int = 9;   

   // 声明一个double变量

   double num_double;   // 隐式转换

   // 将int值分配给double变量

   num_double = num_int;

   cout << "num_int = " << num_int << endl;   

   cout << "num_double = " << num_double << endl;

   return 0;

}
```

**输出结果**

```c++
num_int = 9

num_double = 9
```

在程序中，我们已将int数据分配给double变量。

```c++
num_double = num_int;
```

此处，在将int值分配给num_double变量之前，它会由编译器自动转换为double。 这是隐式类型转换的示例。

示例2：自动从double转换为int

```c++
//隐式类型转换的工作方式

#include <iostream>

using namespace std;

int main() {

   int num_int;

   double num_double = 9.99;

   // 隐式转换

   // 将一个double值赋给一个int变量

   num_int = num_double;

   cout << "num_int = " << num_int << endl;

   cout << "num_double = " << num_double << endl;

   return 0;

}
```

**输出结果**

```c++
num_int = 9

num_double = 9.99
```

在程序中，我们已将double数据分配给int变量。

```c++
num_double = num_int;
```

在此，将double值分配给num_int变量之前，编译器会自动将其转换为int。 这也是隐式类型转换的示例。

注意：由于int不能有小数部分，因此在上面的示例中，小数点后的数字被截断了。

转换期间的数据丢失（窄化转换）

从上面的示例可以看出，从一种数据类型转换为另一种数据类型很容易导致数据丢失。当较大类型的数据转换为较小类型的数据时，会发生这种情况。									   

![如果将较大类型的数据转换为较小类型，则C ++中的数据丢失。](https://www.cainiaojc.com/run/images/cpp-type-conversion.png)										

#### C ++显式转换

当用户手动将数据从一种类型更改为另一种类型时，这称为**显式转换**。这种类型的转换也称为**强制类型转换**。

我们可以使用三种主要方法在C ++中使用显式转换。他们是：

1. C型类型强制转换(也称为强制转换符号)
2. 函数表示法(也称为老式c++风格的类型转换)
3. 类型转换运算符

##### C 风格转换 

顾名思义，这种类型的转换受到**C编程语言的**青睐。也称为**强制转换表示法**。

这种样式的语法是：

```c++
(data_type)expression;
```

例如，

```c++
// 初始化int变量
int num_int = 26;

// 声明double变量
double num_double;

// 从int转换为double
num_double = (double)num_int;
```

##### 函数样式转换

我们还可以使用类似符号的函数将数据从一种类型转换为另一种类型。

这种类型的语法是：

```c++
data_type(expression);
```

例如，

```c++
// 初始化int变量
int num_int = 26;

// 声明double变量
double num_double;

// 从int转换为double
num_double = double(num_int);
```

示例3：类型转换

```c++
#include <iostream>

using namespace std;

int main() {
    // 初始化double变量
    double num_double = 3.56;
    cout << "num_double = " << num_double << endl;

    // 从double到int的C风格转换
    int num_int1 = (int)num_double;
    cout << "num_int1   = " << num_int1 << endl;

    // 从double到int的函数样式转换
    int num_int2 = int(num_double);
    cout << "num_int2   = " << num_int2 << endl;

    return 0;
}
```

**输出结果**

```c++
num_double = 3.56
num_int1   = 3
num_int2   = 3
```

我们使用**C风格类型转换**和**函数样式转换进行类型转换，**并显示结果。由于它们执行相同的任务，因此两者都给我们相同的输出。

##### 类型转换运算符

除了这两个类型转换外，C ++还具有四个用于类型转换的运算符。它们被称为**类型转换运算符**。他们是：

- static_cast
- dynamic_cast
- const_cast
- reinterpret_cast

我们将在以后的教程中了解这些强制转换。

### 五、C++ 运算符

在本教程中，我们将借助示例学习C ++中不同类型的运算符。 在编程中，运算符是对值或变量进行运算的符号。

运算符是对变量和值执行运算的符号。例如，+是用于加法的运算符，而 - 是用于减法的运算符。

C ++中的运算符可以分为六种类型：

1. 算术运算符
2. 赋值运算符
3. 关系运算符
4. 逻辑运算符
5. 按位运算符
6. 其他运算符

#### 1. C ++算术运算符

算术运算符用于对变量和数据执行算术运算。例如，

```c++
a + b;
```

在此，+运算符用于将两个变量a和b相加。同样，C ++中还有其他各种算术运算符。

假设变量 A 的值为 10，变量 B 的值为 20，则：

| 运算符 | 描述                             | 实例             |
| :----- | :------------------------------- | :--------------- |
| +      | 把两个操作数相加                 | A + B 将得到 30  |
| -      | 从第一个操作数中减去第二个操作数 | A - B 将得到 -10 |
| *      | 把两个操作数相乘                 | A * B 将得到 200 |
| /      | 分子除以分母                     | B / A 将得到 2   |
| %      | 取模运算符，整除后的余数         | B % A 将得到 0   |
| ++     | 自增运算符，整数值增加 1         | A++ 将得到 11    |
| --     | 自减运算符，整数值减少 1         | A-- 将得到 9     |

**示例1：算术运算符**

```c++
#include <iostream>
using namespace std;

int main() {
    int a, b;
    a = 7;
    b = 2;

    // 打印a和b的和
    cout << "a + b = " << (a + b) << endl;

    // 打印a和b的差
    cout << "a - b = " << (a - b) << endl;

    // 打印a和b的乘积
    cout << "a * b = " << (a * b) << endl;

    // 打印a除以b
    cout << "a / b = " << (a / b) << endl;

    // 打印a和b的模（余数）
    cout << "a % b = " << (a % b) << endl;

    return 0;
}
```

**输出结果**

```c++
a + b = 9
a - b = 5
a * b = 14
a / b = 3
a % b = 1
```

在这里，运算符+、- 和 * 分别计算加法、减法和乘法，正如我们所期望的那样。

**/ 除法运算符**

注意我们程序中的操作（a / b）。  / 运算符是除法运算符。

从上面的示例可以看到，如果一个整数除以另一个整数，我们将得到商。但是，如果除数或被除数是浮点数，我们将以小数形式得到结果。

```c++
在C++中,

7/2 = 3
7.0 / 2 = 3.5
7 / 2.0 = 3.5
7.0 / 2.0 = 3.5
```

**％ 模运算符**

模运算符 % 计算余数。当a (9)除以b(4)，余数为**1**。

**注意：**%操作只能与整数使用。

##### 自增和自减运算符

C ++还分别提供了递增和递减运算符：++和--。

++将操作数的值增加**1**。

-- 将操作数的值减少**1**。

例如，

```c++
int num = 5;

// num增加1
++num;
```

这里，num的值从初始值5增加到6。

**示例2：增量和减量运算符**

```c++
// 递增和递减运算符的工作

#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 100, result_a, result_b;

    // 将a加1并将结果存储在result_a中
    result_a = ++a;
    cout << "result_a = " << result_a << endl;


    // 将b减1并将结果存储在result_b中
    result_b = --b;
    cout << "result_b = " << result_b << endl;

    return 0;
}
```

**输出结果**

```c++
result_a = 11
result_b = 99
```

在上面的程序中，我们使用++和-运算符作为前缀。 我们还可以将这些运算符用作后缀。

这些运算符用作前缀与用作后缀时略有不同。

#### 2. C ++ 赋值运算符

在C ++中，赋值运算符用于将值赋给变量。例如，

```c++
// 将5赋值给a
a = 5;
```

这里，我们给变量a赋了一个值5。

| 运算符 | 实例    | 等同       |
| :----- | :------ | :--------- |
| =      | a = b;  | a = b;     |
| +=     | a += b; | a = a + b; |
| -=     | a -= b; | a = a - b; |
| *=     | a *= b; | a = a * b; |
| /=     | a /= b; | a = a / b; |
| %=     | a %= b; | a = a % b; |

**示例2：赋值运算符**

```c++
#include <iostream>
using namespace std;

int main() {
    int a, b, temp;

    // a赋值2
    a = 2;

    //b赋值7
    b = 7;

   // 将a的值分配给temp
   temp = a;    // temp将为 2
   cout << "temp = " << temp << endl;

    // 把a和b的和赋值给a
    a += b;       // a = a +b
    cout << "a = " << a << endl;

    return 0;
}
```

**输出结果**

```c++
temp = 2
a = 9
```

#### 3. C ++关系运算符

关系运算符用于检查两个操作数之间的关系。例如，

```c++
// 检查a是否大于b
a > b;
```

在这里，>是一个关系运算符。它检查是否a大于b。

如果该关系为**true**，则返回**1；**如果该关系为**false**，则返回**0**。

假设变量 A 的值为 5，变量 B 的值为 11，则：

| 运算符 | 描述                                                         | 实例              |
| :----- | :----------------------------------------------------------- | :---------------- |
| ==     | 检查两个操作数的值是否相等，如果相等则条件为真。             | (A == B) 不为真。 |
| !=     | 检查两个操作数的值是否相等，如果不相等则条件为真。           | (A != B) 为真。   |
| >      | 检查左操作数的值是否大于右操作数的值，如果是则条件为真。     | (A > B) 不为真。  |
| <      | 检查左操作数的值是否小于右操作数的值，如果是则条件为真。     | (A < B) 为真。    |
| >=     | 检查左操作数的值是否大于或等于右操作数的值，如果是则条件为真。 | (A >= B) 不为真。 |
| <=     | 检查左操作数的值是否小于或等于右操作数的值，如果是则条件为真。 | (A <= B) 为真。   |

**示例4：关系运算符**

```c++
#include <iostream>
using namespace std;

int main() {
    int a, b;
    a = 3;
    b = 5;
    bool result;

    result = (a == b);   // false
    cout << "3 == 5 计算结果为 " << result << endl;

    result = (a != b);  // true
    cout << "3 != 5 计算结果为 " << result << endl;

    result = a > b;   // false
    cout << "3 > 5 计算结果为 " << result << endl;

    result = a < b;   // true
    cout << "3 < 5 计算结果为 " << result << endl;

    result = a >= b;  // false
    cout << "3 >= 5 计算结果为 " << result << endl;

    result = a <= b;  // true
    cout << "3 <= 5 计算结果为 " << result << endl;

    return 0;
}
```

**输出结果**

```c++
3 == 5 计算结果为 0
3 != 5 计算结果为 1
3 > 5 计算结果为 0
3 < 5 计算结果为 1
3 >= 5 计算结果为 0
3 <= 5 计算结果为 1
```

**注意**：关系运算符用于决策和循环。

#### 4. C ++逻辑运算符

逻辑运算符用于检查表达式是**true**还是**false**。如果表达式为**true**，则返回**1；**如果表达式为**false**，则返回**0**。

p>假设变量 A 的值为 1，变量 B 的值为 0，则：

| 运算符 | 描述                                                         | 实例              |
| :----- | :----------------------------------------------------------- | :---------------- |
| &&     | 称为逻辑与运算符。如果两个操作数都非零，则条件为真。         | (A && B) 为假。   |
| \|\|   | 称为逻辑或运算符。如果两个操作数中有任意一个非零，则条件为真。 | (A \|\| B) 为真。 |
| !      | 称为逻辑非运算符。用来逆转操作数的逻辑状态。如果条件为真则逻辑非运算符将使其为假。 | !(A && B) 为真。  |

在C ++中，逻辑运算符通常用于决策制定。为了进一步了解逻辑运算符，让我们看下面的示例，

```c++
假设,
a = 5
b = 8

假如,

(a > 3) && (b > 5) 计算结果为 true
(a > 3)  && (b < 5) 计算结果为 false

(a > 3) || (b > 5) 计算结果为 true
(a > 3) || (b < 5) 计算结果为 true
(a < 3) || (b < 5) 计算结果为 false

!(a == 3) 计算结果为 true
!(a > 3) 计算结果为 false
```

**示例5：逻辑运算符**

```c++
#include <iostream>
using namespace std;

int main() {
    bool result;

    result = (3 != 5) && (3 < 5);     // true
    cout << "(3 != 5) && (3 < 5) 计算结果为 " << result << endl;

    result = (3 == 5) && (3 < 5);    // false
    cout << "(3 == 5) && (3 < 5) 计算结果为 " << result << endl;

    result = (3 == 5) && (3 > 5);    // false
    cout << "(3 == 5) && (3 > 5) 计算结果为 " << result << endl;

    result = (3 != 5) || (3 < 5);    // true
    cout << "(3 != 5) || (3 < 5) 计算结果为 " << result << endl;

    result = (3 != 5) || (3 > 5);    // true
    cout << "(3 != 5) || (3 > 5) 计算结果为 " << result << endl;

    result = (3 == 5) || (3 > 5);    // false
    cout << "(3 == 5) || (3 > 5) 计算结果为 " << result << endl;

    result = !(5 == 2);    // true
    cout << "!(5 == 2) 计算结果为 " << result << endl;

    result = !(5 == 5);    // false
    cout << "!(5 == 5) 计算结果为 " << result << endl;

    return 0;
}
```

**输出结果**

```c++
(3 != 5) && (3 < 5) 计算结果为 1
(3 == 5) && (3 < 5) 计算结果为 0
(3 == 5) && (3 > 5) 计算结果为 0
(3 != 5) || (3 < 5) 计算结果为 1
(3 != 5) || (3 > 5) 计算结果为 1
(3 == 5) || (3 < 5) 计算结果为 0
!(5 == 2) 计算结果为 1
!(5 == 5) 计算结果为 0
```

**逻辑运算符程序的用法**

- (3!= 5)&&(3 <5)求值为1，因为两个操作数(3!= 5)和(3 <5)均为1(true)。
- (3 == 5)&&(3 <5)求值为0，因为操作数(3 == 5)为0(false)。
- (3 == 5)&&(3> 5)求值为0，因为两个操作数(3 == 5)和(3> 5)均为0(false)。
- (3!= 5)||(3 <5)求值为1，因为两个操作数(3!= 5)和(3 <5)均为1(true)。
- (3!= 5)||(3> 5)求值为1，因为操作数(3!= 5)为1(true)。
- (3 == 5)||(3> 5)求值为0，因为两个操作数(3 == 5)和(3> 5)均为0(false)。
- !(5 == 2)求值为1，因为操作数(5 == 2)为0(false)。
- !(5 == 5)求值为0，因为操作数(5 == 5)为1(true)。

#### 5. C ++按位运算符

在C ++中，按位运算符用于对单个位执行操作。 它们只能与char和int数据类型一起使用。

下表显示了 C++ 支持的位运算符。假设变量 A 的值为 60，变量 B 的值为 13，则：

| 运算符 | 描述                                                         | 实例                                                         |
| :----- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| &      | 如果同时存在于两个操作数中，二进制 AND 运算符复制一位到结果中。 | (A & B) 将得到 12，即为 0000 1100                            |
| \|     | 如果存在于任一操作数中，二进制 OR 运算符复制一位到结果中。   | (A \| B) 将得到 61，即为 0011 1101                           |
| ^      | 如果存在于其中一个操作数中但不同时存在于两个操作数中，二进制异或运算符复制一位到结果中。 | (A ^ B) 将得到 49，即为 0011 0001                            |
| ~      | 二进制补码运算符是一元运算符，具有"翻转"位效果，即0变成1，1变成0。 | (~A ) 将得到 -61，即为 1100 0011，一个有符号二进制数的补码形式。 |
| <<     | 二进制左移运算符。左操作数的值向左移动右操作数指定的位数。   | A << 2 将得到 240，即为 1111 0000                            |
| >>     | 二进制右移运算符。左操作数的值向右移动右操作数指定的位数。   | A >> 2 将得到 15，即为 0000 1111                             |

要了解更多信息，请访问[C ++按位运算符](https://www.cainiaojc.com/cpp/cpp-bitwise-operators.html)。

除了上面讨论的运算符，也有一些其他运算符，如sizeof，?，.，&等，它们不能被整齐地划分为一个或另一个类型。我们将在以后的教程中学习更多关于这些操作符的内容。

#### 杂项运算符

下表列出了 C++ 支持的其他一些重要的运算符。

| 运算符                | 描述                                                         |
| :-------------------- | :----------------------------------------------------------- |
| sizeof                | [sizeof 运算符](https://www.cainiaojc.com/cpp/cpp-sizeof-operator.html)返回变量的大小。例如，sizeof(a) 将返回 4，其中 a 是整数。 |
| Condition ? X : Y     | [条件运算符](https://www.cainiaojc.com/cpp/cpp-conditional-operator.html)。如果 Condition 为真 ? 则值为 X : 否则值为 Y。 |
| ,                     | [逗号运算符](https://www.cainiaojc.com/cpp/cpp-comma-operator.html)会顺序执行一系列运算。整个逗号表达式的值是以逗号分隔的列表中的最后一个表达式的值。 |
| .（点）和  ->（箭头） | [成员运算符](https://www.cainiaojc.com/cpp/cpp-member-operators.html)用于引用类、结构和共用体的成员。 |
| Cast                  | [强制转换运算符](https://www.cainiaojc.com/cpp/cpp-casting-operators.html)把一种数据类型转换为另一种数据类型。例如，int(2.2000) 将返回 2。 |
| &                     | [指针运算符 &](https://www.cainiaojc.com/cpp/cpp-pointer-operators.html) 返回变量的地址。例如 &a; 将给出变量的实际地址。 |
| *                     | [指针运算符 *](https://www.cainiaojc.com/cpp/cpp-pointer-operators.html) 指向一个变量。例如，*var; 将指向变量 var。 |

#### C++ 中的运算符优先级

运算符的优先级确定表达式中项的组合。这会影响到一个表达式如何计算。某些运算符比其他运算符有更高的优先级，例如，乘除运算符具有比加减运算符更高的优先级。

例如 x = 7 + 3 * 2，在这里，x 被赋值为 13，而不是 20，因为运算符 * 具有比 + 更高的优先级，所以首先计算乘法 3*2，然后再加上 7。

下表将按运算符优先级从高到低列出各个运算符，具有较高优先级的运算符出现在表格的上面，具有较低优先级的运算符出现在表格的下面。在表达式中，较高优先级的运算符会优先被计算。

| 类别       | 运算符                                     | 结合性   |
| :--------- | :----------------------------------------- | :------- |
| 后缀       | () [] -> .  ++  - -                        | 从左到右 |
| 一元       | +  -  !  ~  ++  - -  (type)*  &  sizeof    | 从右到左 |
| 乘除       | *  /  %                                    | 从左到右 |
| 加减       | +  -                                       | 从左到右 |
| 移位       | << >>                                      | 从左到右 |
| 关系       | < <=  > >=                                 | 从左到右 |
| 相等       | ==  !=                                     | 从左到右 |
| 位与 AND   | &                                          | 从左到右 |
| 位异或 XOR | ^                                          | 从左到右 |
| 位或 OR    | \|                                         | 从左到右 |
| 逻辑与 AND | &&                                         | 从左到右 |
| 逻辑或 OR  | \|\|                                       | 从左到右 |
| 条件       | ?:                                         | 从右到左 |
| 赋值       | =  +=  -=  *=  /=  %=>>=  <<=  &=  ^=  \|= | 从右到左 |
| 逗号       | ,                                          | 从左到右 |

**示例：运算符优先级**

```c++
#include <iostream>
using namespace std;

int main() {

  // 先求出17 * 6
  int num1 = 5 - 17 * 6;

  // 与num1等效的表达式
  int num2 = 5 - (17 * 6);

  // 强制编译器先求5 - 17的值
  int num3 = (5 - 17) * 6;

  cout << "num1 = " << num1 << endl;
  cout << "num2 = " << num2 << endl;
  cout << "num3 = " << num3 << endl;

  return 0;
}
```

**输出结果：**

```c++
num1 = -97
num2 = -97
num3 = -72
```

**注意：由于C ++中有很多运算符具有多个优先级，因此强烈建议我们使用括号使代码更具可读性。**

### 六、C++ 注释

在本教程中，我们将学习C ++注释，为什么使用它们以及如何在示例的帮助下使用它们。

C ++注释是程序员可以添加的代码提示和功能说明，以使他们的代码更易于阅读和理解。注释会被C ++编译器完全忽略。

有两种向代码添加注释的方法：

- // -单行注释
- /* */ -多行注释

#### 单行注释

在C ++中，任何以开头的行//都是注释。例如，

```c++
// 声明一个变量
int a;

// 用值2初始化变量'a'
a = 2;
```

在这里，我们使用了两个单行注释：

- //声明一个变量
- //用值2初始化变量'a'

我们也可以这样使用单行注释：

```c++
int a;    // 声明一个变量
```

#### 多行注释

在C ++中，/**和**/之间的任何一行也是注释。例如，

```c++
/* 
   声明一个变量salary 
   存储员工工资
*/
int salary = 2000;
```

此语法可用于编写单行注释和多行注释。

#### 使用注释进行调试

注释也可以用于禁用代码以阻止其执行。例如，

示例

```c++
#include <iostream>
using namespace std;
int main() {
   cout << "some code";
   cout << ''error code;
   cout << "some other code";

   return 0;
}
```

如果在运行程序时出现错误，我们可以使用注释来禁用它，而不是删除容易出错的代码;这是一个很有用的调试工具。

示例

```c++
#include <iostream>
using namespace std;
int main() {
   cout << "some code";
   // cout << ''error code;
   cout << "some other code";

   return 0;
}
```

**提示：**请记住使用注释的快捷键；这真的很有帮助。对于大多数代码编辑器，它适用于Windows （Ctrl + /）和Mac（Cmd + /）。

#### 为什么要使用注释？

如果我们在代码上写注释，那么将来我们会更容易理解代码。而且，协作其他开发人员将更容易理解项目代码。

**注意：**注释不应该代替用英语解释写得不好的代码的方法。我们应该总是编写结构良好和自解释的代码。然后使用注释。

作为一般的经验法则，请使用注释来解释**为什么**您做了某件事，而不是您**如何**做某件事。

### 七、C++ 修饰符类型

在C ++编程中，**类型修饰符**用于更改基本[数据类型](https://www.cainiaojc.com/cpp/cpp-data-types.html)的含义。

C++ 允许在 **char、int 和 double** 数据类型前放置修饰符。修饰符用于改变基本类型的含义，所以它更能满足各种情境的需求。

下面列出了数据类型修饰符：

- signed
- unsigned
- long
- short

修饰符 **signed、unsigned、long 和 short** 可应用于整型，**signed** 和 **unsigned** 可应用于字符型，**long** 可应用于双精度型。

修饰符 **signed** 和 **unsigned** 也可以作为 **long** 或 **short** 修饰符的前缀。例如：**unsigned long int**。

C++ 允许使用速记符号来声明**无符号短整数**或**无符号长整数**。您可以不写 int，只写单词 **unsigned、short** 或 **unsigned、long**，int 是隐含的。例如，下面的两个语句都声明了无符号整型变量。

```c++
unsigned x;
unsigned int y;
```

为了理解 C++ 解释有符号整数和无符号整数修饰符之间的差别，我们来运行一下下面这个短程序：

示例

```c++
#include <iostream>
using namespace std;
 
/* 
 * 这个程序演示了有符号整数和无符号整数之间的差别
*/
int main()
{
   short int i;           // 有符号短整数
   short unsigned int j;  // 无符号短整数
 
   j = 50000;
 
   i = j;
   cout << i << " " << j;
 
   return 0;
}
```

当上面的程序运行时，会输出下列结果：

```c++
-15536 50000
```

上述结果中，无符号短整数 50,000 的位模式被解释为有符号短整数 -15,536。

这是一个类型修饰符说明列表：

| 数据类型           | 大小      | 含义                                                |
| :----------------- | :-------- | :-------------------------------------------------- |
| signed int         | 4 字节    | 用于整数（等效于int）                               |
| unsigned int       | 4 字节    | 只能存储非负整数                                    |
| short              | 2 字节    | 用于小整数（范围**-32768至32767**）                 |
| long               | 至少4字节 | 用于大整数（等于long int）                          |
| unsigned long      | 4 字节    | 用于大的正整数或0（等于unsigned long int）          |
| long long          | 8 字节    | 用于非常大的整数（等于long long int）。             |
| unsigned long long | 8 字节    | 用于非常大的正整数或0（等于unsigned long long int） |
| long double        | 8字节     | 用于大浮点数                                        |
| signed char        | 1 字节    | 用于字符（保证范围**-127到127**）                   |
| unsigned char      | 1 字节    | 用于字符（范围为**0到255**）                        |

#### short 类型修饰符

我们可以使用short的**小整数**（范围−32,767至+32,767）。

例如，

```c++
// 小整数
short a = 12345;
```

在这里，a是一个short整数变量。

**注意：** short等同于short int。

#### long 类型修饰符 

如果我们需要存储一个**大整数**（范围为-2147483647至2147483647），则可以使用类型修饰符long。例如，

示例

```c++
// 大整数
long b = 123456;
```

**注意：** long等同于long int。

long类型修饰符也可以与double变量一起使用。

示例

```c++
// 大浮点数
long double c = 0.333333333333333333L;
```

**注意：**为了表示long double，我们使用L后缀。如果我们不使用后缀L，则将其double转换为该值long double（可能会导致数据丢失）。

#### long long

long可以重复两次以创建long long类型。此类型用于比long更大的数字。long long类型修饰符只能与int一起使用。

例如，

```c++
// long long int
long long num = 12345678;
```

#### signed 和 unsigned 修饰符

有符号（signed）变量可以包含**正**整数**和负**整数，包括**零**。例如，

```c++
// 正整数值
signed int x = 23;

// 负整数值
signed int y = -13;

// 0值整数
signed int z = 0;
```

这里，

- x持有一个**正值**整数
- y持有一个**负值**整数
- z持有**零值**整数

**无符号变量**（unsigned）只能容纳非负整数。例如，

```c++
// 正值整数
unsigned int x = 2;
unsigned int y = 0;
```

这里，

- x 持有一个正值整数
- y 持零

通常，int变量可以存储范围为从 **-2,147,483,648 到 2,147,483,647** 的值。而unsigned int变量可以存储范围为 **0 到 4,294,967,295** 的值。

#### 有符号（signed），无符号（unsigned）和普通字符（plain char）

C ++有3种不同char类型：char，signed char和unsigned char。实际上，基本上只有两种类型：signed char和unsigned char。

这是因为即使char与标准C ++中的signed char或unsigned char不相同，不同的编译器也会根据自己的喜好将char视为signed char或unsigned char。

**注意：**当我们仅使用char而不是signed char或unsigned char时，此类型称为**plain char（普通字符）**。

您可能已经猜到了，signed char可以存储正整数和负整数，而unsigned char只能存储正整数（包括**0**）。

signed char可以存储的整数值的保证范围是**-127到127**，而unsigned char的范围是**0到255**。

示例

```c++
// 普通字符
char plain_1 = 65;
char plain_2 = 0;

// 带负值的普通字符
// 可能会导致某些编译器出现问题
char plain_3 = -56;

// signed char
signed char  sin_1 = 12;
signed char  sin_2 = 0;
signed char  sin_3 = -12;

// unsigned char
unsigned char  unsin_1 = -85;
unsigned char  unsin_2 = 0;
```

这里，

- plain_1 持有一个正值整数
- plain_2 持有零值整数
- sin_1 持有一个正值整数
- sin_2 持有零值整数
- sin_3 持有一个负值整数
- unsin_1 持有一个负值整数
- unsin_2 持有零值整数

**注意：**最好不要使用普通字符来执行数字操作；应使用signed char 或 unsigned char代替。纯字符应仅用于存储字符值。

#### C++ 中的类型限定符

类型限定符提供了变量的额外信息。

| 限定符   | 含义                                                         |
| :------- | :----------------------------------------------------------- |
| const    | **const** 类型的对象在程序执行期间不能被修改改变。           |
| volatile | 修饰符 **volatile** 告诉编译器不需要优化volatile声明的变量，让程序可以直接从内存中读取变量。对于一般的变量编译器会对变量进行优化，将内存中的变量值放在寄存器中以加快读写效率。 |
| restrict | 由 **restrict** 修饰的指针是唯一一种访问它所指向的对象的方式。只有 C99 增加了新的类型限定符 restrict。 |

### 八、C++ 数字

通常，当我们需要用到数字时，我们会使用原始的数据类型，如 int、short、long、float 和 double 等等。这些用于数字的数据类型，其可能的值和数值范围，我们已经在 C++ 数据类型一章中讨论过。

#### C++ 定义数字

我们已经在之前章节的各种示例中定义过数字。下面是一个 C++ 中定义各种类型数字的综合示例：

```c++
#include <iostream>
using namespace std;
 
int main ()
{
   // 数字定义
   short  s;
   int    i;
   long   l;
   float  f;
   double d;
   
   // 数字赋值
   s = 25;      
   i = 3000;    
   l = 5000000; 
   f = 530.57;  
   d = 50348.574;
   
   // 数字输出
   cout << "short  s :" << s << endl;
   cout << "int    i :" << i << endl;
   cout << "long   l :" << l << endl;
   cout << "float  f :" << f << endl;
   cout << "double d :" << d << endl;
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
short  s :25
int    i :3000
long   l :5000000
float  f :530.57
double d :50348.6
```

#### C++ 数学运算

在 C++ 中，除了可以创建各种函数，还包含了各种有用的函数供您使用。这些函数写在标准 C 和 C++ 库中，叫做**内置**函数。您可以在程序中引用这些函数。

C++ 内置了丰富的数学函数，可对各种数字进行运算。下表列出了 C++ 中一些有用的内置的数学函数。

为了利用这些函数，您需要引用数学头文件 **<cmath>**。

| 序号 | 函数 & 描述                                                  |
| :--- | :----------------------------------------------------------- |
| 1    | **double cos(double);** 该函数返回弧度角（double 型）的余弦。 |
| 2    | **double sin(double);** 该函数返回弧度角（double 型）的正弦。 |
| 3    | **double tan(double);** 该函数返回弧度角（double 型）的正切。 |
| 4    | **double log(double);** 该函数返回参数的自然对数。           |
| 5    | **double pow(double, double);** 假设第一个参数为 x，第二个参数为 y，则该函数返回 x 的 y 次方。 |
| 6    | **double hypot(double, double);** 该函数返回两个参数的平方总和的平方根，也就是说，参数为一个直角三角形的两个直角边，函数会返回斜边的长度。 |
| 7    | **double sqrt(double);** 该函数返回参数的平方根。            |
| 8    | **int abs(int);** 该函数返回整数的绝对值。                   |
| 9    | **double fabs(double);** 该函数返回任意一个浮点数的绝对值。  |
| 10   | **double floor(double);** 该函数返回一个小于或等于传入参数的最大整数。 |

下面是一个关于数学运算的简单示例：

```c++
#include <iostream>
#include <cmath>
using namespace std;
 
int main ()
{
   // 数字定义
   short  s = 20;
   int    i = -2000;
   long   l = 200000;
   float  f = 280.45;
   double d = 300.456;
 
   // 数学运算
   cout << "sin(d) :" << sin(d) << endl;
   cout << "abs(i)  :" << abs(i) << endl;
   cout << "floor(d) :" << floor(d) << endl;
   cout << "sqrt(f) :" << sqrt(f) << endl;
   cout << "pow( d, 2) :" << pow(d, 2) << endl;
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
sin(d) :-0.907332
abs(i)  :2000
floor(d) :300
sqrt(f) :16.7466
pow( d, 2) :90273.8
```

#### C++ 随机数

在许多情况下，需要生成随机数。关于随机数生成器，有两个相关的函数。一个是 **rand()**，该函数只返回一个伪随机数。生成随机数之前必须先调用 **srand()** 函数。

下面是一个关于生成随机数的简单示例。示例中使用了 **time()** 函数来获取系统时间的秒数，通过调用 rand() 函数来生成随机数：

```c++
#include <iostream>
#include <ctime>
#include <cstdlib>
 
using namespace std;
 
int main ()
{
   int i,j;
 
   // 设置种子
   srand( (unsigned)time( NULL ) );
 
   /* 生成 8 个随机数 */
   for( i = 0; i < 8; i++ )
   {
      // 生成实际的随机数
      j= rand();
      cout <<"随机数： " << j << endl;
   }
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
随机数： 21763
随机数： 15941
随机数： 846
随机数： 16376
随机数： 31767
随机数： 28949
随机数： 22265
随机数： 21475
```

### 九、C++ 关键字和标识符

在本教程中，我们将学习关键字（C ++编程中的保留关键字，它们是语法的一部分）。另外，我们还将学习标识符以及如何命名它们。

#### C++ 关键字

关键字是**预定义的**单词，对编译器具有特殊的含义。例如，

```c
int money;
```

这里，int是一个关键字，表示money是整数类型的变量。

这是所有C ++关键字的列表。（从C ++ 17开始）

| alignas    | decltype     | namespace        | struct       |
| ---------- | ------------ | ---------------- | ------------ |
| alignof    | default      | new              | switch       |
| and        | delete       | noexcept         | template     |
| and_eq     | do           | not              | this         |
| asm        | double       | not_eq           | thread_local |
| auto       | dynamic_cast | nullptr          | throw        |
| bitand     | else         | operator         | true         |
| bitor      | enum         | or               | try          |
| bool       | explicit     | or_eq            | typedef      |
| break      | export       | private          | typeid       |
| case       | extern       | protected        | typename     |
| catch      | false        | public           | union        |
| char       | float        | register         | unsigned     |
| char16_t   | for          | reinterpret_cast | using        |
| char32_t   | friend       | return           | virtual      |
| class      | goto         | short            | void         |
| compl      | if           | signed           | volatile     |
| const      | inline       | sizeof           | wchar_t      |
| constexpr  | int          | static           | while        |
| const_cast | long         | static_assert    | xor          |
| continue   | mutable      | static_cast      | xor_eq       |

**注意：**由于C ++是区分大小写的语言，因此所有关键字都必须用小写字母编写。

#### C++ 标识符

标识符是程序员给变量、类、函数或其他实体的唯一名称。例如,

```c++
int money;
double accountBalance;
```

在这里，money和accountBalance是标识符。

##### 标识符命名规则

- 标识符可以由字母，数字和下划线字符组成。
- 它对名称长度没有限制。
- 它必须以字母或下划线开头。
- 区分大小写。
- 我们不能将关键字用作标识符。

如果遵循上述规则，我们可以选择任何名称作为标识符。但是，我们应该为有意义的标识符提供有意义的名称。

##### 好坏标识符示例

| 不合法的识别符 | 错误的标识符 | 好的标识符  |
| :------------- | :----------- | :---------- |
| Total points   | T_points     | totalPoint  |
| 1list          | list_1       | list1       |
| float          | n_float      | floatNumber |

## (三)C++ 流程控制

### 一、C++ if, if...else和嵌套if...else

在本文中，您将学习使用不同形式的if..else语句在C ++程序中创建决策语句。

| 语句                                                         |
| :----------------------------------------------------------- |
| [if 语句 ](https://www.cainiaojc.com/cpp/cpp-if-else.html#if) |
| [if...else 语句](https://www.cainiaojc.com/cpp/cpp-if-else.html#if-else) |
| [嵌套if ... else语句](https://www.cainiaojc.com/cpp/cpp-if-else.html#nested-if-else) |
| [三元运算符](https://www.cainiaojc.com/cpp/cpp-if-else.html#conditional-operator) |

#### C ++ if语句

```c++
if (testExpression) 
{
   // 如果testExpression为真将执行的语句
}
```

if语句在括号内评估testExpression。

如果testExpression的计算结果为true，则执行if主体内的语句。

如果testExpression的计算结果为false，则跳过if主体内部的语句。

##### if语句如何工作？

![C ++编程中if语句的工作](https://www.cainiaojc.com/run/images/working-if-statement-C%2b%2b.jpg)

##### if语句流程图

![C ++编程中if语句的流程图](https://www.cainiaojc.com/run/images/flowchart-if-programming_0.jpg)

上图描述了if语句的工作。

**示例1：C ++ if语句**

```c++
// 程序打印用户输入的正数
// 如果用户输入负数，则跳过
 
#include <iostream>
using namespace std;

int main() 
{
    int number;
    cout << "输入一个整数: ";
    cin >> number;

    // 检查数字是否为正数
    if ( number > 0) 
    {
        cout << "你输入了一个正整数: " << number << endl;
    }

    cout << "这个语句总是被执行。";
    return 0;

}
```

**输出1**

```c++
输入一个整数: 5
你输入了一个正整数: 5
这个语句总是被执行。
```

**输出2**

```c++
输入一个整数: -5
这个语句总是被执行。
```

#### C ++ if...else 语句

如果测试表达式（test Expression）为true，则if...else在if语句的主体内执行代码，并跳过else主体内部的代码。

如果测试表达式（test Expression）为false，则在else语句主体内执行代码，并跳过if主体内的代码。

##### if.. else语句如何工作？

![C ++编程中if else语句的工作](https://www.cainiaojc.com/run/images/how-if-else-works-C%2b%2b.jpg)

##### if ... else的流程图

![C ++编程中if ... else语句的流程图](https://www.cainiaojc.com/run/images/flowchart-if-else-programming.jpg)

**示例2：C ++ if ... else语句**

```c++
//程序检查整数是正数还是负数
//该程序将0视为正数

#include <iostream>
using namespace std;

int main() 
{
    int number;
    cout << "输入一个整数: ";
    cin >> number;

    if ( number >= 0)
    {
        cout << "您输入了一个正整数：" << number << endl;
    }
    
    else
    {
        cout << "您输入了一个负整数： " << number << endl;
    }

    cout << "此行始终被打印。";
    return 0;
}
```

**输出结果**

```c++
输入一个整数: -4
您输入了一个负整数： -4.
此行始终被打印。
```

#### C ++ 嵌套if...else语句

if...else语句执行两个不同的代码，具体取决于测试表达式（Test expression）为true还是false。有时，必须从两种以上的可能性中进行选择。

使用嵌套if...else语句，您可以检查多个测试表达式（Test expression）并针对两个以上的条件执行不同的代码。

这意味着您可以在一个 if 或 else if 语句内使用另一个 if 或 else if 语句。

##### 嵌套if ... else的语法

```c++
if (testExpression1) 
{
   // 如果testExpression1为真，则执行语句
}
else if(testExpression2) 
{
   // 如果testExpression1为假，testExpression2为真，则执行的语句
}
else{
    if (testExpression 3) 
    {
       // 如果testExpression1和testExpression2为假，testExpression3为真，则执行的语句
    }
    else 
    {
       // 如果所有测试表达式均为假，将执行的语句
    }
}
```

**示例3：C ++ if...else嵌套**

```c++
// 程序检查一个整数是正、负还是零

#include <iostream>
using namespace std;

int main() 
{
    int number;
    cout << "输入一个整数: ";
    cin >> number;

    if ( number > 0)
    {
        cout << "您输入了一个正整数：" << number << endl;
    }
    else
    {
        if (number < 0)
            {
                cout<<"您输入了一个负整数： " << number << endl;
            }else{
             cout << "您输入了0。" << endl;
        }
    }

    cout << "This line is always printed.";
    return 0;
}
```

**输出结果**

```c++
输入一个整数: 0
您输入了0。
这一行总是打印出来的。
```

#### 条件/三元运算符（？：）

三元运算符对3个操作数进行运算，可以代替if...else语句来使用。

以下if代码：

```c++
if ( a < b ) {
   a = b;
}
else {
   a = -b;
}
```

您可以使用三元运算将以上代码替换为：

```c++
a = (a < b) ? b : -b;
```

三元运算符比if...else条件语句更短更具可读性。

### 二、C++ for 循环

在编程中使用循环来重复特定的代码块。在本教程中，您将学习在C ++编程中创建一个for循环（带有示例）。

在编程中使用循环来重复特定的块，直到满足某些结束条件为止。C ++编程中有三种循环类型：

1. for 循环
2. [while 循环](https://www.cainiaojc.com/cpp/cpp-do-while-loop.html)
3. [do... while循环](https://www.cainiaojc.com/cpp/cpp-do-while-loop.html)

#### C ++ for循环语法

```c++
for(initializationStatement; testExpression; updateStatement) {
    //代码
}
```

其中，仅testExpression是强制必须的。

#### for循环如何工作？

1. 初始化语句（initializationStatement）仅在开始时执行一次。
2. 然后，评估测试表达式（testExpression）。
3. 如果测试表达式（testExpression）为false，则for循环终止。但是，如果测试表达式（testExpression）为true，则执行for 循环体内的代码，并更新update表达式（updateStatement）。
4. 再次评估测试表达式（testExpression），然后重复此过程，直到测试表达式（testExpression）为false。

#### C ++中for循环的流程图

![C ++编程中for循环的流程图](https://www.cainiaojc.com/run/images/for-loop.jpg)

**示例1：C ++ for循环**

```c++
// C ++程序查找数字的阶乘
// n阶乘= 1 * 2 * 3 * ... * n

#include <iostream>
using namespace std;

int main() 
{
    int i, n, factorial = 1;

    cout << "输入一个正整数: ";
    cin >> n;

    for (i = 1; i <= n; ++i) {
        factorial *= i;   // factorial = factorial * i;
    }

    cout<< "计算 "<<n<<" 的阶乘 = "<<factorial;
    return 0;
}
```

**输出结果**

```c++
输入一个正整数: 5
计算 5 的阶乘= 120
```

在程序中，要求用户输入一个正整数，该整数存储在变量n中（假设用户输入了5）。这是for 循环的工作流程：

1. 最初i等于1，测试表达式为true，阶乘为1。
2. i 更新为2，测试表达式为true，阶乘变为2。
3. i 更新为3，测试表达式为true，阶乘变为6。
4. i 更新为4，测试表达式为true，阶乘变为24。
5. i 更新为5，测试表达式为true，阶乘变为120。
6. i更新为6，测试表达式为false，for循环终止。

在以上程序中，变量i不在for循环外使用。在这种情况下，最好在for循环中（在初始化语句中）声明变量。如下所示：

```c++
#include <iostream>
using namespace std;

int main() 
{
    int n, factorial = 1;

    cout << "输入一个正整数: ";
    cin >> n;

    for (int i = 1; i <= n; ++i) {
        factorial *= i;   // factorial = factorial * i;
    }

    cout<< "计算 "<<n<<" 的阶乘 = "<<factorial;
    return 0;
}
```

这个代码实现的效果和上面的代码效果是一致的。

### 三、C++ while 和 do...while 循环

在编程中使用循环来重复特定的代码块。在本文中，您将学习在C ++编程中创建while和do ... while循环。

在计算机编程中，循环重复执行特定的代码块，直到满足某些结束条件为止。

C ++编程中有3种循环类型：

- [for 循环](https://www.cainiaojc.com/cpp/cpp-for-loop.html)
- while 循环
- do...while 循环

#### C ++ while循环

##### while循环的语法

```
while (testExpression) 
{
     // 要执行的代码
}
```

其中，在while循环的每个条目上检查testExpression。

##### while循环如何工作？

- while循环评估测试表达式（testExpression）。
- 如果测试表达式（testExpression）为true，则会评估while循环体内的代码。
- 然后，再次评估测试表达式（testExpression）。这个过程一直进行到测试表达式（testExpression）为false。
- 当测试表达式（testExpression）为false时，while循环终止。

##### While循环流程图

![C ++编程中while循环的流程图](https://www.cainiaojc.com/run/images/while-loop_0.jpg)

**示例1：C ++ while 循环语句**

```c++
// C ++程序来计算数字的阶乘
// n的阶乘= 1 * 2 * 3 ... * n

#include <iostream>
using namespace std;

int main() 
{
    int number, i = 1, factorial = 1;

    cout << "输入一个正整数: ";
    cin >> number;
    
    while ( i <= number) {
        factorial *= i;      //factorial = factorial * i;
        ++i;
    }

    cout<<"计算出 "<< number <<" 的阶乘= "<< factorial;
    return 0;
}
```

**输出结果**

```c++
输入一个正整数: 4
计算出 4 的阶乘= 24
```

在这个程序中，要求用户输入一个存储在变量number中的正整数。假设用户输入4。

然后，while循环开始执行代码。这是while循环的工作方式：

1. 最初，i = 1测试表达式i <= number为true，阶乘变为1。
2. 变量i更新为2，测试表达式为true，阶乘变为2。
3. 变量i更新为3，测试表达式为true，阶乘变为6。
4. 变量i更新为4，测试表达式为true，阶乘变为24。
5. 变量i更新为5，测试表达式为false，而循环终止。

#### C ++ do... while 循环语句

do ... while循环是while循环的变体，但有一个重要区别。do ... while循环的主体在检查测试表达式（testExpression）之前执行一次。

##### do..while循环的语法

```
do {
   // 执行代码;
}
while (testExpression);
```

##### do... while循环如何工作？

- 循环体内的代码至少执行一次。然后，再检查测试表达式（testExpression）。
- 如果测试表达式（testExpression）为true，则执行循环主体。这个过程一直持续到测试表达式（testExpression）变为false。
- 当测试表达式（testExpression）为false时，do ... while循环终止。

##### do ... while循环流程图

![C ++编程中的while循环流程图](https://www.cainiaojc.com/run/images/do-while-loop.jpg)

**示例2：C ++ do ... while循环**

```c++
// C++程序来添加数字，直到用户输入0
#include <iostream>
using namespace std;

int main() 
{
    float number, sum = 0.0;
    
    do {
        cout<<"输入一个数字: ";
        cin>>number;
        sum += number;
    }
    while(number != 0.0);

    cout<<"总和 = "<<sum;
    
    return 0;
}
```

**输出结果**

```c++
输入一个数字: 2
输入一个数字: 3
输入一个数字: 4
输入一个数字: -4
输入一个数字: 2
输入一个数字: 4.4
输入一个数字: 2
输入一个数字: 0
```

### 四、C++ break和continue 语句

在本文中，您将了解C ++语句：break和continue 语句。更具体地说，它们是什么，何时使用它们以及如何有效使用它们。

在C ++中，有两个语句break;，continue;专门用于更改程序的正常流程。

有时，希望跳过某个测试条件的循环执行，或者不检查条件就立即终止它。

例如：您想遍历所有65岁以上老年人的数据。或者，您想查找20岁以下的第一个人。

在此类情况下，可以使用一条continue;或break;语句。

#### C ++ break 语句

break；语句出现时将立即终止循环（[for](https://www.cainiaojc.com/cpp/cpp-for-loop.html)，[while 和 do..while loop](https://www.cainiaojc.com/cpp/cpp-do-while-loop.html)）和 [switch语句](https://www.cainiaojc.com/cpp/cpp-switch-case.html)。

##### break语法

```
break;
```

在实际实践中，break语句几乎总是在循环中的条件语句(if…else)中使用。

##### break语句如何工作？

![C ++编程中break语句的工作](https://www.cainiaojc.com/run/images/working-break.jpg)

**示例1：C ++ break 语句** 

**C ++程序添加用户输入的所有数字，直到用户输入0。**

示例

```
// C ++程序演示break语句的工作

#include <iostream>
using namespace std;
int main() {
    float number, sum = 0.0;

    // 测试表达式始终为真
    while (true)
    {
        cout << "输入一个数字: ";
        cin >> number;
        
        if (number != 0.0)
        {
            sum += number;
        }
        else
        {
            // 如果数字等于0.0，则终止循环
            break;
        }

    }
    cout << "总和 = " << sum;

    return 0;
}
```

**输出结果**

```
输入一个数字: 5
输入一个数字: 3.4
输入一个数字: 6.7
输入一个数字: -4.5
输入一个数字: 0
总和 = 10.6
```

在上面的程序中，测试表达式始终为true。

要求用户输入一个存储在变量number中的数字。如果用户输入的数字不是0，则该数字将被加到sum并存储到sum中。

同样，要求用户输入另一个数字。 当用户输入0时，if语句中的测试表达式为false，执行else的主体，终止循环。

最后，显示总和。

#### C ++ continue语句

有时有必要在循环中跳过某些测试条件。在这种情况下，continue;在C ++编程中使用语句。

##### continue的语法

```
continue;
```

实际上， continue;语句几乎总是在条件语句中使用。

##### continue工作流程

![C ++编程中的continue语句的工作](https://www.cainiaojc.com/run/images/working-continue.jpg)

**示例2：C ++继续**

**C ++程序显示1到10之间的整数，除了6和9。**

示例

```
#include <iostream>
using namespace std;

int main()
{
    for (int i = 1; i <= 10; ++i)
    {
        if ( i == 6 || i == 9)
        {
            continue;
        }
        cout << i << "\t";
    }
    return 0;
}
```

**输出结果**

```
1	2	3	4	5      7	8	10	
```

在上述程序中，当i为6或9时,使用continue;语句跳过，其他条件下在循环内执行 cout << i << "\t"。

### 五、C++ switch 语句

在本文中，您将学习在C ++编程中创建一个switch语句（带有示例）。

C++ **switch语句**从多个条件执行一个语句。 它就类似于在C++中的`if-else-if`语句。

但switch语句通常比if ... else更快。另外，switch语句的语法更简洁，更易于理解。

#### C ++ switch ...case 语句语法

```
switch (n)
{
    case constant1:
        //如果n等于constant1，将执行的代码；
        break;

    case constant2:
        //如果n等于constant2，将执行的代码；
        break;
        .
        .
        .
    default:
        // 如果n不匹配任何constant，将执行的代码
}
```

当找到与case表达式匹配的（constant1，constant2....constant）时，程序的控制权将传递给与该case关联的代码块。

在上述代码中，假设的值n等于constant2。编译器将执行与case语句关联的constant2代码块，直到switch块的末尾或遇到[break语句](https://www.cainiaojc.com/cpp/cpp-break-continue.html)为止。

break语句用于防止代码进入下一种情况。

#### switch...case语句流程图

![C ++编程中的switch case语句流程图](https://www.cainiaojc.com/run/images/flowchart-switch-statement.jpg)

上图显示了switch语句的工作方式，并在switch case子句中检查了条件。

**示例：C ++ switch语句**

```c++
// 程序使用switch语句构建一个简单的计算器
#include <iostream>
using namespace std;

int main()
{
    char o;
    float num1, num2;

    cout << "输入一个运算符 (+, -, *, /): ";
    cin >> o;

    cout << "输入两个操作数: ";
    cin >> num1 >> num2;
    
    switch (o) 
    {
        case '+':
            cout << num1 << " + " << num2 << " = " << num1+num2;
            break;
        case '-':
            cout << num1 << " - " << num2 << " = " << num1-num2;
            break;
        case '*':
            cout << num1 << " * " << num2 << " = " << num1*num2;
            break;
        case '/':
            cout << num1 << " / " << num2 << " = " << num1/num2;
            break;
        default:
            // 运算符不匹配任何一个 (+, -, *, /)
            cout << "错误！ 运算符不正确";
            break;
    }
    
    return 0;
}
```

**输出结果**

```c++
输入一个运算符 (+, -, *, /): +
-
输入两个操作数: 2.3
4.5
2.3 - 4.5 = -2.2
```

用户输入的 - 运算符存储在o变量中。而两个操作数2.3和4.5分别存储在变量num1和num2中。

然后，程序的控制跳转到

```c++
cout << num1 << " - " << num2 << " = " << num1-num2;
```

最后，break;语句结束了switch语句。

如果不使用break语句，则执行符合条件case后的所有case语句。	

### 六、C++ goto 语句

在本文中，您将了解goto语句，它是如何工作的，以及为什么应该避免它。

在C ++编程中，goto语句用于通过将控制权转移到程序的其他部分来更改程序执行的正常顺序。

#### goto语句的语法

```c++
goto label;
... .. ...
... .. ...
... .. ...
label: 
statement;
... .. ...
```

在上面的语法中，label是标识符。当遇到goto label;，程序的指定跳转到label:并执行它下面的代码。

![在C ++编程中使用goto语句](https://www.cainiaojc.com/run/images/working-goto.jpg)

#### 示例：goto语句

```c++
//此程序计算用户输入的数字的平均值。

//如果用户输入负数，它将忽略该数字，并且

//计算之前输入的数字的平均值。

# include <iostream>
using namespace std;

int main()
{
    float num, average, sum = 0.0;
    int i, n;

    cout << "最大输入数: ";
    cin >> n;

    for(i = 1; i <= n; ++i)
    {
        cout << "输入数字 n" << i << ": ";
        cin >> num;
        
        if(num < 0.0)
        {
           // 控制程序跳转到jump
            goto jump;
        } 
        sum += num;
    }
    
jump:
    average = sum / (i - 1);
    cout << "\n平均数 = " << average;
    return 0;
}
```

**输出结果**

```
最大输入数: 10
输入数字 n1: 2.3
输入数字 n2: 5.6
输入数字 n3: -5.6

平均数 = 3.95
```

您可以编写任何c++程序，而不需要使用goto语句，因此不使用goto语句通常被认为是一个好主意。

#### 避免使用goto声明的原因

goto语句可以跳转到程序的任何部分，但会使程序的逻辑变得复杂而混乱。

在现代编程中，goto语句被认为是有害的构造和不良的编程习惯。

在大多数C ++程序中，可以使用[break和continue语句](https://www.cainiaojc.com/cpp/cpp-break-continue.html)代替goto 语句。

## (四)C++ 函数

### 一、C++ 函数简介

在本文中，您将学习有关C ++中函数的所有知识。有哪些类型的函数，如何在示例中使用它们。

在编程中，函数是指将代码分组以执行特定任务的代码块。

取决于函数是预定义的还是由程序员创建的；函数有两种类型：

1. 标准库函数
2. 用户定义函数

#### 标准库函数

库函数是C ++编程中的内置函数。

程序员可以通过直接调用函数来使用库函数；他们不需要自己编写。

**示例1：库函数**

```c++
#include <iostream>
#include <cmath>

using namespace std;

int main()
{
    double number, squareRoot;
    cout << "输入一个数字: ";
    cin >> number;

    // sqrt()是一个用于计算平方根的库函数
    squareRoot = sqrt(number);
    cout << "数字 " << number << " 的平方根= " << squareRoot;
    return 0;
}
```

**输出结果**

```c++
输入一个数字: 26
数字 26 的平方根 = 5.09902
```

在上面的示例中，调用sqrt()库函数来计算数字26的平方根。

上述程序中的注意代码#include <cmath>。 在这里cmath是头文件。sqrt()函数定义在cmath头文件中。

当您使用#include <cmath>将文件cmath的内容包含到这个程序中时，您可以使用cmath中定义的所有函数。

每个有效的C ++程序至少具有一个函数，即main()函数。

#### 用户定义函数

C ++允许程序员定义自己的函数。

用户定义的函数将执行特定任务的代码分组，并为该组代码指定名称（标识符）。

从程序的任何部分调用该函数时，它们都将执行函数主体中定义的代码。

##### 用户定义函数在C编程中如何工作？

![C ++编程中的函数工作](https://www.cainiaojc.com/run/images/function.jpg)

根据上图。

当程序开始运行时，系统将调用main()函数，即程序开始运行时从main()函数执行代码。

当程序的控制权到达main()内部的function_name()时，它将移至void function_name()并执行void function_name()内部的所有代码。

然后，程序的控制返回到主函数，在该函数中，如上图所示，执行了对function_name()的调用之后的代码。

**示例2：用户定义的函数**

**C ++程序将两个整数相加。创建一个函数add()以添加整数并在main()函数中显示sum。**

示例

```c++
#include <iostream>
using namespace std;

// 函数原型(声明)
int add(int, int);

int main()
{
    int num1, num2, sum;
    cout<<"输入两个要相加的数字: ";
    cin >> num1 >> num2;

    // 调用函数
    sum = add(num1, num2);
    cout << "总和 = " << sum;
    return 0;
}

// 函数定义
int add(int a, int b)
{
    int add;
    add = a + b;

    // 返回语句
    return add;
}
```

**输出结果**

```c++
输入两个要相加的数字: 8
-4
总和 = 4
```

##### 函数原型（声明）

如果在main()函数之后定义用户定义的函数，编译器将显示错误。这是因为编译器不知道用户定义的函数、传递给函数的参数类型和返回类型。

在C ++中，函数原型是函数的声明，而没有它的主体来提供有关用户定义函数的编译器信息。 上例中的函数原型为：

```c++
int add(int, int);
```

你可以看到，原型中没有函数体。而且，只有返回类型的参数，没有参数。您也可以像下面这样声明函数原型，但不需要编写参数。

```c++
int add(int a, int b);
```

**注意：**如果用户定义的函数在main()函数之前存在，则不必定义原型。

##### 函数调用

要执行功能主体的代码，需要调用（调用）用户定义的功能。

在上面的程序中，add(num1,num2);内部main()函数调用用户定义的函数。

该函数返回一个整数，该整数存储在variable中add。

##### 函数定义

函数本身称为函数定义。上面程序中的函数定义是：

```c++
// 函数定义
int add(int a,int b)
{
    int add;
    add = a + b;
    return add;
}
```

当函数被调用时，控制被转移到函数体的第一个语句。

然后，依次执行函数体中的其他语句。

当函数定义中的所有代码都被执行时，程序的控制移动到调用程序。

##### 将参数传递给函数

在编程中，参数(parameter)是指在调用函数时传递给函数(函数定义)的数据。

在上面的示例中，两个变量num1和num2在函数调用期间被传递给函数。这些参数称为实际参数。

num1和num2的值分别初始化为变量a和b。 这些参数a和b称为形式参数。

如下图所示：

![在C ++编程中将参数传递给函数](https://www.cainiaojc.com/run/images/passing-arguments-cpp.jpg)

**关于传递参数的注意事项**

- 实际参数和形式参数的数量应相同。（例外：[函数重载](https://www.cainiaojc.com/cpp/cpp-function-overloading.html)）
- 第一个实际参数的类型应与第一个形式参数的类型匹配。同样，第二个实际参数的类型应该与第二个形式参数的类型匹配，依此类推。
- 您可以在不传递任何参数的情况下调用函数a。 传递给函数的参数数量取决于程序员如何解决问题。
- 您可以为参数指定默认值。这些参数称为[默认参数](https://www.cainiaojc.com/cpp/cpp-default-argument.html)。
- 在上面的程序中，两个参数都是int类型。但是没有必要同时使用两个相同类型的参数。

##### return 语句

函数可以使用return语句将单个值返回到调用程序。

在上面的程序中，使用以下语句将add的值从用户定义函数返回到调用程序：

```c++
return add;
```

下图演示了return语句的工作。

![从C ++编程中的函数返回值。](https://www.cainiaojc.com/run/images/return-value-cpp_0.jpg)

在上面的程序中，将用户定义函数中的add值返回给调用函数。然后该值被存储到一个变量sum中。

注意返回的变量，即add是int类型，sum也是int类型。

另外，请注意，函数的返回类型是在函数声明符int add(int a, int b)中定义的，在add(int a, int b)之前的int表示函数应该返回一个int类型的值。

如果没有值返回到调用函数，则应使用void。

### 二、C++ 用户定义的函数类型

在本教程中，您将学习使用函数来解决单个问题的不同方法。

为了更好地理解参数和函数返回，可以将用户定义的函数归类为：

- [没有参数也没有返回值的函数](https://www.cainiaojc.com/cpp/cpp-user-defined-function-types.html#no_argument_no_return)
- [没有参数但返回值的函数](https://www.cainiaojc.com/cpp/cpp-user-defined-function-types.html#no_argument_yes_return)
- [有参数但无返回值的函数](https://www.cainiaojc.com/cpp/cpp-user-defined-function-types.html#yes_argument_no_return)
- [有参数和返回值的函数](https://www.cainiaojc.com/cpp/cpp-user-defined-function-types.html#yes_argument_yes_return)

考虑一种情况，您必须检查素数。通过以上述4种不同的方式制作用户定义的函数，可以解决以下问题。

#### 1.没有传递参数，也没有返回值

示例

```c++
#include <iostream>
using namespace std;

void prime();
int main()
{
    // 没有参数传递给prime()
    prime();
    return 0;
}


// 函数的返回类型为void，因为未返回值。
void prime()
{

    int num, i, flag = 0;
    cout << "输入一个正整数进行检查: ";
    cin >> num;
    for(i = 2; i <= num/2; ++i)
    {
        if(num % i == 0)
        {
            flag = 1; 
            break;
        }
    }

    if (flag == 1)
    {
        cout << num << " 不是质数。";
    }
    else
    {
        cout << num << " 是质数。";
    }
}
```

在上面的程序中，在main()中调用prime()，但没有参数。

prime() 函数用来从用户处获取输入的正数，并检查该数字是否为质数。

由于prime()返回类型为void，因此该函数不返回任何值。

#### 2.不传递任何参数，但有返回值

示例

```c++
#include <iostream>
using namespace std;

int prime();

int main()
{
    int num, i, flag = 0;
    // 没有参数被传递给prime()
    num = prime();
    for (i = 2; i <= num/2; ++i)
    {
        if (num%i == 0)
        {
            flag = 1;
            break;
        }
    }

    if (flag == 1)
    {
        cout<<num<<" 不是质数。";
    }
    else
    {
        cout<<num<<" 是质数。";
    }
    return 0;
}

// 函数的返回类型是int
int prime()
{
    int n;

    printf("输入一个正整数进行检查: ");
    cin >> n;

    return n;
}
```

在上面的程序中，从main()调用prime()函数，没有参数。

prime()从用户处获取一个正整数。 由于该函数的返回类型为int，因此它将用户输入的数字返回给调用main()函数。

然后，在main()本身中检查数字是否为质数并打印到屏幕上。

#### 3.参数已传递但没有返回值

示例

```c++
#include <iostream>
using namespace std;

void prime(int n);

int main()
{
    int num;
    cout << "输入一个正整数进行检查: ";
    cin >> num;
    
    // 参数num被传递给函数prime()
    prime(num);
    return 0;
}

// 调用函数没有返回值。 因此，函数的返回类型为void。 */
void prime(int n)
{
    int i, flag = 0;
    for (i = 2; i <= n/2; ++i)
    {
        if (n%i == 0)
        {
            flag = 1;
            break;
        }
    }

    if (flag == 1)
    {
        cout << n << " 不是质数。";
    }
    else {
        cout << n << " 是质数。";
    }
}
```

在上述程序中，首先要求用户输入正数，该正数存储在变量num中。

然后，将num传递给prime()函数，在其中检查并打印数字是否为质数。

因为，prime()返回类型是void，prime()函数没有返回值。

#### 4.传递的参数和返回值。

示例

```c++
#include <iostream>
using namespace std;

int prime(int n);

int main()
{
    int num, flag = 0;
    cout << "输入正整数进行检查: ";
    cin >> num;

    // 参数num被传递给check()函数
    flag = prime(num);

    if(flag == 1)
        cout << num << " 不是质数。";
    else
        cout<< num << " 是质数。";
    return 0;
}

/* 此函数返回整数值。 */
int prime(int n)
{
    int i;
    for(i = 2; i <= n/2; ++i)
    {
        if(n % i == 0)
            return 1;
    }

    return 0;
}
```

在上面的程序中，向用户询问一个正整数并将其存储在变量num中。

然后，将num传递给函数prime()，在其中检查数字是否为质数。

由于prime()的返回类型为int，因此将1或0返回给main()调用函数。 如果数字是质数，则返回1。 如果不是，则返回0。

在main()函数中，返回的1或0存储在变量flag中，相应的文本打印到屏幕上。

**哪种方法更好？**

上面所有四个程序都提供相同的输出结果，并且在技术上都是正确的程序。

对于选择哪种方法没有严格的指定。

根据具体情况以及您要如何解决问题来选择特定的方法。

### 三、C++ 函数重载

具有相同名称但参数不同的两个或多个函数称为重载函数。在本文中，您将通过示例了解函数重载。

[函数](https://www.cainiaojc.com/cpp/cpp-function.html)是指将代码分组以执行特定任务的代码片段。

在C ++编程中，如果传递的参数的个数或类型不同，则两个函数可以具有相同的名称。

这些具有不同参数个数或类型（或两者兼有）参数的函数称为重载函数。例如：

```c++
int test() { }
int test(int a) { }
float test(double a) { }
int test(int a, double b) { }
```

这里，所有4个函数都是重载函数，因为传递给这些函数的参数不同。

注意，这4个函数的返回类型并不相同。重载函数可能有也可能没有不同的返回类型，但是应该有不同的参数。

```c++
// 错误代码
int test(int a) { }
double test(int b){ }
```

即使返回类型不同，但是传递给这两个函数的参数个数和数据类型都相同。因此，编译器将抛出错误。

**示例1：**

```c++
#include <iostream>
using namespace std;

void display(int);
void display(float);
void display(int, float);

int main() {

    int a = 5;
    float b = 5.5;

    display(a);
    display(b);
    display(a, b);

    return 0;
}

void display(int var) {
    cout << "整数: " << var << endl;
}

void display(float var) {
    cout << "浮点数: " << var << endl;
}

void display(int var1, float var2) {
    cout << "整数: " << var1;
    cout << " 和浮点数:" << var2;
}
```

**输出结果**

```c++
整数: 5
浮点数: 5.5
整数: 5 和浮点数:5.5
```

在这里，display()函数使用不同类型或数量的参数调用了三次。

所有这些函数的返回类型都是相同的，但这不是必需的。

**示例2：函数重载**

```c++
//程序计算绝对值

//对整数和浮点数都有效

#include <iostream>
using namespace std;

int absolute(int);
float absolute(float);

int main() {
    int a = -5;
    float b = 5.5;
    
    cout << "数字 " << a << " 的绝对值= " << absolute(a) << endl;
    cout << "数字 " << b << " 的绝对值= " << absolute(b);
    return 0;
}

int absolute(int var) {
     if (var < 0)
         var = -var;
    return var;
}

float absolute(float var){
    if (var < 0.0)
        var = -var;
    return var;
}
```

**输出结果**

```c++
数字 -5 的绝对值= 5
数字 5.5 的绝对值= 5.5
```

在上面的示例中，两个 absolute()函数被重载。

这两个函数都采用单个参数。但是，一个函数将integer作为参数，而另一个将float作为参数。

以int作为参数调用absolute()函数时，调用此函数：

示例

```c++
int absolute(int var) {
     if (var < 0)
         var = -var;
    return var;
}
```

以float作为参数调用absolute()函数时，将调用此函数：

示例

```c++
float absolute(float var){
    if (var < 0.0)
        var = -var;
    return var;
}
```

### 四、C++ 默认参数 (实参)

在本文中，您将学习什么是默认参数，如何使用它们以及使用它的必要声明。

在C ++编程中，您可以提供[函数](https://www.cainiaojc.com/cpp/cpp-function.html)参数的默认值。

默认参数背后的想法很简单。如果通过传递参数调用函数，则这些参数将由函数使用。

但是，如果在调用函数时未传递参数，则使用默认值。

默认值传递给函数原型中的参数。

#### 默认参数的工作

![C ++中的默认参数](https://www.cainiaojc.com/run/images/cpp-default-argument.jpg)

**示例：默认参数**

```c++
// c++程序演示默认参数的工作方式

#include <iostream>
using namespace std;

void display(char = '*', int = 1);

int main()
{
    cout << "没有参数传递:\n";
    display();
    
    cout << "\n第一个参数被传递:\n";
    display('#');
    
    cout << "\n两个参数被传递:\n";
    display('$', 5);

    return 0;
}

void display(char c, int n)
{
    for(int i = 1; i <= n; ++i)
    {
        cout << c;
    }
    cout << endl;
}
```

**输出结果**

```c++
没有参数传递:
*

第一个参数被传递:
#

两个参数被传递:
$$$$$
```

在上面的程序中，您可以看到分配默认值给参数 void display(char ='*'，int = 1);。

首先，在display()不传递任何参数的情况下调用函数。在这种情况下，display()函数同时使用了默认参数c = *和n = 1。

然后，第二次使用该函数只传递第一个参数。在这种情况下，函数不使用传递的第一个默认值。它使用作为第一个参数传递的实际参数c = #，并将默认值n = 1作为第二个参数。

当第三次display()被调用时传递两个参数，都不使用默认参数。传递的值分别为 c = $和n = 5.

#### 使用默认参数时的常见错误

1.不能跳过两个参数之间的默认参数。下面的函数将无法编译，在这种情况下，c还应分配一个默认值。

```c++
void add(int a, int b = 3, int c, int d = 4);
```

2.必须在b之后为每个参数提供默认值。在这种情况下，c和d也应该被分配缺省值。下面的函数也不会编译。

```c++
void add(int a, int b = 3, int c, int d);
```


如果只需要一个默认参数，请确保该参数是最后一个参数。如：

```c++
void add(int a, int b, int c, int d = 4);
```

3.如果您的函数执行了多项操作，或者逻辑看起来过于复杂，则可以使用 [函数重载](https://www.cainiaojc.com/cpp/cpp-function-overloading.html)更好地分离逻辑。

4.无论如何使用默认参数，都应该始终编写一个函数，使它只用于一个目的。

### 五、C++ 存储类

C ++中的每个变量都有两个特性：类型和存储类。

类型指定可以存储在变量中的数据类型。 例如：int，float，char等。

并且，存储类控制变量的两个不同属性：生命周期（确定变量可以存在多长时间）和作用域（确定程序的哪一部分可以访问它）。

存储类定义 C++ 程序中变量/函数的范围（可见性）和生命周期。这些说明符放置在它们所修饰的类型之前。下面列出 C++ 程序中可用的存储类：

- auto
- register
- static
- extern
- mutable
- thread_local (C++11)

从 C++ 17 开始，auto 关键字不再是 C++ 存储类说明符，且 register 关键字被弃用。

#### 1.auto 存储类

自 C++ 11 以来，**auto** 关键字用于两种情况：声明变量时根据初始化表达式自动推断该变量的类型、声明函数时函数返回值的占位符。

C++98标准中auto关键字用于自动变量的声明，但由于使用极少且多余，在C++11中已删除这一用法。

根据初始化表达式自动推断被声明的变量的类型，如：

```c++
auto f=3.14;      //double
auto s("hello");  //const char*
auto z = new auto(9); // int*
auto x1 = 5, x2 = 5.0, x3='r';//错误，必须是初始化为同一类型
```

#### 2.register 存储类

**register** 存储类用于定义存储在寄存器中而不是 RAM 中的局部变量。这意味着变量的最大尺寸等于寄存器的大小（通常是一个词），且不能对它应用一元的 '&' 运算符（因为它没有内存位置）。

```c++
{
   register int  miles;
}
```

寄存器只用于需要快速访问的变量，比如计数器。还应注意的是，定义 'register' 并不意味着变量将被存储在寄存器中，它意味着变量可能存储在寄存器中，这取决于硬件和实现的限制。

#### 3.static 存储类

**static** 存储类指示编译器在程序的生命周期内保持局部变量的存在，而不需要在每次它进入和离开作用域时进行创建和销毁。因此，使用 static 修饰局部变量可以在函数调用之间保持局部变量的值。

static 修饰符也可以应用于全局变量。当 static 修饰全局变量时，会使变量的作用域限制在声明它的文件内。

在 C++ 中，当 static 用在类数据成员上时，会导致仅有一个该成员的副本被类的所有对象共享。

示例

```c++
#include <iostream>
 
// 函数声明 
void func(void);
 
static int count = 25; /* 全局变量 */
 
int main()
{
    while(count--)
    {
       func();
    }
    return 0;
}
// 函数定义
void func( void )
{
    static int i = 8; // 局部静态变量
    i++;
    std::cout << "变量 i 为 " << i ;
    std::cout << " , 变量 count 为 " << count << std::endl;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
变量 i 为 9 , 变量 count 为 24
变量 i 为 10 , 变量 count 为 23
变量 i 为 11 , 变量 count 为 22
变量 i 为 12 , 变量 count 为 21
变量 i 为 13 , 变量 count 为 20
变量 i 为 14 , 变量 count 为 19
变量 i 为 15 , 变量 count 为 18
变量 i 为 16 , 变量 count 为 17
变量 i 为 17 , 变量 count 为 16
变量 i 为 18 , 变量 count 为 15
变量 i 为 19 , 变量 count 为 14
变量 i 为 20 , 变量 count 为 13
变量 i 为 21 , 变量 count 为 12
变量 i 为 22 , 变量 count 为 11
变量 i 为 23 , 变量 count 为 10
变量 i 为 24 , 变量 count 为 9
变量 i 为 25 , 变量 count 为 8
变量 i 为 26 , 变量 count 为 7
变量 i 为 27 , 变量 count 为 6
变量 i 为 28 , 变量 count 为 5
变量 i 为 29 , 变量 count 为 4
变量 i 为 30 , 变量 count 为 3
变量 i 为 31 , 变量 count 为 2
变量 i 为 32 , 变量 count 为 1
变量 i 为 33 , 变量 count 为 0
```

#### 4.extern 存储类

**extern** 存储类用于提供一个全局变量的引用，全局变量对所有的程序文件都是可见的。当您使用 'extern' 时，对于无法初始化的变量，会把变量名指向一个之前定义过的存储位置。

当您有多个文件且定义了一个可以在其他文件中使用的全局变量或函数时，可以在其他文件中使用 *extern* 来得到已定义的变量或函数的引用。可以这么理解，*extern* 是用来在另一个文件中声明一个全局变量或函数。

extern 修饰符通常用于当有两个或多个文件共享相同的全局变量或函数的时候，如下所示：

第一个文件：main.cpp

示例

```c++
#include <iostream>
 
int count ;
extern void write_extern();
 
int main()
{
   count = 5;
   write_extern();
}
```

第二个文件：support.cpp

示例

```c++
#include <iostream>
 
extern int count;
 
void write_extern(void)
{
   std::cout << "Count is " << count << std::endl;
}
```

在这里，第二个文件中的 *extern* 关键字用于声明已经在第一个文件 main.cpp 中定义的 count。现在 ，编译这两个文件，如下所示：

```c++
$ g++ main.cpp support.cpp -o write
```

这会产生 **write** 可执行程序，尝试执行 **write**，它会产生下列结果：

```c++
$ ./write
Count is 5
```

#### 5.mutable 存储类

**mutable** 说明符仅适用于类的对象，这将在本教程的最后进行讲解。它允许对象的成员代替常量。也就是说，mutable 成员可以通过 const 成员函数修改。

#### 6.thread_local 存储类

使用 thread_local 说明符声明的变量仅可在它在其上创建的线程上访问。 变量在创建线程时创建，并在销毁线程时销毁。 每个线程都有其自己的变量副本。

thread_local 说明符可以与 static 或 extern 合并。

可以将 thread_local 仅应用于数据声明和定义，thread_local 不能用于函数声明或定义。

以下演示了可以被声明为 thread_local 的变量：

```c++
thread_local int x;  // 命名空间下的全局变量
class X
{
    static thread_local std::string s; // 类的static成员变量
};
static thread_local std::string X::s;  // X::s 是需要定义的
 
void foo()
{
    thread_local std::vector<int> v;  // 本地变量
}
```

### 六、C++ 递归函数

在本文中，您将学习创建递归函数。调用自身的函数。

调用自身的[函数](https://www.cainiaojc.com/cpp/cpp-function.html)称为递归函数。并且，这种技术称为递归。

#### 递归在C ++中如何工作？

```
void recurse()
{
    ... .. ...
    recurse();
    ... .. ...
}

int main()
{
    ... .. ...
    recurse();
    ... .. ...
}
```

下图显示了递归调用的方式。

![递归在C ++编程中如何工作？](https://www.cainiaojc.com/run/images/how-recursion-works-c%2b%2b.jpg)

递归一直持续到满足某些条件为止。

为了防止无限递归，可以在一个分支进行递归调用而另一个不进行递归调用的情况下使用[if ... else语句](https://www.cainiaojc.com/cpp/cpp-if-else.html)（或类似方法）。

**示例1：使用递归分解一个数字**

```c++
// n的阶乘 = 1*2*3*...*n

#include <iostream>
using namespace std;

int factorial(int);

int main() 
{
    int n;
    cout<<"输入一个数字来查找阶乘: ";
    cin >> n;
    cout << "数字 " << n <<" 的阶乘= " << factorial(n);
    return 0;
}

int factorial(int n) 
{
    if (n > 1) 
    {
        return n*factorial(n-1);
    }
    else 
    {
        return 1;
    }
}
```

**输出结果**

```c++
输入一个数字来查找阶乘: 4
数字 4的阶乘= 24
```

#### 用法解释：这个实例是如何工作的？

![递归在C ++编程中如何工作？](https://www.cainiaojc.com/run/images/working-recursion.jpg)

假设用户输入了4，并将其传递给该factorial()函数。

1. 在第一个factorial()函数中，测试[if语句](https://www.cainiaojc.com/cpp/cpp-if-else.html)为true 内的表达式。return num*factorial(num-1);语句被执行，它调用第二个factorial()函数，传递的参数num-1为3。
2. 在第二个factorial()函数中，测试if语句为true内的表达式。return num*factorial(num-1);语句被执行，它调用第三个factorial()函数，传递的参数为num-1为2。
3. 在第三个factorial()函数中，测试if语句为true内的表达式。return num*factorial(num-1);语句被执行，它调用第四个factorial()函数，并且传递的参数是num-1是1。
4. 在第四个factorial()函数中，测试if语句为false内的表达式。return 1;语句被执行，返回1至第三个factorial()函数。
5. 第三个factorial()函数将2返回到第二个factorial()函数。
6. 第二个factorial()函数将6返回到第一个factorial()函数。
7. 最后，第一个factorial()函数将24返回到main()函数，该函数将显示在屏幕上。

### 七、C++ 返回引用

在本文中，您将学习如何在函数中通过引用返回值，以及如何在程序中有效地使用它。

在C ++编程中，不仅可以通过引用将值传递给[函数](https://www.cainiaojc.com/cpp/cpp-function.html)，还可以通过引用返回值。

要了解此功能，您应该了解以下内容：

- [全局变量](https://www.cainiaojc.com/cpp/cpp-storage-class.html#global_variable)

**示例：通过引用返回**

```c++
#include <iostream>
using namespace std;

// 全局变量
int num;

// 函数声明
int& test();

int main()
{
    test() = 5;
    cout << num;
    return 0;
}

int& test()
{
    return num;
}
```

**输出结果**

```c++
5
```

在上面的程序中，test()函数的返回类型为int&。因此，此函数返回变量num的引用。

return语句是return num;。与按值返回不同，该语句不返回num的值，而是返回变量本身(地址)。

因此，当返回**变量**时，可以为它分配一个值，就像在test()= 5中完成的一样；

这会将5存储到变量num，该变量num显示在屏幕上。

**通过引用返回时要记住的重要事项。**

普通函数返回值，但此函数不返回。因此，您不能从此函数返回常量。

```c++
int& test() {
    return 2;
}
```

您不能从此函数返回局部变量。

```c++
int& test()
{
    int n = 2; 
    return n; 
}
```

## (五)C++ 数组 & 字符串

### 一、C++ 数组

在本文中，您将学习使用数组。您将学习在C ++编程中声明，初始化和访问数组元素。

在编程中，经常碰到的问题之一是处理大量相同类型的数据。

例如这种情况，您正在对100个人进行调查，并且必须存储他们的年龄。要在C ++中解决此问题，可以创建一个包含100个元素的整数数组。

数组是保存固定数量的相同类型值的数据集合。例如：

```c++
int age[100];
```

在此，age数组最多可容纳100个整数类型的元素。

声明数组后，数组的大小和类型不能更改。

#### 如何在C ++中声明数组？

```c++
dataType arrayName[arraySize];
```

例如，

```c++
float mark[5];
```

在这里，我们声明了一个浮点类型和大小为5 的mark数组。这意味着数组mark可以容纳5个浮点值。

#### 数组的元素及如何访问数组元素？

您可以使用索引访问数组的元素。

假设您如上所述声明了一个mark数组。第一个元素是 mark[0]，第二个元素是 mark[1]，依此类推。

![C ++数组声明 ](https://www.cainiaojc.com/run/images/c-array-declaration.jpg)

**几个主要注意事项：**

- 数组的第一个索引为0，而不是1。在此示例中，mark[0]为第一个元素。
- 如果数组的大小为n，若要访问最后一个元素，将使用索引(n-1)。在此示例中，mark[4]是最后一个元素。
- 假设mark [0]的起始地址为2120d。 然后，下一个地址a [1]将为2124d，a [2]的地址将为2128d，依此类推。 这是因为float的大小为4个字节。

#### 如何在C ++编程中初始化数组？

在声明过程中可以初始化数组。例如，

```c++
int mark[5] = {19, 10, 8, 17, 9};
```

在声明期间初始化数组的另一种方法：

```c++
int mark[] = {19, 10, 8, 17, 9};
```

![在C编程中初始化数组](https://www.cainiaojc.com/run/images/c-array-initialization.jpg)

这里，

```c++
mark[0] = 19
mark[1] = 10
mark[2] = 8
mark[3] = 17
mark[4] = 9
```

#### 如何插入和打印数组元素？

示例

```c++
int mark[5] = {19, 10, 8, 17, 9}

// 将第4个元素改为9
mark[3] = 9;

// 从用户获取输入并插入第三个元素
cin >> mark[2];


// 接受用户输入并插入第（i + 1）个元素
cin >> mark[i];

// 打印数组的第一个元素
cout << mark[0];

// 打印数组的第i个元素
cout >> mark[i-1];
```

**示例：C ++数组**

**C ++程序用于存储和计算用户使用数组输入的5个数字的总和。**

```c++
#include <iostream>
using namespace std;

int main() 
{
    int numbers[5], sum = 0;
    cout << "输入5个数字: ";
    
    //将用户输入的5个数字存储在数组中
     //查找输入的数字总和
    for (int i = 0; i < 5; ++i) 
    {
        cin >> numbers[i];
        sum += numbers[i];
    }
    
    cout << "总和 = " << sum << endl;  
    
    return 0;
}
```

**输出结果**

```c++
输入5个数字: 3
4
5
4
2
总和 = 18
```

#### 在C ++中使用数组时要记住的事情

假设您声明了一个由10个元素组成的数组。比方说

```c++
int testArray[10];
```

您可以使用访问从testArray[0]到testArray[9]的数组成员。

如果试图在数组的界限之外访问数组元素，比如 testArray[14]，编译器可能不会显示任何错误。但是，这可能会导致意外的输出(未定义的行为)。

在继续之前，请查看以下C ++数组文章：

- [如何将数组传递给函数？](https://www.cainiaojc.com/cpp/cpp-passing-arrays-function.html)
- [数组与指针之间的关系](https://www.cainiaojc.com/cpp/cpp-pointers-arrays.html)
- [多维数组](https://www.cainiaojc.com/cpp/cpp-multidimensional-arrays.html)

#### C++ 中数组详解

在 C++ 中，数组是非常重要的，我们需要了解更多有关数组的细节。下面列出了 C++ 程序员必须清楚的一些与数组相关的重要概念：

| 概念                                                         | 描述                                                         |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| [多维数组](https://www.cainiaojc.com/cpp/cpp-multidimensional-arrays.html) | C++ 支持多维数组。多维数组最简单的形式是二维数组。           |
| [指向数组的指针](https://www.cainiaojc.com/cpp/cpp-pointers-arrays.html) | 您可以通过指定不带索引的数组名称来生成一个指向数组中第一个元素的指针。 |
| [传递数组给函数](https://www.cainiaojc.com/cpp/cpp-passing-arrays-function.html#pass_array_to_function) | 您可以通过指定不带索引的数组名称来给函数传递一个指向数组的指针。 |
| [从函数返回数组](https://www.cainiaojc.com/cpp/cpp-passing-arrays-function.html#return_array_from_function) | C++ 允许从函数返回数组。                                     |

### 二、c++ 多维数组

在本文中，您将学习C ++中的多维数组。更具体地说，如何在程序中声明它们，访问它们并有效使用它们。

在C ++中，可以创建一个多维[数组](https://www.cainiaojc.com/cpp/cpp-arrays.html)。例如：

```c++
int x[3][4];
```

在这里，x是一个二维数组。它最多可容纳12个元素。

您可以将此数组视为具有3行的表，每行有4列，如下所示。

![C ++编程中的二维数组中的元素](https://www.cainiaojc.com/run/images/two-dimensional-array.jpg)

三维数组也以类似的方式工作。例如：

```c++
float x[2][4][3];
```

该数组x最多可容纳24个元素。 您可以认为此示例为：2个元素中的每个元素都可以容纳4个元素，即8个元素，而这8个元素中的每个元素都可以包含3个元素。 因此，此数组可以容纳的元素总数为24。

#### 多维数组初始化

您可以通过多种方式初始化多维数组。

##### 1.二维数组的初始化

```c++
int test[2][3] = {2, 4, -5, 9, 0, 9};
```

更好的方法，来初始化这个数组与上面相同的数组元素。

```c++
int  test[2][3] = { {2, 4, 5}, {9, 0 0}};
```

**示例1：二维数组**

**C ++程序显示初始化的二维数组的所有元素。**

```c++
#include <iostream>
using namespace std;

int main()
{
    int test[3][2] =
    {
        {2, -5},
        {4, 0},
        {9, 1}
    };

    // 使用访问二维数组
    // 嵌套循环
    for(int i = 0; i < 3; ++i)
    {
        for(int j = 0; j < 2; ++j)
        {
            cout<< "test[" << i << "][" << j << "] = " << test[i][j] << endl;
        }
    }

    return 0;
}
```

**输出结果**

```c++
test[0][0] = 2
test[0][1] = -5
test[1][0] = 4
test[1][1] = 0
test[2][0] = 9
test[2][1] = 1
```

**示例2：二维数组**

**C ++程序将两个不同城市的温度存储一周并显示它。**

```c++
#include <iostream>
using namespace std;

const int CITY = 2;
const int WEEK = 7;

int main()
{
    int temperature[CITY][WEEK];

    cout << "输入第一个城市和第二个城市一周的所有温度。 \n";

    // 将值插入到温度数组中
    for (int i = 0; i < CITY; ++i)
    {
        for(int j = 0; j < WEEK; ++j)
        {
            cout << "City " << i + 1 << ", Day " << j + 1 << " : ";
            cin >> temperature[i][j];
        }
    }

    cout << "\n\n显示值:\n";

    // 访问温度数组中的值
    for (int i = 0; i < CITY; ++i)
    {
        for(int j = 0; j < WEEK; ++j)
        {
            cout << "City " << i + 1 << ", Day " << j + 1 << " = " << temperature[i][j] << endl;
        }
    }

    return 0;
}
```

**输出结果**

```c++
输入第一个城市和第二个城市一周的所有温度。
City 1, Day 1 : 32
City 1, Day 2 : 33
City 1, Day 3 : 32
City 1, Day 4 : 34
City 1, Day 5 : 35
City 1, Day 6 : 36
City 1, Day 7 : 38
City 2, Day 1 : 23
City 2, Day 2 : 24
City 2, Day 3 : 26
City 2, Day 4 : 22
City 2, Day 5 : 29
City 2, Day 6 : 27
City 2, Day 7 : 23


显示值:
City 1, Day 1 = 32
City 1, Day 2 = 33
City 1, Day 3 = 32
City 1, Day 4 = 34
City 1, Day 5 = 35
City 1, Day 6 = 36
City 1, Day 7 = 38
City 2, Day 1 = 23
City 2, Day 2 = 24
City 2, Day 3 = 26
City 2, Day 4 = 22
City 2, Day 5 = 29
City 2, Day 6 = 27
City 2, Day 7 = 23
```

##### 2.三维数组的初始化

```c++
int test[2][3][4] = {3, 4, 2, 3, 0, -3, 9, 11, 23, 12, 23, 
                 2, 13, 4, 56, 3, 5, 9, 3, 5, 5, 1, 4, 9};
```

更好的方法，来初始化这个数组与上述相同的元素。

```c++
int test[2][3][4] = { 
                     { {3, 4, 2, 3}, {0, -3, 9, 11}, {23, 12, 23, 2} },
                     { {13, 4, 56, 3}, {5, 9, 3, 5}, {3, 1, 4, 9} }
                 };
```

**示例3：三维数组**

**C ++程序，用于将用户输入的值存储在三维数组中并显示出来。**

```c++
#include <iostream>
using namespace std;

int main()
{
    // 这个数组最多可以存储12个元素 (2x3x2)
    int test[2][3][2];

    cout << "输入12个值: \n";
    
        //将值插入测试数组
        //使用3个嵌套的for循环。
    for(int i = 0; i < 2; ++i)
    {
        for (int j = 0; j < 3; ++j)
        {
            for(int k = 0; k < 2; ++k )
            {
                cin >> test[i][j][k];
            }
        }
    }

    cout<<"\n显示已存储的值:"<<endl;

    // 显示具有索引的值。
    for(int i = 0; i < 2; ++i)
    {
        for (int j = 0; j < 3; ++j)
        {
            for(int k = 0; k < 2; ++k)
            {
                cout << "test[" << i << "][" << j << "][" << k << "] = " << test[i][j][k] << endl;
            }
        }
    }

    return 0;
}
```

**输出结果**

```c++
输入12个数字: 
1
2
3
4
5
6
7
8
9
10
11
12

显示已存储的值:
test[0][0][0] = 1
test[0][0][1] = 2
test[0][1][0] = 3
test[0][1][1] = 4
test[0][2][0] = 5
test[0][2][1] = 6
test[1][0][0] = 7
test[1][0][1] = 8
test[1][1][0] = 9
test[1][1][1] = 10
test[1][2][0] = 11
test[1][2][1] = 12
```

随着维数的增加，尽管概念非常相似，但复杂度也大大增加。

### 三、C++ 数组和函数

在本文中，您将学习将数组传递给C ++中的函数。您将学习如何传递一维和多维数组。

[数组](https://www.cainiaojc.com/cpp/cpp-arrays.html)可以作为参数传递给[函数](https://www.cainiaojc.com/cpp/cpp-function.html)。也可以从函数返回数组。考虑以下示例，将一维数组传递给函数：

#### 1.将一维数组传递给函数

**C ++程序通过将一维数组传递给函数来显示5个学生的分数。**

示例

```c++
#include <iostream>
using namespace std;

void display(int marks[5]);

int main()
{
    int marks[5] = {88, 76, 90, 61, 69};
    display(marks);
    return 0;
}

void display(int m[5])
{
    cout << "显示分数:  "<< endl;

    for (int i = 0; i < 5; ++i)
    {
        cout << "Student "<< i + 1 <<": "<< m[i] << endl;
    }
}
```

**输出结果**

```c++
显示分数: 
Student 1: 88
Student 2: 76
Student 3: 90
Student 4: 61
Student 5: 69
```

将数组作为参数传递给函数时，仅将数组名称用作参数。

```c++
display(marks);
```

还要注意将数组作为参数与变量传递时的区别。

```c++
void display(int m[5]);
```

上面代码中的参数marks表示数组marks[5]的第一个元素的内存地址。

函数声明中的形式参数int m [5]转换为int * m;。 该指针指向由数组marks指向的相同地址。

这就是原因，尽管该函数是在用户定义的函数中使用不同的数组名称m[5]进行操作，但是原始数组仍在marks进行操作。

C ++以这种方式处理将数组传递给函数以节省内存和时间。

#### 2.将多维数组传递给函数

[多维数组](https://www.cainiaojc.com/cpp/cpp-multidimensional-arrays.html)可以通过与一维数组相似的方式传递。考虑以下示例，将二维数组传递给函数：

**C ++程序通过将二维数组的元素传递给函数来显示它。**

示例

```c++
#include <iostream>
using namespace std;

void display(int n[3][2]);

int main()
{
    int num[3][2] = {
        {3, 4},
        {9, 5},
        {7, 1}

    };
    display(num);

    return 0;
}

void display(int n[3][2])
{

    cout << "显示值: " << endl;
    for(int i = 0;  i < 3; ++i)
    {
        for(int j = 0; j < 2; ++j)
        {
            cout << n[i][j] << " ";
        }
    }
}
```

**输出结果**

```c++
显示值: 
3 4 9 5 7 1
```

在上面的程序中，多维数组num被传递给函数display()。

在display()函数内部，使用嵌套的for循环遍历数组n（num）。

该程序使用2个[for循环](https://www.cainiaojc.com/cpp/cpp-for-loop.html)遍历二维数组中的元素。如果是一个三维数组，那么应该使用3 for循环。

最后，所有元素都被打印到屏幕上。

**注意：** 维度大于2的多维数组可以以类似于二维数组的方式传递。

#### 3.C++ 从函数返回数组

C++ 不允许返回一个完整的数组作为函数的参数。但是，您可以通过指定不带索引的数组名来返回一个指向数组的指针。

如果您想要从函数返回一个一维数组，您必须声明一个返回指针的函数，如下：

```c++
int * myFunction()
{
.
.
.
}
```

另外，C++ 不支持在函数外返回局部变量的地址，除非定义局部变量为 **static** 变量。

现在，让我们来看下面的函数，它会生成 10 个随机数，并使用数组来返回它们，具体如下：

示例

```c++
#include <iostream>
#include <cstdlib>
#include <ctime>
 
using namespace std;
 
// 要生成和返回随机数的函数
int * getRandom( )
{
  static int  r[8];
 
  // 设置种子
  srand( (unsigned)time( NULL ) );
  for (int i = 0; i < 8; ++i)
  {
    r[i] = rand();
    cout << r[i] << endl;
  }
 
  return r;
}
 
// 要调用上面定义函数的主函数
int main ()
{
   // 一个指向整数的指针
   int *p;
 
   p = getRandom();
   for ( int i = 0; i < 8; i++ )
   {
       cout << "*(p + " << i << ") : ";
       cout << *(p + i) << endl;
   }
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
30737
23110
21765
14820
8295
12330
28395
191
*(p + 0) : 30737
*(p + 1) : 23110
*(p + 2) : 21765
*(p + 3) : 14820
*(p + 4) : 8295
*(p + 5) : 12330
*(p + 6) : 28395
*(p + 7) : 191
```

### 四、C++ 字符串

在本文中，您将学习如何在C中处理字符串。您将学习声明它们，对其进行初始化以及将它们用于各种输入/输出操作。

字符串是字符的集合。C ++编程语言中通常使用两种类型的字符串：

- 作为字符串类对象的字符串（标准C ++库字符串类）
- C字符串（C风格的字符串）

#### 1.C 风格字符串

在C编程中，字符集合以数组的形式存储，C ++编程也支持这种形式。因此，它称为C 风格字符串（C-string）。

c -string是以null字符结尾的char类型的数组，即\0 (null字符的ASCII值为0)。

**如何定义一个C字符串？**

```c++
char str[] = "C++";
```

在上面的代码中，str是一个字符串，它包含4个字符。

虽然“c++”有3个字符，但是null字符\0被自动添加到字符串的末尾。

**定义字符串的代替方法**

```c++
char str[4] = "C++";
     
char str[] = {'C','+','+','\0'};

char str[4] = {'C','+','+','\0'};
```

与数组一样，不需要使用为字符串分配的所有空间。例如:

```c++
char str[100] = "C++";
```

**示例1：使用C ++字符串读取单词**

**C ++程序显示用户输入的字符串。**

```c++
#include <iostream>
using namespace std;

int main()
{
    char str[100];

    cout << "输入字符串: ";
    cin >> str;
    cout << "您输入了: " << str << endl;

    cout << "\n输入另一个字符串: ";
    cin >> str;
    cout << "您输入了: "<<str<<endl;

    return 0;
}
```

**输出结果**

```c++
输入字符串: C++
您输入了: C++

输入另一个字符串: Programming is fun.
您输入了: Programming
```

请注意，在第二个示例中，仅显示“Programming”，而不是“Programming is fun.”。

这是因为提取运算符>>与C语言中scanf()方法一样，认为空格“ ”具有终止字符。

**示例2：C ++字符串以读取一行文本**

**C ++程序读取并显示用户输入的整行。**

```c++
#include <iostream>
using namespace std;

int main()
{
    char str[100];
    cout << "输入一个字符串: ";
    cin.get(str, 100);

    cout << "您输入了: " << str << endl;
    return 0;
}
```

**输出结果**

```c++
输入一个字符串: Programming is fun.
您输入了: Programming is fun.
```

要读取包含空格的文本，可以使用cin.get函数。该函数有两个参数。

第一个参数是字符串的名称（字符串的第一个元素的地址），第二个参数是数组的最大容量。

在上面的程序中，str是字符串的名称，100是数组的最大容量。

#### 2.字符串对象

在C ++中，您还可以创建一个用于保存字符串的字符串对象。

与使用char数组不同，字符串对象没有固定的长度，可以根据需要进行扩展。

**示例3：使用字符串数据类型的C ++字符串**

```c++
#include <iostream>
using namespace std;

int main()
{
    //声明一个字符串对象
    string str;
    cout << "输入字符串: ";
    getline(cin, str);

    cout << "您输入了: " << str << endl;
    return 0;
}
```

**输出结果**

```c++
输入字符串: Programming is fun.
您输入了: Programming is fun.
```

在此程序中，str声明了一个字符串。然后从用户询问字符串。

除了使用cin>>或cin.get()函数外，还可以使用getline()来获取输入的文本行。

getline()函数将输入流作为第一个参数，cin和str作为要存储的行的位置。

#### **3.将字符串传递给函数**

字符串以类似的方式传递给函数，[数组也可以传递给函数](https://www.cainiaojc.com/cpp/cpp-passing-arrays-function.html)。

示例

```c++
#include <iostream>

using namespace std;

void display(char *);
void display(string);

int main()
{
    string str1;
    char str[100];

    cout << "输入字符串: ";
    getline(cin, str1);

    cout << "输入另一个字符串: ";
    cin.get(str, 100, '\n');

    display(str1);
    display(str);
    return 0;
}

void display(char s[])
{
    cout << "输入的字符数组为: " << s << endl;
}

void display(string s)
{
    cout << "输入的字符串是: " << s << endl;
}
```

**输出结果**

```c++
输入字符串:  Programming is fun.
输入另一个字符串:  Really?
输入的字符串是: Programming is fun.
输入的字符数组为: Really?
```

在上面的程序中，要求输入两个字符串。它们分别存储在str和str1中，其中str是一个char数组，而str1是一个string对象。

然后，我们有两个函数display()，它们将字符串输出到字符串中。

这两个函数之间的唯一区别是参数。第一个display()函数将char数组作为参数，而第二个函数将string作为参数。

此过程称为函数重载。了解有关[函数重载的](https://www.cainiaojc.com/cpp/cpp-function-overloading.html)更多信息。

## (六)C++ 数据结构

### 一、C++ 结构体（struct）

在本文中，您将学习C ++编程中的结构。它是什么，如何定义它并在程序中使用它。

结构是一个单一名称下不同数据类型的变量的集合。它与[类](https://www.cainiaojc.com/cpp/cpp-object-class.html)相似，两者都保存着不同数据类型的数据集合。

**例如：**您要存储有关某个人的一些信息：其姓名，身份证号码和薪水。您可以轻松创建不同的变量name, citNo, salary来分别存储这些信息。

但是，将来，您可能希望存储有关多个人的信息。现在，您需要为每个人的每个信息创建不同的变量：name1, citNo1, salary1, name2, citNo2, salary2

您可以看到变量和代码看起来有多大和混乱。另外，由于变量之间不存在任何关系（信息），因此这将是一项艰巨的任务。

更好的方法是将所有相关信息收集在一个Person下，并将其用于每个人。 现在，代码看起来也更加简洁，易读且高效。

用一个单独的名字Person收集的所有相关信息就是一个结构体。

#### 如何在C ++编程中声明结构体？

struct关键字定义一个结构类型，后跟一个标识符(结构的名称)。

然后，在花括号内，可以声明该结构的一个或多个成员（在花括号内声明变量）。例如：

```c++
struct Person
{
    char name[50];
    int age;
    float salary;
};
```

这里定义结构体Person，其具有三个成员：name，age和salary。

创建结构时，不会分配内存。

结构定义只是创建变量的蓝图。您可以将其作为一中数据类型。当您如下定义整数时：

```c++
int foo;
```

int指定变量foo只能接纳整数元素。 同样，结构定义仅指定结构变量在定义时所拥有的属性。

**注意：** 切记要以分号**（;）**结束结构体的声明

#### 如何定义结构体变量？

一旦你像上面那样声明了一个结构体 Person。你可以定义一个结构变量如下:

```c++
Person bill;
```

这里定义了一个结构变量bill，它的类型是结构体Person。

定义了结构体变量后，编译器才分配所需的内存。

考虑到您具有32位或64位系统，float的内存为4字节，int的内存为4字节，而char的内存为1字节。

因此，为结构体变量bill分配了58个字节的内存。

#### 如何访问结构体的成员？

使用**点（.）**运算符可以访问结构变量的成员。

假设您要访问结构变量bill的成员属性age并给其分配值50。您可以使用以下代码执行此任务：

```c++
bill.age = 50;
```

**示例：C ++结构**

C ++程序，用于将数据分配给结构变量的成员并显示它。

```c++
#include <iostream>
using namespace std;

struct Person
{
    char name[50];
    int age;
    float salary;
};

int main()
{
    Person p1;
    
    cout << "输入姓名: ";
    cin.get(p1.name, 50);
    cout << "输入年龄: ";
    cin >> p1.age;
    cout << "输入工资: ";
    cin >> p1.salary;

    cout << "显示信息：" << endl;
    cout << "姓名: " << p1.name << endl;
    cout <<"年龄: " << p1.age << endl;
    cout << "工资: " << p1.salary;

    return 0;
}
```

**输出结果**

```c++
输入姓名: 张小三
输入年龄: 22
输入工资: 12200

显示信息：
姓名: 张小三
年龄: 22
工资: 12200
```

在这里，声明一个具有三个成员name，age和salary的结构体。

在main() [函数](https://www.cainiaojc.com/cpp/cpp-function.html)内部，p1定义了一个结构变量。然后，要求用户输入信息，并显示用户输入的数据。

### 二、C++ 结构体和函数

在本文中，您将找到相关示例，将结构体作为参数传递给函数，并在程序中使用它们。

可以将[结构体](https://www.cainiaojc.com/cpp/cpp-structure.html)变量传递给[函数](https://www.cainiaojc.com/cpp/cpp-function.html)并以与普通自变量类似的方式返回。

#### 将结构体传递给C ++中的函数

可以像普通参数一样将结构体变量传递给函数。考虑以下示例：

**示例1：C ++结构体和函数**

```c++
#include <iostream>
using namespace std;

struct Person
{
    char name[50];
    int age;
    float salary;
};

void displayData(Person);   // 声明函数

int main()
{
    Person p;

    cout << "输入姓名: ";
    cin.get(p.name, 50);
    cout << "输入年龄: ";
    cin >> p.age;
    cout << "输入工资: ";
    cin >> p.salary;

    // 函数调用，结构变量作为参数
    displayData(p);

    return 0;
}

void displayData(Person p)
{
    cout << "显示信息" << endl;
    cout << "姓名: " << p.name << endl;
    cout <<"年龄: " << p.age << endl;
    cout << "工资: " << p.salary;
}
```

**输出结果**

```c++
输入姓名: Bill Jobs
输入年龄: 55
输入工资: 34233.4

显示信息
姓名: Bill Jobs
年龄: 55
工资: 34233.4
```

在这个程序中，要求用户在main()函数中输入一个人的姓名、年龄和工资。

然后，使用将结构变量p传递给函数。

```c++
displayData(p);
```

displayData()的返回类型为void，并传递一个类型为结构Person的参数。

然后从这个函数中显示结构p的成员。

**示例2：从C ++中的函数返回结构**

```c++
#include <iostream>
using namespace std;

struct Person {
    char name[50];
    int age;
    float salary;
};

Person getData(Person); 
void displayData(Person); 

int main()
{

    Person p;

    p = getData(p);   
    displayData(p);

    return 0;
}

Person getData(Person p) {

    cout << "输入姓名: ";
    cin.get(p.name, 50);
    cout << "输入年龄: ";
    cin >> p.age;
    cout << "输入工资: ";
    cin >> p.salary;

    return p;
}

void displayData(Person p)
{
    cout << "显示信息" << endl;
    cout << "姓名: " << p.name << endl;
    cout <<"年龄: " << p.age << endl;
    cout << "工资: " << p.salary;
}
```

该程序的输出结果与上面的程序相同。

在此程序中，类型为Person的结构变量p在main()函数中定义。

结构变量p被传递给getData()函数，函数从用户那里获取输入，然后返回给（main）主函数。

```c++
p = getData(p);
```

**注意：**如果两个结构变量的类型相同，则可以使用赋值运算符**（=**）将结构变量的所有成员的值分配给另一个结构。您无需手动分配每个成员。

然后将结构变量p传递给displayData()函数，该函数显示信息。

### 三、C ++ 结构体指针

在本文中，您将找到相关的示例，这些示例将帮助您使用指针来访问结构中的数据。

[指针](https://www.cainiaojc.com/cpp/cpp-pointers.html)变量不仅可以为本机类型(int、float、double等)创建，还可以为用户定义的类型(如[结构体](https://www.cainiaojc.com/cpp/cpp-structure.html))创建。

如果您不知道什么是指针，请访问[C ++指针](https://www.cainiaojc.com/cpp/cpp-pointers.html)。

这是创建结构体指针的方法：

示例

```c++
#include <iostream>
using namespace std;

struct temp {
    int i;
    float f;
};

int main() {
    temp *ptr;
    return 0;
}
```

这个程序创建一个结构类型为temp的指针ptr。

**示例：结构体指针**

```c++
#include <iostream>
using namespace std;

struct Distance
{
    int feet;
    float inch;
};

int main()
{
    Distance *ptr, d;

    ptr = &d;
    
    cout << "输入英尺: ";
    cin >> (*ptr).feet;
    cout << "输入英寸: ";
    cin >> (*ptr).inch;
 
    cout << "显示信息" << endl;
    cout << "距离 = " << (*ptr).feet << " 英尺 " << (*ptr).inch << " 英寸";

    return 0;
}
```

**输出结果**

```c++
输入英尺: 4
输入英寸: 3.5
显示信息
距离 = 4 英尺 3.5 英寸
```

该程序定义了结构体类型的Distance，拥有指针变量*ptr和普通变量d。

变量d的地址存储在指针变量中，即ptr指向变量d，然后使用指针访问变量d的成员函数。

**注意：**由于指针ptr在此程序中指向变量d，因此（* ptr）.inch和d.inch是完全相同的单元。 同样，（* ptr）.feet和d.feet是完全相同的单元。

使用指针访问成员函数的语法很丑陋，但是还有一种更常见的代替符号**->**。

### 四、C++ 枚举（enum）

在本文中，您将学习使用枚举（enum）。此外，您还将学习C ++编程中通常使用枚举的地方。

枚举是用户定义的数据类型，由整数常量组成。可以使用关键字**enum**，定义枚举。

```c++
enum season { spring, summer, autumn, winter };
```

在这里，枚举的名称是season。

而且，spring，summer和winter是season类型的值。

默认情况下spring为0，summer为1，依此类推。您可以在声明期间更改枚举元素的默认值（如有必要的话）。

```c++
enum season 
{   spring = 0, 
    summer = 4, 
    autumn = 8,
    winter = 12
};
```

#### 1.枚举类型声明

创建枚举类型时，只会创建该变量的蓝图。这是创建枚举类型变量的方法。

```c++
enum boolean { false, true };

// 内部函数
enum boolean check;
```

在这里，创建了**enum boolean**类型的变量check。

这是使用不同语法声明相同check变量的另一种方法。

```c++
enum boolean 
{ 
   false, true
} check;
```

**示例1：枚举类型**

```c++
#include <iostream>
using namespace std;

enum week { 周日,周一,周二,周三,周四,周五,周六 };

int main()
{
    week today;
    today = 周二;
    cout << "星期几?" << today+1;
    return 0;
}
```

**输出结果**

```c++
星期几?3
```

**示例2：更改枚举的默认值**

```c++
#include <iostream>
using namespace std;

enum seasons { spring = 34, summer = 4, autumn = 9, winter = 32};

int main() {

    seasons s;

    s = summer;
    cout << "Summer = " << s << endl;

    return 0;
}
```

**输出结果**

```c++
Summer = 4
```

#### 2.使用枚举的原因

枚举变量仅取许多可能值中的一个值。如下示例来演示它：

```c++
#include <iostream>
using namespace std;

enum suit {
    club = 0,
    diamonds = 10,
    hearts = 20,
    spades = 3
} card;

int main() 
{
    card = club;
    cout << "enum变量的大小 " << sizeof(card) << " bytes.";   
    return 0;
}
```

**输出结果**

```c++
enum变量的大小 4 bytes.
```

这是因为整数的大小为4个字节。

这使得enum成为使用标志的一个很好的选择。

您可以使用[C ++结构](https://www.cainiaojc.com/cpp/cpp-structure.html)完成相同的任务。但是，使用枚举可以提高效率和灵活性。

#### 3.枚举用于标志

让我们举个实例，

```c++
enum designFlags {
	ITALICS = 1,
	BOLD = 2,
	UNDERLINE = 4
} button;
```

假设您正在为Windows应用程序设计一个按钮。可以设置标志 ITALICS，BOLD和UNDERLINE 来处理文本。

在上面的伪代码中，所有的积分常数都是2的幂是有原因的。

```c++
// In binary

ITALICS = 00000001
BOLD = 00000010
UNDERLINE = 00000100
```

由于积分常数是2的幂，所以可以同时组合两个或多个标志，而不用使用按位或|操作符进行重叠。这允许您同时选择两个或多个标志。例如,

```c++
#include <iostream>
using namespace std;

enum designFlags {
    BOLD = 1,
    ITALICS = 2,
    UNDERLINE = 4
};

int main() 
{
    int myDesign = BOLD | UNDERLINE; 

        //    00000001
        //  | 00000100
        //  ___________
        //    00000101

    cout << myDesign;

    return 0;
}
```

输出结果

```c++
5
```

当输出为5时，您始终知道会使用粗体（bold） 和 （underline） 下划线。

另外，您可以在要求中添加标志。

```c++
if (myDesign & ITALICS) {
    // 斜体代码
}
```

在这里，我们在设计中添加了斜体。注意，只有斜体代码写在[if语句中](https://www.cainiaojc.com/cpp/cpp-if-else.html)。

您无需使用枚举就可以在C ++编程中完成几乎所有任务。但是，它们在某些情况下可能非常方便。这也或许是优秀程序员与更优秀程序员的不同之处。

## (七)C++ 类 & 对象

### 一、C++ 对象和类

在本文中，您将学习在C ++编程中使用对象和类。

C ++是一种多范式编程语言。意思是说，它支持不同的编程风格。

解决编程问题的一种流行方法是创建对象，即所谓的面向对象编程风格。

C ++支持面向对象（OO）的编程风格，该风格使您可以通过创建对象将复杂的问题分成较小的集合。

对象只是数据的集合和作用于这些数据的函数。

#### 1.C ++类

在C ++中创建对象之前，需要定义一个类。

类是对象的蓝图。

我们可以将类视为房子的草图（原型）。它包含有关地板，门，窗户等的所有详细信息。基于这些描述，我们建造了房屋。而房子就是对象。

由于可以用相同的描述制作许多房屋，因此我们可以根据一个类创建许多对象。

##### 如何在C ++中定义一个类？

在C ++中，使用关键字class及其后的类名定义了一个类。

类的主体在大括号内定义，并在末尾以**分号**结束。

```c++
class className
   {
   // 一些数据
   //一些功能
   };
```

**示例：C ++中的类**

```c++
class Test
{
    private:
        int data1;
        float data2;  

    public:  
        void function1()
        {   data1 = 2;  } 

        float function2()
        { 
            data2 = 3.5;
            return data2;
        }
   };
```

在这里，我们定义了一个名为Test的类。

此类具有两个数据成员：data1和data2和两个成员函数：function1()和function2()。

##### 关键字：private 和 public

在上面的示例中，您可能已经注意到两个关键字：private和public。

private关键字使数据和函数变为私有。只能从同一类内部访问私有数据和函数。

public关键字将数据和函数公开。数据和函数可以在类之外访问。

这里，data1和data2是私有成员，而function1()和function2()是公共成员。

如果尝试从类外部访问私有数据，则编译器将引发错误。OOP中的此功能称为数据隐藏。

#### 2.C ++对象

定义类时，仅定义对象的规范；没有分配内存或存储空间。

要使用类中定义的数据和访问函数，需要创建对象。

##### 在C ++中定义对象的语法

```c++
className objectVariableName;
```

您可以用如下方法创建Test类的对象（在上面的示例中定义）：

示例

```c++
class Test
{
    private:
        int data1;
        float data2;  

    public:  
        void function1()
        {   data1 = 2;  } 

        float function2()
        { 
            data2 = 3.5;
            return data2;
        }
   };

int main()
{
    Test o1, o2;
}
```

在这里，创建了Test类的两个对象o1和o2。

在上面的Test类中，data1和data2是数据成员，而function1()和function2()是成员函数。

##### 如何在C ++中访问数据成员和成员函数？

您可以使用来访问数据成员和成员函数。（.）运算符。例如，

```c++
o2.function1();
```

这将在Test类中为对象o2调用function1()函数。

同样，可以通过以下方式访问数据成员：

```c++
o1.data2 = 5.5;
```

重要的是要注意，只能从类内部访问私有成员。

因此，您可以使用o2.function1(); 上面示例中的任何函数或类。 但是，代码o1.data2 = 5.5; 应该始终在类Test中。

**示例：C ++编程中的对象和类**

```c++
// 用于说明C ++编程中对象和类的工作的程序
#include <iostream>
using namespace std;

class Test
{
    private:
        int data1;
        float data2;

    public:
       
       void insertIntegerData(int d)
       {
          data1 = d;
          cout << "数字: " << data1;
        }

       float insertFloatData()
       {
           cout << "\n输入数据: ";
           cin >> data2;
           return data2;
        }
};

 int main()
 {
      Test o1, o2;
      float secondDataOfObject2;

      o1.insertIntegerData(12);
      secondDataOfObject2 = o2.insertFloatData();

      cout << "您输入了 " << secondDataOfObject2;
      return 0;
 }
```

**输出结果**

```c++
数字: 12
输入数据: 23.3
您输入了 23.3
```

在这个程序中，在Test类中定义了两个数据成员data1和data2，以及两个成员函数insertIntegerData()和insertFloatData()。

声明同一个类的两个对象o1和o2。

使用以下方法为o1对象调用insertIntegerData()函数：

```c++
o1.insertIntegerData(12);
```

这会将对象o1的data1值设置为12。

然后，调用对象o2的insertFloatData()函数，并使用以下方法将函数的返回值存储在变量secondDataOfObject2中:

```c++
secondDataOfObject2 = o2.insertFloatData();
```

在这个程序中，o1的data2和o2的data1没有被使用，并且包含垃圾值。

### 二、C++ 构造函数

在本文中，您将学习C ++中的构造函数。您将学习什么是构造函数，如何创建它以及C ++中的构造函数类型。

构造函数是成员函数的一种特殊类型，它在创建[对象](https://www.cainiaojc.com/cpp/cpp-object-class.html)时会自动对其进行初始化。

编译器通过其名称和返回类型将给定的成员函数标识为构造函数。

构造函数与该类具有相同的名称，并且没有任何返回类型。同样，构造函数始终是公共的。

```c++
... .. ...
class temporary
{
private: 
    int x;
    float y;
public:
    // 构造函数
    temporary(): x(5), y(5.5)
    {
        // 构造函数体
    }
    ... ..  ...
};

int main()
{
    Temporary t1;
    ... .. ...
}
```

上面的程序显示了定义的构造函数，没有返回类型，并且名称与类相同。

#### 构造函数如何工作？

在上面的代码中，temporary()是一个构造函数。

创建类的对象时，将自动调用构造函数temporary，并将x其初始化为5，然后y初始化为5.5。

您还可以按以下方式初始化构造函数体内的数据成员。但是，这种不推荐使用此方法。

```c++
temporary()
{
   x = 5;
   y = 5.5;
}
// 这种方法不是首选的。
```

#### 在C ++中使用构造函数

假设您正在处理100个Person对象，并且数据成员age的默认值为0。手动初始化所有对象将是一项非常繁琐的任务。

相反，您可以定义一个初始化age为0 的构造函数。然后，您要做的就是创建一个Person对象，构造函数将自动初始化age。

这些情况在处理对象数组时经常出现。

另外，如果要在创建对象后立即执行一些代码，可以将代码放在构造函数的主体内。

**示例：C ++中的构造方法**

**计算并显示矩形的面积。**

```c++
#include <iostream>
using namespace std;

class Area
{
    private:
       int length;
       int breadth;

    public:
       // 构造函数
       Area(): length(5), breadth(2){ }

       void GetLength()
       {
           cout << "分别输入长度和宽度: ";
           cin >> length >> breadth;
       }

       int AreaCalculation() {  return (length * breadth);  }

       void DisplayArea(int temp)
       {
           cout << "面积: " << temp;
       }
};

int main()
{
    Area A1, A2;
    int temp;

    A1.GetLength();
    temp = A1.AreaCalculation();
    A1.DisplayArea(temp);

    cout << endl << "不从用户那里获取值时的默认面积为:" << endl;

    temp = A2.AreaCalculation();
    A2.DisplayArea(temp);

    return 0;
}
```

在这个程序中，创建类Area来处理面积相关的函数。它有两个数据成员length和breadth。

定义了一个初始化length为5和breadth为2的构造函数。

我们还具有三个附加的成员函数GetLength(), AreaCalculation() 和 DisplayArea()，分别从用户处获取长度，计算面积以及显示面积。

当创建对象A1和A2时，由于构造函数的关系，这两个对象的长度(length)和(breadth)宽度分别初始化为5和2。

然后，调用成员函数GetLength()，该函数从用户那里获取对象A1的长度(length)和(breadth)宽度值。 这改变了对象A1的长度(length)和(breadth)宽度。

然后，通过调用AreaCalculation()函数计算对象A1的面积，并将其存储在变量temp中，最后显示出来。

对于对象A2，不要求用户提供任何数据。 因此，长度(length)和(breadth)宽度分别保持5和2。

然后，计算并显示A2的面积为10。

**输出结果**

```c++
分别输入长度和宽度: 6
7
面积: 42
不从用户那里获取值时的默认面积为:
面积: 10
```

#### 构造函数重载

构造函数也可以类似于[函数重载的](https://www.cainiaojc.com/cpp/cpp-function-overloading.html)方式重载。

重载的构造函数具有相同的名称（类的名称），但参数个数不同。

根据传递的参数的个数和类型，将调用特定的构造函数。

由于存在多个构造函数，因此在创建对象时也应传递构造函数的参数。

**示例2：构造函数重载**

```c++
// 源代码演示重载的构造函数的工作原理
#include <iostream>
using namespace std;

class Area
{
    private:
       int length;
       int breadth;

    public:
       // 无参数构造函数
       Area(): length(5), breadth(2) { }

       // 有两个参数的构造函数
       Area(int l, int b): length(l), breadth(b){ }

       void GetLength()
       {
           cout << "分别输入长度和宽度： ";
           cin >> length >> breadth;
       }

       int AreaCalculation() {  return length * breadth;  }

       void DisplayArea(int temp)
       {
           cout << "面积: " << temp << endl;
       }
};

int main()
{
    Area A1, A2(2, 1);
    int temp;

    cout << "没有传递参数时的默认面积。" << endl;
    temp = A1.AreaCalculation();
    A1.DisplayArea(temp);

    cout << "（2,1）作为参数传递时的面积。" << endl;
    temp = A2.AreaCalculation();
    A2.DisplayArea(temp);

    return 0;
}
```

对于对象A1，创建对象时不传递任何参数。

因此，将调用不带参数的构造函数，该构造函数将长度(length)初始化为5，宽度(breadth)初始化为2。因此，对象A1的面积将为10。

对于对象A2，在创建对象时将2和1作为参数传递。

因此，将调用具有两个参数的构造函数，该构造函数将长度(length)初始化为l（在这种情况下为2），并将宽度(breadth)初始化为b（在这种情况下为1）。 因此，对象A2的面积将为2。

**输出结果**

```c++
没有传递参数时的默认面积。
面积: 10
(2,1）作为参数传递时的面积。
面积: 2
```

#### 默认拷贝构造函数

一个对象可以用另一个相同类型的对象初始化。这与将一个类的内容复制到另一个类是一样的。

在上面的程序中，如果你想初始化一个对象A3，使它包含与A2相同的值，可以这样执行:

```c++
....
int main()
{
   Area A1, A2(2, 1);

   // 将A2的内容复制到A3
   Area A3(A2);
     OR, 
   Area A3 = A2;
}
```

您可能会想，您需要创建一个新的构造函数来执行这个任务。但是，不需要额外的构造函数。这是因为默认情况下，复制构造函数已经内置到所有类中。

### 三、C++ 函数中传递和返回对象

在本文中，您将学习在C ++编程中将对象传递给函数并从函数返回对象。

在C ++编程中，[对象可以通过与结构相似的方式传递给函数](https://www.cainiaojc.com/cpp/cpp-structure-function.html)。

#### 如何将对象传递给函数？

![将对象传递给C ++中的函数](https://www.cainiaojc.com/run/images/pass-object-function-C%2b%2b.jpg)

**示例1：将对象传递给函数**

**C ++程序通过将对象传递给函数来添加两个复数。**

```c++
#include <iostream>
using namespace std;

class Complex
{
    private:
       int real;
       int imag;
    public:
       Complex(): real(0), imag(0) { }
       void readData()
        {
           cout << "分别输入实数和虚数："<<endl;
           cin >> real >> imag;
        }
        void addComplexNumbers(Complex comp1, Complex comp2)
        {
           // real表示对象c3的实际数据，因为使用代码c3.add（c1，c2）;可以调用此函数；
            real=comp1.real+comp2.real;

             // imag代表对象c3的imag数据，因为使用代码c3.add（c1，c2）;可以调用此函数
            imag=comp1.imag+comp2.imag;
        }

        void displaySum()
        {
            cout << "Sum = " << real<< "+" << imag << "i";
        }
};
int main()
{
    Complex c1,c2,c3;

    c1.readData();
    c2.readData();

    c3.addComplexNumbers(c1, c2);
    c3.displaySum();

    return 0;
}
```

**输出结果**

```c++
分别输入实数和虚数：
2
4
分别输入实数和虚数：
-3
4
Sum = -1+8i
```

#### 如何从函数返回对象？

在C ++编程中， [对象可以从函数返回的方式与结构体相似](https://www.cainiaojc.com/cpp/cpp-structure-function.html)。
![从C ++中的函数返回对象](https://www.cainiaojc.com/run/images/return-object-function-C%2b%2b.jpg)

**示例2：从函数传递和返回对象**

在这个程序中，将把复数(对象)的和返回给main()函数并显示出来。

```c++
#include <iostream>
using namespace std;
class Complex
{
    private:
       int real;
       int imag;
    public:
       Complex(): real(0), imag(0) { }
       void readData()
        {
           cout << "分别输入实数和虚数："<<endl;
           cin >> real >> imag;
        }
        Complex addComplexNumbers(Complex comp2)
        {
            Complex temp;

            //real表示对象c3的实际数据，因为使用代码c3.add（c1，c2）;可以调用此函数；
            temp.real = real+comp2.real;

            //imag代表对象c3的imag数据，因为使用代码c3.add（c1，c2）;可以调用此函数
            temp.imag = imag+comp2.imag;
            return temp;
        }
        void displayData()
        {
            cout << "Sum = " << real << "+" << imag << "i";
        }
};

int main()
{
    Complex c1, c2, c3;

    c1.readData();
    c2.readData();

    c3 = c1.addComplexNumbers(c2);

    c3.displayData();
    
    return 0;
}
```

### 四、C++ 重载运算符和重载函数

C++ 允许在同一作用域中的某个**函数**和**运算符**指定多个定义，分别称为**函数重载**和**运算符重载**。

重载声明是指一个与之前已经在该作用域内声明过的函数或方法具有相同名称的声明，但是它们的参数列表和定义（实现）不相同。

当您调用一个**重载函数**或**重载运算符**时，编译器通过把您所使用的参数类型与定义中的参数类型进行比较，决定选用最合适的定义。选择最合适的重载函数或重载运算符的过程，称为**重载决策**。

#### 1.C++ 中的函数重载

在同一个作用域内，可以声明几个功能类似的同名函数，但是这些同名函数的形式参数（指参数的个数、类型或者顺序）必须不同。您不能仅通过返回类型的不同来重载函数。

下面的示例中，同名函数 **print()** 被用于输出不同的数据类型：

示例

```c++
#include <iostream>
using namespace std;
 
class printData
{
   public:
      void print(int i) {
        cout << "整数为: " << i << endl;
      }
 
      void print(double  f) {
        cout << "浮点数为: " << f << endl;
      }
 
      void print(char c[]) {
        cout << "字符串为: " << c << endl;
      }
};
 
int main(void)
{
   printData pd;
 
   // 输出整数
   pd.print(5);
   // 输出浮点数
   pd.print(500.263);
   // 输出字符串
   char c[] = "Hello C++";
   pd.print(c);
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
整数为: 5
浮点数为: 500.263
字符串为: Hello C++
```

#### 2.C++ 中的运算符重载

您可以重定义或重载大部分 C++ 内置的运算符。这样，您就能使用自定义类型的运算符。

重载的运算符是带有特殊名称的函数，函数名是由关键字 operator 和其后要重载的运算符符号构成的。与其他函数一样，重载运算符有一个返回类型和一个参数列表。

```c++
Box operator+(const Box&);
```

声明加法运算符用于把两个 Box 对象相加，返回最终的 Box 对象。大多数的重载运算符可被定义为普通的非成员函数或者被定义为类成员函数。如果我们定义上面的函数为类的非成员函数，那么我们需要为每次操作传递两个参数，如下所示：

```c++
Box operator+(const Box&, const Box&);
```

下面的示例使用成员函数演示了运算符重载的概念。在这里，对象作为参数进行传递，对象的属性使用 **this** 运算符进行访问，如下所示：

示例

```c++
#include <iostream>
using namespace std;
 
class Box
{
   public:
 
      double getVolume(void)
      {
         return length * breadth * height;
      }
      void setLength( double len )
      {
          length = len;
      }
 
      void setBreadth( double bre )
      {
          breadth = bre;
      }
 
      void setHeight( double hei )
      {
          height = hei;
      }
      // 重载 + 运算符，用于把两个 Box 对象相加
      Box operator+(const Box& b)
      {
         Box box;
         box.length = this->length + b.length;
         box.breadth = this->breadth + b.breadth;
         box.height = this->height + b.height;
         return box;
      }
   private:
      double length;      // 长度
      double breadth;     // 宽度
      double height;      // 高度
};
// 程序的主函数
int main( )
{
   Box Box1;                // 声明 Box1，类型为 Box
   Box Box2;                // 声明 Box2，类型为 Box
   Box Box3;                // 声明 Box3，类型为 Box
   double volume = 0.0;     // 把体积存储在该变量中
 
   // Box1 详述
   Box1.setLength(6.0); 
   Box1.setBreadth(7.0); 
   Box1.setHeight(5.0);
 
   // Box2 详述
   Box2.setLength(12.0); 
   Box2.setBreadth(13.0); 
   Box2.setHeight(10.0);
 
   // Box1 的体积
   volume = Box1.getVolume();
   cout << "Box1的体积 : " << volume <<endl;
 
   // Box2 的体积
   volume = Box2.getVolume();
   cout << "Box2的体积 : " << volume <<endl;
 
   // 把两个对象相加，得到 Box3
   Box3 = Box1 + Box2;
 
   // Box3 的体积
   volume = Box3.getVolume();
   cout << "Box3的体积 : " << volume <<endl;
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
Box1的体积 : 210
Box2的体积 : 1560
Box3的体积 : 5400
```

#### 3.可重载运算符/不可重载运算符

下面是可重载的运算符列表：

| 双目算术运算符 | + (加)，-(减)，*(乘)，/(除)，% (取模)                        |
| -------------- | ------------------------------------------------------------ |
| 关系运算符     | ==(等于)，!= (不等于)，< (小于)，> (大于>，<=(小于等于)，>=(大于等于) |
| 逻辑运算符     | \|\|(逻辑或)，&&(逻辑与)，!(逻辑非)                          |
| 单目运算符     | + (正)，-(负)，*(指针)，&(取地址)                            |
| 自增自减运算符 | ++(自增)，--(自减)                                           |
| 位运算符       | \| (按位或)，& (按位与)，~(按位取反)，^(按位异或),，<< (左移)，>>(右移) |
| 赋值运算符     | =, +=, -=, *=, /= , % = , &=, \|=, ^=, <<=, >>=              |
| 空间申请与释放 | new, delete, new[ ] , delete[]                               |
| 其他运算符     | ()(函数调用)，->(成员访问)，,(逗号)，[](下标)                |

下面是不可重载的运算符列表：

- .：成员访问运算符
- .*, ->*：成员指针访问运算符
- ::：域运算符
- sizeof：长度运算符
- ?:：条件运算符
- \#： 预处理符号

#### 4.运算符重载示例

下面提供了各种运算符重载的示例，帮助您更好地理解重载的概念。

| 序号 | 运算符和示例                                                 |
| :--- | :----------------------------------------------------------- |
| 1    | [一元运算符重载](https://www.cainiaojc.com/cpp/unary-operators-overloading.html) |
| 2    | [二元运算符重载](https://www.cainiaojc.com/cpp/binary-operators-overloading.html) |
| 3    | [关系运算符重载](https://www.cainiaojc.com/cpp/relational-operators-overloading.html) |
| 4    | [输入/输出运算符重载](https://www.cainiaojc.com/cpp/input-output-operators-overloading.html) |
| 5    | [++ 和 -- 运算符重载](https://www.cainiaojc.com/cpp/increment-decrement-operators-overloading.html) |
| 6    | [赋值运算符重载](https://www.cainiaojc.com/cpp/assignment-operators-overloading.html) |
| 7    | [函数调用运算符 () 重载](https://www.cainiaojc.com/cpp/function-call-operator-overloading.html) |
| 8    | [下标运算符 [\] 重载](https://www.cainiaojc.com/cpp/subscripting-operator-overloading.html) |
| 9    | [类成员访问运算符 -> 重载](https://www.cainiaojc.com/cpp/class-member-access-operator-overloading.html) |

## (八)C++ 指针

### 一、C++ 指针简介

在本文中，您将学习有关指针的所有知识。您将学习如何将值存储在计算机中以及如何使用指针访问它们。

指针是C++的强大特性，它将C++与其他编程语言(如Java和Python)区分开来。

指针在C ++程序中用于访问内存和操纵地址。

#### C ++地址

要了解指针，您首先应该知道如何在计算机上存储数据。

在程序中创建的每个变量都在计算机内存中分配了一个位置。变量存储的值实际上存储在指定的位置中。

为了知道数据存储在哪里，C++有一个&操作符。操作符& (reference)给出变量占用的地址。

如果var是变量，则&var给出该变量的地址。

**示例1：C ++中的地址**

```c++
#include <iostream>
using namespace std;

int main()
{
    int var1 = 3;
    int var2 = 24;
    int var3 = 17;
    cout << &var1 << endl;
    cout << &var2 << endl;
    cout << &var3 << endl;
}
```

**输出结果**

```c++
0x7fff5fbff8ac
0x7fff5fbff8a8
0x7fff5fbff8a4
```

**注意：** 在您的系统上可能不会得到相同的结果。

开头的0x表示地址为十六进制格式。

请注意，第一个地址与第二个地址相差4个字节，第二个地址与第三个地址相差4个字节。

这是因为在64位系统中，整数（类型为int的变量）的大小为4个字节。

#### 指针变量

C ++使您能够直接操作计算机内存中的数据。 您可以根据需要分配和取消分配内存中的任何空间。 这是使用Pointer（指针）变量完成的。

指针变量是指向内存中另一个变量所指向的特定地址的变量。

#### 如何声明一个指针？

```
int *p;
      或,
int* p;
```

上面的语句定义了一个指针变量p。它保存了内存地址

星号（*）是解引用运算符，表示**指向的指针****。**

在这里，指针p是指向int的指针，即它指向存储器地址中的整数值。

#### 引用运算符（＆）和引用运算符（*）

如上所述的引用运算符（＆）给出了变量的地址。

要获取存储在内存地址中的值，我们使用解引用运算符（*）。

**例如**：如果number变量存储在内存地址**0x123**中，并且它包含一个值**5**。

reference(&)操作符给出值**0x123**，而dereference(*)操作符给出值**5**。

**注意：**注意:c++指针声明中使用的(*)符号不是引用指针。它只是一个创建指针的类似符号。

**示例2：C ++指针**

**C ++程序演示了指针的工作。**

```c++
#include <iostream>
using namespace std;
int main() {
    int *pc, c;
    
    c = 5;
    cout << "Address of c (&c): " << &c << endl;
    cout << "Value of c (c): " << c << endl << endl;

    pc = &c;    // 指针pc保存变量c的内存地址
    cout << "pc持有的指针地址(pc): "<< pc << endl;
    cout << "地址指针pc持有的值(*pc): " << *pc << endl << endl;
    
    c = 11;    // 内存地址＆c中的值从5更改为11。
    cout << "地址指针pc持有(pc): " << pc << endl;
    cout << "地址指针pc持有的内容(*pc): " << *pc << endl << endl;

    *pc = 2; 
    cout << "Address of c (&c): " << &c << endl;
    cout << "Value of c (c): " << c << endl << endl;

    return 0;
}
```

**输出结果**

```c++
Address of c (&c): 0046FD44
Value of c (c): 5

pc持有的指针地址(pc): 0046F
地址指针pc持有的值(*pc): 5

地址指针pc持有(pc): 0046FD4
地址指针pc持有的内容(*pc):

Address of c (&c): 0046FD44
Value of c (c): 2
```

![C ++编程中指针的工作](https://www.cainiaojc.com/run/images/pointers.jpg)

**程序的用法说明**

- 当c = 5;值5存储在变量c-0x7fff5fbff8c 的地址中。
- 当pc = &c;指针pc的地址为c-0x7fff5fbff8c时，表达式（解引用运算符）*pc输出存储在该地址中的值5。
- 当c = 11;由于pc持有的地址指针与c - 0x7fff5fbff8c相同，所以当执行表达式*pc时，c的值也会发生变化，现在输出11。
- 当*pc = 2时;它改变了pc - 0x7fff5fbff8c存储的地址的内容。这个从11变成了2。因此，当我们输出c的值时，这个值也是2。

#### 使用指针时的常见错误

假设您希望指针pc指向c的地址。然后，

```c++
int c, *pc;
pc=c;  /* 错误！  pc是地址，而c不是地址。 */
*pc=&c; /*错误！  * pc是地址指向的值，而&c是地址。*/
pc=&c; /* 正确！  pc是一个地址，&c也是一个地址。 */
*pc=c; /* 正确！  * pc是地址指向的值，而c也是一个值。 */
```

在这两种情况下，指针pc都不是指向c的地址。

### 二、C++ 指针和数组

在本文中，您将了解数组与指针之间的关系，并在程序中有效地使用它们。

[指针](https://www.cainiaojc.com/cpp/cpp-pointers.html)是保存地址的变量。指针不仅可以存储单个变量的地址，还可以存储[数组](https://www.cainiaojc.com/cpp/cpp-arrays.html)单元的地址。

看以下示例：

```
int* ptr;
int a[5];
ptr = &a[2];  // &a[2]是a[5]的第三个元素的地址。
```

![指向数组单元格的指针](https://www.cainiaojc.com/run/images/cpp-array-as-pointers.jpg)

假设指针需要指向数组的第四个元素，即在上述情况下的第四个数组元素的保存地址。

由于ptr指向上面示例中的第三个元素，ptr + 1将指向第四个元素。

您可能会认为，ptr +1为您提供了ptr的下一个字节的地址。 但这是不正确的。

这是因为指针ptr是指向int的指针，并且int的大小对于操作系统是固定的（64位操作系统中int类型大小是4字节）。 因此，ptr和ptr +1之间的地址相差4个字节。

如果指针ptr是指向char的指针，那么ptr和ptr + 1之间的地址将相差1个字节，因为一个字符的大小是1个字节。

#### 1.指针和数组

**C ++程序使用数组和指针显示数组元素的地址**

```c++
#include <iostream>
using namespace std;

int main()
{
    float arr[5];
    float *ptr;
    
    cout << "使用数组显示地址: " << endl;
    for (int i = 0; i < 5; ++i)
    {
        cout << "&arr[" << i << "] = " << &arr[i] << endl;
    }

    // ptr = &arr[0]
    ptr = arr;

    cout<<"\n使用指针显示地址: "<< endl;
    for (int i = 0; i < 5; ++i)
    {
        cout << "ptr + " << i << " = "<< ptr + i << endl;
    }

    return 0;
}
```

**输出结果**

```c++
使用数组显示地址:
&arr[0] = 0015F718
&arr[1] = 0015F71C
&arr[2] = 0015F720
&arr[3] = 0015F724
&arr[4] = 0015F728

使用指针显示地址:
ptr + 0 = 0015F718
ptr + 1 = 0015F71C
ptr + 2 = 0015F720
ptr + 3 = 0015F724
ptr + 4 = 0015F728
```

在上面的程序中，使用不同的指针ptr来显示数组元素arr的地址。

但是，数组元素可以通过使用相同的数组名arr来使用指针表示法来访问。例如:

```c++
int arr[3];

&arr[0] 等同于 arr
&arr[1] 等同于 arr + 1
&arr[2] 等同于 arr + 2
```

#### 2.指针和数组

**C ++程序使用指针符号显示数组元素的地址。**

示例

```c++
#include <iostream>
using namespace std;

int main() {
    float arr[5];
    
    cout<<"使用指针符号显示地址: "<< endl;
    for (int i = 0; i < 5; ++i) {
        cout << arr + i <<endl;
    }

    return 0;
}
```

**输出结果**

```c++
使用指针符号显示地址:
045FB90
045FB94
045FB98
045FB9C
045FBA0
```

您知道，指针ptr保存地址，而表达式*ptr给出存储在地址中的值。

类似地，可以使用*(ptr + 1)获取存储在指针ptr + 1中的值。

请考虑以下代码：

```c++
int ptr[5] = {3, 4, 5, 5, 3};
```

- &ptr[0]等于ptr，*ptr等于ptr[0]
- &ptr[1]等于ptr + 1，*(ptr + 1) 等于ptr[1]
- &ptr[2]等于ptr + 2，*(ptr + 2)等于ptr[2]
- &ptr[i]等于ptr + i ，*(ptr + i)等于ptr[i]

#### 3.指针和数组

**C ++程序，用于插入和显示使用指针符号输入的数据。**

示例

```c++
#include <iostream>
using namespace std;

int main() {
    float arr[5];
    
   // 使用指针符号插入数据
    cout << "输入5个数字: ";
    for (int i = 0; i < 5; ++i) {
        cin >> *(arr + i) ;
    }

    // 使用指针符号显示数据
    cout << "显示数据: " << endl;
    for (int i = 0; i < 5; ++i) {
        cout << *(arr + i) << endl ;
    }

    return 0;
}
```

**输出结果**

```c++
输入5个数字: 125
145
180
225
335
显示数据:
125
145
180
225
335
```

### 三、C++ 指针和函数

在本文中，您将学习将指针作为函数的参数传递，并在程序中有效地使用它。

在[C ++函数](https://www.cainiaojc.com/cpp/cpp-function.html)文章中，您了解了有关将参数传递给函数的知识。因为传递了实际值，所以使用的此方法称为按值传递。

但是，还有另一种方法可以将参数传递给一个函数，在这种方法中不传递参数的实际值。相反，只传递对该值的引用。

#### 1.不带指针的引用传递

```c++
#include <iostream>
using namespace std;

// 函数原型
void swap(int&, int&);

int main()
{
    int a = 11, b = 22;
    cout << "交换之前" << endl;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;

    swap(a, b);

    cout << "交换之后" << endl;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;

    return 0;
}

void swap(int& n1, int& n2) {
    int temp;
    temp = n1;
    n1 = n2;
    n2 = temp;
}
```

**输出结果**

```c++
交换之前
a = 11
b = 22

交换之后
a = 22
b = 11
```

在main()函数中，定义了两个整数变量a和b。这些整数通过引用传递给swap()函数。

编译器可以识别出这是通过引用传递的，因为函数定义是void swap(int& n1, int& n2)（请注意数据类型后的**＆**符号）。

在swap()函数中仅接收变量a和b的引用（地址），并且交换发生在变量的原始地址中。

在swap()函数中，n1和n2是形式参数，实际上分别与变量a和b相同。

还有另一种使用[指针](https://www.cainiaojc.com/cpp/cpp-pointers.html)完成相同任务的方法。

#### 2.使用指针传递引用

示例

```c++
#include <iostream>
using namespace std;

// 函数原型
void swap(int*, int*);

int main()
{
    int a = 1, b = 2;
    cout << "交换之前" << endl;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;

    swap(&a, &b);

    cout << "\n交换之后" << endl;
    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
    return 0;
}

void swap(int* n1, int* n2) {
    int temp;
    temp = *n1;
    *n1 = *n2;
    *n2 = temp;
}
```

此示例的输出与之前的输出结果相同。

在这种情况下，变量的地址是在函数调用期间传递的，而不是变量本身。

```c++
swap(&a, &b); // &a是a的地址，&b是b的地址
```

由于传递的是地址而不是值，因此必须使用解引用运算符来访问存储在该地址中的值。

```c++
void swap(int* n1, int* n2) { 
 ... .. ...
}
```

\* n1和* n2分别给出存储在地址n1和n2处的值。

由于n1包含a的地址，因此对* n1所做的任何事情也会改变main()函数中a的值。 类似地，b将具有与* n2相同的值。

### 四、C++ 内存管理（new 和 delete）

在本文中，您将学习使用new和delete操作在C ++中有效地管理内存。

[数组](https://www.cainiaojc.com/cpp/cpp-arrays.html)可用于存储多个同类型数据，但是使用数组存在严重的缺点。

声明数组时应分配内存，但在大多数情况下，直到运行时才能确定所需的确切内存。

在这种情况下，最好的做法是声明一个具有最大可能所需内存的数组（声明一个预期具有最大可能大小的数组）。

不利的一面是未使用的内存被浪费了，不能被任何其他程序使用。

为避免浪费内存，您可以在C ++中使用new和delete运算符动态分配运行时所需的内存。

**示例1:C ++内存管理**

**c++程序存储n个学生的成绩，并将其显示，其中n为用户输入的学生人数。**

```c++
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    int num;
    cout << "输入学生总数: ";
    cin >> num;
    float* ptr;
    
    // 内存分配的浮点数
    ptr = new float[num];

    cout << "输入学生的成绩。" << endl;
    for (int i = 0; i < num; ++i)
    {
        cout << "学生" << i + 1 << ": ";
        cin >> *(ptr + i);
    }

    cout << "\n显示学生的成绩。" << endl;
    for (int i = 0; i < num; ++i) {
        cout << "学生" << i + 1 << " :" << *(ptr + i) << endl;
    }

    // ptr内存被释放
    delete [] ptr;

    return 0;
}
```

**输出结果**

```c++
输入学生总数: 5
输入学生的成绩。
学生1: 295
学生2: 485
学生3: 650
学生4: 700
学生5: 540

显示学生的成绩。
学生1 :295
学生2 :485
学生3 :650
学生4 :700
学生5 :540
```

在这个程序中，只动态声明存储num(由用户输入)浮点数所需的内存。

#### 1.new 运算符 

`new` 是 C++ 中用于动态内存分配的重要运算符，它在堆(heap)上为对象或数组分配内存，并返回指向该内存的指针。

```c++
ptr = new float[num];
```

上面程序中的表达式返回一个指向内存部分的[指针](https://www.cainiaojc.com/cpp/cpp-pointers.html)，该内存恰好足以容纳num个浮点数据。

#### 2.delete 运算符

使用new运算符分配内存后，应将其释放回操作系统。

如果程序使用new占用大量内存，则系统可能会崩溃，因为操作系统没有可用的内存，导致内存耗尽。

以下表达式将内存释放返回给操作系统。

```c++
delete [] ptr;
```

方括号[]表示数组已被删除。如果需要删除单个对象，则不需要使用方括号。如：

```c++
delete ptr;
```

**示例2:C ++内存管理**

***\*C ++中\**用面向对象的方法来处理的上述程序。**

```c++
#include <iostream>
using namespace std;

class Test
{
private:
    int num;
    float *ptr;

public:
    Test()
    {
        cout << "输入学生总数: ";
        cin >> num;
        
        ptr = new float[num];
        
        cout << "输入学生的成绩。" << endl;
        for (int i = 0; i < num; ++i)
        {
            cout << "学生" << i + 1 << ": ";
            cin >> *(ptr + i);
        }
    }
    
    ~Test() {
        delete[] ptr;
    }

    void Display() {
        cout << "\n显示学生的成绩。" << endl;
        for (int i = 0; i < num; ++i) {
            cout << "学生" << i+1 << " :" << *(ptr + i) << endl;
        }
    }
    
};
int main() {
    Test s;
    s.Display();
    return 0;
}
```

该程序的输出与上述程序输出结果相同。

创建对象s时，将调用构造函数，该构造函数为num个浮点数据分配内存。

当对象被销毁时，即，对象超出范围时，将自动调用析构函数。

```c++
    ~Test() {
        delete[] ptr;
    }
```

这个析构函数执行delete[] ptr;并将内存返回给操作系统。

## (九)C++ 继承

### 一、C++ 继承简介

在本文中，您将学习有关C ++中继承的所有知识。更具体地说，继承是什么以及通过示例实现继承的不同方法。

继承是C ++中面向对象编程的主要功能之一。它允许用户从现有的类（基类）创建一个新的[类](https://www.cainiaojc.com/cpp/cpp-object-class.html)（派生类）。

派生类继承了基类的所有功能，并且可以拥有自己的其他功能。

#### 为什么要使用继承？

假设您在游戏中需要三个角色-一个**数学老师**（Maths teacher），一个**足球运动员（Footballer）**和一个**商人**（Businessman）。

由于所有角色都是人，因此他们可以走路和说话。但是，他们各自也有一些特殊技能。数学老师可以**教数学**，足球运动员可以**踢足球**，商人可以**经营企业**。

您可以单独创建三个可以走路，说话和执行其特殊技能的类，如下图所示。

![解决C ++中没有继承的问题](https://www.cainiaojc.com/run/images/cpp-without-inheritance_1.jpg)

在每个类中，您将为每个角色复制相同的Walk（走路）和说话（Talk）代码。

如果要添加新功能-eat（吃饭），则需要为每个字符实现相同的代码。这很容易导致错误（复制时）和重复代码。

如果我们拥有一个**Person**类，它具有基本的功能，例如说话，走路，吃饭，睡觉，并根据我们的角色向这些功能添加特殊技能，那就容易**得多**。这是使用继承完成的。

![解决C ++中的继承问题](https://www.cainiaojc.com/run/images/cpp-with-inheritance.jpg)

使用继承，现在您不必为每个类实现相同的代码。您只需要**继承**它们即可。

因此，对于数学老师（派生类），您可以继承Person（基类）的所有功能并添加新功能**TeachMaths**（教数学）。同样，对于足球运动员，您继承了Person的所有功能并添加了新功能**PlayFootball**（踢足球）等。

这使您的代码更简洁，易于理解和可扩展。

**重要的是要记住：**当使用继承时，每个派生类都应该满足条件，不管它是否是基类。在上面的实例中，数学老师是**一个人**，足球运动员是**一个人**。你不可能拥有:**商人就是企业**。

#### C ++编程中继承的实现

```c++
class Person 
{
  ... .. ...
};

class MathsTeacher : public Person 
{
  ... .. ...
};

class Footballer : public Person
{
  .... .. ...
};
```

在上面的示例中，Person类是基类，而MathsTeacher和Footballer类则是从Person派生出来的。

派生的类与类的声明一起出现，后跟冒号，关键字public和派生该类的基类名称。

由于MathsTeacher和Footballer是从Person派生的，因此可以从它们访问Person的所有成员数据和成员函数。

**示例：C ++编程中的继承**

使用继承概念创建游戏角色。

```c++
#include <iostream>
using namespace std;

class Person
{
     public:
        string profession;
        int age;

        Person(): profession("unemployed"), age(16) { }
        void display()
        {
             cout << "我的职业是: " << profession << endl;
             cout << "我的年龄是: " << age << endl;
             walk();
             talk();
        }
        void walk() { cout << "我会走路。" << endl; }
        void talk() { cout << "我会说话" << endl; }
};

// MathsTeacher类派生自基类Person。
class MathsTeacher : public Person
{
    public:
       void teachMaths() { cout << "我会教数学。" << endl; }
};

// Footballer类派生自基类Person。
class Footballer : public Person
{
    public:
       void playFootball() { cout << "我会踢足球。" << endl; }
};

int main()
{
     MathsTeacher teacher;
     teacher.profession = "老师";
     teacher.age = 23;
     teacher.display();
     teacher.teachMaths();

     Footballer footballer;
     footballer.profession = "运动员";
     footballer.age = 19;
     footballer.display();
     footballer.playFootball();

     return 0;
}
```

**输出结果**

```c++
我的职业是: 老师
我的年龄是: 23
我会走路。
我会说话
我会教数学。
我的职业是: 运动员
我的年龄是: 19
我会走路。
我会说话
我会踢足球。
```

在此程序中，Person是基类，而MathsTeacher和Footballer则从基类Person派生出来的。

Person类具有两个数据成员- profession和age。它还具有两个成员函数- walk()和talk()。

既MathsTeacher和Footballer可以访问Person的所有的数据成员和成员函数。

但是，MathsTeacher和Footballer也分别具有自己的成员函数：teachMaths()和playFootball()。这些函数只能由自己的类访问。

在main()函数中，创建了一个新MathsTeacher teacher对象。

因为，它可以访问Person的数据成员，因此可以设置teacher的profession（职业）和age（年龄）。使用Person类中定义的display()函数显示此数据。 同样，在MathsTeacher类中定义了teachingMaths()函数。

同样，还将创建一个新Footballer footballer对象。它也可以访问Person的数据成员，也可以通过调用display()函数来显示。然后只有足球运动员（footballer）才能访问的playFootball()函数。

##### 继承中的访问说明符

从基类创建派生类时，可以使用不同的访问说明符来继承基类的数据成员。

这些可以是public, protected 或 private.。

在上面的实例中，基类Person被MathsTeacher和football公开地继承了。

##### 继承中的成员函数重写

假设基类和派生类的成员函数具有相同的名称和参数。

如果创建派生类的对象并尝试访问该成员函数，则只能调用派生类中的成员函数。

派生类的成员函数将覆盖基类的成员函数。

### 二、C++ 继承访问权限控制(public,protected,private)

在本文中，您将学习在C ++中使用公共继承，受保护继承和私有继承。您将通过示例学习在何处以及如何使用它。

您可以从具有不同访问指定的基类声明一个派生[类](https://www.cainiaojc.com/cpp/cpp-object-class.html)，即公共[继承](https://www.cainiaojc.com/cpp/cpp-inheritance.html)，受保护继承或私有继承。

```c++
#include <iostream>
using namespace std;

class base
{
.... ... ....
};

class derived : access_specifier base
{
.... ... ....
};
```

**注意：**可以使用public，protected或private关键字代替上面代码中使用的access_specifier（访问说明符）术语。

#### 访问控制和继承

派生类可以访问基类中所有的非私有成员。因此基类成员如果不想被派生类的成员函数访问，则应在基类中声明为 private。

我们可以根据访问权限总结出不同的访问类型，如下所示：

| 访问     | public | protected | private |
| :------- | :----- | :-------- | :------ |
| 同一个类 | yes    | yes       | yes     |
| 派生类   | yes    | yes       | no      |
| 外部的类 | yes    | no        | no      |

一个派生类继承了所有的基类方法，但下列情况除外：

- 基类的构造函数、析构函数和拷贝构造函数。
- 基类的重载运算符。
- 基类的友元函数。

#### 继承类型

当一个类派生自基类，该基类可以被继承为 **public、protected** 或 **private** 几种类型。继承类型是通过上面讲解的访问修饰符 access-specifier 来指定的。

我们几乎不使用 **protected** 或 **private** 继承，通常使用 **public** 继承。当使用不同类型的继承时，遵循以下几个规则：

- **公有继承（public）：**当一个类派生自**公有**基类时，基类的**公有**成员也是派生类的**公有**成员，基类的**保护**成员也是派生类的**保护**成员，基类的**私有**成员不能直接被派生类访问，但是可以通过调用基类的**公有**和**保护**成员来访问。
- **保护继承（protected）：** 当一个类派生自**保护**基类时，基类的**公有**和**保护**成员将成为派生类的**保护**成员。
- **私有继承（private）：**当一个类派生自**私有**基类时，基类的**公有**和**保护**成员将成为派生类的**私有**成员。

#### 多继承

多继承即一个子类可以有多个父类，它继承了多个父类的特性。

C++ 类可以从多个类继承成员，语法如下：

```c++
class <派生类名>:<继承方式1><基类名1>,<继承方式2><基类名2>,…
{
<派生类类体>
};
```

其中，访问修饰符继承方式是 **public、protected** 或 **private** 其中的一个，用来修饰每个基类，各个基类之间用逗号分隔，如上所示。现在让我们一起看看下面的示例：

示例

```c++
#include <iostream>
 
using namespace std;
 
// 基类 Shape
class Shape 
{
   public:
      void setWidth(int w)
      {
         width = w;
      }
      void setHeight(int h)
      {
         height = h;
      }
   protected:
      int width;
      int height;
};
 
// 基类 PaintCost
class PaintCost 
{
   public:
      int getCost(int area)
      {
         return area * 70;
      }
};
 
// 派生类
class Rectangle: public Shape, public PaintCost
{
   public:
      int getArea()
      { 
         return (width * height); 
      }
};
 
int main(void)
{
   Rectangle Rect;
   int area;
 
   Rect.setWidth(5);
   Rect.setHeight(7);
 
   area = Rect.getArea();
   
   // 输出对象的面积
   cout << "总面积: " << Rect.getArea() << endl;
 
   // 输出总花费
   cout << "总花费: $" << Rect.getCost(area) << endl;
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
总面积: 35
总花费: $2450
```

### 三、C++ 多重、多层和分层继承

在本文中，您将学习C ++编程中的不同继承模型：带有示例的多继承，多层和分层继承。

[继承](https://www.cainiaojc.com/cpp/cpp-inheritance.html)是面向对象编程语言的核心功能之一。它允许软件开发人员从现有的类派生一个新的类。派生类继承基类（现有类）的功能。

C ++编程中有多种继承模型。

#### 1.C ++多层继承

在C ++编程中，不仅可以从基类派生一个类，还可以从派生类派生一个类。这种继承形式称为多层继承。

```c++
class A
{ 
... .. ... 
};
class B: public A
{
... .. ...
};
class C: public B
{
... ... ...
};
```

这里，类B派生自基类A，类C派生自派生类B。

**示例1：C ++多层继承**

```c++
#include <iostream>
using namespace std;

class A
{
    public:
      void display()
      {
          cout<<"基类的内容。";
      }
};

class B : public A
{

};

class C : public B
{
 
};

int main()
{
    C obj;
    obj.display();
    return 0;
}
```

**输出结果**

```c++
基类的内容。
```

在这个程序中，C类是从B类派生出来的(B类是从基类A派生出来的)。

C类的obj对象在main()函数中定义。

调用display()函数时，将执行类A中的display()。 这是因为在C类和B类中没有display()函数。

编译器首先在类C中查找display()函数。由于该函数在该类中不存在，因此它将在类B中查找该函数（因为C是从B派生的）。

这个display()函数在B类中也不存在，所以编译器在A类中寻找它(因为B是从A派生出来的)。

如果C中存在display()函数，则编译器将覆盖类A的display()（因为[成员函数覆盖](https://www.cainiaojc.com/cpp/cpp-function-overriding.html)）。

#### 2.C ++多重继承

在C ++编程中，一个类可以从多个父类派生。 例如：Bat类是从Mammal和WingedAnimal基类派生的。 这很有意义，因为蝙蝠既是哺乳动物（Mammal）又是有翅膀的动物（WingedAnimal）。

![C ++多重继承示例](https://www.cainiaojc.com/run/images/multiple-inheritance-example.jpg)

**示例2：C ++编程中的多重继承**

```c++
#include <iostream>
using namespace std;

class Mammal {
  public:
    Mammal()
    {
      cout << "哺乳动物可以直接出生。" << endl;
    }
};

class WingedAnimal {
  public:
    WingedAnimal()
    {
      cout << "有翼的动物能拍动翅膀。" << endl;
    }
};

class Bat: public Mammal, public WingedAnimal {

};

int main()
{
    Bat b1;
    return 0;
}
```

**输出结果**

```c++
哺乳动物可以直接出生。
有翼的动物能拍动翅膀。
```

**多重继承中的歧义**

多重继承最明显的问题发生在函数重写期间。

假设两个基类具有相同的函数，但在派生类中未重写该函数。

如果尝试使用派生类的对象调用该函数，则编译器将显示错误。这是因为编译器不知道要调用哪个函数。例如，

```c++
class base1
{
  public:
     void someFunction( )
     { .... ... .... }  
};
class base2
{
    void someFunction( )
     { .... ... .... } 
};
class derived : public base1, public base2
{
    
};

int main()
{
    derived obj;

    obj.someFunction() // 错误!  
}
```

这个问题可以通过使用范围解析函数来指定哪个函数属于base1或base2类来解决

```
int main()
{
    obj.base1::someFunction( );  // 调用base1类的函数
    obj.base2::someFunction();   // 调用base2类的函数
}
```

#### 3.C ++分层继承

如果从基类继承多个类，则称为分层继承。在分层继承中，子类中共有的所有功能都包括在基类中。

例如：物理，化学，生物学均来自科学课。

**分层继承的语法**

```c++
class base_class {
     ... .. ...
}

class first_derived_class: public base_class {
     ... .. ...
}

class second_derived_class: public base_class {
     ... .. ...
}

class third_derived_class: public base_class {
     ... .. ...
}
```

### 四、C++ 函数重写

在本文中，您将学习函数重写。此外，您还将学习如何在C ++编程中评估基类的函数重写。

[继承](https://www.cainiaojc.com/cpp/cpp-inheritance.html)允许软件开发人员从现有类派生新类。派生类继承基类（现有类）的功能。

假设基类和派生类都具有一个具有相同名称和参数（参数的数量和类型）的成员函数。

如果创建派生类的对象并调用在两个类（基类和派生类）中都存在的成员函数，则将调用派生类的成员函数，而忽略基类的函数。

C ++中的此功能称为函数重写。

![函数重写在C ++中如何工作？](https://www.cainiaojc.com/run/images/function-overriding-C%2b%2b.jpg)

 

**如何从派生类访问基类中的重写函数？**

要从派生类访问基类的重写函数，请使用范围解析运算符::。例如，

如果要访问基类的getData()函数，则可以在派生类中使用以下语句。

```c++
Base::getData();
```

![在C ++中访问基类中的重写函数](https://www.cainiaojc.com/run/images/access-member-function-base-class-C%2b%2b.jpg)

### 五、C++ 友元函数和友元类

在本文中，您将学习在C ++中创建友元函数和友元类，并在程序中有效地使用它们。

OOP的重要概念之一是数据隐藏，即[非成员函数](https://www.cainiaojc.com/cpp/cpp-object-class.html)无法访问对象的私有或受保护的数据。

但是，有时这种限制可能迫使程序员编写冗长而复杂的代码。因此，C ++编程内置了一种机制，可以从非成员函数访问私有或受保护的数据。

这是使用友元函数和友元类完成的。

#### 1.C ++中的友元函数

如果将函数定义为友元函数，则可以使用[函数](https://www.cainiaojc.com/cpp/cpp-function.html)访问类的私有数据和受保护数据。

通过使用关键字**friend**，编译器知道给定的函数是友元函数。

要访问数据，应该在类的内部以关键字friend开始声明友元函数(可以是类内部的任何地方，可以是private部分，也可以是public部分)。

**C ++中的友元函数声明**

```c++
class class_name
{
    ... .. ...
    friend return_type function_name(argument/s);
    ... .. ...
}
```

现在，您可以将友元函数定义为访问该类数据的普通函数。friend定义中未使用任何关键字。

```c++
class className
{
    ... .. ...
    friend return_type functionName(argument/s);
    ... .. ...
}

return_type functionName(argument/s)
{
    ... .. ...
    // 可以从这个位置访问className的私有和受保护数据
     //因为此函数是className的友元函数。
    ... .. ...
}
```

**示例1：友元函数的工作**

```c++
/* C ++程序演示友元函数的工作。*/
#include <iostream>
using namespace std;

class Distance
{
    private:
        int meter;
    public:
        Distance(): meter(0) { }
        //友元函数
        friend int addFive(Distance);
};

// 友元函数的定义
int addFive(Distance d)
{
    //从非成员函数访问私有数据
    d.meter += 5;
    return d.meter;
}

int main()
{
    Distance D;
    cout<<"距离: "<< addFive(D);
    return 0;
}
```

**输出结果**

```c++
距离: 5
```

这里，友元函数addFive()在Distance类中声明。因此，可以从这个函数访问私有数据。

尽管此示例为您提供了有关友元函数概念的想法，但并未显示任何有意义的用途。

当您需要对两个不同类的对象进行操作时，将有一种更有意义的用法。那时，友元函数会非常有帮助。

你完全可以在不使用friend函数的情况下操作两个不同类的对象，但是这个程序会很长，很复杂，很难理解。

**示例2：使用友元函数添加两个不同类的成员**

```c++
#include <iostream>
using namespace std;

// 前置声明
class B;
class A {
    private:
      int numA;
    public:
      A(): numA(12) { }
      //友元函数声明
      friend int add(A, B);
};

class B {
    private:
       int numB;
    public:
       B(): numB(1) { }
       // 友元函数声明
       friend int add(A , B);
};

//函数add()是类A和B的友元函数
//访问成员变量numA和numB
int add(A objectA, B objectB)
{
   return (objectA.numA + objectB.numB);
}

int main()
{
    A objectA;
    B objectB;
    cout<<"Sum: "<< add(objectA, objectB);
    return 0;
}
```

**输出结果**

```c++
Sum: 13
```

在这个程序中，类A和B已经将add()声明为friend函数。因此，这个函数可以访问这两个类的私有数据。

在这里，add()函数将两个对象objectS和object的私有数据numA和numB相加，并将其返回给main函数。

为了使这个程序正常工作，应该像上面的实例中所示的那样，对一个类B进行前置声明。

这是因为使用以下代码在class A中引用了class B的友元函数：friend int add（A，B）;

#### 2.C ++编程中的友元类(friend class) 

类似地，像一个友元函数一样，一个类也可以使用关键字friend成为另一个类的友元类。例如:

```c++
... .. ...
class B;
class A
{
   // class B 是 class A的友元类
   friend class B;
   ... .. ...
}

class B
{
   ... .. ...
}
```

当一个类成为另一个类的friend类（友元类）时，这就意味着这个类的所有成员函数都是另一个类的友元函数。

在这个程序中，B类的所有成员函数都是A类的朋友函数，因此B类的任何成员函数都可以访问A类的私有和受保护的数据，但是A类的成员函数不能访问B类的数据。

**C ++编程中如何互为友元类** 

如何实现classA与B互为友元，即A可以访问B的私有，B也可以访问A的私有呢？案例如下：

```c++
#include <iostream>

using namespace std;
//必须提前声明class B不然编译会报错
class B;
class A{
private:
    int a;
public:
    friend class B;

    A(){
        cout << "类A被构造" << endl;
        a = 20;
    }
    ~A(){
        cout << "类A被析构" << endl;
    }
    void show(B & b);
};

class B{
private:
    int b;
public:
    friend class A;
    B(){
        cout << "类B的构造" << endl;
        b = 12;
    }
    ~B(){
        cout << "类B被析构" << endl;
    }
    void show(A &a){
        cout << "a="<<a.a ;
        cout << " b=" <<b<<endl;
    }
};
//函数不能放在class A 中，不然会编译报错
void A::show(B &b){
    cout << "a="<<a ;
    cout << " b="<<b.b<< endl;
}

int main(){
    A a;
    B b;
    a.show(b);
    b.show(a);

    return 0;
}
```

运行结果：

```c++
类A被构造
类B的构造
a=20 b=12
a=20 b=12
类B被析构
类A被析构
```

**互为友元类的做法就是，在class A中声明friend class B;在classB 中声明friend class A;**

**注意：**类A中使用到了类B的地方必须在类B的声明后定义，在类A中只能声明。例如左边类A中的show函数，不能在类A中直接定义，只能放在类B的声明之后定义。

### 六、C++ 虚函数和抽象类

在本文中，您将了解虚函数及其使用位置。此外，您还将学习纯虚函数和抽象类。

虚函数是基类中的成员函数，您希望在派生类中重新定义这些函数。

在详细介绍之前，让我们先了解一下为什么首先需要虚函数。

**一个实例开始**

让我们假设，我们正在开发一个游戏（比如道具：武器）。

我们创建了Weapon该类并派生了两个类，Bomb和Gun加载了各自武器的功能。

示例

```c++
#include <iostream>
using namespace std;

class Weapon {
   public:
   void loadFeatures() { cout << "载入武器特性。\n"; }
};

class Bomb : public Weapon {
   public:
   void loadFeatures() { cout << "装载刀的特性。\n"; }
};

class Gun : public Weapon {
   public:
   void loadFeatures() { cout << "装载枪的特性\n"; }
};

int main() {
   Weapon *w = new Weapon;
   Bomb *b = new Bomb;
   Gun *g = new Gun;

   w->loadFeatures();
   b->loadFeatures();
   g->loadFeatures();

   return 0;
}
```

**输出结果**

```c++
装载武器特性。
装载刀的特性。
装载枪的特性。
```

我们分别定义了Weapon，Bomb和Gun类的三个指针对象w，b和g。 并且，我们使用以下命令调用每个对象的loadFeatures()成员函数：

```c++
w->loadFeatures();
b->loadFeatures();
g->loadFeatures();
```

完美的作品！

但是，我们的游戏项目开始变得越来越大。并且，我们决定创建一个单独的Loader类来加载武器功能。

此类Loader根据选择的武器加载武器的其他功能。

示例

```c++
class Loader
{
   public:
     void loadFeatures(Weapon *weapon)
     {
        weapon->features();
     }     
};
```

loadFeatures()负载特定武器的特征。

**让我们尝试实现我们的Loader类**

```c++
#include <iostream>
using namespace std;
class Weapon {
   public:
   Weapon() { cout << "装载武器特性。\n"; }

   void features() { cout << "装载武器特性。\n"; }
};
class Bomb : public Weapon {
   public:
   void features() {
      this->Weapon::features();
      cout << "装载刀的特性。\n";
   }
};
class Gun : public Weapon {
   public:
   void features() {
      this->Weapon::features();
      cout << "加载枪的特性。\n";
   }
};
class Loader {
   public:
   void loadFeatures(Weapon *weapon) {
      weapon->features();
   }
};
int main() {
   Loader *l = new Loader;
   Weapon *w;
   Bomb b;
   Gun g;
   w = &b;
   l->loadFeatures(w);
   w = &g;
   l->loadFeatures(w);
   return 0;
}
```

**输出结果**

```c++
装载武器特性。
装载武器特性。
装载武器特性。
装载武器特性。
```

我们的实现似乎是正确的。但是，装载武器特性被加载了4次。为什么？

最初，武器对象w指向（Bomb）类的b对象。 并且，我们尝试使用l对象指向（Loader类的）指针将其传递给loadFeatures()函数来加载Bomb对象的特性。

同样，我们尝试加载Gun对象的特性。

但是，Loader类的loadFeatures()函数将指向Weapon类对象的指针作为参数：

```c++
void loadFeatures(Weapon *weapon)
```

这就是为什么武器特性被加载4次的原因。为了解决这个问题，我们需要使用virtual关键字实现基类(Weapon类)的虚函数。

示例

```c++
class Weapon
{
    public:
      virtual void features()
         { cout << "装载武器特性。\n"; }
};
```

**示例：使用虚函数解决问题**

```c++
#include <iostream>
using namespace std;

class Weapon {
   public:
   virtual void features() { cout << "装载武器特性。\n"; }
};

class Bomb : public Weapon {
   public:
   void features() {
      this->Weapon::features();
      cout << "装载刀的特性。\n";
   }
};

class Gun : public Weapon {
   public:
   void features() {
      this->Weapon::features();
      cout << "加载枪的特性。\n";
   }
};

class Loader {
   public:
   void loadFeatures(Weapon *weapon) {
      weapon->features();
   }
};

int main() {
   Loader *l = new Loader;
   Weapon *w;
   Bomb b;
   Gun g;

   w = &b;
   l->loadFeatures(w);

   w = &g;
   l->loadFeatures(w);

   return 0;
}
```

**输出结果**

```c++
装载武器特性。
装载刀的特性。
装载武器特性。
加载枪的特性。
```

另外，注意，l->loadFeatures(w)函数会根据l对象所指向的对象调用不同类的函数。

使用虚函数使我们的代码不仅更加清晰，而且更加灵活。

在以上程序中，“装载武器特性。”被打印了两次。我们建议您在上述程序上添加其他代码，以便只加载一次武器特性。

如果我们想添加另一种武器（比如说 弓），我们可以轻松地添加和加载其特性。**如何添加**？

示例

```c++
class Bow : public Weapon {
   public:
   void features() {
      this-<Weapon::features();
      cout >> "加载弓的特性。\n";
   }
};
```

并且，在main()函数中添加如下代码。

```c++
Bow b; 
w = &b; 
l->loadFeatures(w);
```

值得注意的是，我们没有更改Loader类中的任何内容来加载刀的特性。

#### 1.C ++抽象类

面向对象编程的目的是将一个复杂的问题分成几个小集合。这有助于有效理解和处理问题。

有时，最好仅在更好地可视化问题的情况下使用继承。

在C ++中，您可以创建一个无法实例化的抽象类（您不能创建该类的对象）。但是，您可以从中派生一个类并实例化派生类的对象。

**虚函数(virtual function)** 的核心特性就是允许在派生类中重新定义（重写）基类的函数实现，这是C++实现**运行时多态**的关键机制。使用`override`关键字（C++11起）明确表示重写（非强制但推荐），

抽象类是无法实例化的基类。包含纯虚函数的类称为抽象类。

#### 2.纯虚函数

声明以结尾的=0虚函数称为纯虚函数。例如，

```c++
class Weapon
{
    public:
      virtual void features() = 0;
};
```

在这里，纯虚函数是

```c++
virtual void features() = 0
```

并且，该类Weapon是抽象类。

**示例：抽象类和纯虚函数**

```c++
#include <iostream>
using namespace std;

// 抽象类（不允许实例化的类）
class Shape                   
{
    protected:
       float l;
    public:
       void getData()       
       {
           cin >> l;
       }
       
       // 虚函数
       virtual float calculateArea() = 0;
};

class Square : public Shape
{
    public:
       float calculateArea()
       {   return l*l;  }
};

class Circle : public Shape
{
    public:
       float calculateArea()
       { return 3.14*l*l; }
};

int main()
{
    Square s;
    Circle c;

    cout << "输入长度来计算正方形的面积: ";
    s.getData();
    cout<<"正方形的面积: " << s.calculateArea();
    cout<<"\n输入半径以计算圆的面积: ";
    c.getData();
    cout << "圆的面积: " << c.calculateArea();

    return 0;
}
```

**输出结果**

```c++
输入长度来计算正方形的面积: 4
正方形的面积: 16
输入半径以计算圆的面积: 5
圆的面积: 78.5
```

在此程序中，纯虚函数virtual float area()= 0; 在Shape类中定义。

**final关键字**：禁止派生类重写某个虚函数

```c++
class Base {
public:
    virtual void cannotOverride() final {}
};
```

需要注意的一件事是，您应该在派生类中重写基类的纯虚函数。 如果重写失败，则派生类也将成为抽象类。

### 七、C++ 模板

在本文中，您将学习C ++中的模板。您将学习如何使用模板的功能进行通用编程。

模板是C ++的强大功能，可让您编写通用程序。简而言之，您可以使用模板创建一个函数或一个类来处理不同的数据类型。

模板通常在较大的代码库中使用，目的是实现代码的可重用性和程序的灵活性。

模板的概念可以两种不同的方式使用：

- 函数模板
- 类模板

#### 1.函数模板

函数模板的工作方式与普通[函数](https://www.cainiaojc.com/cpp/cpp-function.html)相似，只是有一个不同之处。

单个函数模板可以一次处理不同的数据类型，但是单个普通函数只能处理一组数据类型。

通常，如果需要对两种或更多种类型的数据执行相同的操作，则可以使用函数重载来创建具有所需函数声明的两个函数。

但是，更好的方法是使用函数模板，因为您可以使用较少的代码来执行相同的任务。

**如何声明函数模板？**

函数模板以关键字template开头，其后是<>内的模板参数，然后是函数声明。

```c++
template <class T>
T someFunction(T arg)
{
   ... .. ...
}
```

在上面的代码中，T是一个模板参数，它接受不同的数据类型（如int，float等），而**class**是关键字。

在上面的示例中，您还可以使用关键字typename代替class。

当将数据类型的参数传递给someFunction()时，编译器会为给定数据类型生成someFunction()的新版本。

**示例1：查找最大数量的函数模板**

**程序使用函数模板显示两个数字中最大的一个。**

```c++
//如果将两个字符传递给函数模板，则显示ASCII值较大的字符。

#include <iostream>
using namespace std;

// template function
template <class T>
T Large(T n1, T n2)
{
	return (n1 > n2) ? n1 : n2;
}

int main()
{
	int i1, i2;
	float f1, f2;
	char c1, c2;

	cout << "输入两个整数:\n";
	cin >> i1 >> i2;
	cout << Large(i1, i2) <<" 更大。" << endl;

	cout << "\n输入两个浮点数:\n";
	cin >> f1 >> f2;
	cout << Large(f1, f2) <<" 更大。" << endl;

	cout << "\n输入两个字符:\n";
	cin >> c1 >> c2;
	cout << Large(c1, c2) << " 具有较大的ASCII值。";

	return 0;
}
```

**输出结果**

```c++
输入两个整数:
5
10
10 is larger.

输入两个浮点数:
12.4
10.2
12.4 is larger.

输入两个字符:
z
Z
z 具有较大的ASCII值。
```

在上面的程序中，定义了一个函数模板Large()，它接受数据类型为T的两个参数n1和n2。T表示这个参数可以是任何数据类型。

Large()函数使用简单的[条件操作](https://www.cainiaojc.com/cpp/cpp-if-else.html)返回两个参数中最大的一个。

在main()函数内部，声明了三种不同数据类型的变量：int，float和char。 然后将变量作为普通函数传递给Large()函数模板。

在运行时，将整数传递给模板函数时，编译器知道必须生成一个Large()函数来接受int参数，并且也是这样做的。

同样，当传递浮点数据和char数据时，它知道自变量数据类型并相应地生成Large()函数。

这样，仅使用一个函数模板即可替换三个相同的常规函数，并使您的代码更少也更容易维护。

**示例2：使用函数模板交换数据**

**程序使用函数模板交换数据。**

```c++
#include <iostream>
using namespace std;

template <typename T>
void Swap(T &n1, T &n2)
{
	T temp;
	temp = n1;
	n1 = n2;
	n2 = temp;
}

int main()
{
	int i1 = 1, i2 = 2;
	float f1 = 1.1, f2 = 2.2;
	char c1 = 'a', c2 = 'b';

	cout << "在将数据传递给函数模板之前。\n";
	cout << "i1 = " << i1 << "\ni2 = " << i2;
	cout << "\nf1 = " << f1 << "\nf2 = " << f2;
	cout << "\nc1 = " << c1 << "\nc2 = " << c2;

	Swap(i1, i2);
	Swap(f1, f2);
	Swap(c1, c2);

        cout << "\n\n将数据传递给函数模板后。\n";
	cout << "i1 = " << i1 << "\ni2 = " << i2;
	cout << "\nf1 = " << f1 << "\nf2 = " << f2;
	cout << "\nc1 = " << c1 << "\nc2 = " << c2;

	return 0;
}
```

**输出结果**

```c++
在将数据传递给函数模板之前。
i1 = 1
i2 = 2
f1 = 1.1
f2 = 2.2
c1 = a
c2 = b

将数据传递给函数模板后。
i1 = 2
i2 = 1
f1 = 2.2
f2 = 1.1
c1 = b
c2 = a
```

在此程序中，不是通过传递值来调用函数，而是[通过引用](https://www.cainiaojc.com/cpp/cpp-pointers-function.html)进行调用。

Swap()函数模板接受两个参数，并通过引用交换它们。

#### 2.类模板

与函数模板一样，您也可以为通用类操作创建类模板。

有时，您需要一个适用于所有类的类实现，只是所使用的数据类型不同。

通常，您需要为每种数据类型创建一个不同的类，或者在一个类中创建不同的成员变量和函数。

这将会增加很类似的代码，并且将难以维护。

但是，类模板使对所有数据类型重复使用相同的代码变得更容易。

##### 如何声明一个类模板？

```c++
template <class T>
class className
{
   ... .. ...
public:
   T var;
   T someOperation(T arg);
   ... .. ...
};
```

在上面的声明中，T是模板参数，它是所使用数据类型的占位符。

在类内部，成员变量var和成员函数someOperation()均为T类型。

##### 如何创建类模板对象？

要创建类模板对象，需要在创建时在< >中定义数据类型。

```c++
className<dataType> classObject;
```

例如：

```c++
className<int> classObject;
className<float> classObject;
className<string> classObject;
```

**示例3：使用类模板的简单计算器**

程序使用类模板对两个数字进行加，减，乘和除运算

```c++
#include <iostream>
using namespace std;

template <class T>
class Calculator
{
private:
	T num1, num2;
	
public:
	Calculator(T n1, T n2)
	{
		num1 = n1;
		num2 = n2;
	}
	
	void displayResult()
	{
		cout << "Numbers are: " << num1 << " and " << num2 << "." << endl;
		cout << "Addition is: " << add() << endl;
		cout << "Subtraction is: " << subtract() << endl;
		cout << "Product is: " << multiply() << endl;
		cout << "Division is: " << divide() << endl;
	}
	
	T add() { return num1 + num2; }
	
	T subtract() { return num1 - num2; }
	
	T multiply() { return num1 * num2; }
	
	T divide() { return num1 / num2; }
};

int main()
{
	Calculator<int> intCalc(2, 1);
	Calculator<float> floatCalc(2.4, 1.2);
	
	cout << "Int results:" << endl;
	intCalc.displayResult();
	
	cout << endl << "Float results:" << endl;
	floatCalc.displayResult();
	
	return 0;
}
```

**输出结果**

```c++
Int results:
Numbers are: 2 and 1.
Addition is: 3
Subtraction is: 1
Product is: 2
Division is: 2

Float results:
Numbers are: 2.4 and 1.2.
Addition is: 3.6
Subtraction is: 1.2
Product is: 2.88
Division is: 2
```

在上面的程序中，声明了一个类模板Calculator。

该类包含两个类型为T的私有成员：num1和num2，以及用于初始化成员的构造函数。

它还包含公共成员函数，用于计算数字的加，减，乘和除，以返回用户定义的数据类型的值。 同样，函数displayResult()将最终结果输出显示到屏幕上。

在main()函数中，分别为数据类型创建了两个不同的Calculator对象intCalc和floatCalc：int和float。 使用构造函数初始化值。

注意，我们在创建对象时使用<int>和<float>。这些告诉编译器用于类创建的数据类型。

这将为int和float分别创建一个类定义，然后相应地使用它们。

然后，displayResult()两个对象都被调用，

然后，调用这两个对象的displayResult()，它执行计算器操作并显示输出。

## (十)C++ STL 教程

### 一.概述	

STL 是“Standard Template Library”的缩写，中文译为“标准模板库”。STL 是 C++ 标准库的一部分，不用单独安装。

在前面的章节中，我们已经学习了 C++ 模板的概念。C++ STL（标准模板库）是一套功能强大的 C++ 模板类，提供了通用的模板类和函数，这些模板类和函数可以实现多种流行和常用的算法和数据结构，如向量、链表、队列、栈。

C++ 对模板（Template）支持得很好，STL 就是借助模板把常用的数据结构及其算法都实现了一遍，并且做到了数据结构和算法的分离。例如，vector 的底层为顺序表（数组），list 的底层为双向链表，deque 的底层为循环队列，set 的底层为红黑树，hash_set 的底层为哈希表。

C++ 标准模板库的核心包括以下三个组件：							  

| 组件                | 描述                                                         |
| :------------------ | :----------------------------------------------------------- |
| 容器（Containers）  | 容器是用来管理某一类对象的集合。C++ 提供了各种不同类型的容器，比如 deque、list、vector、map 等。 |
| 算法（Algorithms）  | 算法作用于容器。它们提供了执行各种操作的方式，包括对容器内容执行初始化、排序、搜索和转换等操作。 |
| 迭代器（iterators） | 迭代器用于遍历对象集合的元素。这些集合可能是容器，也可能是容器的子集。 |

这三个组件都带有丰富的预定义函数，帮助我们通过简单的方式处理复杂的任务。

下面的程序演示了向量容器（一个 C++ 标准的模板），它与数组十分相似，唯一不同的是，向量在需要扩展大小的时候，会自动处理它自己的存储需求：							   

```c++
#include <iostream>
#include <vector>
using namespace std;
 
int main()
{
   // 创建一个向量存储 int
   vector<int> vec; 
   int i;
 
   // 显示 vec 的原始大小
   cout << "vec 的原始大小 = " << vec.size() << endl;
 
   // 添加 6 个值到向量中
   for(i = 0; i < 6; i++){
      vec.push_back(i+1);
   }
 
   // 显示 vec 扩展后的大小
   cout << "vec 扩展后的大小 = " << vec.size() << endl;
 
   // 访问向量中的 5 个值
   for(i = 0; i < 5; i++){
      cout << " vec [" << i << "] 的值= " << vec[i] << endl;
   }
 
   // 使用迭代器 iterator 访问值
   vector<int>::iterator v = vec.begin();
   while( v != vec.end()) {
      cout << "v 的值 = " << *v << endl;
      v++;
   }
 
   return 0;
}
```

当上面的代码被编译和执行时，它会产生下列结果：

```c++
vec 的原始大小 = 0
vec 扩展后的大小 = 6
 vec [0] 的值= 1
 vec [1] 的值= 2
 vec [2] 的值= 3
 vec [3] 的值= 4
 vec [4] 的值= 5
 vec [5] 的值= 6
v 的值 = 1
v 的值 = 2
v 的值 = 3
v 的值 = 4
v 的值 = 5
v 的值 = 6
```

关于上面示例中所使用的各种函数，有几点要注意：

- push_back( ) 成员函数在向量的末尾插入值，如果有必要会扩展向量的大小。
- size( ) 函数显示向量的大小。
- begin( ) 函数返回一个指向向量开头的迭代器。
- end( ) 函数返回一个指向向量末尾的迭代器。

### 二.Vector（向量）

vector是C++标准模板库中的部分内容，它是一个多功能的，能够操作多种数据结构和算法的模板类和函数库。vector之所以被认为是一个容器，是因为它能够像容器一样存放各种类型的对象，简单地说，vector是一个能够存放任意类型的动态数组，能够增加和压缩数据。

向量可将元素存储在连续的内存位置中，并在运行时根据需要分配内存。								   

**向量（Vector）和数组（array）之间的区别**							 

数组遵循静态方法，这意味着在运行时不能更改其大小，而vector实现动态数组意味着在添加元素时会自动调整其大小。

语法

创建向量 'v1'。语法为：

```c++
vector<object_type> v1;
```

为了可以使用vector，必须在你的头文件中包含下面的代码：

```c++
#include <vector>
```

示例

```c++
#include<iostream>
#include<vector>
using namespace std;
int main()
{
    vector<string> v1;
    v1.push_back("我是你爸爸");
    v1.push_back("，哈哈哈");
    for(vector<string>::iterator itr=v1.begin();itr!=v1.end();++itr){
        cout<<*itr;
    }
    return 0; 
}
```

**输出：**

```c++
(我是你爸爸，哈哈哈)
```

在此示例中，Vector类用于显示字符串。

#### 向量函数

| 函数                                                         | 描述                                                    |
| :----------------------------------------------------------- | :------------------------------------------------------ |
| [at(idx)](https://www.cainiaojc.com/cpp/cpp-vector-at-function.html) | 传回索引idx所指的数据，如果idx越界，抛出out_of_range。  |
| [back()](https://www.cainiaojc.com/cpp/cpp-vector-back-function.html) | 返回最后一个原始，不检查这个数据是否存在。              |
| [front()](https://www.cainiaojc.com/cpp/cpp-vector-front-function.html) | 返回第一个元素。                                        |
| [swap()](https://www.cainiaojc.com/cpp/cpp-vector-swap-function.html) | 交换两个Vector。                                        |
| [push_back()](https://www.cainiaojc.com/cpp/cpp-vector-push-back-function.html) | 在Vector最后添加一个元素。                              |
| [pop_back()](https://www.cainiaojc.com/cpp/cpp-vector-pop-back-function.html) | 它从向量中删除最后一个元素。                            |
| [empty()](https://www.cainiaojc.com/cpp/cpp-vector-empty-function.html) | 判断Vector是否为空（返回true时为空）                    |
| [insert()](https://www.cainiaojc.com/cpp/cpp-vector-insert-function.html) | 它将在指定位置插入新元素。                              |
| [erase()](https://www.cainiaojc.com/cpp/cpp-vector-erase-function.html) | 删除指定的元素。                                        |
| [resize()](https://www.cainiaojc.com/cpp/cpp-vector-resize-function.html) | 它修改向量的大小。                                      |
| [clear()](https://www.cainiaojc.com/cpp/cpp-vector-clear-function.html) | 它从向量中删除所有元素。                                |
| [size()](https://www.cainiaojc.com/cpp/cpp-vector-size-function.html) | 返回Vector元素数量的大小。                              |
| [capacity()](https://www.cainiaojc.com/cpp/cpp-vector-capacity-function.html) | 返回vector所能容纳的元素数量(在不重新分配内存的情况下） |
| [assign()](https://www.cainiaojc.com/cpp/cpp-vector-assign-function.html) | 它将新值分配给向量。                                    |
| [operator=()](https://www.cainiaojc.com/cpp/cpp-vector-operator-equal-function.html) | 它将新值分配给向量容器。                                |
| [operator[]()](https://www.cainiaojc.com/cpp/cpp-vector-operator-select-function.html) | 它访问指定的元素。                                      |
| [end()](https://www.cainiaojc.com/cpp/cpp-vector-end-function.html) | 返回最末元素的迭代器(实指向最末元素的下一个位置)        |
| [emplace()](https://www.cainiaojc.com/cpp/cpp-vector-emplace-function.html) | 它将在位置pos之前插入一个新元素。                       |
| [emplace_back()](https://www.cainiaojc.com/cpp/cpp-vector-emplace-back-function.html) | 它在末尾插入一个新元素。                                |
| [rend()](https://www.cainiaojc.com/cpp/cpp-vector-rend-function.html) | 它指向向量的第一个元素之前的元素。                      |
| [rbegin()](https://www.cainiaojc.com/cpp/cpp-vector-rbegin-function.html) | 它指向向量的最后一个元素。                              |
| [begin()](https://www.cainiaojc.com/cpp/cpp-vector-begin-function.html) | 返回第一个元素的迭代器。                                |
| [max_size()](https://www.cainiaojc.com/cpp/cpp-vector-max-size-function.html) | 返回Vector所能容纳元素的最大数量（上限）。              |
| [cend()](https://www.cainiaojc.com/cpp/cpp-vector-cend-function.html) | 它指向量中的last-last-element。                         |
| [cbegin()](https://www.cainiaojc.com/404.html)               | 它指向量的第一个元素。                                  |
| [crbegin()](https://www.cainiaojc.com/cpp/cpp-vector-crbegin-function.html) | 它指的是向量的最后一个字符。                            |
| [crend()](https://www.cainiaojc.com/cpp/cpp-vector-crend-function.html) | 它指的是向量的第一个元素之前的元素。                    |
| [data()](https://www.cainiaojc.com/cpp/cpp-vector-data-function.html) | 它将向量的数据写入数组。                                |
| [shrink_to_fit()](https://www.cainiaojc.com/cpp/cpp-vector-shrink-to-fit-function.html) | 它减少了容量并使它等于向量的大小。                      |

### 三.Deque（双端队列）

双端队列表示双端队列。它概括了队列数据结构，即可以从前端或后端的两端进行插入和删除。

基本特性

1. **双端操作**：可以在头部和尾部进行插入和删除
2. **动态数组**：内部使用多个连续存储块实现
3. **随机访问**：支持通过下标直接访问元素
4. **内存效率**：比vector更高效地处理前端插入/删除

![C ++双端队列](https://www.cainiaojc.com/run/images/cpp-deque.png)

创建双端队列对象的语法：

```c++
deque<object_type> deque_name;
```

#### 1. 创建deque

```c++
std::deque<int> d1;               // 空deque
std::deque<int> d2(5, 100);       // 5个元素，每个都是100
std::deque<int> d3(d2.begin(), d2.end()); // 通过迭代器构造
std::deque<int> d4(d3);           // 拷贝构造
```

#### 2. 元素访问

```c++
std::deque<int> d = {1, 2, 3, 4, 5};

// 使用下标访问（不检查边界）
int a = d[2];       // 获取第3个元素

// 使用at()访问（会检查边界）
int b = d.at(1);    // 获取第2个元素

// 访问首尾元素
int front = d.front(); // 第一个元素
int back = d.back();   // 最后一个元素
```

#### 3. 修改操作

```c++
// 前端操作
d.push_front(0);    // 在前面插入0
d.pop_front();      // 删除第一个元素

// 后端操作
d.push_back(6);     // 在末尾插入6
d.pop_back();       // 删除最后一个元素

// 插入和删除
auto it = d.begin() + 2;
d.insert(it, 10);   // 在第3个位置插入10
d.erase(it);        // 删除指定位置的元素
```

#### 4. 容量操作

```c++
if (!d.empty()) {
    std::cout << "Deque不为空，大小为: " << d.size() << std::endl;
}

d.resize(10);       // 调整大小为10，新增元素默认初始化
d.resize(15, 99);   // 调整大小为15，新增元素初始化为99
```

**注意事项**

1. deque不保证所有元素存储在连续内存中
2. 对于只需要后端操作的场景，queue可能更合适
3. 需要大量中间插入/删除时，list可能性能更好

#### 5.双端队列函数

| 方法                                                         | 描述                                   |
| :----------------------------------------------------------- | :------------------------------------- |
| [assign()](https://www.cainiaojc.com/cpp/cpp-deque-assign-function.html) | 它分配新内容并替换旧内容。             |
| [emplace()](https://www.cainiaojc.com/cpp/cpp-deque-emplace-function.html) | 它将在指定位置添加一个新元素。         |
| [emplace_back()](https://www.cainiaojc.com/cpp/cpp-deque-emplace_back-function.html) | 它在末尾添加一个新元素。               |
| [emplace_front()](https://www.cainiaojc.com/cpp/cpp-deque-emplace_front-function.html) | 它在双端队列的开头添加一个新元素。     |
| [insert()](https://www.cainiaojc.com/cpp/cpp-deque-insert-function.html) | 它在指定位置之前添加一个新元素。       |
| [push_back()](https://www.cainiaojc.com/cpp/cpp-deque-push_back-function.html) | 它在容器的末尾添加一个新元素。         |
| [push_front()](https://www.cainiaojc.com/cpp/cpp-deque-push_front-function.html) | 它在容器的开头添加一个新元素。         |
| [pop_back()](https://www.cainiaojc.com/cpp/cpp-deque-pop_back-function.html) | 它从双端队列中删除最后一个元素。       |
| [pop_front()](https://www.cainiaojc.com/cpp/cpp-deque-pop_front-function.html) | 它从双端队列中删除第一个元素。         |
| [swap()](https://www.cainiaojc.com/cpp/cpp-deque-swap-function.html) | 它交换两个双端队列的内容。             |
| [clear()](https://www.cainiaojc.com/cpp/cpp-deque-clear-function.html) | 它将删除双端队列的所有内容。           |
| [empty()](https://www.cainiaojc.com/cpp/cpp-deque-empty-function.html) | 它检查容器是否为空。                   |
| [erase()](https://www.cainiaojc.com/cpp/cpp-deque-erase-function.html) | 它删除元素。                           |
| [max_size()](https://www.cainiaojc.com/cpp/cpp-deque-max_size-function.html) | 它确定双端队列的最大大小。             |
| [resize()](https://www.cainiaojc.com/cpp/cpp-deque-resize-function.html) | 它改变了双端队列的大小。               |
| [shrink_to_fit()](https://www.cainiaojc.com/cpp/cpp-deque-shrink_to_fit-function.html) | 它减少了内存以适合双端队列的大小。     |
| [size()](https://www.cainiaojc.com/cpp/cpp-deque-size-function.html) | 它返回元素数。                         |
| [at()](https://www.cainiaojc.com/cpp/cpp-deque-at-function.html) | 它访问位置pos处的元素。                |
| [operator[]()](https://www.cainiaojc.com/cpp/cpp-deque-operator-select-function.html) | 它访问位置pos处的元素。                |
| [operator=()](https://www.cainiaojc.com/cpp/cpp-deque-operator-equal-function.html) | 它将新的内容分配给容器。               |
| [back()](https://www.cainiaojc.com/cpp/cpp-deque-back-function.html) | 它访问最后一个元素。                   |
| [begin()](https://www.cainiaojc.com/cpp/cpp-deque-begin-function.html) | 它将迭代器返回到双端队列的开头。       |
| [cbegin()](https://www.cainiaojc.com/cpp/cpp-deque-cbegin-function.html) | 它向双端队列的开头返回一个常量迭代器。 |
| [end()](https://www.cainiaojc.com/cpp/cpp-deque-end-function.html) | 它将迭代器返回到末尾。                 |
| [cend()](https://www.cainiaojc.com/cpp/cpp-deque-cend-function.html) | 它将常量迭代器返回到末尾。             |
| [rbegin()](https://www.cainiaojc.com/cpp/cpp-deque-rbegin-function.html) | 它将反向迭代器返回到开头。             |
| [crbegin()](https://www.cainiaojc.com/cpp/cpp-deque-crbegin-function.html) | 它将常量反向迭代器返回到开头。         |
| [rend()](https://www.cainiaojc.com/cpp/cpp-deque-rend-function.html) | 它将反向迭代器返回到末尾。             |
| [crend()](https://www.cainiaojc.com/cpp/cpp-deque-crend-function.html) | 它将常量反向迭代器返回到末尾。         |
| front()                                                      | 它访问最后一个元素。                   |

### 四.List（列表）

- List是连续的容器，而vector是非连续的容器，即list将元素存储在连续的存储器中，而vector存储在不连续的存储器中。
- 向量（vector）中间的插入和删除是非常昂贵的，因为它需要大量的时间来移动所有的元素。链表克服了这个问题，它是使用list容器实现的。
- List支持双向，并为插入和删除操作提供了一种有效的方法。
- 在列表中遍历速度很慢，因为列表元素是按顺序访问的，而vector支持随机访问。

#### 列表模板

示例

```c++
#include<iostream>
#include<list>
using namespace std;
int main()
{
   list<int> l;
}
```

它创建一个空的整数类型值列表。

**列表也可以使用参数初始化。**

示例

```c++
#include<iostream>
#include<list>
using namespace std;
int main()
{
   list<int> l{1,2,3,4};
}
```

**列表可以通过两种方式初始化。**

示例

```c++
list<int>  new_list{1,2,3,4};
or
list<int> new_list = {1,2,3,4};
```

#### 列表函数

以下是列表的成员函数：

| 方法                                                         | 描述                                       |
| :----------------------------------------------------------- | :----------------------------------------- |
| [insert()](https://www.cainiaojc.com/cpp/cpp-list-insert-function.html) | 它将新元素插入到迭代器指向的位置之前。     |
| [push_back()](https://www.cainiaojc.com/cpp/cpp-list-push_back-function.html) | 它在容器的末尾添加了一个新元素。           |
| [push_front()](https://www.cainiaojc.com/cpp/cpp-list-push_front-function.html) | 它在前面增加了一个新元素。                 |
| [pop_back()](https://www.cainiaojc.com/cpp/cpp-list-pop_back-function.html) | 删除最后一个元素。                         |
| [pop_front()](https://www.cainiaojc.com/cpp/cpp-list-pop_front-function.html) | 删除第一个元素。                           |
| [empty()](https://www.cainiaojc.com/cpp/cpp-list-empty-function.html) | 它检查列表是否为空。                       |
| [size()](https://www.cainiaojc.com/cpp/cpp-list-size-function.html) | 它查找列表中存在的元素数。                 |
| [max_size()](https://www.cainiaojc.com/cpp/cpp-list-max_size-function.html) | 它找到列表的最大大小。                     |
| [front()](https://www.cainiaojc.com/cpp/cpp-list-front-function.html) | 它返回列表的第一个元素。                   |
| [back()](https://www.cainiaojc.com/cpp/cpp-list-back-function.html) | 它返回列表的最后一个元素。                 |
| [swap()](https://www.cainiaojc.com/cpp/cpp-list-swap-function.html) | 当两个列表的类型相同时，它将交换两个列表。 |
| [reverse()](https://www.cainiaojc.com/cpp/cpp-list-reverse-function.html) | 它反转了列表的元素。                       |
| [sort()](https://www.cainiaojc.com/cpp/cpp-list-sort-function.html) | 它以递增的顺序对列表中的元素进行排序。     |
| [merge()](https://www.cainiaojc.com/cpp/cpp-list-merge-function.html) | 它合并两个排序的列表。                     |
| [splice()](https://www.cainiaojc.com/cpp/cpp-list-splice-function.html) | 它将新列表插入到调用列表中。               |
| [unique()](https://www.cainiaojc.com/cpp/cpp-list-unique-function.html) | 它从列表中删除所有重复的元素。             |
| [resize()](https://www.cainiaojc.com/cpp/cpp-list-resize-function.html) | 它更改列表容器的大小。                     |
| [assign()](https://www.cainiaojc.com/cpp/cpp-list-assign-function.html) | 它将一个新元素分配给列表容器。             |
| [emplace()](https://www.cainiaojc.com/cpp/cpp-list-emplace-function.html) | 它将在指定位置插入一个新元素。             |
| [emplace_back()](https://www.cainiaojc.com/cpp/cpp-list-emplace_back-function.html) | 它将在容器的末尾插入一个新元素。           |
| [emplace_front()](https://www.cainiaojc.com/cpp/cpp-list-emplace_front-function.html) | 它将在列表的开头插入一个新元素。           |

### 五.Set（集合）

#### 1.set介绍

**集合**是**C ++ STL（标准模板库）的一部分**。集合是存储排序键的关联容器，其中每个键都是唯一的，可以插入或删除但不能更改。

语法：

```c++
template < class T,                             // set::key_type/value_type
           class Compare = less<T>,        // set::key_compare/value_compare
           class Alloc = allocator<T>         // set::allocator_type
           > class set;
```

参数：

**T**：存储在容器集中的元素类型。

**Compare**：一个比较类，它接受两个具有相同bool类型的参数并返回一个值。此参数是可选的，二进制谓词less <T>是默认值。

**Alloc**：分配器对象的类型，用于定义存储分配模型。

#### 2.成员函数

以下是set的所有成员函数的列表：

#### 构造函数/析构函数

| 函数                                                         | 描述                           |
| :----------------------------------------------------------- | :----------------------------- |
| [(constructor)](https://www.cainiaojc.com/cpp/cpp-set-constructor.html) | 构造集                         |
| [(destructor)](https://www.cainiaojc.com/cpp/cpp-set-destructor.html) | set析构函数                    |
| [operator=](https://www.cainiaojc.com/cpp/cpp-set-operator%3d()-function.html) | 将集合的元素复制到另一个集合。 |

#### 迭代器

| 函数                                                         | 描述                                    |
| :----------------------------------------------------------- | :-------------------------------------- |
| [begin](https://www.cainiaojc.com/cpp/cpp-set-begin-function.html) | 返回一个指向集合中第一个元素的迭代器。  |
| [cbegin](https://www.cainiaojc.com/cpp/cpp-set-cbegin-function.html) | 返回指向集合中第一个元素的const迭代器。 |
| [end](https://www.cainiaojc.com/cpp/cpp-set-end-function.html) | 返回指向末尾的迭代器。                  |
| [cend](https://www.cainiaojc.com/cpp/cpp-set-cend-function.html) | 返回指向末尾的常量迭代器。              |
| [rbegin](https://www.cainiaojc.com/cpp/cpp-set-rbegin-function.html) | 返回指向末尾的反向迭代器。              |
| [rend](https://www.cainiaojc.com/cpp/cpp-set-rend-function.html) | 返回指向起点的反向迭代器。              |
| [crbegin](https://www.cainiaojc.com/cpp/cpp-set-crbegin-function.html) | 返回指向末尾的常量反向迭代器。          |
| [crend](https://www.cainiaojc.com/cpp/cpp-set-crend-function.html) | 返回指向起点的常量反向迭代器。          |

#### 容量

| 函数                                                         | 描述                      |
| :----------------------------------------------------------- | :------------------------ |
| [empty](https://www.cainiaojc.com/cpp/cpp-set-empty-function.html) | 如果set为空，则返回true。 |
| [size](https://www.cainiaojc.com/cpp/cpp-set-size-function.html) | 返回集合中元素的数量。    |
| [max_size](https://www.cainiaojc.com/cpp/cpp-set-max_size-function.html) | 返回集合的最大大小。      |

#### 修饰符

| 函数                                                         | 描述                                   |
| :----------------------------------------------------------- | :------------------------------------- |
| [insert](https://www.cainiaojc.com/cpp/cpp-set-insert-function.html) | 在集合中插入元素。                     |
| [erase](https://www.cainiaojc.com/cpp/cpp-set-erase-function.html) | 从集合中擦除元素。                     |
| [swap](https://www.cainiaojc.com/cpp/cpp-set-swap-function.html) | 交换集合的内容。                       |
| [clear](https://www.cainiaojc.com/cpp/cpp-set-clear-function.html) | 删除集合中的所有元素。                 |
| [emplace](https://www.cainiaojc.com/cpp/cpp-set-emplace-function.html) | 构造新元素并将其插入到集合中。         |
| [emplace_hint](https://www.cainiaojc.com/cpp/cpp-set-emplace_hint-function.html) | 通过提示构造新元素并将其插入到集合中。 |

#### 观测比较

| 函数                                                         | 描述                               |
| :----------------------------------------------------------- | :--------------------------------- |
| [key_comp](https://www.cainiaojc.com/cpp/cpp-set-key_comp-function.html) | 返回一个用于元素间值比较的函数。   |
| [value_comp](https://www.cainiaojc.com/cpp/cpp-set-value_comp-function.html) | 返回一个用于比较元素间的值的函数。 |

#### 操作查找

| 函数                                                         | 描述                                             |
| :----------------------------------------------------------- | :----------------------------------------------- |
| [find](https://www.cainiaojc.com/cpp/cpp-set-find-function.html) | 搜索具有给定键的元素。                           |
| [count](https://www.cainiaojc.com/cpp/cpp-set-count-function.html) | 获取与给定键匹配的元素数。                       |
| [lower_bound](https://www.cainiaojc.com/cpp/cpp-set-lower_bound-function.html) | 返回指向大于（或等于）某值的第一个元素的迭代器。 |
| [upper_bound](https://www.cainiaojc.com/cpp/cpp-set-upper_bound-function.html) | 返回大于某个值元素的迭代器。                     |
| [equal_range](https://www.cainiaojc.com/cpp/cpp-set-equal_range-function.html) | 返回集合中与给定值相等的上下限的两个迭代器。     |

#### 分配器

| 函数                                                         | 描述                           |
| :----------------------------------------------------------- | :----------------------------- |
| [get_allocator](https://www.cainiaojc.com/cpp/cpp-set-get_allocator-function.html) | 返回用于构造集合的分配器对象。 |

#### 非成员重载函数

| 函数                                                         | 描述                             |
| :----------------------------------------------------------- | :------------------------------- |
| [operator==](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator%3d%3d.html) | 检查两组是否相等。               |
| [operator!=](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator!%3d.html) | 检查两组是否相等。               |
| [operator<](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator-less-than.html) | 检查第一组是否小于其他组。       |
| [operator<=](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator-less-than%3d.html) | 检查第一组是否小于或等于其他。   |
| [operator>](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator-greater-than.html) | 检查第一个集合是否大于其他集合。 |
| [operator>=](https://www.cainiaojc.com/cpp/cpp-set-non-member-operator-greater-than%3d.html) | 检查第一个集合是否大于其他集合。 |
| [swap()](https://www.cainiaojc.com/cpp/cpp-set-non-member-swap-function.html) | 交换两组元素。                   |

### 六. Stack（栈）

在计算机科学领域，我们致力于各种程序。他们每个人都有自己的域和实用程序。根据程序创建的目的和环境，我们有大量数据结构可供选择。其中之一是“堆栈”。在讨论这种数据类型之前，让我们看一下它的语法。

语法

```c++
template<class T, class Container = deque<T> > class stack;
```

这种数据结构使用LIFO技术，其中LIFO表示后进先出。首先插入的元素将在末尾提取，以此类推。有一个名为“top”的元素，它是位于最上面位置的元素。所有插入和删除操作都是在堆栈的顶部元素本身进行的。

应用区域中的堆栈暗示为容器适配器。

容器应支持以下操作列表：

- empty
- size
- back
- push_back
- pop_back

模板参数

**T**：参数指定容器适配器将保留的元素的类型。

**Container**：参数指定容器的内部对象，用于容纳堆栈的元素。

#### 成员类型

下面给出了堆栈成员类型的列表，并对其进行了简短描述。

| 会员类型       | 描述                   |
| :------------- | :--------------------- |
| value_type     | 指定了元素类型。       |
| container_type | 指定了基础容器类型。   |
| size_type      | 它指定元素的大小范围。 |

#### 函数

借助函数，可以在编程领域中使用对象或变量。堆栈提供了大量可以在程序中使用或嵌入的函数。相同的列表如下：

| 函数                                                         | 描述                                                         |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| (constructor)                                                | 该函数用于构造堆栈容器。                                     |
| [empty](https://www.cainiaojc.com/cpp/cpp-stack-empty-function.html) | 该函数用于测试堆栈是否为空。如果堆栈为空，则该函数返回true，否则返回false。 |
| [size](https://www.cainiaojc.com/cpp/cpp-stack-size-function.html) | 该函数返回堆栈容器的大小，该大小是堆栈中存储的元素数量的度量。 |
| [top](https://www.cainiaojc.com/cpp/cpp-stack-top-function.html) | 该函数用于访问堆栈的顶部元素。该元素起着非常重要的作用，因为所有插入和删除操作都是在顶部元素上执行的。 |
| [push](https://www.cainiaojc.com/cpp/cpp-stack-push-function.html) | 该函数用于在堆栈顶部插入新元素。                             |
| [pop](https://www.cainiaojc.com/cpp/cpp-stack-pop-function.html) | 该函数用于删除元素，堆栈中的元素从顶部删除。                 |
| [emplace](https://www.cainiaojc.com/cpp/cpp-stack-emplace-function.html) | 该函数用于在当前顶部元素上方的堆栈中插入新元素。             |
| swap                                                         | 该函数用于交换引用的两个容器的内容。                         |
| relational operators                                         | 非成员函数指定堆栈所需的关系运算符。                         |
| uses allocator<stack>                                        | 顾名思义，非成员函数将分配器用于堆栈。                       |

示例：一个简单的程序，说明基本堆栈函数的用法。

```c++
#include <iostream>
#include <stack>
using namespace std;
void newstack(stack <int> ss)
{
	stack <int> sg = ss;
	while (!sg.empty())
	{
		cout << '\t' << sg.top();
		sg.pop();
	}
	cout << '\n';
}
int main ()
{
	stack <int> newst;
	newst.push(55);
	newst.push(44);
	newst.push(33);
	newst.push(22);
	newst.push(11);

	cout << "最新的堆栈是 : ";
	newstack(newst);
	cout << "\n newst.size() : " << newst.size();
	cout << "\n newst.top() : " << newst.top();
	cout << "\n newst.pop() : ";
	newst.pop();
	newstack(newst); 
	return 0;
}
```

**输出：**

```c++
最新的堆栈是 : 	11	22	33	44	55

 newst.size() : 5
 newst.top() : 11
 newst.pop() : 	22	33	44	55
```

### 七.Queue（队列）

在计算机科学领域，我们致力于各种程序。他们每个人都有自己的域和实用程序。根据程序创建的目的和环境，我们有大量数据结构可供选择。其中之一就是“队列”。在讨论这种数据类型之前，让我们看一下它的语法。

语法

```c++
template<class T, class Container = deque<T> > class queue;
```

此数据结构适用于FIFO技术，其中FIFO表示先进先出。首先插入的元素将首先被提取，依此类推。有一个称为“前”的元素，它是位于最前位置或位于第一个位置的元素，也有一个名为“后”的元素，它是位于最后位置的元素。在普通队列中，元素的插入在尾部，而删除则从前面开始。

应用程序区域中的队列隐含为容器适配器。

容器应支持以下操作列表：

- empty
- size
- push_back
- pop_front
- front
- back

模板参数

**T**：参数指定容器适配器将保留的元素的类型。

**Container**：参数指定容器的内部对象，其中保留队列的元素。

#### 成员类型

下面给出了队列成员类型的列表，并对其进行了简短描述。

| 成员类型        | 描述                     |
| :-------------- | :----------------------- |
| value_type      | 指定了元素类型。         |
| container_type  | 指定了底层容器类型。     |
| size_type       | 它指定元素的大小范围。   |
| reference       | 它是容器的引用类型。     |
| const_reference | 它是常量容器的引用类型。 |

#### 函数

借助函数，可以在编程领域中使用对象或变量。队列提供了大量可以在程序中使用或嵌入的函数。相同的列表如下：

| 函数                                                         | 描述                                                         |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| (constructor)                                                | 该函数用于构造队列容器。                                     |
| [empty](https://www.cainiaojc.com/cpp/cpp-queue-empty-function.html) | 该函数用于测试队列是否为空。如果队列为空，则该函数返回true，否则返回false。 |
| [size](https://www.cainiaojc.com/cpp/cpp-queue-size-function.html) | 该函数返回队列中元素的个数。                                 |
| [front](https://www.cainiaojc.com/cpp/cpp-queue-front-function.html) | 该函数返回第一个元素。元素起着非常重要的作用，因为所有的删除操作都是在front元素上执行的。 |
| [back](https://www.cainiaojc.com/cpp/cpp-queue-back-function.html) | 该函数返回最后一个元素。该元素起着非常重要的作用，因为所有插入操作都在后面元素上执行。 |
| [push](https://www.cainiaojc.com/cpp/cpp-queue-push-function.html) | 该函数用于在末尾插入一个新元素。                             |
| [pop](https://www.cainiaojc.com/cpp/cpp-queue-pop-function.html) | 该函数用于删除第一个元素。                                   |
| [emplace](https://www.cainiaojc.com/cpp/cpp-queue-emplace-function.html) | 该函数用于在当前后元素上方的队列中插入新元素。               |
| swap                                                         | 该函数用于交换参考中两个容器的内容。                         |
| relational operators                                         | 非成员函数指定队列所需的关系运算符。                         |
| uses allocator<queue>                                        | 顾名思义，非成员函数将分配器用于队列。                       |

示例：一个简单的程序，显示基本队列函数的使用。

```c++
#include <iostream>
#include <queue>
using namespace std;
void showsg(queue <int> sg)
{
	queue <int> ss = sg;
	while (!ss.empty())
	{
		cout << '\t' << ss.front();
		ss.pop();
	}
	cout << '\n';
}

int main()
{
	queue <int> fquiz;
	fquiz.push(10);
	fquiz.push(20);
	fquiz.push(30);

	cout << "队列fquiz是 : ";
	showsg(fquiz);

	cout << "\nfquiz.size() : " << fquiz.size();
	cout << "\nfquiz.front() : " << fquiz.front();
	cout << "\nfquiz.back() : " << fquiz.back();

	cout << "\nfquiz.pop() : ";
	fquiz.pop();
	showsg(fquiz);

	return 0;
}
```

**输出：**

```c++
队列fquiz是 : 	10	20	30

fquiz.size() : 3
fquiz.front() : 10
fquiz.back() : 30
fquiz.pop() : 	20	30
```

### 八.优先队列(priority_queue)

C ++中的优先队列是STL中的派生容器，它仅考虑最高优先级元素。队列遵循FIFO策略，而优先队列根据优先级弹出元素，即，优先级最高的元素首先弹出。

它在某些方面类似于普通队列，但在以下方面有所不同：

- 在优先队列中，队列中的每个元素都与某个优先级相关联，但是优先级在队列数据结构中不存在。
- 优先队列中具有最高优先级的元素将被首先删除，而队列遵循**FIFO（先进先出）**策略，这意味着**先**插入的元素将被首先删除。
- 如果存在多个具有相同优先级的元素，则将考虑该元素在队列中的顺序。

注意：优先队列是普通队列的扩展版本，但优先级最高的元素将首先从优先队列中删除。

优先队列的语法

```c++
priority_queue<int> variable_name;
```

**让我们通过一个简单的示例了解优先队列。**

![C ++中的优先队列](https://www.cainiaojc.com/run/images/priority-queue-in-cpp.png)

在上图中，我们通过使用push()函数插入了元素，并且插入操作与普通队列相同。但是，当我们使用pop()函数从队列中删除元素时，优先级最高的元素将首先被删除。

**优先队列的成员函数**

| 函数          | 描述                                                     |
| :------------ | :------------------------------------------------------- |
| **push()**    | 它将新元素插入优先队列。                                 |
| **pop()**     | 它将优先级最高的元素从队列中删除。                       |
| **top()**     | 此函数用于寻址优先队列的最顶层元素。                     |
| **size()**    | 返回优先队列的大小。                                     |
| **empty()**   | 它验证队列是否为空。基于验证，它返回队列的状态。         |
| **swap()**    | 它将优先队列的元素与具有相同类型和大小的另一个队列交换。 |
| **emplace()** | 它在优先队列的顶部插入一个新元素。                       |

**让我们创建一个简单的优先队列程序。**

示例

```c++
#include <iostream>
#include<queue>
using namespace std;
int main()
{
 priority_queue<int> p;  // 变量声明.
 p.push(10); // 插入 10 到队列, top=10
 p.push(30); // 插入 30 到队列, top=30
 p.push(20); // 插入 20 到队列, top=20
 cout<<"可用元素的数量 到 'p' :"<<p.size()<<endl;
 while(!p.empty())
 {
     std::cout << p.top() << std::endl; 
     p.pop();
 }
 return 0;
}
```

在上面的代码中，我们创建了一个优先队列，在其中插入三个元素，即10、30、20。在插入这些元素之后，我们使用while循环显示优先队列的所有元素。

**输出结果**

```c++
可用元素的数量 到 'p' :3
30
20
10
```

**让我们看看优先队列的另一个示例。**

示例

```c++
#include <iostream>
#include<queue>
using namespace std;
int main()
{
   priority_queue<int> p;  //优先队列声明
   priority_queue<int> q;  //优先队列声明
   p.push(1); // 插入 '1' 到 p.
   p.push(2); // 插入 '2' 到 p.
   p.push(3); // 插入 '3' 到 p.
   p.push(4); // 插入 '4' 到 p.
   q.push(5); // 插入 '5' 到 q.
   q.push(6); // 插入 '6' 到 q.
   q.push(7); // 插入 '7' 到 q.
   q.push(8); // 插入 '8' 到 q.
   p.swap(q);
   std::cout << "p队列元素是 : " << std::endl;
   while(!p.empty())
   {
      std::cout << p.top() << std::endl;
       p.pop();
   }
   std::cout << "q优先队列元素是 :" << std::endl;
    while(!q.empty())
   {
      std::cout << q.top() << std::endl;
       q.pop();
   }
    return 0;
}
```

在上面的代码中，我们声明了两个优先队列，即p和q。我们在“ p”优先队列中插入了四个元素，在“ q”优先队列中插入了四个元素。插入元素之后，我们使用swap()函数将'p'队列的元素与'q'队列交换。

**输出结果**

```c++
p优先队列元素是 :                                                                                                             
8                                                                                                                               
7                                                                                                                               
6                                                                                                                               
5                                                                                                                               
q优先队列元素是 :                                                                                                             
4                                                                                                                               
3                                                                                                                               
2                                                                                                                               
1
```

### 九.map 

#### 使用方法及示例

map是 C ++ STL（标准模板库）的一部分。map是存储排序的键值对的关联容器，其中每个键都是唯一的，可以插入或删除，但不能更改。但是与键关联的值可以更改。

**例如：**一个员工map容器，其中员工ID是键，姓名是值，则可以表示为：

| 键   | 值     |
| :--- | :----- |
| 101  | Nikita |
| 102  | Robin  |
| 103  | Deep   |
| 104  | John   |

语法

示例

```c++
template < class Key,                     //map::key_type
           class T,                 //map::mapped_type
           class Compare = less,         //map::key_compare
           class Alloc = allocator<pair>    //map::allocator_type
           > class map;
```

参数

**key：**要存储在map中的键的数据类型。

**type：**要存储在map中的值的数据类型。

**compare：**一个比较类，它接受两个bool类型相同的参数，并返回一个值。此参数是可选的，二进制谓词less <“ key”>是默认值。

**alloc：**分配器对象的类型。此参数是可选的，默认值为分配器。

#### 创建 map

使用以下语句可以轻松创建map：

```c++
typedef pair<const Key, T> value_type;
```

上面的语句将用于创建一个键类型为**Key类型,**且**value值\**类型\**为 value_type**的map**。**重要的一点是，map的键和相应的值始终成对插入，您不能在map中仅插入键或仅插入值。

实例1

```c++
#include <string.h>  
#include <iostream>  
#include <map>  
#include <utility>  
using namespace std;  
int main()
{
   mapEmployees;
   //(1) 使用数组索引符号进行赋值
   Employees[101] = "Nikocharm";
   Employees[105] = "John";
   Employees[103] = "Dolly";
   Employees[104] = "Deep";
   Employees[102] = "Aman";
   cout << "Employees[104]=" << Employees[104] << endl << endl;
   cout << "Map 大小: " << Employees.size() << endl;
   cout << endl << "自然顺序:" << endl;
   for( map::iterator ii=Employees.begin(); ii!=Employees.end(); ++ii)
   {
       cout << (*ii).first << ": " << (*ii).second << endl;
   }
   cout << endl << "相反顺序:" << endl;
   for( map::reverse_iterator ii=Employees.rbegin(); ii!=Employees.rend(); ++ii)
   {
       cout << (*ii).first << ": " << (*ii).second << endl;
   }
}
```

**输出：**

```c++
Employees[104]=Deep

Map 大小: 5

自然顺序:
101: Nikocharm
102: Aman
103: Dolly
104: Deep
105: John

相反顺序:
105: John
104: Deep
103: Dolly
102: Aman
101: Nikocharm
```

#### 成员函数

以下是map的所有成员函数的列表：

##### 构造函数/析构函数

| 函数                                                         | 描述                           |
| :----------------------------------------------------------- | :----------------------------- |
| constructors                                                 | 构造map                        |
| destructors                                                  | map析构函数                    |
| [operator=](https://www.cainiaojc.com/cpp/cpp-map-operator-equal-function.html) | 将map元素复制到另一个map容器。 |

##### 迭代器

| 函数                                                         | 描述                                   |
| :----------------------------------------------------------- | :------------------------------------- |
| [begin](https://www.cainiaojc.com/cpp/cpp-map-begin-function.html) | 返回指向map中第一个元素的迭代器。      |
| [cbegin](https://www.cainiaojc.com/cpp/cpp-map-cbegin-function.html) | 返回指向map中第一个元素的const迭代器。 |
| [end](https://www.cainiaojc.com/cpp/cpp-map-end-function.html) | 返回指向末尾的迭代器。                 |
| [cend](https://www.cainiaojc.com/cpp/cpp-map-cend-function.html) | 返回指向末尾的常量迭代器。             |
| [rbegin](https://www.cainiaojc.com/cpp/cpp-map-rbegin-function.html) | 返回指向末尾的反向迭代器。             |
| [rend](https://www.cainiaojc.com/cpp/cpp-map-rend-function.html) | 返回指向起点的反向迭代器。             |
| [crbegin](https://www.cainiaojc.com/cpp/cpp-map-crbegin-function.html) | 返回指向末尾的常量反向迭代器。         |
| [crend](https://www.cainiaojc.com/cpp/cpp-map-crend-function.html) | 返回指向起点的常量反向迭代器。         |

##### 容量

| 函数                                                         | 描述                      |
| :----------------------------------------------------------- | :------------------------ |
| [empty](https://www.cainiaojc.com/cpp/cpp-map-empty-function.html) | 如果map为空，则返回true。 |
| [size](https://www.cainiaojc.com/cpp/cpp-map-size-function.html) | 返回map中的元素数。       |
| [max_size](https://www.cainiaojc.com/cpp/cpp-map-max_size-function.html) | 返回map的最大容量。       |

##### 元素访问

| 函数                                                         | 描述                 |
| :----------------------------------------------------------- | :------------------- |
| [operator[\]](https://www.cainiaojc.com/cpp/cpp-map-operator[]-function.html) | 用给定的键检索元素。 |
| [at](https://www.cainiaojc.com/cpp/cpp-map-at-function.html) | 用给定的键检索元素。 |

##### 修饰符

| 函数                                                         | 描述                              |
| :----------------------------------------------------------- | :-------------------------------- |
| [insert](https://www.cainiaojc.com/cpp/cpp-map-insert-function.html) | 在map中插入元素。                 |
| [erase](https://www.cainiaojc.com/cpp/cpp-map-erase-function.html) | 从map上擦除元素。                 |
| [swap](https://www.cainiaojc.com/cpp/cpp-map-swap-function.html) | 交换map内容。                     |
| [clear](https://www.cainiaojc.com/cpp/cpp-map-clear-function.html) | 删除map的所有元素。               |
| [emplace](https://www.cainiaojc.com/cpp/cpp-map-emplace-function.html) | 构造新元素并将其插入map。         |
| [emplace_hint](https://www.cainiaojc.com/cpp/cpp-map-emplace_hint-function.html) | 通过提示构造新元素并将其插入map。 |

##### 观测器

| 函数       | 描述                   |
| :--------- | :--------------------- |
| key_comp   | 返回键比较对象的副本。 |
| value_comp | 返回值比较对象的副本。 |

##### 操作方式

| 函数                                                         | 描述                         |
| :----------------------------------------------------------- | :--------------------------- |
| [find](https://www.cainiaojc.com/cpp/cpp-map-find-function.html) | 搜索具有给定键的元素。       |
| count                                                        | 获取与给定键匹配的元素数。   |
| lower_bound                                                  | 返回迭代器的下限。           |
| upper_bound                                                  | 返回一个迭代器到上限。       |
| equal_range                                                  | 返回与给定键匹配的元素范围。 |

##### 分配器

| 函数          | 描述                          |
| :------------ | :---------------------------- |
| get_allocator | 返回用于构造map的分配器对象。 |

##### 非成员重载函数

| 函数                                                         | 描述                                 |
| :----------------------------------------------------------- | :----------------------------------- |
| operator==                                                   | 检查两个map是否相等。                |
| operator!=                                                   | 检查两个map是否相等。                |
| operator<                                                    | 检查第一个map是否小于其他map。       |
| operator<=                                                   | 检查第一个map是否小于或等于其他map。 |
| operator>                                                    | 检查第一个map是否大于其他map。       |
| operator>=                                                   | 检查第一个map是否大于其他map。       |
| [swap()](https://www.cainiaojc.com/cpp/cpp-map-swap-function.html) | 交换两个map的元素。                  |

## (十一)C++ 	**cmath**数学函数

标准库 数学函数大全

```c++
#include<cmath>
```

C++头文件声明了一组函数来执行数学运算，例如：sqrt()计算平方根，log()查找数字的自然对数，等等。

| 方法                                                         | 描述                                    |
| :----------------------------------------------------------- | :-------------------------------------- |
| [abs()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-abs.html) | 返回参数的绝对值                        |
| [acos()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-acos.html) | 返回反余弦数字                          |
| [acosh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-acosh.html) | 返回数字的双曲余弦值                    |
| [asin()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-asin.html) | 返回反正弦值                            |
| [asinh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-asinh.html) | 返回数字的双曲正弦值                    |
| [atan()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-atan.html) | 返回反正切数字                          |
| [atan2()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-atan2.html) | 返回坐标的反正切                        |
| [atanh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-atanh.html) | 返回数字的弧双曲正切                    |
| [cbrt()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-cbrt.html) | 计算数字的立方根                        |
| [ceil()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-ceil.html) | 返回数字的上限值                        |
| [copysign(x,y)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-copysign.html) | 它以y的符号返回x的大小。                |
| [cos()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-cos.html) | 返回参数的余弦                          |
| [cosh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-cosh.html) | 返回某个角度的双曲余弦值                |
| [exp()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-exp.html) | 它计算升为幂x的指数e。                  |
| [exp2()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-exp2.html) | 它计算x的以2为底的指数。                |
| [expm1()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-expm1.html) | 它计算出幂乘以x减一的指数。             |
| [fabs()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fabs.html) | 返回参数的绝对值                        |
| [fdim(x,y)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fdim.html) | 返回x和y之间的正差。                    |
| [floor()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-floor.html) | 返回十进制数字的下限值                  |
| [fma(x,y,z)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fma.html) | 它计算表达式x * y + z。                 |
| [fmax()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fmax.html) | 返回传递的两个参数中最大的              |
| [fmin()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fmin.html) | 返回两个给定参数中的最小值              |
| [fmod()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-fmod.html) | 计算除法浮点数的余数                    |
| [frexp()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-frexp.html) | 返回一个浮点数的尾数和指数。            |
| [hypot()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-hypot.html) | 返回参数平方和的平方根                  |
| [ilogb()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-ilogb.html) | 返回\| x \|的对数的整数部分             |
| [ldexp()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-ldexp.html) | 将x和2的乘积返回到幂e                   |
| [llrint()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-llrint.html) | 使用当前舍入模式舍入参数                |
| [llround()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-llround.html) | 将参数四舍五入到最接近的long long int值 |
| [log()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-log.html) | 返回数字的自然对数                      |
| [log10()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-log10.html) | 返回数字的以10为底的对数                |
| [log1p()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-log1p.html) | 返回x + 1的自然对数。                   |
| [log2(x)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-log2.html) | 它计算x的以2为底的对数。                |
| [logb(x)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-logb.html) | 返回\| x \|的对数                       |
| [lrint()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-lrint.html) | 使用当前舍入模式舍入参数                |
| [lround()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-lround.html) | 返回最接近参数的long int值              |
| [modf()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-modf.html) | 将数字分解为整数和小数部分              |
| [nan()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-nan.html) | 返回NaN值                               |
| [nearbyint](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-nearbyint.html)() | 将参数舍入为使用当前舍入模式            |
| [nextafter()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-nextafter.html) | 它表示x在y方向上的下一个可表示值。      |
| [nexttoward()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-nexttoward.html) | 它表示x在y方向上的下一个可表示值。      |
| [pow()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-pow.html) | 计算幂                                  |
| [restder(x,y)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-remainder.html) | 返回x / y的余数                         |
| [remquo(x,y)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-remquo.html) | 计算机余数并存储x / y的商               |
| [rint()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-rint.html) | 使用当前舍入模式舍入参数                |
| [round()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-round.html) | 返回最接近参数的整数值                  |
| [scalbln(x,n)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-scalbln.html) | 计算x和FLT_RADX乘以n的乘积。            |
| [scalbn(x,n)](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-scalbn.html) | 计算x和FLT_RADX乘以n的乘积。            |
| [sin()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-sin.html) | 返回参数的正弦                          |
| [sinh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-sinh.html) | 返回某个角度的双曲正弦                  |
| [sqrt()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-sqrt.html) | 计算数字的平方根                        |
| [tan()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-tan.html) | 返回参数的切线                          |
| [tanh()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-tanh.html) | 返回角度的双曲正切                      |
| [trunc()](https://www.cainiaojc.com/cpp/cpp-library-function-cmath-trunc.html) | 截断数字的符号部分                      |

## (十二)C++运算符

### 一.按位运算符

在本教程中，我们将借助示例学习C ++中的按位运算符。

在C ++中，按位运算符对单个位级别的整数数据执行运算。这些操作包括测试，设置或移位实际位。例如，

示例

```c++
a & b;
a | b;
```

这是C ++中包含的6个按位运算符的列表。

| 运算符 | 名称     | 描述                                                         | 实例                                                         |
| :----- | :------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| &      | 按位与   | 如果同时存在于两个操作数中，二进制 AND 运算符复制一位到结果中。 | (A & B) 将得到 12，即为 0000 1100                            |
| \|     | 按位或   | 如果存在于任一操作数中，二进制 OR 运算符复制一位到结果中。   | (A \| B) 将得到 61，即为 0011 1101                           |
| ^      | 按位异或 | 如果存在于其中一个操作数中但不同时存在于两个操作数中，二进制异或运算符复制一位到结果中。 | (A ^ B) 将得到 49，即为 0011 0001                            |
| ~      | 按位补码 | 二进制补码运算符是一元运算符，具有"翻转"位效果，即0变成1，1变成0。 | (~A ) 将得到 -61，即为 1100 0011，一个有符号二进制数的补码形式。 |
| <<     | 左移     | 二进制左移运算符。左操作数的值向左移动右操作数指定的位数。   | A << 2 将得到 240，即为 1111 0000                            |
| >>     | 右移     | 二进制右移运算符。左操作数的值向右移动右操作数指定的位数。   | A >> 2 将得到 15，即为 0000 1111                             |

这些运算符是必需的，因为计算机CPU中的算术逻辑单元(ALU)在位级执行算术运算。

**注意：**按位运算符只能与 char 和 int数据类型一起使用。

#### 1. C ++按位与（&）运算符

当且仅当两个操作数均为1时，按位AND＆运算符才返回1。否则，它将返回0。

下表演示了按位AND运算符的工作方式。 假设a和b是两个只能取二进制值即1和0的操作数。

| a    | b    | a & b |
| :--- | :--- | :---- |
| 0    | 0    | 0     |
| 0    | 1    | 0     |
| 1    | 0    | 0     |
| 1    | 1    | 1     |

**注意：上**表被按位AND运算符称为“真值表”。

让我们看一下两个整数12和25的按位与运算：

```c++
12 = 00001100 (二进制)

25 = 00011001 (二进制)

//12和25的按位与运算

     00001100
&  00011001
     _________
     00001000  = 8 (十进制)
```

示例1：按位与（&）

```c++
#include <iostream>
using namespace std;

int main() {
    //声明变量
    int a = 12, b = 25;

    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
    cout << "a & b = " << (a & b) << endl;

    return 0;
}
```

**输出结果**

```c++
a = 12
b = 25
a & b = 8
```

在上面的示例中，我们声明了两个变量a和b。在这里，请注意这行，

示例

```c++
cout << "a & b = " << (a & b) << endl;
```

在这里，我们在变量a和b之间执行按位与(&)操作。

#### 2. C ++按位或（|）运算符

如果至少有一个操作数为1，则按位或（|）运算符返回1。否则返回0。

下面的真值表演示了按位OR运算符的工作方式。假设**a**和**b**为两个只能取二进制值（即**1或0）的**操作数。

| a    | b    | a \| b |
| :--- | :--- | :----- |
| 0    | 0    | 0      |
| 0    | 1    | 1      |
| 1    | 0    | 1      |
| 1    | 1    | 1      |

让我们看一下两个整数**12**和**25**的按位或运算：

```c++
12 = 00001100 (二进制)
25 = 00011001 (二进制)

//12和25的按位或运算
    00001100
|  00011001
    _________
    00011101  = 29 (十进制)
```

示例2：按位或（|）运算符

```c++
#include <iostream>

int main() {
    int a = 12, b = 25;

    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
    cout << "a | b = " << (a | b) << endl;

    return 0;
}
```

**输出结果**

```c++
a = 12
b = 25
a | b = 29
```

在**按位或**中a = 12和b = 25得出29。

#### 3. C ++按位异或（^）运算符

当且仅当其中一个操作数为1时，按位XOR ^运算符才返回1。但是，如果两个操作数均为0，或者两个都为1，则结果为0。

下面的真值表演示了按位OR运算符的工作方式。假设**a**和**b**为两个只能取二进制值（即**1或0）的**操作数。

| a    | b    | a ^ b |
| :--- | :--- | :---- |
| 0    | 0    | 0     |
| 0    | 1    | 1     |
| 1    | 0    | 1     |
| 1    | 1    | 0     |

让我们看一下两个整数12和25的按位XOR运算：

```c++
12 = 00001100 (二进制)
25 = 00011001 (二进制)

//12和25的位异或运算
    00001100
^  00011001
    _________
    00010101  = 21 (十进制)
```

示例3：按位异或（^）运算符

```c++
#include <iostream>

int main() {
    int a = 12, b = 25;

    cout << "a = " << a << endl;
    cout << "b = " << b << endl;
    cout << "a ^ b = " << (a ^ b) << endl;

    return 0;
}
```

**输出结果**

```c++
a = 12
b = 25
a ^ b = 21
```

a = 12和b = 25的按位异或运算得到21。

#### 4. C ++按位补码运算符

按位补码运算符是一元运算符（仅在一个操作数上起作用）。 用~表示，将二进制数字1更改为0，将0更改为1。

![C ++中的按位补码运算](https://www.cainiaojc.com/run/images/cpp-bitwise-complement.png)按位补码

需要注意的是，任何整数N的位补码等于 -（N+1）。例如

例如整数**35**。按照规则，**35**的按位补码应为**-（35 +1）= -36**。现在，让我们看看是否得到正确的答案。

```c++
35 = 00100011 (二进制)

// 使用按位补码运算符
~ 00100011 
 __________
  11011100
```

在上面的示例中，我们得出**00100011**（**35**）的按位补码为**11011100**。在这里，如果将结果转换为十进制，则得到**220**。

但是，需要注意的是，我们不能直接将结果转换为十进制，从而获得所需的输出。这是因为二进制结果**11011100**也相当于**-36**。

为了理解这一点，我们首先需要计算**-36**的二进制输出。我们使用2的补数来计算负整数的二进制数。

**2的补码**

在二进制算术中，1的补码将0更改为1，将1更改为0。 而且，如果我们在1的补码结果上加1，我们就会得到原始数字的2的补码。

例如，

```c++
36 = 00100100 (二进制)

1的补码 = 11011011 

2的补码 :   
11011011
 +           1
_________
11011100
```

在这里，我们可以看到36的2的补码(即-36)是11011100。 该值相当于35的按位补码。

因此，我们可以说35的位补码是-36。

**示例4：按位补码**

```c++
#include <iostream>

int main() {
    int num1 = 35;
    int num2 = -150;
    cout << "~(" << num1 << ") = " << (~num1) << endl;
    cout << "~(" << num2 << ") = " << (~num2) << endl;

    return 0;
}
```

**输出结果**

```c++
~(35) = -36
~(-150) = 149
```

在上面的示例中，我们声明了两个整数变量num1和num2，并分别用值35和-150初始化它们。
然后我们分别用代码(~num1)和(~num2)计算它们的位补码，并将它们显示在屏幕上。

```c++
35的按位补码 = - (35 + 1) = -36
即 ~35 = -36

-150的按位补码 = - (-150 + 1) = - (-149) = 149
即 ~(-150) = 149
```

这正是我们在输出中得到的。

### 二.移位运算符

C ++编程中有两个移位运算符：

- 右移运算符 >>
- 左移运算符 <<

#### 1、C ++右移运算符（>>）

右移运算符将所有位向右移一定数量的指定位。用>>表示。

当我们向右移动任何数字时，**最低有效位**将被丢弃，而**最高有效位**将被零替换。

![img](https://www.cainiaojc.com/run/images/Right-shift.png)右移一位

从上图可以看到，我们有一个4位数字。当我们对其执行一位右移操作时，每个单独的位向右移1位。

结果，最右边的位被丢弃(Discarded)，而最左边的位保持为空。此空位由**0**代替（Replacement Bit）。

#### 2、C ++左移运算符（<<）

左移位运算符将所有位向左移位一定数量的指定位。用<<表示。

![img](https://www.cainiaojc.com/run/images/left-shift.png)左移一位

从上图可以看到，我们有一个4位数字。当我们对其执行1位左移操作时，每个单独的位向左移1位。

结果，最左边的位被丢弃(Discarded)，而最右边的位保持为空。此空位由**0**代替（Replacement Bit）。

**示例5：移位运算符**

```c++
#include <iostream>

int main() {

    //声明两个整数变量
    int num = 212, i;

    //右移操作
    cout << "右移:" << endl;

    //使用for循环将num从0位右移到3位
    for (i = 0; i < 4; i++) {
        cout << "212 >> " << i << " = " << (212 >> i) << endl;
    }

    //左移操作
    cout << "\n左移:" << endl;

    //使用for循环将num从0位左移到3位
    for (i = 0; i < 4; i++) {
        cout << "212 << " << i << " = " << (212 << i) << endl;
    }

    return 0;
}
```

**输出结果**

```c++
右移:
212 >> 0 = 212
212 >> 1 = 106
212 >> 2 = 53
212 >> 3 = 26

左移:
212 << 0 = 212
212 << 1 = 424
212 << 2 = 848
212 << 3 = 1696
```

从上面程序的输出，我们可以推断出，对于任何数字**N**，右移运算符的结果都是：

```c++
N >> 0 = N
N >> 1 = (N >> 0) / 2
N >> 2 = (N >> 1) / 2
N >> 3 = (N >> 2) / 2
```

等等。

同样，左移运算符的结果为：

```c++
N << 0 = N
N << 1 = (N << 0) * 2
N << 2 = (N << 1) * 2
N << 3 = (N << 2) * 2
```

等等。

因此，我们可以得出结论，

```c++
N >> m = [ N >> (m-1) ] / 2
N << m = [ N << (m-1) ] * 2
```

### 三.运算符优先级和关联性

在本教程中，我们将借助示例来了解C ++中运算符的优先级和关联性。

#### C ++运算符优先级

如果单个表达式中有多个运算符，则不会同时评估这些运算。 相反，具有**较高优先级**的运算符将首先对其操作进行评估。

让我们看一个实例：

```c++
int x = 5 - 17 * 6;
```

在此，乘法运算符 * 的优先级高于减法运算符 - 。因此，17 * 6首先进行评估。

结果，以上表达式等效于

```c++
int x = 5 - (17 * 6);
```

如果我们想先进行评估5 - 17，则必须将它们放在**括号内**：

```c++
int x = (5 - 17) * 6;
```

示例1：运算符优先级

```c++
#include <iostream>
using namespace std;

int main() {

  // 首先评估17 * 6
  int num1 = 5 - 17 * 6;

  //与num1等效的表达式
  int num2 = 5 - (17 * 6);

  //强制编译器首先评估5-17
  int num3 = (5 - 17) * 6;

  cout << "num1 = " << num1 << endl;
  cout << "num2 = " << num2 << endl;
  cout << "num3 = " << num3 << endl;

  return 0;
}
```

**输出结果**

```c++
num1 = -97
num2 = -97
num3 = -72
```

**注意：**由于C ++中有很多运算符具有多个优先级，因此强烈建议我们使用**括号**使代码更具可读性。

#### C ++运算符优先级表

下表显示了C ++运算符的优先级。优先级1表示优先级最高的运算符，而优先级17表示优先级最低的运算符。

| 优先级 | 运算符                                                       | 描述                                                         | 结合律   |
| :----- | :----------------------------------------------------------- | :----------------------------------------------------------- | :------- |
| 1      | ::                                                           | 作用域                                                       | 从左至右 |
| 2      | a++ a-- type( ) type{ } a( ) a[ ] . ->                       | 后缀/后缀增量 后缀/后缀减量 函数风格转型函数风格转型函数调用 下标 从对象访问成员 从对象ptr访问成员 | 从左至右 |
| 3      | ++a --a +a -a ! ~ (type) *a &a sizeof co_await new new[ ] delete delete[] | 前缀增量 前缀减量 正 负 逻辑非 按位非 C风格转型 间接（解引用） 取地址 取大小 await表达式 动态内存分配 动态内存释放 | 从右至左 |
| 4      | .* ->*                                                       | 成员对象选择器成员指针选择器                                 | 从左至右 |
| 5      | a * b a / b a % b                                            | 乘除取模                                                     | 从左至右 |
| 6      | a + b a - b                                                  | 加 减                                                        | 从左至右 |
| 7      | << >>                                                        | 按位左移 按位右移                                            | 从左至右 |
| 8      | <=>                                                          | 三向比较运算符                                               | 从左至右 |
| 9      | < <= > >=                                                    | 小于 小于或等于 大于 大于或等于                              | 从左至右 |
| 10     | == !=                                                        | 等于不相等                                                   | 从左至右 |
| 11     | &                                                            | 按位与                                                       | 从左至右 |
| 12     | ^                                                            | 按位异或                                                     | 从左至右 |
| 13     | \|                                                           | 按位或                                                       | 从左至右 |
| 14     | &&                                                           | 逻辑与                                                       | 从左至右 |
| 15     | \|\|                                                         | 逻辑或                                                       | 从左至右 |
| 16     | a ? b : c throw co_yield = += -= *= /= %= <<= >>= &= ^= \|=  | 三元条件运算 throw 运算符 yield 表达式（C++ 20） 赋值 加法赋值 减法赋值 乘法赋值 除法分配 模数赋值 按位左移赋值 按位右移赋值 按位与赋值 按位异或赋值 按位或赋值 | 从右至左 |
| 17     | ,                                                            | 逗号运算符                                                   | 从左至右 |

**关联**性的属性将在稍后讨论。

#### C ++运算符的关联性

运算符的关联性是计算表达式的**方向**。例如，

示例

```c++
int a = 1;
int b = 4;

// a = 4
a = b;
```

请看a=4；语句。 = 运算符的关联性是从右到左。 因此，b的值被赋值给a。

同样，多个运算符可以具有相同的优先级（如上表所示）。在表达式中使用相同优先级的多个运算符时，将根据它们的**关联性**对它们进行求值。

示例

```c++
int a = 1;
int b = 4;
b += a -= 6;
```

运算符+=和-=运算符具有相同的优先级。由于这些运算符的关联性是从右到左，因此这是最后一条语句的求值方式。

- a -= 6 首先评估。因此，a将为**-5**
- 然后，b += -5将被评估。因此，b将为**-1**

示例2：运算符的关联性

```c++
#include <iostream>
using namespace std;

int main() {
  int a = 1;
  int b = 4;

// a -= 6 首先进行评估
  b += a -= 6;

  cout << "a = " << a << endl; ;
  cout << "b = " << b;
}
```

**输出结果**

```c++
a = -5
b = -1
```

## (十三）算法扩展

### 一.排序算法

以下是七种经典排序算法的C++实现，包含时间复杂度和适用场景分析。

#### 1. 冒泡排序（Bubble Sort）
```cpp
void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n-1; i++) {
        for (int j = 0; j < n-i-1; j++) {
            if (arr[j] > arr[j+1]) {
                swap(arr[j], arr[j+1]);
            }
        }
    }
}
```
- **时间复杂度**：O(n²)（最坏和平均）
- **特点**：简单但效率低，适合小规模数据或教学使用

#### 2. 选择排序（Selection Sort）
```cpp
void selectionSort(int arr[], int n) {
    for (int i = 0; i < n-1; i++) {
        int minIdx = i;
        for (int j = i+1; j < n; j++) {
            if (arr[j] < arr[minIdx]) {
                minIdx = j;
            }
        }
        swap(arr[i], arr[minIdx]);
    }
}
```
- **时间复杂度**：O(n²)
- **特点**：交换次数少（最多n-1次），适合数据移动成本高的场景

#### 3. 插入排序（Insertion Sort）
```cpp
void insertionSort(int arr[], int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i-1;
        while (j >= 0 && arr[j] > key) {
            arr[j+1] = arr[j];
            j--;
        }
        arr[j+1] = key;
    }
}
```
- **时间复杂度**：O(n²)（最坏），O(n)（最好，已排序时）
- **特点**：对小规模或基本有序数据效率高

#### 4. 快速排序（Quick Sort）
```cpp
int partition(int arr[], int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i+1], arr[high]);
    return i+1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi-1);
        quickSort(arr, pi+1, high);
    }
}
```
- **时间复杂度**：O(nlogn)（平均），O(n²)（最坏）
- **特点**：实际应用中最快的排序算法之一

#### 5. 归并排序（Merge Sort）
```cpp
void merge(int arr[], int l, int m, int r) {
    int n1 = m - l + 1;
    int n2 = r - m;
    int L[n1], R[n2];
    
    for (int i = 0; i < n1; i++) L[i] = arr[l + i];
    for (int j = 0; j < n2; j++) R[j] = arr[m + 1 + j];
    
    int i = 0, j = 0, k = l;
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) arr[k++] = L[i++];
        else arr[k++] = R[j++];
    }
    while (i < n1) arr[k++] = L[i++];
    while (j < n2) arr[k++] = R[j++];
}

void mergeSort(int arr[], int l, int r) {
    if (l < r) {
        int m = l + (r - l) / 2;
        mergeSort(arr, l, m);
        mergeSort(arr, m+1, r);
        merge(arr, l, m, r);
    }
}
```
- **时间复杂度**：O(nlogn)（所有情况）
- **特点**：稳定排序，适合链表排序和大规模数据

#### 6. 堆排序（Heap Sort）
```cpp
void heapify(int arr[], int n, int i) {
    int largest = i;
    int l = 2*i + 1;
    int r = 2*i + 2;
    
    if (l < n && arr[l] > arr[largest]) largest = l;
    if (r < n && arr[r] > arr[largest]) largest = r;
    
    if (largest != i) {
        swap(arr[i], arr[largest]);
        heapify(arr, n, largest);
    }
}

void heapSort(int arr[], int n) {
    for (int i = n/2 - 1; i >= 0; i--)
        heapify(arr, n, i);
    
    for (int i = n-1; i > 0; i--) {
        swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
}
```
- **时间复杂度**：O(nlogn)
- **特点**：原地排序，适合优先队列实现

#### 7. 计数排序（Counting Sort）
```cpp
void countingSort(int arr[], int n) {
    int maxVal = *max_element(arr, arr+n);
    int count[maxVal+1] = {0};
    
    for (int i = 0; i < n; i++) count[arr[i]]++;
    
    int index = 0;
    for (int i = 0; i <= maxVal; i++) {
        while (count[i]--) {
            arr[index++] = i;
        }
    }
}
```
- **时间复杂度**：O(n+k)（k是数据范围）
- **特点**：非比较排序，适合数据范围小的整数排序

#### 算法对比表

| 排序算法 | 平均时间复杂度 | 最坏时间复杂度 | 空间复杂度 | 稳定性 | 适用场景             |
| -------- | -------------- | -------------- | ---------- | ------ | -------------------- |
| 冒泡排序 | O(n²)          | O(n²)          | O(1)       | 稳定   | 教学、小规模数据     |
| 选择排序 | O(n²)          | O(n²)          | O(1)       | 不稳定 | 交换成本高的场景     |
| 插入排序 | O(n²)          | O(n²)          | O(1)       | 稳定   | 小规模或基本有序数据 |
| 快速排序 | O(nlogn)       | O(n²)          | O(logn)    | 不稳定 | 通用排序，大规模数据 |
| 归并排序 | O(nlogn)       | O(nlogn)       | O(n)       | 稳定   | 链表排序、外部排序   |
| 堆排序   | O(nlogn)       | O(nlogn)       | O(1)       | 不稳定 | 原地排序，优先队列   |
| 计数排序 | O(n+k)         | O(n+k)         | O(k)       | 稳定   | 小范围非负整数排序   |

#### 使用建议

1. **小规模数据**（n < 100）：插入排序
2. **通用场景**：快速排序（标准库常用）
3. **需要稳定性**：归并排序
4. **内存有限**：堆排序
5. **已知数据范围**：计数排序/桶排序

C++标准库中的`sort()`函数通常采用快速排序+插入排序的混合实现（IntroSort）。

### 输出水仙花数

在控制台输出所有的“水仙花数”。 

水仙花数是指一个三位数，其各位数字的立方和等于该数本身。 

举例：153就是一个水仙花数。
 153 = 1*1*1 + 5*5*5 + 3*3*3 = 1 + 125 + 27 = 153

```c++
#include <iostream>
#include <string>
#include <cmath>
using namespace std;
int main() {
  // write your code here......
  for(int i=100;i<=999;i++){
    int sum=0;
    string temp=std::to_string(i);
    for(int j=0;j<=2;j++){sum+=pow((temp[j]-'0'),3);}
    if(i==sum)cout<<i<<endl;
  }
  return 0;

}
```

打印乘法表

键盘输入一个正整数 n，打印对应的乘法表。 

 例如键盘输入 3，则打印 3 × 3 乘法表 

  1 * 1 = 1 

  1 * 2 = 2  2 * 2 = 4 

  1 * 3 = 3  2 * 3 = 6  3 * 3 = 9

```c++
#include <iostream>
using namespace std;
int main() {
  int n;
  cin >> n;
  // write your code here......
  for(int i=1;i<=n;i++){
    for(int j=1;j<=i;j++){
      cout<<j<<" * "<<i<<" = "<<j*i<<"   ";
    }
    cout<<"\n";
  }
  return 0;
}
```

将数组元素反转

```c++
#include <iostream>
using namespace std;
#define swap(a,b){int temp=a;a=b;b=temp;}
int main() {
  int arr[6] = { 0 };
  int len = sizeof(arr) / sizeof(int);
  for (int i = 0; i < len; i++) {
    cin >> arr[i];
  }
  cout << "[";
  for (int i = 0; i < len; i++) {
    if (i == len - 1) {
      cout << arr[i] << "]" << endl;
      break;
    }
    cout << arr[i] << ", ";
  }
  // write your code here......
  for(int i=0;i<len/2;i++){
    swap(arr[i], arr[len-i-1]);
  }
  cout << "[";
  for (int i = 0; i < len; i++) {
    if (i == len - 1) {
      cout << arr[i] << "]" << endl;
      break;
    }
    cout << arr[i] << ", ";
  }
  return 0;

}
```

斐波那契数列是指这样一个数列：0, 1, 1, 2, 3, 5, 8, 13...，其中每个数字都是前两个数字之和。要求输出一组斐波那契数列。

1.for循环

```c++
#include <iostream>
using namespace std;

void printFibonacci(int n) {
    int a = 0, b = 1;
    cout << "斐波那契数列前" << n << "项: ";
    for (int i = 0; i < n; i++) {
        cout << a << " ";
        int next = a + b;
        a = b;
        b = next;
    }
}

int main() {
    int n;
    cout << "请输入要输出的项数: ";
    cin >> n;
    printFibonacci(n);
    return 0;
}
```

2.递归

```c++
#include <iostream>
using namespace std;
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);
}
void printFibonacci(int n) {
    cout << "斐波那契数列前" << n << "项: ";
    for (int i = 0; i < n; i++) {
        cout << fib(i) << " ";
    }
}
int main() {
    int n;
    cout << "请输入要输出的项数: ";
    cin >> n;
    printFibonacci(n);
    return 0;
}
```

另一种算法

```c++
#include <iostream>
using namespace std;
int getSum(int n);
int main() {
  int n;
  cin >> n;
  cout << getSum(n) << endl;
  return 0;
}
int getSum(int n) {
  // write your code here......
  int s1=1,s2=1;
  if(n<=0)return 0;
  else if(n<3)return 1;
  else return getSum(n-1)+getSum(n-2);
}
```

输入一个大于 1 的整数，判断其是不是质数。

‌**质数（又称素数）是指在大于1的自然数中，除了1和自身外无法被其他自然数整除的数**‌。

```c++
#include <iostream>
using namespace std;
int main() {
  // write your code here......
  int num;
  cin>>num;
  bool flag=true;
  for(int i=2;i<num;i++){
    if(num%i==0)flag=false;
  }
  cout<<(flag?"是质数":"不是质数");
  return 0;
}
```

获取数组中的最小值和最大值并输出。

```c++
#include <iostream>
using namespace std;
int main() {
  int arr[6] = { 0 };
  int len = sizeof(arr) / sizeof(int);
  for (int i = 0; i < len; i++) {
    cin >> arr[i];
  }
  int min=arr[0];
  int max=arr[0];
  // write your code here......
  for(int i=0;i<len;i++){
    if(arr[i]>max)max=arr[i];
    if(arr[i]<min)min=arr[i]; 
  }
  cout<<min<<" "<<max;
  return 0;
}
```

