# Pandas 

## 1.Pandas 教程

![img](https://www.runoob.com/wp-content/uploads/2021/04/pandas.png)

**Pandas 是 Python 语言的一个扩展程序库，用于数据分析。**

Pandas 名字衍生自术语 "panel data"（面板数据）和 "**Python data analysis**"（Python 数据分析）。

Pandas 是一个开放源码、BSD 许可的库，提供高性能、易于使用的数据结构和数据分析工具。

Pandas 一个强大的分析结构化数据的工具集，基础是 [Numpy](https://www.runoob.com/numpy/numpy-tutorial.html)（提供高性能的矩阵运算）。

------

### 学习本教程前你需要了解

在开始学习 Pandas 教程之前，我们需要具备基本的 Python 基础，如果你对 Python还不了解，可以阅读我们的教程：

- [Python 2.x 版本](https://www.runoob.com/python/python-tutorial.html)
- [Python 3.x 版本](https://www.runoob.com/python3/python3-tutorial.html)
- [Matplotlib 教程](https://www.runoob.com/matplotlib/matplotlib-tutorial.html)

------

### Pandas 应用

Pandas 可以从各种文件格式比如 CSV、JSON、SQL、Microsoft Excel 导入数据。

Pandas 可以对各种数据进行运算操作，比如归并、再成形、选择，还有数据清洗和数据加工特征。

Pandas 广泛应用在学术、金融、统计学等各个数据分析领域。

------

### Pandas 功能

Pandas 是数据分析的利器，它不仅提供了高效、灵活的数据结构，还能帮助你以极低的成本完成复杂的数据操作和分析任务。

Pandas 提供了丰富的功能，包括：

- 数据清洗：处理缺失数据、重复数据等。
- 数据转换：改变数据的形状、结构或格式。
- 数据分析：进行统计分析、聚合、分组等。
- 数据可视化：通过整合 Matplotlib 和 Seaborn 等库，可以进行数据可视化。

------

### 数据结构

Pandas 的主要数据结构是 Series （一维数据）与 DataFrame（二维数据）。

- **[Series](https://www.runoob.com/pandas/pandas-series.html)** 是一种类似于一维数组的对象，它由一组数据（各种 Numpy 数据类型）以及一组与之相关的数据标签（即索引）组成。
- **[DataFrame](https://www.runoob.com/pandas/pandas-dataframe.html)** 是一个表格型的数据结构，它含有一组有序的列，每列可以是不同的值类型（数值、字符串、布尔型值）。DataFrame 既有行索引也有列索引，它可以被看做由 Series 组成的字典（共同用一个索引）。

Pandas 是 Python 数据科学领域中不可或缺的工具之一，它的灵活性和强大的功能使得数据处理和分析变得更加简单和高效。

------

**第一个 pandas 实例**

以下实例创建一个简单的 DataFrame：

**实例**

```python
import pandas as pd

\# 创建一个简单的 DataFrame
data = {'Name': ['Google', 'Runoob', 'Taobao'], 'Age': [25, 30, 35]}
df = pd.DataFrame(data)

\# 查看 DataFrame
print(df)
```

以上代码输出结果为：

```python
     Name  Age
0  Google   25
1  Runoob   30
2  Taobao   35
```

------

**相关链接**

- Pandas 官网 https://pandas.pydata.org/
- Pandas 源代码：https://github.com/pandas-dev/pandas





## 2.Pandas 简介

Pandas 是一个开源的数据分析和数据处理库，它是基于 Python 编程语言的。

Pandas 提供了易于使用的数据结构和数据分析工具，特别适用于处理结构化数据，如表格型数据（类似于Excel表格）。

Pandas 是数据科学和分析领域中常用的工具之一，它使得用户能够轻松地从各种数据源中导入数据，并对数据进行高效的操作和分析。

Pandas 主要引入了两种新的数据结构：**Series** 和 **DataFrame**。

- **Series**： 类似于一维数组或列表，是由一组数据以及与之相关的数据标签（索引）构成。Series 可以看作是 DataFrame 中的一列，也可以是单独存在的一维数据结构。

  ![img](https://www.runoob.com/wp-content/uploads/2023/12/628084-20201205212241597-1156923446.png)

- **DataFrame**： 类似于一个二维表格，它是 Pandas 中最重要的数据结构。DataFrame 可以看作是由多个 Series 按列排列构成的表格，它既有行索引也有列索引，因此可以方便地进行行列选择、过滤、合并等操作。

  ![img](https://www.runoob.com/wp-content/uploads/2023/12/01_table_dataframe.svg)

**DataFrame 可视为由多个 Series 组成的数据结构：**

![img](https://www.runoob.com/wp-content/uploads/2021/04/pandas-DataStructure.png)

下面这张图展示了两个 Series 对象相加得到一个 DataFrame 对象：

![img](https://www.runoob.com/wp-content/uploads/2023/12/object_creation_01.png)

DataFrame 由 Index、Key、Value 组成：

![img](https://www.runoob.com/wp-content/uploads/2023/12/object_creation_02.png)

**实例**

```python
import pandas as pd

\# 创建两个Series对象
series_apples = pd.Series([1, 3, 7, 4])
series_bananas = pd.Series([2, 6, 3, 5])

\# 将两个Series对象相加，得到DataFrame，并指定列名
df = pd.DataFrame({ 'Apples': series_apples, 'Bananas': series_bananas })

\# 显示DataFrame
print(df)
```

输出结果为：

```python
   Apples  Bananas
0       1        2
1       3        6
2       7        3
3       4        5
```

------

### Pandas 特点

**高效的数据结构**：

- **Series**：一维数据结构，类似于列表（List），但拥有更强的功能，支持索引。
- **DataFrame**：二维数据结构，类似于表格或数据库中的数据表，行和列都具有标签（索引）。

**数据清洗与预处理**：

- Pandas 提供了丰富的函数来处理缺失值、重复数据、数据类型转换、字符串操作等，帮助用户轻松清理和转换数据。

**数据操作与分析**：

- 支持高效的数据选择、筛选、切片，按条件提取数据、合并、连接多个数据集、数据分组、汇总统计等操作。
- 可以进行复杂的数据变换，如数据透视表、交叉表、时间序列分析等。

**数据读取与导出**：

- 支持从各种格式的数据源读取数据，如 CSV、Excel、JSON、SQL 数据库等。
- 也可以将处理后的数据导出为不同格式，如 CSV、Excel 等。

**数据可视化**：

- 通过与 Matplotlib 和其他可视化工具的集成，Pandas 可以快速生成折线图、柱状图、散点图等常见图表。

**时间序列分析**：

- 支持强大的时间序列处理功能，包括日期的解析、重采样、时区转换等。

**性能与优化**：

- Pandas 优化了大规模数据处理，提供高效的向量化操作，避免了使用 Python 循环处理数据的低效。
- 还支持一些内存优化技术，比如使用 `category` 类型处理重复的数据。

------

### Pandas 应用

Pandas 在数据科学和数据分析领域中具有广泛的应用，其主要优势在于能够处理和分析结构化数据。

以下是 Pandas 的一些主要应用领域：

- **金融领域**：金融机构使用 Pandas 来处理和分析股票市场数据、财务数据、交易数据等。Pandas 的灵活性和高效性使得金融分析师能够快速进行数据清洗、统计分析、建模等工作。
- **科学研究**：科学研究领域经常涉及大量的实验数据、观测数据等，Pandas 提供了强大的工具来处理和分析这些数据，例如天文学、生物学、地球科学等领域。
- **企业数据分析**：各种企业和组织都需要对业务数据进行分析，以支持决策和战略规划。Pandas 提供了处理和分析企业数据的功能，包括销售数据、客户数据、运营数据等。
- **社交媒体分析**：社交媒体平台产生的海量数据需要进行分析来了解用户行为、趋势和情感倾向。Pandas 可以帮助分析师处理和分析社交媒体数据，进行用户行为分析、情感分析等。
- **医疗保健**：医疗保健领域需要处理和分析大量的医疗数据，包括患者数据、临床试验数据、医疗图像数据等。Pandas 提供了处理和分析这些数据的工具，支持医疗研究和临床决策。
- **教育研究**：教育领域可以利用 Pandas 来处理学生表现数据、教学评估数据、课程数据等，从而进行教育研究和改进教学质量。
- **市场营销**：市场营销专业人员可以使用 Pandas 分析市场数据、客户数据、广告数据等，以制定营销策略和优化市场活动效果。

Pandas 在许多领域中都是一种强大而灵活的工具，为数据科学家、分析师和工程师提供了处理和分析数据的便捷方式。

## 3.Pandas 安装

安装 pandas 需要基础环境是 Python，Pandas 是一个基于 Python 的库，因此你需要先安装 Python，然后再通过 Python 的包管理工具 **pip** 安装 Pandas。

使用 pip 安装 pandas:

```python
pip install pandas
```

安装成功后，我们就可以导入 pandas 包使用：

```python
import pandas
```

### 实例 - 查看 pandas 版本

```python
>>> import pandas
>>> pandas.__version__  # 查看版本
'1.1.5'
```

导入 pandas 一般使用别名 **pd** 来代替：

```python
import pandas as pd
```

### 实例 - 查看 pandas 版本

```python
>>> import pandas as pd
>>> pd.__version__  # 查看版本
'1.1.5'
```

一个简单的 pandas 实例：

**实例**

```python
import pandas as pd

mydataset = {
 'sites': ["Google", "Runoob", "Wiki"],
 'number': [1, 2, 3]
}

myvar = pd.DataFrame(mydataset)

print(myvar)
```

执行以上代码，输出结果为：

![img](https://www.runoob.com/wp-content/uploads/2021/04/0332CA88-50C3-4BF6-BACC-D9963BE0F724.jpg)

## 4.Pandas 数据结构 - Series

Series 是 Pandas 中的一个核心数据结构，类似于一个一维的数组，具有数据和索引。

Series 可以存储任何数据类型（整数、浮点数、字符串等），并通过标签（索引）来访问元素。

Series 的数据结构是非常有用的，因为它可以处理各种数据类型，同时保持了高效的数据操作能力，比如可以通过标签来快速访问和操作数据。

### Series 特点：

- **一维数组：**Series 中的每个元素都有一个对应的索引值。
- **索引：** 每个数据元素都可以通过标签（索引）来访问，默认情况下索引是从 0 开始的整数，但你也可以自定义索引。
- **数据类型：** `Series` 可以容纳不同数据类型的元素，包括整数、浮点数、字符串、Python 对象等。
- **大小不变性：**Series 的大小在创建后是不变的，但可以通过某些操作（如 append 或 delete）来改变。
- **操作：**Series 支持各种操作，如数学运算、统计分析、字符串处理等。
- **缺失数据：**Series 可以包含缺失数据，Pandas 使用NaN（Not a Number）来表示缺失或无值。
- **自动对齐：**当对多个 Series 进行运算时，Pandas 会自动根据索引对齐数据，这使得数据处理更加高效。

我们可以使用 Pandas 库来创建一个 Series 对象，并且可以为其指定索引（Index）、名称（Name）以及值（Values）：

![img](https://www.runoob.com/wp-content/uploads/2021/04/1_fgFKkClAfRMEsUtJvDtXAQ.png)

**实例**

```python
import pandas as pd

# 创建一个Series对象，指定名称为'A'，值分别为1, 2, 3, 4
# 默认索引为0, 1, 2, 3
series = pd.Series([1, 2, 3, 4], name='A')

# 显示Series对象
print(series)

# 如果你想要显式地设置索引，可以这样做：
custom_index = [1, 2, 3, 4] # 自定义索引
series_with_index = pd.Series([1, 2, 3, 4], index=custom_index, name='A')

# 显示带有自定义索引的Series对象
print(series_with_index)
```

输出结果为：

```python
0    1
1    2
2    3
3    4
Name: A, dtype: int64
1    1
2    2
3    3
4    4
Name: A, dtype: int64
```

Series 是 Pandas 中的一种基本数据结构，类似于一维数组或列表，但具有标签（索引），使得数据在处理和分析时更具灵活性。

以下是关于 Pandas 中的 Series 的详细介绍。

------

### 创建 Series

可以使用 pd.Series() 构造函数创建一个 Series 对象，传递一个数据数组（可以是列表、NumPy 数组等）和一个可选的索引数组。

```python
pandas.Series(data=None, index=None, dtype=None, name=None, copy=False, fastpath=False)
```

参数说明：

- `data`：Series 的数据部分，可以是列表、数组、字典、标量值等。如果不提供此参数，则创建一个空的 Series。
- `index`：Series 的索引部分，用于对数据进行标记。可以是列表、数组、索引对象等。如果不提供此参数，则创建一个默认的整数索引。
- `dtype`：指定 Series 的数据类型。可以是 NumPy 的数据类型，例如 `np.int64`、`np.float64` 等。如果不提供此参数，则根据数据自动推断数据类型。
- `name`：Series 的名称，用于标识 Series 对象。如果提供了此参数，则创建的 Series 对象将具有指定的名称。
- `copy`：是否复制数据。默认为 False，表示不复制数据。如果设置为 True，则复制输入的数据。
- `fastpath`：是否启用快速路径。默认为 False。启用快速路径可能会在某些情况下提高性能。

创建一个简单的 Series 实例：

**实例**

```python
import pandas as pd

a = [1, 2, 3]

myvar = pd.Series(a)

print(myvar)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/FD659034-1715-4020-A6BF-400FAC9CE849.jpg)

从上图可知，如果没有指定索引，索引值就从 0 开始，我们可以根据索引值读取数据：

**实例**

```python
import pandas as pd

a = [1, 2, 3]

myvar = pd.Series(a)

print(myvar[1])
```

输出结果如下：

```python
2
```

我们可以指定索引值，如下实例：

**实例**

```python
import pandas as pd

a = ["Google", "Runoob", "Wiki"]

myvar = pd.Series(a, index = ["x", "y", "z"])

print(myvar)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/32B49FA4-ED68-446A-9EBF-C52FCB6D0CD6.jpg)

根据索引值读取数据:

**实例**

```python
import pandas as pd

a = ["Google", "Runoob", "Wiki"]

myvar = pd.Series(a, index = ["x", "y", "z"])

print(myvar["y"])
```

输出结果如下：

```python
Runoob
```

我们也可以使用 key/value 对象，类似字典来创建 Series：

**实例**

```python
import pandas as pd

sites = {1: "Google", 2: "Runoob", 3: "Wiki"}

myvar = pd.Series(sites)

print(myvar)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/C01F8A55-5D06-4FAD-BE34-A569A8B05E2C.jpg)

从上图可知，字典的 key 变成了索引值。

如果我们只需要字典中的一部分数据，只需要指定需要数据的索引即可，如下实例：

**实例**

```python
import pandas as pd

sites = {1: "Google", 2: "Runoob", 3: "Wiki"}

myvar = pd.Series(sites, index = [1, 2])

print(myvar)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/6CC2CFBA-3CC5-459D-8FE0-D89C1EE1AEB9.jpg)

设置 Series 名称参数：

**实例**

```python
import pandas as pd

sites = {1: "Google", 2: "Runoob", 3: "Wiki"}

myvar = pd.Series(sites, index = [1, 2], name="RUNOOB-Series-TEST" )

print(myvar)
```

![img](https://www.runoob.com/wp-content/uploads/2021/04/1FB6D419-06D7-4229-9148-1F4E79DE6ACF.jpg)

------

### Series 方法

下面是 Series 中一些常用的方法：

| **方法名称**                 | **功能描述**                                           |
| :--------------------------- | :----------------------------------------------------- |
| `index`                      | 获取 Series 的索引                                     |
| `values`                     | 获取 Series 的数据部分（返回 NumPy 数组）              |
| `head(n)`                    | 返回 Series 的前 n 行（默认为 5）                      |
| `tail(n)`                    | 返回 Series 的后 n 行（默认为 5）                      |
| `dtype`                      | 返回 Series 中数据的类型                               |
| `shape`                      | 返回 Series 的形状（行数）                             |
| `describe()`                 | 返回 Series 的统计描述（如均值、标准差、最小值等）     |
| `isnull()`                   | 返回一个布尔 Series，表示每个元素是否为 NaN            |
| `notnull()`                  | 返回一个布尔 Series，表示每个元素是否不是 NaN          |
| `unique()`                   | 返回 Series 中的唯一值（去重）                         |
| `value_counts()`             | 返回 Series 中每个唯一值的出现次数                     |
| `map(func)`                  | 将指定函数应用于 Series 中的每个元素                   |
| `apply(func)`                | 将指定函数应用于 Series 中的每个元素，常用于自定义操作 |
| `astype(dtype)`              | 将 Series 转换为指定的类型                             |
| `sort_values()`              | 对 Series 中的元素进行排序（按值排序）                 |
| `sort_index()`               | 对 Series 的索引进行排序                               |
| `dropna()`                   | 删除 Series 中的缺失值（NaN）                          |
| `fillna(value)`              | 填充 Series 中的缺失值（NaN）                          |
| `replace(to_replace, value)` | 替换 Series 中指定的值                                 |
| `cumsum()`                   | 返回 Series 的累计求和                                 |
| `cumprod()`                  | 返回 Series 的累计乘积                                 |
| `shift(periods)`             | 将 Series 中的元素按指定的步数进行位移                 |
| `rank()`                     | 返回 Series 中元素的排名                               |
| `corr(other)`                | 计算 Series 与另一个 Series 的相关性（皮尔逊相关系数） |
| `cov(other)`                 | 计算 Series 与另一个 Series 的协方差                   |
| `to_list()`                  | 将 Series 转换为 Python 列表                           |
| `to_frame()`                 | 将 Series 转换为 DataFrame                             |
| `iloc[]`                     | 通过位置索引来选择数据                                 |
| `loc[]`                      | 通过标签索引来选择数据                                 |

**实例**

```python
import pandas as pd

# 创建 Series
data = [1, 2, 3, 4, 5, 6]
index = ['a', 'b', 'c', 'd', 'e', 'f']
s = pd.Series(data, index=index)

# 查看基本信息
print("索引：", s.index)
print("数据：", s.values)
print("数据类型：", s.dtype)
print("前两行数据：", s.head(2))

# 使用 map 函数将每个元素加倍
s_doubled = s.map(lambda x: x * 2)
print("元素加倍后：", s_doubled)

# 计算累计和
cumsum_s = s.cumsum()
print("累计求和：", cumsum_s)

# 查找缺失值（这里没有缺失值，所以返回的全是 False）
print("缺失值判断：", s.isnull())

# 排序
sorted_s = s.sort_values()
print("排序后的 Series：", sorted_s)
```

输出结果为：

```python
索引： Index(['a', 'b', 'c', 'd', 'e', 'f'], dtype='object')
数据： [1 2 3 4 5 6]
数据类型： int64
前两行数据： a    1
b    2
dtype: int64
元素加倍后： a     2
b     4
c     6
d     8
e    10
f    12
dtype: int64
累计求和： a     1
b     3
c     6
d    10
e    15
f    21
dtype: int64
缺失值判断： a    False
b    False
c    False
d    False
e    False
f    False
dtype: bool
排序后的 Series： a    1
b    2
c    3
d    4
e    5
f    6
dtype: int64
```

------

### 更多 Series 说明

**使用列表、字典或数组创建一个默认索引的 Series。**

```python
# 使用列表创建 Series
s = pd.Series([1, 2, 3, 4])

# 使用 NumPy 数组创建 Series
s = pd.Series(np.array([1, 2, 3, 4]))

# 使用字典创建 Series
s = pd.Series({'a': 1, 'b': 2, 'c': 3, 'd': 4})
```

**基本操作：**

```python
# 指定索引创建 Series
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])

# 获取值
value = s[2]  # 获取索引为2的值
print(s['a'])  # 返回索引标签 'a' 对应的元素

# 获取多个值
subset = s[1:4]  # 获取索引为1到3的值

# 使用自定义索引
value = s['b']  # 获取索引为'b'的值

# 索引和值的对应关系
for index, value in s.items():
    print(f"Index: {index}, Value: {value}")


# 使用切片语法来访问 Series 的一部分
print(s['a':'c'])  # 返回索引标签 'a' 到 'c' 之间的元素
print(s[:3])  # 返回前三个元素

# 为特定的索引标签赋值
s['a'] = 10  # 将索引标签 'a' 对应的元素修改为 10

# 通过赋值给新的索引标签来添加元素
s['e'] = 5  # 在 Series 中添加一个新的元素，索引标签为 'e'

# 使用 del 删除指定索引标签的元素。
del s['a']  # 删除索引标签 'a' 对应的元素

# 使用 drop 方法删除一个或多个索引标签，并返回一个新的 Series。
s_dropped = s.drop(['b'])  # 返回一个删除了索引标签 'b' 的新 Series
```

**基本运算：**

```python
# 算术运算
result = series * 2  # 所有元素乘以2

# 过滤
filtered_series = series[series > 2]  # 选择大于2的元素

# 数学函数
import numpy as np
result = np.sqrt(series)  # 对每个元素取平方根
```

**计算统计数据：使用 Series 的方法来计算描述性统计。**

```python
print(s.sum())  # 输出 Series 的总和
print(s.mean())  # 输出 Series 的平均值
print(s.max())  # 输出 Series 的最大值
print(s.min())  # 输出 Series 的最小值
print(s.std())  # 输出 Series 的标准差
```

**属性和方法：**

```python
# 获取索引
index = s.index

# 获取值数组
values = s.values

# 获取描述统计信息
stats = s.describe()

# 获取最大值和最小值的索引
max_index = s.idxmax()
min_index = s.idxmin()

# 其他属性和方法
print(s.dtype)   # 数据类型
print(s.shape)   # 形状
print(s.size)    # 元素个数
print(s.head())  # 前几个元素，默认是前 5 个
print(s.tail())  # 后几个元素，默认是后 5 个
print(s.sum())   # 求和
print(s.mean())  # 平均值
print(s.std())   # 标准差
print(s.min())   # 最小值
print(s.max())   # 最大值
```

**使用布尔表达式：根据条件过滤 Series。**

```python
print(s > 2)  # 返回一个布尔 Series，其中的元素值大于 2
```

**查看数据类型：使用 dtype 属性查看 Series 的数据类型。**

```python
print(s.dtype)  # 输出 Series 的数据类型
```

**转换数据类型：使用 astype 方法将 Series 转换为另一种数据类型。**

```python
s = s.astype('float64')  # 将 Series 中的所有元素转换为 float64 类型
```

**注意事项：**

- `Series` 中的数据是有序的。
- 可以将 `Series` 视为带有索引的一维数组。
- 索引可以是唯一的，但不是必须的。
- 数据可以是标量、列表、NumPy 数组等。

## 5.Pandas 数据结构 - DataFrame

DataFrame 是 Pandas 中的另一个核心数据结构，类似于一个二维的表格或数据库中的数据表。

DataFrame 是一个表格型的数据结构，它含有一组有序的列，每列可以是不同的值类型（数值、字符串、布尔型值）。

DataFrame 既有行索引也有列索引，它可以被看做由 Series 组成的字典（共同用一个索引）。

DataFrame 提供了各种功能来进行数据访问、筛选、分割、合并、重塑、聚合以及转换等操作。

DataFrame 是一个非常灵活且强大的数据结构，广泛用于数据分析、清洗、转换、可视化等任务。

**DataFrame 特点：**

- **二维结构：** `DataFrame` 是一个二维表格，可以被看作是一个 Excel 电子表格或 SQL 表，具有行和列。可以将其视为多个 `Series` 对象组成的字典。
- **列的数据类型：** 不同的列可以包含不同的数据类型，例如整数、浮点数、字符串或 Python 对象等。
- **索引**：`DataFrame` 可以拥有行索引和列索引，类似于 Excel 中的行号和列标。
- **大小可变**：可以添加和删除列，类似于 Python 中的字典。
- **自动对齐**：在进行算术运算或数据对齐操作时，`DataFrame` 会自动对齐索引。
- **处理缺失数据**：`DataFrame` 可以包含缺失数据，Pandas 使用 `NaN`（Not a Number）来表示。
- **数据操作**：支持数据切片、索引、子集分割等操作。
- **时间序列支持**：`DataFrame` 对时间序列数据有特别的支持，可以轻松地进行时间数据的切片、索引和操作。
- **丰富的数据访问功能**：通过 `.loc`、`.iloc` 和 `.query()` 方法，可以灵活地访问和筛选数据。
- **灵活的数据处理功能**：包括数据合并、重塑、透视、分组和聚合等。
- **数据可视化**：虽然 `DataFrame` 本身不是可视化工具，但它可以与 Matplotlib 或 Seaborn 等可视化库结合使用，进行数据可视化。
- **高效的数据输入输出**：可以方便地读取和写入数据，支持多种格式，如 CSV、Excel、SQL 数据库和 HDF5 格式。
- **描述性统计**：提供了一系列方法来计算描述性统计数据，如 `.describe()`、`.mean()`、`.sum()` 等。
- **灵活的数据对齐和集成**：可以轻松地与其他 `DataFrame` 或 `Series` 对象进行合并、连接或更新操作。
- **转换功能**：可以对数据集中的值进行转换，例如使用 `.apply()` 方法应用自定义函数。
- **滚动窗口和时间序列分析**：支持对数据集进行滚动窗口统计和时间序列分析。

![img](https://www.runoob.com/wp-content/uploads/2021/04/pandas-DataStructure.png)

![img](https://www.runoob.com/wp-content/uploads/2021/04/df-dp.png)

DataFrame 构造方法如下：

```python
pandas.DataFrame(data=None, index=None, columns=None, dtype=None, copy=False)
```

参数说明：

- `data`：DataFrame 的数据部分，可以是字典、二维数组、Series、DataFrame 或其他可转换为 DataFrame 的对象。如果不提供此参数，则创建一个空的 DataFrame。
- `index`：DataFrame 的行索引，用于标识每行数据。可以是列表、数组、索引对象等。如果不提供此参数，则创建一个默认的整数索引。
- `columns`：DataFrame 的列索引，用于标识每列数据。可以是列表、数组、索引对象等。如果不提供此参数，则创建一个默认的整数索引。
- `dtype`：指定 DataFrame 的数据类型。可以是 NumPy 的数据类型，例如 `np.int64`、`np.float64` 等。如果不提供此参数，则根据数据自动推断数据类型。
- `copy`：是否复制数据。默认为 False，表示不复制数据。如果设置为 True，则复制输入的数据。

Pandas DataFrame 是一个二维的数组结构，类似二维数组。

**实例 - 使用列表创建**

```python
import pandas as pd

data = [['Google', 10], ['Runoob', 12], ['Wiki', 13]]

# 创建DataFrame
df = pd.DataFrame(data, columns=['Site', 'Age'])

# 使用astype方法设置每列的数据类型
df['Site'] = df['Site'].astype(str)
df['Age'] = df['Age'].astype(float)

print(df)
```

也可以使用字典来创建：

**实例 - 使用字典创建**

```python
import pandas as pd

data = {'Site':['Google', 'Runoob', 'Wiki'], 'Age':[10, 12, 13]}

df = pd.DataFrame(data)

print (df)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/BE773E8F-DEC2-4434-8630-91E660A1DFC0.jpg)

以下实例使用 ndarrays 创建，ndarray 的长度必须相同， 如果传递了 index，则索引的长度应等于数组的长度。如果没有传递索引，则默认情况下，索引将是range(n)，其中n是数组长度。

ndarrays 可以参考：[NumPy Ndarray 对象](https://www.runoob.com/numpy/numpy-ndarray-object.html)

**实例 - 使用 ndarrays 创建**

```python
import numpy as np
import pandas as pd

# 创建一个包含网站和年龄的二维ndarray
ndarray_data = np.array([
  ['Google', 10],
  ['Runoob', 12],
  ['Wiki', 13]
])

# 使用DataFrame构造函数创建数据帧
df = pd.DataFrame(ndarray_data, columns=['Site', 'Age'])

# 打印数据帧
print(df)
```

输出结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/04/BE773E8F-DEC2-4434-8630-91E660A1DFC0.jpg)

从以上输出结果可以知道， DataFrame 数据类型一个表格，包含 rows（行） 和 columns（列）：

![img](https://www.runoob.com/wp-content/uploads/2021/04/rows-cloumns.png)

还可以使用字典（key/value），其中字典的 key 为列名:

**实例 - 使用字典创建**

```python
import pandas as pd

data = [{'a': 1, 'b': 2},{'a': 5, 'b': 10, 'c': 20}]

df = pd.DataFrame(data)

print (df)
```

输出结果为：

```python
   a   b     c
0  1   2   NaN
1  5  10  20.0
```

没有对应的部分数据为 **NaN**。

Pandas 可以使用 **loc** 属性返回指定行的数据，如果没有设置索引，第一行索引为 **0**，第二行索引为 **1**，以此类推：

**实例**

```python
import pandas as pd

data = {
 "calories": [420, 380, 390],
 "duration": [50, 40, 45]
}

# 数据载入到 DataFrame 对象
df = pd.DataFrame(data)

\# 返回第一行
print(df.loc[0])
\# 返回第二行
print(df.loc[1])
```

输出结果如下：

```python
calories    420
duration     50
Name: 0, dtype: int64
calories    380
duration     40
Name: 1, dtype: int64
```

**注意：**返回结果其实就是一个 Pandas Series 数据。

也可以返回多行数据，使用 **[[ ... ]]** 格式，**...** 为各行的索引，以逗号隔开：

**实例**

```python
import pandas as pd

data = {
 "calories": [420, 380, 390],
 "duration": [50, 40, 45]
}

# 数据载入到 DataFrame 对象
df = pd.DataFrame(data)

# 返回第一行和第二行
print(df.loc[[0, 1]])
```

输出结果为：

```python
   calories  duration
0       420        50
1       380        40
```

**注意：**返回结果其实就是一个 Pandas DataFrame 数据。

我们可以指定索引值，如下实例：

**实例**

```python
import pandas as pd

data = {
 "calories": [420, 380, 390],
 "duration": [50, 40, 45]
}

df = pd.DataFrame(data, index = ["day1", "day2", "day3"])

print(df)
```

输出结果为：

```python
      calories  duration
day1       420        50
day2       380        40
day3       390        45
```

Pandas 可以使用 **loc** 属性返回指定索引对应到某一行：

**实例**

```python
import pandas as pd

data = {
 "calories": [420, 380, 390],
 "duration": [50, 40, 45]
}

df = pd.DataFrame(data, index = ["day1", "day2", "day3"])

\# 指定索引
print(df.loc["day2"])
```

输出结果为：

```python
calories    380
duration     40
Name: day2, dtype: int64
```

------

### DataFrame 方法

DataFrame 的常用操作和方法如下表所示：

| **方法名称**        | **功能描述**                                                |
| :------------------ | :---------------------------------------------------------- |
| `head(n)`           | 返回 DataFrame 的前 n 行数据（默认前 5 行）                 |
| `tail(n)`           | 返回 DataFrame 的后 n 行数据（默认后 5 行）                 |
| `info()`            | 显示 DataFrame 的简要信息，包括列名、数据类型、非空值数量等 |
| `describe()`        | 返回 DataFrame 数值列的统计信息，如均值、标准差、最小值等   |
| `shape`             | 返回 DataFrame 的行数和列数（行数, 列数）                   |
| `columns`           | 返回 DataFrame 的所有列名                                   |
| `index`             | 返回 DataFrame 的行索引                                     |
| `dtypes`            | 返回每一列的数值数据类型                                    |
| `sort_values(by)`   | 按照指定列排序                                              |
| `sort_index()`      | 按行索引排序                                                |
| `dropna()`          | 删除含有缺失值（NaN）的行或列                               |
| `fillna(value)`     | 用指定的值填充缺失值                                        |
| `isnull()`          | 判断缺失值，返回一个布尔值 DataFrame                        |
| `notnull()`         | 判断非缺失值，返回一个布尔值 DataFrame                      |
| `loc[]`             | 按标签索引选择数据                                          |
| `iloc[]`            | 按位置索引选择数据                                          |
| `at[]`              | 访问 DataFrame 中单个元素（比 `loc[]` 更高效）              |
| `iat[]`             | 访问 DataFrame 中单个元素（比 `iloc[]` 更高效）             |
| `apply(func)`       | 对 DataFrame 或 Series 应用一个函数                         |
| `applymap(func)`    | 对 DataFrame 的每个元素应用函数（仅对 DataFrame）           |
| `groupby(by)`       | 分组操作，用于按某一列分组进行汇总统计                      |
| `pivot_table()`     | 创建透视表                                                  |
| `merge()`           | 合并多个 DataFrame（类似 SQL 的 JOIN 操作）                 |
| `concat()`          | 按行或按列连接多个 DataFrame                                |
| `to_csv()`          | 将 DataFrame 导出为 CSV 文件                                |
| `to_excel()`        | 将 DataFrame 导出为 Excel 文件                              |
| `to_json()`         | 将 DataFrame 导出为 JSON 格式                               |
| `to_sql()`          | 将 DataFrame 导出为 SQL 数据库                              |
| `query()`           | 使用 SQL 风格的语法查询 DataFrame                           |
| `duplicated()`      | 返回布尔值 DataFrame，指示每行是否是重复的                  |
| `drop_duplicates()` | 删除重复的行                                                |
| `set_index()`       | 设置 DataFrame 的索引                                       |
| `reset_index()`     | 重置 DataFrame 的索引                                       |
| `transpose()`       | 转置 DataFrame（行列交换）                                  |

**实例**

```python
import pandas as pd

# 创建 DataFrame
data = {
  'Name': ['Alice', 'Bob', 'Charlie', 'David'],
  'Age': [25, 30, 35, 40],
  'City': ['New York', 'Los Angeles', 'Chicago', 'Houston']
}
df = pd.DataFrame(data)

# 查看前两行数据
print(df.head(2))

# 查看 DataFrame 的基本信息
print(df.info())

# 获取描述统计信息
print(df.describe())

# 按年龄排序
df_sorted = df.sort_values(by='Age', ascending=False)
print(df_sorted)

# 选择指定列
print(df[['Name', 'Age']])

# 按索引选择行
print(df.iloc[1:3]) # 选择第二到第三行（按位置）

# 按标签选择行
print(df.loc[1:2]) # 选择第二到第三行（按标签）

# 计算分组统计（按城市分组，计算平均年龄）
print(df.groupby('City')['Age'].mean())

# 处理缺失值（填充缺失值）
df['Age'] = df['Age'].fillna(30)

# 导出为 CSV 文件
df.to_csv('output.csv', index=False)
```

输出结果为：

```python
# 查看前两行数据
     Name  Age         City
0   Alice   25     New York
1     Bob   30  Los Angeles

# 查看 DataFrame 的基本信息
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 4 entries, 0 to 3
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   Name    4 non-null      object 
 1   Age     4 non-null      int64  
 2   City    4 non-null      object 
dtypes: int64(1), object(2)
memory usage: 148.0+ bytes

# 获取描述统计信息
             Age
count   4.000000
mean   32.500000
std     6.454972
min    25.000000
25%    27.500000
50%    32.500000
75%    37.500000
max    40.000000

# 按年龄排序
      Name  Age         City
3    David   40     Houston
2  Charlie   35      Chicago
1      Bob   30  Los Angeles
0    Alice   25     New York

# 按标签选择行
      Name  Age         City
1     Bob   30  Los Angeles
2  Charlie   35      Chicago

# 计算分组统计（按城市分组，计算平均年龄）
City
Chicago        35.0
Houston        40.0
Los Angeles    30.0
New York       25.0
Name: Age, dtype: float64
```

------

### 更多 DataFrame 说明

#### 创建 DataFrame

**从字典创建：**字典的键成为列名，值成为列数据。

**实例**

```python
import pandas as pd

# 通过字典创建 DataFrame
df = pd.DataFrame({'Column1': [1, 2, 3], 'Column2': [4, 5, 6]})
```

**从列表的列表创建：**外层列表代表行，内层列表代表列。

\# 通过列表的列表创建 DataFrame

**实例**

```python
df = pd.DataFrame([[1, 2, 3], [4, 5, 6], [7, 8, 9]],
columns=['Column1', 'Column2', 'Column3'])
```

**从 NumPy 数组创建：**提供一个二维 NumPy 数组。

**实例**

```python
import numpy as np

# 通过 NumPy 数组创建 DataFrame
df = pd.DataFrame(np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]]))
```

**从 Series 创建 DataFrame：**通过 **pd.Series()** 创建。

**实例**

```python
# 从 Series 创建 DataFrame
s1 = pd.Series(['Alice', 'Bob', 'Charlie'])
s2 = pd.Series([25, 30, 35])
s3 = pd.Series(['New York', 'Los Angeles', 'Chicago'])
df = pd.DataFrame({'Name': s1, 'Age': s2, 'City': s3})
```

#### DataFrame 的属性和方法

DataFrame 对象有许多属性和方法，用于数据操作、索引和处理，例如：shape、columns、index、head()、tail()、info()、describe()、mean()、sum() 等。

**实例**

```python
# DataFrame 的属性和方法
print(df.shape)   # 形状
print(df.columns)  # 列名
print(df.index)   # 索引
print(df.head())   # 前几行数据，默认是前 5 行
print(df.tail())   # 后几行数据，默认是后 5 行
print(df.info())   # 数据信息
print(df.describe())# 描述统计信息
print(df.mean())   # 求平均值
print(df.sum())   # 求和
```

#### 访问 DataFrame 元素

**访问列：**使用列名作为属性或通过 **.loc[]**、**.iloc[]** 访问，也可以使用标签或位置索引。。

**实例**

```python
# 通过列名访问
print(df['Column1'])

# 通过属性访问
print(df.Name)   

# 通过 .loc[] 访问
print(df.loc[:, 'Column1'])

# 通过 .iloc[] 访问
print(df.iloc[:, 0]) # 假设 'Column1' 是第一列

# 访问单个元素
print(df['Name'][0])
```

**访问行：**使用行的标签和 **.loc[]** 访问。

**实例**

```python
# 通过行标签访问
print(df.loc[0, 'Column1'])
```

#### 修改 DataFrame

**修改列数据：**直接对列进行赋值。

```python
df['Column1'] = [10, 11, 12]
```

**添加新列：**给新列赋值。

```python
df['NewColumn'] = [100, 200, 300]
```

**添加新行：**使用 loc、append 或 concat 方法。

**实例**

```python
# 使用 loc 为特定索引添加新行
df.loc[3] = [13, 14, 15, 16]

# 使用 append 添加新行到末尾
new_row = {'Column1': 13, 'Column2': 14, 'NewColumn': 16}
df = df.append(new_row, ignore_index=True)
```

**注意：****append()** 方法在 pandas 版本 1.4.0 中已经被标记为弃用，并将在未来的版本中被移除，官方推荐使用 **concat()** 作为替代方法来进行数据的合并操作。

concat() 方法用于合并两个或多个 DataFrame，当你想要添加一行到另一个 DataFrame 时，可以将新行作为一个新的 DataFrame，然后使用 concat()：

**实例**

```python
# 使用concat添加新行
new_row = pd.DataFrame([[4, 7]], columns=['A', 'B']) 
# 创建一个只包含新行的DataFrame
df = pd.concat([df, new_row], ignore_index=True) 
# 将新行添加到原始DataFrame
print(df)
```

#### 删除 DataFrame 元素

**删除列：**使用 drop 方法。

```
df_dropped = df.drop('Column1', axis=1)
```

**删除行：**同样使用 drop 方法。

```
df_dropped = df.drop(0)  # 删除索引为 0 的行
```

#### DataFrame 的统计分析

**描述性统计：**使用 **.describe()** 查看数值列的统计摘要。

```
df.describe()
```

**计算统计数据：**使用聚合函数如 **.sum()、.mean()、.max()** 等。

```
df['Column1'].sum()
df.mean()
```

#### DataFrame 的索引操作

**重置索引：**使用 **.reset_index()**。

```
df_reset = df.reset_index(drop=True)
```

**设置索引：**使用 **.set_index()**。

```
df_set = df.set_index('Column1')
```

#### DataFrame 的布尔索引

使用布尔表达式：根据条件过滤 DataFrame。

```
df[df['Column1'] > 2]
```

#### DataFrame 的数据类型

查看数据类型：使用 **dtypes** 属性。

```
df.dtypes
```

**转换数据类型：**使用 **astype** 方法。

```
df['Column1'] = df['Column1'].astype('float64')
```

#### DataFrame 的合并与分割

**合并：**使用 **concat** 或 **merge** 方法。

```
# 纵向合并
pd.concat([df1, df2], ignore_index=True)

# 横向合并
pd.merge(df1, df2, on='Column1')
```

**分割：**使用 **pivot、melt** 或自定义函数。

```
# 长格式转宽格式
df_pivot = df.pivot(index='Column1', columns='Column2', values='Column3')

# 宽格式转长格式
df_melt = df.melt(id_vars='Column1', value_vars=['Column2', 'Column3'])
```

#### 索引和切片

DataFrame 支持对行和列进行索引和切片操作。

**实例**

```python
\# 索引和切片
print(df[['Name', 'Age']]) # 提取多列
print(df[1:3])        # 切片行
print(df.loc[:, 'Name'])   # 提取单列
print(df.loc[1:2, ['Name', 'Age']]) # 标签索引提取指定行列
print(df.iloc[:, 1:])     # 位置索引提取指定列
```

#### 注意事项

- `DataFrame` 是一种灵活的数据结构，可以容纳不同数据类型的列。
- 列名和行索引可以是字符串、整数等。
- `DataFrame` 可以通过多种方式进行数据选择、过滤、修改和分析。
- 通过对 `DataFrame` 的操作，可以进行数据清洗、转换、分析和可视化等工作。

## 6.Pandas CSV 文件

CSV（Comma-Separated Values，逗号分隔值，有时也称为字符分隔值，因为分隔字符也可以不是逗号），其文件以纯文本形式存储表格数据（数字和文本）。

CSV 是一种通用的、相对简单的文件格式，被用户、商业和科学广泛应用。

Pandas 可以很方便的处理 CSV 文件，常用方法有：

| **方法名称**         | **功能描述**                          | **常用参数**                                                 |
| :------------------- | :------------------------------------ | :----------------------------------------------------------- |
| `pd.read_csv()`      | 从 CSV 文件读取数据并加载为 DataFrame | `filepath_or_buffer` (路径或文件对象)，`sep` (分隔符)，`header` (行标题)，`names` (自定义列名)，`dtype` (数据类型)，`index_col` (索引列) |
| `DataFrame.to_csv()` | 将 DataFrame 写入到 CSV 文件          | `path_or_buffer` (目标路径或文件对象)，`sep` (分隔符)，`index` (是否写入索引)，`columns` (指定列)，`header` (是否写入列名)，`mode` (写入模式) |

本文以 [nba.csv](https://static.jyshare.com/download/nba.csv) 为例，你可以[下载 nba.csv](https://static.jyshare.com/download/nba.csv) 或[打开 nba.csv](https://static.jyshare.com/download/nba.csv.txt) 查看。

### pd.read_csv() - 读取 CSV 文件

read_csv() 是从 CSV 文件中读取数据的主要方法，将数据加载为一个 DataFrame。

```python
import pandas as pd

# 读取 CSV 文件，并自定义列名和分隔符
df = pd.read_csv('data.csv', sep=';', header=0, names=['A', 'B', 'C'], dtype={'A': int, 'B': float})
print(df)
```

read_csv 常用参数:

| **参数**             | **说明**                                                     | **默认值** |
| :------------------- | :----------------------------------------------------------- | :--------- |
| `filepath_or_buffer` | CSV 文件的路径或文件对象（支持 URL、文件路径、文件对象等）   | 必需参数   |
| `sep`                | 定义字段分隔符，默认是逗号（`,`），可以改为其他字符，如制表符（`\t`） | `','`      |
| `header`             | 指定行号作为列标题，默认为 0（表示第一行），或者设置为 `None` 没有标题 | `0`        |
| `names`              | 自定义列名，传入列名列表                                     | `None`     |
| `index_col`          | 用作行索引的列的列号或列名                                   | `None`     |
| `usecols`            | 读取指定的列，可以是列的名称或列的索引                       | `None`     |
| `dtype`              | 强制将列转换为指定的数据类型                                 | `None`     |
| `skiprows`           | 跳过文件开头的指定行数，或者传入一个行号的列表               | `None`     |
| `nrows`              | 读取前 N 行数据                                              | `None`     |
| `na_values`          | 指定哪些值应视为缺失值（NaN）                                | `None`     |
| `skipfooter`         | 跳过文件结尾的指定行数                                       | `0`        |
| `encoding`           | 文件的编码格式（如 `utf-8`，`latin1` 等）                    | `None`     |

读取 nba.csv 文件数据：

**实例**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.to_string())
```

**to_string()** 用于返回 DataFrame 类型的数据，如果不使用该函数，则输出结果为数据的前面 5 行和末尾 5 行，中间部分以 **...** 代替。

**实例**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df)
```

输出结果为：

```python
              Name            Team  Number Position   Age Height  Weight            College     Salary
0    Avery Bradley  Boston Celtics     0.0       PG  25.0    6-2   180.0              Texas  7730337.0
1      Jae Crowder  Boston Celtics    99.0       SF  25.0    6-6   235.0          Marquette  6796117.0
2     John Holland  Boston Celtics    30.0       SG  27.0    6-5   205.0  Boston University        NaN
3      R.J. Hunter  Boston Celtics    28.0       SG  22.0    6-5   185.0      Georgia State  1148640.0
4    Jonas Jerebko  Boston Celtics     8.0       PF  29.0   6-10   231.0                NaN  5000000.0
..             ...             ...     ...      ...   ...    ...     ...                ...        ...
453   Shelvin Mack       Utah Jazz     8.0       PG  26.0    6-3   203.0             Butler  2433333.0
454      Raul Neto       Utah Jazz    25.0       PG  24.0    6-1   179.0                NaN   900000.0
455   Tibor Pleiss       Utah Jazz    21.0        C  26.0    7-3   256.0                NaN  2900000.0
456    Jeff Withey       Utah Jazz    24.0        C  26.0    7-0   231.0             Kansas   947276.0
457            NaN             NaN     NaN      NaN   NaN    NaN     NaN                NaN        NaN
```

### df.to_csv() - 将 DataFrame 写入 CSV 文件

to_csv() 是将 DataFrame 写入 CSV 文件的方法，支持自定义分隔符、列名、是否包含索引等设置。

```python
import pandas as pd

# 假设 df 是一个已有的 DataFrame
df.to_csv('output.csv', index=False, header=True, columns=['A', 'B'])
```

to_csv 常用参数:

| **参数**          | **说明**                                                     | **默认值** |
| :---------------- | :----------------------------------------------------------- | :--------- |
| `path_or_buffer`  | CSV 文件的路径或文件对象（支持文件路径、文件对象）           | 必需参数   |
| `sep`             | 定义字段分隔符，默认是逗号（`,`），可以改为其他字符，如制表符（`\t`） | `','`      |
| `index`           | 是否写入行索引，默认 `True` 表示写入索引                     | `True`     |
| `columns`         | 指定写入的列，可以是列的名称列表                             | `None`     |
| `header`          | 是否写入列名，默认 `True` 表示写入列名，设置为 `False` 表示不写列名 | `True`     |
| `mode`            | 写入文件的模式，默认是 `w`（写模式），可以设置为 `a`（追加模式） | `'w'`      |
| `encoding`        | 文件的编码格式，如 `utf-8`，`latin1` 等                      | `None`     |
| `line_terminator` | 定义行结束符，默认为 `\n`                                    | `None`     |
| `quoting`         | 设置如何对文件中的数据进行引号处理（0-3，具体引用方式可查文档） | `None`     |
| `quotechar`       | 设置用于引用的字符，默认为双引号 `"`                         | `'"'`      |
| `date_format`     | 自定义日期格式，如果列包含日期数据，则可以使用此参数指定日期格式 | `None`     |
| `doublequote`     | 如果为 `True`，则在写入时会将包含引号的文本使用双引号括起来  | `True`     |

我们也可以使用 **to_csv()** 方法将 DataFrame 存储为 csv 文件：

**实例**

```python
import pandas as pd
  
# 三个字段 name, site, age
nme = ["Google", "Runoob", "Taobao", "Wiki"]
st = ["www.google.com", "www.runoob.com", "www.taobao.com", "www.wikipedia.org"]
ag = [90, 40, 80, 98]
  
# 字典
dict = {'name': nme, 'site': st, 'age': ag}
   
df = pd.DataFrame(dict)
 
# 保存 dataframe
df.to_csv('site.csv')
```

执行成功后，我们打开 site.csv 文件，显示结果如下：

![img](https://www.runoob.com/wp-content/uploads/2021/05/9758194A-0D8E-4C53-95A0-157C690614E6.jpg)

------

### 数据处理

#### head()

**head( \*n\* )** 方法用于读取前面的 n 行，如果不填参数 n ，默认返回 5 行。

**实例 - 读取前面 5 行**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.head())
```

输出结果为：

```python
            Name            Team  Number Position   Age Height  Weight            College     Salary
0  Avery Bradley  Boston Celtics     0.0       PG  25.0    6-2   180.0              Texas  7730337.0
1    Jae Crowder  Boston Celtics    99.0       SF  25.0    6-6   235.0          Marquette  6796117.0
2   John Holland  Boston Celtics    30.0       SG  27.0    6-5   205.0  Boston University        NaN
3    R.J. Hunter  Boston Celtics    28.0       SG  22.0    6-5   185.0      Georgia State  1148640.0
4  Jonas Jerebko  Boston Celtics     8.0       PF  29.0   6-10   231.0                NaN  5000000.0
```

**实例 - 读取前面 10 行**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.head(10))
```

输出结果为：

```python
            Name            Team  Number Position   Age Height  Weight            College      Salary
0  Avery Bradley  Boston Celtics     0.0       PG  25.0    6-2   180.0              Texas   7730337.0
1    Jae Crowder  Boston Celtics    99.0       SF  25.0    6-6   235.0          Marquette   6796117.0
2   John Holland  Boston Celtics    30.0       SG  27.0    6-5   205.0  Boston University         NaN
3    R.J. Hunter  Boston Celtics    28.0       SG  22.0    6-5   185.0      Georgia State   1148640.0
4  Jonas Jerebko  Boston Celtics     8.0       PF  29.0   6-10   231.0                NaN   5000000.0
5   Amir Johnson  Boston Celtics    90.0       PF  29.0    6-9   240.0                NaN  12000000.0
6  Jordan Mickey  Boston Celtics    55.0       PF  21.0    6-8   235.0                LSU   1170960.0
7   Kelly Olynyk  Boston Celtics    41.0        C  25.0    7-0   238.0            Gonzaga   2165160.0
8   Terry Rozier  Boston Celtics    12.0       PG  22.0    6-2   190.0         Louisville   1824360.0
9   Marcus Smart  Boston Celtics    36.0       PG  22.0    6-4   220.0     Oklahoma State   3431040.0
```

#### tail()

**tail( \*n\* )** 方法用于读取尾部的 n 行，如果不填参数 n ，默认返回 5 行，空行各个字段的值返回 **NaN**。

**实例 - 读取末尾 5 行**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.tail())
```

输出结果为：

```python
             Name       Team  Number Position   Age Height  Weight College     Salary
453  Shelvin Mack  Utah Jazz     8.0       PG  26.0    6-3   203.0  Butler  2433333.0
454     Raul Neto  Utah Jazz    25.0       PG  24.0    6-1   179.0     NaN   900000.0
455  Tibor Pleiss  Utah Jazz    21.0        C  26.0    7-3   256.0     NaN  2900000.0
456   Jeff Withey  Utah Jazz    24.0        C  26.0    7-0   231.0  Kansas   947276.0
457           NaN        NaN     NaN      NaN   NaN    NaN     NaN     NaN        NaN
```

**实例 - 读取末尾 10 行**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.tail(10))
```

输出结果为：

```python
               Name       Team  Number Position   Age Height  Weight   College      Salary
448  Gordon Hayward  Utah Jazz    20.0       SF  26.0    6-8   226.0    Butler  15409570.0
449     Rodney Hood  Utah Jazz     5.0       SG  23.0    6-8   206.0      Duke   1348440.0
450      Joe Ingles  Utah Jazz     2.0       SF  28.0    6-8   226.0       NaN   2050000.0
451   Chris Johnson  Utah Jazz    23.0       SF  26.0    6-6   206.0    Dayton    981348.0
452      Trey Lyles  Utah Jazz    41.0       PF  20.0   6-10   234.0  Kentucky   2239800.0
453    Shelvin Mack  Utah Jazz     8.0       PG  26.0    6-3   203.0    Butler   2433333.0
454       Raul Neto  Utah Jazz    25.0       PG  24.0    6-1   179.0       NaN    900000.0
455    Tibor Pleiss  Utah Jazz    21.0        C  26.0    7-3   256.0       NaN   2900000.0
456     Jeff Withey  Utah Jazz    24.0        C  26.0    7-0   231.0    Kansas    947276.0
457             NaN        NaN     NaN      NaN   NaN    NaN     NaN       NaN         NaN
```

#### info()

info() 方法返回表格的一些基本信息：

**实例**

```python
import pandas as pd

df = pd.read_csv('nba.csv')

print(df.info())
```

输出结果为：

```python
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 458 entries, 0 to 457          # 行数，458 行，第一行编号为 0
Data columns (total 9 columns):            # 列数，9列
 #   Column    Non-Null Count  Dtype       # 各列的数据类型
---  ------    --------------  -----  
 0   Name      457 non-null    object 
 1   Team      457 non-null    object 
 2   Number    457 non-null    float64
 3   Position  457 non-null    object 
 4   Age       457 non-null    float64
 5   Height    457 non-null    object 
 6   Weight    457 non-null    float64
 7   College   373 non-null    object         # non-null，意思为非空的数据    
 8   Salary    446 non-null    float64
dtypes: float64(4), object(5)                 # 类型
```

non-null 为非空数据，我们可以看到上面的信息中，总共 458 行，College 字段的空值最多。

## 7.Pandas Excel 文件操作

Pandas 提供了丰富的 Excel 文件操作功能，帮助我们方便地读取和写入 `.xls` 和 `.xlsx` 文件，支持多表单、索引、列选择等复杂操作，是数据分析中必备的工具。

| **操作**                    | **方法**               | **说明**                                       |
| :-------------------------- | :--------------------- | :--------------------------------------------- |
| 读取 Excel 文件             | `pd.read_excel()`      | 读取 Excel 文件，返回 DataFrame                |
| 将 DataFrame 写入 Excel     | `DataFrame.to_excel()` | 将 DataFrame 写入 Excel 文件                   |
| 加载 Excel 文件             | `pd.ExcelFile()`       | 加载 Excel 文件并访问多个表单                  |
| 使用 ExcelWriter 写多个表单 | `pd.ExcelWriter()`     | 写入多个 DataFrame 到同一 Excel 文件的不同表单 |

### `pd.read_excel() - 读取 Excel 文件`

pd.read_excel() 方法用于从 Excel 文件中读取数据并加载为 DataFrame。它支持读取 .xls 和 .xlsx 格式的文件。**语法格式如下：**

```python
pandas.read_excel(io, sheet_name=0, *, header=0, names=None, index_col=None, usecols=None, dtype=None, engine=None, converters=None, true_values=None, false_values=None, skiprows=None, nrows=None, na_values=None, keep_default_na=True, na_filter=True, verbose=False, parse_dates=False, date_parser=<no_default>, date_format=None, thousands=None, decimal='.', comment=None, skipfooter=0, storage_options=None, dtype_backend=<no_default>, engine_kwargs=None)
```

**参数说明：**

- `io`：这是必需的参数，指定了要读取的 Excel 文件的路径或文件对象。
- `sheet_name=0`：指定要读取的工作表名称或索引。默认为0，即第一个工作表。
- `header=0`：指定用作列名的行。默认为0，即第一行。
- `names=None`：用于指定列名的列表。如果提供，将覆盖文件中的列名。
- `index_col=None`：指定用作行索引的列。可以是列的名称或数字。
- `usecols=None`：指定要读取的列。可以是列名的列表或列索引的列表。
- `dtype=None`：指定列的数据类型。可以是字典格式，键为列名，值为数据类型。
- `engine=None`：指定解析引擎。默认为`None`，pandas 会自动选择。
- `converters=None`：用于转换数据的函数字典。
- `true_values=None`：指定应该被视为布尔值`True`的值。
- `false_values=None`：指定应该被视为布尔值`False`的值。
- `skiprows=None`：指定要跳过的行数或要跳过的行的列表。
- `nrows=None`：指定要读取的行数。
- `na_values=None`：指定应该被视为缺失值的值。
- `keep_default_na=True`：指定是否要将默认的缺失值（例如`NaN`）解析为`NA`。
- `na_filter=True`：指定是否要将数据转换为`NA`。
- `verbose=False`：指定是否要输出详细的进度信息。
- `parse_dates=False`：指定是否要解析日期。
- `date_parser=<no_default>`：用于解析日期的函数。
- `date_format=None`：指定日期的格式。
- `thousands=None`：指定千位分隔符。
- `decimal='.'`：指定小数点字符。
- `comment=None`：指定注释字符。
- `skipfooter=0`：指定要跳过的文件末尾的行数。
- `storage_options=None`：用于云存储的参数字典。
- `dtype_backend=<no_default>`：指定数据类型后端。
- `engine_kwargs=None`：传递给引擎的额外参数字典。

本文以 [runoob_pandas_data.xlsx](https://static.jyshare.com/download/runoob_pandas_data.xlsx) 为例，你可以[下载 runoob_pandas_data.xlsx](https://static.jyshare.com/download/runoob_pandas_data.xlsx) 来测试。

**实例**

```python
import pandas as pd

# 读取 data.xlsx 文件
df = pd.read_excel('runoob_pandas_data.xlsx')

# 打印读取的 DataFrame
print(df)
```

输出结果为：

```python
  表格 1 Unnamed: 1   Unnamed: 2

0     Name        Age         City
1    Alice         25     New York
2      Bob         30  Los Angeles
3  Charlie         35      Chicago
```

read_excel 默认读取第一个表单（sheet_name=0），假设 data.xlsx 文件中只有一个表单，读取后的数据会存储在一个 DataFrame 中。

如果 data.xlsx 文件中有多个表单，可以通过指定 sheet_name 来读取特定表单的数据，例如 **pd.read_excel('data.xlsx', sheet_name='Sheet1')**。

**实例**

```python
import pandas as pd

# 读取默认的第一个表单
df = pd.read_excel('data.xlsx')
print(df)

# 读取指定表单的内容（表单名称）
df = pd.read_excel('data.xlsx', sheet_name='Sheet1')
print(df)

# 读取多个表单，返回一个字典
dfs = pd.read_excel('data.xlsx', sheet_name=['Sheet1', 'Sheet2'])
print(dfs)

# 自定义列名并跳过前两行
df = pd.read_excel('data.xlsx', header=None, names=['A', 'B', 'C'], skiprows=2)
print(df)
```

**DataFrame.to_excel() - 将 DataFrame 写入 Excel 文件**

`to_excel()` 方法用于将 DataFrame 写入 Excel 文件，支持 `.xls` 和 `.xlsx` 格式。

**语法格式如下：**

```python
DataFrame.to_excel(excel_writer, *, sheet_name='Sheet1', na_rep='', float_format=None, columns=None, header=True, index=True, index_label=None, startrow=0, startcol=0, engine=None, merge_cells=True, inf_rep='inf', freeze_panes=None, storage_options=None, engine_kwargs=None)
```

**参数说明：**

- `excel_writer`：这是必需的参数，指定了要写入的 Excel 文件路径或文件对象。
- `sheet_name='Sheet1'`：指定写入的工作表名称，默认为 `'Sheet1'`。
- `na_rep=''`：指定在 Excel 文件中表示缺失值（NaN）的字符串，默认为空字符串。
- `float_format=None`：指定浮点数的格式。如果为 `None`，则使用 Excel 的默认格式。
- `columns=None`：指定要写入的列。如果为 `None`，则写入所有列。
- `header=True`：指定是否写入列名作为第一行。如果为 `False`，则不写入列名。
- `index=True`：指定是否写入索引作为第一列。如果为 `False`，则不写入索引。
- `index_label=None`：指定索引列的标签。如果为 `None`，则不写入索引标签。
- `startrow=0`：指定开始写入的行号，默认从第0行开始。
- `startcol=0`：指定开始写入的列号，默认从第0列开始。
- `engine=None`：指定写入 Excel 文件时使用的引擎，默认为 `None`，pandas 会自动选择。
- `merge_cells=True`：指定是否合并单元格。如果为 `True`，则合并具有相同值的单元格。
- `inf_rep='inf'`：指定在 Excel 文件中表示无穷大值的字符串，默认为 `'inf'`。
- `freeze_panes=None`：指定冻结窗格的位置。如果为 `None`，则不冻结窗格。
- `storage_options=None`：用于云存储的参数字典。
- `engine_kwargs=None`：传递给引擎的额外参数字典。

**ExcelFile - 加载 Excel 文件**

`ExcelFile` 是一个用于读取 Excel 文件的类，它可以处理多个表单，并在不重新打开文件的情况下访问其中的数据。

**语法格式如下：**

```python
excel_file = pd.ExcelFile('data.xlsx')
```

**实例**

```python
import pandas as pd

# 使用 ExcelFile 加载 Excel 文件
excel_file = pd.ExcelFile('data.xlsx')

# 查看所有表单的名称
print(excel_file.sheet_names)

# 读取指定的表单
df = excel_file.parse('Sheet1')
print(df)

# 关闭文件
excel_file.close()
```

**ExcelWriter - 写入 Excel 文件**

ExcelWriter 是 pandas 提供的一个类，用于将 DataFrame 或 Series 对象写入 Excel 文件。使用 ExcelWriter，你可以在一个 Excel 文件中写入多个工作表，并且可以更灵活地控制写入过程。

**语法格式如下：**

```python
pandas.ExcelWriter(path, engine=None, date_format=None, datetime_format=None, mode='w', storage_options=None, if_sheet_exists=None, engine_kwargs=None)
```

参数说明：

- `path`：这是必需的参数，指定了要写入的 Excel 文件的路径、URL 或文件对象。可以是本地文件路径、远程存储路径（如 S3）、URL 链接或已打开的文件对象。
- `engine`：这是一个可选参数，用于指定写入 Excel 文件的引擎。如果为 `None`，则 pandas 会自动选择一个可用的引擎（默认优先选择 `openpyxl`，如果不可用则选择其他可用引擎）。常见的引擎包括 `'openpyxl'`（用于 `.xlsx` 文件）、`'xlsxwriter'`（提供高级格式化和图表功能）、`'odf'`（用于 OpenDocument 格式如 `.ods`）等。
- `date_format`：这是一个可选参数，指定写入 Excel 文件中日期的格式字符串，例如 `"YYYY-MM-DD"`。
- `datetime_format`：这是一个可选参数，指定写入 Excel 文件中日期时间对象的格式字符串，例如 `"YYYY-MM-DD HH:MM:SS"`。
- `mode`：这是一个可选参数，默认为 `'w'`，表示写入模式。如果设置为 `'a'`，则表示追加模式，向现有文件中添加数据（仅支持部分引擎，如 `openpyxl`）。
- `storage_options`：这是一个可选参数，用于指定与存储后端连接的额外选项，例如认证信息、访问权限等，适用于写入远程存储（如 S3、GCS）。
- `if_sheet_exists`：这是一个可选参数，默认为 `'error'`，指定如果工作表已经存在时的行为。选项包括 `'error'`（抛出错误）、`'new'`（创建一个新工作表）、`'replace'`（替换现有工作表的内容）、`'overlay'`（在现有工作表上覆盖写入）。
- `engine_kwargs`：这是一个可选参数，用于传递给引擎的其他关键字参数。这些参数会传递给相应引擎的函数，例如 `xlsxwriter.Workbook(file, **engine_kwargs)` 或 `openpyxl.Workbook(**engine_kwargs)` 等。

**创建 ExcelWriter 对象：**

**实例**

```python
with ExcelWriter('output.xlsx') as writer:
  df.to_excel(writer, sheet_name='Sheet1')
```

这里，ExcelWriter 被用作上下文管理器，确保文件在操作完成后正确关闭。

**写入多个工作表：**

你可以使用同一个 ExcelWriter 对象将不同的 DataFrame 写入同一个 Excel 文件的不同工作表。

**实例**

```python
df1 = pd.DataFrame([["AAA", "BBB"]], columns=["Spam", "Egg"]) 
df2 = pd.DataFrame([["ABC", "XYZ"]], columns=["Foo", "Bar"]) 
with pd.ExcelWriter("path_to_file.xlsx") as writer:
  df1.to_excel(writer, sheet_name="Sheet1") 
  df2.to_excel(writer, sheet_name="Sheet2")
```

设置日期格式或日期时间格式：

**实例**

```python
from datetime import date, datetime 
df = pd.DataFrame(
  [
    [date(2014, 1, 31), date(1999, 9, 24)],
    [datetime(1998, 5, 26, 23, 33, 4), datetime(2014, 2, 28, 13, 5, 13)],
  ],
  index=["Date", "Datetime"],
  columns=["X", "Y"],
) 
with pd.ExcelWriter(
  "path_to_file.xlsx",
  date_format="YYYY-MM-DD",
  datetime_format="YYYY-MM-DD HH:MM:SS"
) as writer:
  df.to_excel(writer)
```

向现有 Excel 文件追加内容：

**实例**

```python
with pd.ExcelWriter(
    "path_to_file.xlsx", 
    mode="a", 
    engine="openpyxl"
) as writer:
  df.to_excel(writer, sheet_name="Sheet3")
```

使用 if_sheet_exists 参数替换已存在的工作表：

**实例**

```python
with ExcelWriter(
  "path_to_file.xlsx",
  mode="a",
  engine="openpyxl",
  if_sheet_exists="replace",
) as writer:
  df.to_excel(writer, sheet_name="Sheet1")
```

向同一个工作表写入多个 DataFrame，注意 if_sheet_exists 参数需要设置为 overlay：

**实例**

```python
with ExcelWriter("path_to_file.xlsx",
  mode="a",
  engine="openpyxl",
  if_sheet_exists="overlay",
) as writer:
  df1.to_excel(writer, sheet_name="Sheet1")
  df2.to_excel(writer, sheet_name="Sheet1", startcol=3)
```

将 Excel 文件存储在内存中：

**实例**

```python
import io
df = pd.DataFrame([["ABC", "XYZ"]], columns=["Foo", "Bar"])
buffer = io.BytesIO()
with pd.ExcelWriter(buffer) as writer:
  df.to_excel(writer)
```

将 Excel 文件打包到 zip 压缩文件中：

**实例**

```python
import** zipfile 
df = pd.DataFrame([["ABC", "XYZ"]], columns=["Foo", "Bar"]) 
with zipfile.ZipFile("path_to_file.zip", "w") as zf:
  with zf.open("filename.xlsx", "w") as buffer:
    with pd.ExcelWriter(buffer) as writer:
      df.to_excel(writer)
```

向底层引擎传递额外的参数：

**实例**

```python
with pd.ExcelWriter(
  "path_to_file.xlsx",
  engine="xlsxwriter",
  engine_kwargs={"options": {"nan_inf_to_errors": True}}
) as writer:
  df.to_excel(writer)
```

在追加模式下，engine_kwargs 会传递给 openpyxl 的 load_workbook：

**实例**

```python
with pd.ExcelWriter(
  "path_to_file.xlsx",
  engine="openpyxl",
  mode="a",
  engine_kwargs={"keep_vba": True}
) as writer:
  df.to_excel(writer, sheet_name="Sheet2")
```

