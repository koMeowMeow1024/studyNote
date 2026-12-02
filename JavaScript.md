# JavaScript

## JavaScript 教程

![img](https://www.runoob.com/wp-content/uploads/2013/07/js-logo.png)

JavaScript 是 Web 的编程语言。

所有现代的 HTML 页面都可以使用 JavaScript。

JavaScript 非常容易学。

本教程将教你学习从初级到高级 JavaScript 知识。

### JavaScript 在线实例

本教程包含了大量的 JavaScript 实例， 您可以点击 "尝试一下" 来在线查看实例。

**实例**

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>菜鸟教程(runoob.com)</title>
<script>
function displayDate(){
	document.getElementById("demo").innerHTML=Date();
}
</script>
</head>
<body>
<h1>我的第一个 JavaScript 程序</h1>
<p id="demo">这是一个段落</p>
<button type="button" onclick="displayDate()">显示日期</button>
</body>
</html>


### 为什么学习 JavaScript?

JavaScript 是 web 开发人员必须学习的 3 门语言中的一门：

1. **HTML** 定义了网页的内容
2. **CSS** 描述了网页的布局
3. **JavaScript** 控制了网页的行为

本教程是关于 JavaScript 及介绍 JavaScript 如何与 HTML 和 CSS 一起工作。



### 谁适合阅读本教程?

1. 如果您想学习 JavaScript，您可以学习本教程：

了解 JavaScript 是如何与 HTML 和 CSS 一起工作的。

2. 如果在此之前您已经使用过 JavaScript，您也可以阅读本教程：

JavaScript 一直在升级，所以我们需要时刻了解 JavaScript 的新技术。



### 阅读本教程前，您需要了解的知识：

阅读本教程，您需要有以下基础：

- [HTML 教程](https://www.runoob.com/html/html-tutorial.html)
- [CSS 教程](https://www.runoob.com/css/css-tutorial.html)



### JavaScript 实例

学习 100 多个 JavaScript 实例！

在实例页面中，您可以点击 "尝试一下" 来查看 JavaScript 在线实例。

- [JavaScript 实例](https://www.runoob.com/js/js-examples.html)
- [JavaScript 对象实例](https://www.runoob.com/js/js-ex-objects.html)
- [JavaScript 浏览器支持实例](https://www.runoob.com/js/js-ex-browser.html)
- [JavaScript HTML DOM 实例](https://www.runoob.com/js/js-ex-dom.html)



### JavaScript 测验

在菜鸟教程中测试您的 JavaScript 技能！

[JavaScript 测验](https://www.runoob.com/js/js-quiz.html)



### JavaScript 参考手册

在菜鸟教程中，我们为您提供完整的 JavaScript 对象、浏览器对象、HTML DOM 对象参考手册。

以下手册包含了每个对象、属性、方法的实例。

- [JavaScript 内置对象](https://www.runoob.com/jsref/jsref-tutorial.html)
- [Browser 对象](https://www.runoob.com/jsref/jsref-tutorial.html)
- [HTML DOM 对象](https://www.runoob.com/jsref/jsref-tutorial.html)

### HTML/CSS/JS 在线工具

HTML/CSS/JS 在线工具可以在线编辑 HTML、CSS、JS 代码，并实时查看效果，你也可以将优质代码保存分享：https://www.jyshare.com/front-end/61/

## JavaScript 简介

------

JavaScript 是互联网上最流行的脚本语言，这门语言可用于 HTML 和 web，更可广泛用于服务器、PC、笔记本电脑、平板电脑和智能手机等设备。

------

### JavaScript 是脚本语言

JavaScript 是一种轻量级的编程语言。

JavaScript 是可插入 HTML 页面的编程代码。

JavaScript 插入 HTML 页面后，可由所有的现代浏览器执行。

JavaScript 很容易学习。

------

### 您将学到什么

下面是您将在本教程中学到的主要内容。

------

### JavaScript：直接写入 HTML 输出流

**实例**

```javascript
document.write("<h1>这是一个标题</h1>"); document.write("<p>这是一个段落。</p>");
```

| ![lamp](https://www.runoob.com/images/lamp.jpg) | 您只能在 HTML 输出中使用 document.write。如果您在文档加载后使用该方法，会覆盖整个文档。 |
| ----------------------------------------------- | ------------------------------------------------------------ |
|                                                 |                                                              |

------

### JavaScript：对事件的反应

**实例**

```javascript
<button type="button" onclick="alert('欢迎!')">点我!</button>
```

alert() 函数在 JavaScript 中并不常用，但它对于代码测试非常方便。

onclick 事件只是您即将在本教程中学到的众多事件之一。

------

### JavaScript：改变 HTML 内容

使用 JavaScript 来处理 HTML 内容是非常强大的功能。

**实例**

```javascript
x=document.getElementById("demo");  //查找元素 
x.innerHTML="Hello JavaScript";    //改变内容
```

您会经常看到 **document.getElementById("*****some id*****")**。这个方法是 HTML DOM 中定义的。

DOM (**D**ocument **O**bject **M**odel)（文档对象模型）是用于访问 HTML 元素的正式 W3C 标准。

您将在本教程的多个章节中学到有关 HTML DOM 的知识。

------

### JavaScript：改变 HTML 图像

本例会动态地改变 HTML <image> 的来源（src）：

点亮灯泡

```javascript
<script> function changeImage() {     element=document.getElementById('myimage')     if (element.src.match("bulbon"))     {         element.src="/images/pic_bulboff.gif";     }     else     {         element.src="/images/pic_bulbon.gif";     } } </script> <img id="myimage" onclick="changeImage()" src="/images/pic_bulboff.gif" width="100" height="180">
```

点击以下灯泡查看效果：

![img](https://www.runoob.com/images/pic_bulboff.gif)

点击灯泡就可以打开或关闭这盏灯

> 以上实例中代码 **element.src.match("bulbon")** 的作用意思是：检索 **<img id="myimage" onclick="changeImage()" src="/images/pic_bulboff.gif" width="100" height="180">** 里面 src 属性的值有没有包含 **bulbon** 这个字符串，如果存在字符串 **bulbon**，图片 **src** 更新为 **bulboff.gif**，若匹配不到 **bulbon** 字符串，**src** 则更新为 **bulbon.gif**

JavaScript 能够改变任意 HTML 元素的大多数属性，而不仅仅是图片。

------

### JavaScript：改变 HTML 样式

改变 HTML 元素的样式，属于改变 HTML 属性的变种。

**实例**

```javascript
x=document.getElementById("demo")  //找到元素
x.style.color="#ff0000";           //改变样式
```

### JavaScript：验证输入

JavaScript 常用于验证用户的输入。

**实例**

```javascript
if isNaN(x) {    alert("不是数字"); }
```

以上实例只是普通的验证，如果要在生产环境中使用，需要严格判断，如果输入的空格，或者连续空格 isNaN 是判别不出来的。可以添加正则来判断（后续章节会说明）：

**实例**

```javascript
if(isNaN(x)||x.replace(/(^\s*)|(\s*$)/g,"")==""){    alert("不是数字"); 
}
```



------

### 您知道吗？

| ![lamp](https://www.runoob.com/images/lamp.jpg) | JavaScript 与 Java 是两种完全不同的语言，无论在概念上还是设计上。 Java（由 Sun 发明）是更复杂的编程语言。  ECMA-262 是 JavaScript 标准的官方名称。  JavaScript 由 Brendan Eich 发明。它于 1995 年出现在 Netscape 中（该浏览器已停止更新），并于 1997 年被 ECMA（一个标准协会）采纳。 |
| ----------------------------------------------- | ------------------------------------------------------------ |
|                                                 |                                                              |

------

### ECMAScript 版本

JavaScript 已经由 ECMA（欧洲电脑制造商协会）通过 ECMAScript 实现语言的标准化。

| 年份 | 名称           | 描述                                              |
| :--- | :------------- | :------------------------------------------------ |
| 1997 | ECMAScript 1   | 第一个版本                                        |
| 1998 | ECMAScript 2   | 版本变更                                          |
| 1999 | ECMAScript 3   | 添加正则表达式 添加 try/catch                     |
|      | ECMAScript 4   | 没有发布                                          |
| 2009 | ECMAScript 5   | 添加 "strict mode"，严格模式 添加 JSON 支持       |
| 2011 | ECMAScript 5.1 | 版本变更                                          |
| 2015 | ECMAScript 6   | 添加类和模块                                      |
| 2016 | ECMAScript 7   | 增加指数运算符 (**) 增加 Array.prototype.includes |

> ECMAScript 6 也称为 ECMAScript 2015。
>
> ECMAScript 7 也称为 ECMAScript 2016。

## JavaScript 用法

------

HTML 中的 Javascript 脚本代码必须位于 **<script>** 与 **</script>** 标签之间。

Javascript 脚本代码可被放置在 HTML 页面的 **<body>** 和 **<head>** 部分中。

------

### script 标签

如需在 HTML 页面中插入 JavaScript，请使用 <script> 标签。

<script> 和 </script> 会告诉 JavaScript 在何处开始和结束。

<script> 和 </script> 之间的代码行包含了 JavaScript:

<script> alert("我的第一个 JavaScript"); </script>

您无需理解上面的代码。只需明白，浏览器会解释并执行位于 <script> 和 </script>之间的 JavaScript 代码 

| ![lamp](https://www.runoob.com/images/lamp.jpg) | 那些老旧的实例可能会在 <script> 标签中使用 type="text/javascript"。现在已经不必这样做了。JavaScript 是所有现代浏览器以及 HTML5 中的默认脚本语言。 |
| ----------------------------------------------- | ------------------------------------------------------------ |
|                                                 |                                                              |



------

### body 中的 JavaScript

在本例中，JavaScript 会在页面加载时向 HTML 的 <body> 写文本：

**实例**

```javascript
<!DOCTYPE html> 
    <html>
    <body> . . 
        <script> 
            document.write("<h1>这是一个标题</h1>"); 
			document.write("<p>这是一个段落</p>"); 
		</script> 
            . . 
		</body> 
</html>
```

------

### JavaScript 函数和事件

上面例子中的 JavaScript 语句，会在页面加载时执行。

通常，我们需要在某个事件发生时执行代码，比如当用户点击按钮时。

如果我们把 JavaScript 代码放入函数中，就可以在事件发生时调用该函数。

您将在稍后的章节学到更多有关 JavaScript 函数和事件的知识。

------

### 在  head  或者 body 的JavaScript

您可以在 HTML 文档中放入不限数量的脚本。

脚本可位于 HTML 的 <body> 或 <head> 部分中，或者同时存在于两个部分中。

通常的做法是把函数放入 <head> 部分中，或者放在页面底部。这样就可以把它们安置到同一处位置，不会干扰页面的内容。

------

### head 中的 JavaScript 函数

在本例中，我们把一个 JavaScript 函数放置到 HTML 页面的 <head> 部分。

该函数会在点击按钮时被调用：

**实例**

<!DOCTYPE html> <html> <head> <script> function myFunction() {     document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数"; } </script> </head> <body> <h1>我的 Web 页面</h1> <p id="demo">一个段落</p> <button type="button" onclick="myFunction()">尝试一下</button> </body> </html>
### body 中的 JavaScript 函数

在本例中，我们把一个 JavaScript 函数放置到 HTML 页面的 <body> 部分。

该函数会在点击按钮时被调用：

**实例**

<!DOCTYPE html> <html> <body> <h1>我的 Web 页面</h1> <p id="demo">一个段落</p> <button type="button" onclick="myFunction()">尝试一下</button> <script> function myFunction() {    document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数"; } </script> </body> </html>


------

### 外部的 JavaScript

也可以把脚本保存到外部文件中。外部文件通常包含被多个网页使用的代码。

外部 JavaScript 文件的文件扩展名是 .js。

如需使用外部文件，请在 <script> 标签的 "src" 属性中设置该 .js 文件：

**实例**

<!DOCTYPE html> <html> <body> <script src="myScript.js"></script> </body> </html>


你可以将脚本放置于 <head> 或者 <body>中，放在 <script> 标签中的脚本与外部引用的脚本运行效果完全一致。

myScript.js 文件代码如下：

```javascript
function myFunction() {    
	document.getElementById("demo").innerHTML="我的第一个 JavaScript 函数";
    }
```



| ![lamp](https://www.runoob.com/images/lamp.jpg) | 外部脚本不能包含 <script> 标签。 |
| ----------------------------------------------- | -------------------------------- |
|                                                 |                                  |

## JavaScript VScode

在上一章节中我们已经介绍了 JavaScript 基本概念及实例，本章节我们将介绍 JS 代码的编辑器 -- VScode。

VSCode（全称：Visual Studio Code）是一款由微软开发且跨平台的免费源代码编辑器，VSCode 开发环境非常简单易用。

Visual Studio Code 已经内置了对 JavaScript 功能的支持，包括 JavaScript 的智能感知、调试、格式化等功能。

感知功能如下所示：

<video controls="" style="display: block; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; width: 644.438px;"></video>

### 安装 VS Code

VSCode 安装也很简单，打开官网 https://code.visualstudio.com/，下载软件包，一步步安装即可，安装过程注意安装路径设置、环境变量默认自动添加到系统中，勾选以下所有选项：

![img](https://www.runoob.com/wp-content/uploads/2021/08/RM04TZb.png)

VSCode 完整安装教程参考：https://www.runoob.com/vscode/vscode-tutorial.html

------

### 创建一个 JS 代码文件

打开 VScode，然后点击新建文件：

![img](https://www.runoob.com/wp-content/uploads/2021/08/vscode-py-1.jpeg)

点击选择语言：

![img](https://www.runoob.com/wp-content/uploads/2021/08/vscode-py-2.jpg)

在搜索框输入 js，创建 **test.js** 文件：

![img](https://www.runoob.com/wp-content/uploads/2024/04/c54f2a8f6a9b9eaf0f706c477d078204.png)

![img](https://www.runoob.com/wp-content/uploads/2024/04/d79ed689a243326973a6bcf90f26ffbf.png)

输入代码：

```javascript
console.log("Hello, World!");
```

保存 test.js 文件代码，右击文件名，在集成终端执行以下命令：

```javascript
# node test.js
Hello, World!        # 输出结果
```

![img](https://www.runoob.com/wp-content/uploads/2024/04/dc2e7847e58ebc4cbee2876b5b8f8c67.png)

> **node** 是可以运行在 JavaScript 的命令，基于 Chrome V8 引擎的 JavaScript 运行时环境。
>
> 更多 Node.js 内容可以参考：[Node.js 教程](https://www.runoob.com/nodejs/nodejs-tutorial.html)

## JavaScript AI 编程助手

这两年 AI 发展迅猛，作为开发人员，我们总是追求更快、更高效的工作方式，AI 的出现可以说改变了很多人的编程方式。

AI 对我们来说就是一个可靠的编程助手，给我们提供了实时的建议和解决方案，无论是快速修复错误、提升代码质量，或者查找关键文档和资源，AI 作为编程助手都能让你事半功倍。

今天为大家推荐一款适配了 Viusal Studio，VS Code(本文使用)，JetBrains 系列以及 Vim 等多种编译器环境的插件 Fitten Code，Fitten Code 是由非十大模型驱动的 AI 编程助手，它可以自动生成代码，提升开发效率，帮您调试 Bug，节省您的时间，另外还可以对话聊天，解决您编程碰到的问题。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/image1.png)

上图为 Fitten Code Agent 模式使用 JavaScript 语言生成的可预览可交互的贪吃蛇小游戏，只需要一句话就可以在很短的时间内看到想要的结果。

除此之外，Fitten Code 免费且支持 80 多种语言：Python、C++、Javascript、Typescript、Java 等。

### 安装

如果您已经安装 VS Code 且版本大于等于 1.68.0，请直接跳过此步骤，否则请点击[[下载\]](https://code.visualstudio.com/download)前往官网下载安装VS Code。

打开 VS Code，点击左侧 Extensions（扩展）按钮：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/js/image2.png)

在搜索框中搜索关键字 Fitten Code：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/js/image3.png)

在搜索结果中点击 Install：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/js/image4.png)

登录注册后即可开始使用：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/js/image5.jpg)

### 智能补全

打开代码文件，输入一段代码，Fitten Code 就会为您自动补全代码：

![img](https://static.jyshare.com/images/re/fittencode/202509/js/image6.png)

按下 `tab` 键接受所有补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/js/image7.png)

按下 `Ctrl + →` 键(mac 系统为 `Command + →`)接收单个词补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/js/image8.png)

按下 `Esc` 键取消补全建议

代码智能补全分为三种：普通补全、整项目感知补全、编辑式补全。

具体更详细的补全用法的技巧可详见以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



### Agent 自主编程智能体

自主编程智能体具备强大的主动执行能力：

- 根据任务需求智能调用工具，主动分析背景信息；
- 自主拆解复杂问题，通过多步骤迭代精准完成任务；
- 显著提升编程自动化效率与精细度。

在使用该功能时，只需要输入需要完成的开发任务，例如"将此 js 函数拆分成多个 js 文件并放入当前文件夹下"、"修改此对象，将其封装为类"等，智能体就可以根据任务调用不同工具逐步完成开发任务。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/agent%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95.jpg)

在 Agent 执行的过程中，涉及到创建和修改文件、执行终端命令的操作时，点击"同意"或"拒绝"即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/%E5%90%8C%E6%84%8F%E6%88%96%E6%8B%92%E7%BB%9D.jpg)

需要和智能体结束对话时，点击右上角菜单中的："回到首页" 即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/%E5%9B%9E%E5%88%B0%E9%A6%96%E9%A1%B5.jpg)

更多关于 Agent 的使用技巧和方法可以参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



#### 添加 Rules

在开发程序时，用户项目往往有着各种各样的要求，例如 `统一使用两个空格缩进而不是四个空格`、`一律使用 const 和 let`、`优先使用数组的高阶迭代方法而不是传统for循环` 等等要求，如果 Agent 不知道用户项目定制化的特殊要求，用户可以将这些要求写入规则文件，进而增强 Agent 的代码生成规范和行为规范。

例如：在 Rules 中添加项目的背景介绍和技术栈，Agent 在执行文件创建、重命名时能够更加符合项目规范。或者在 Rules 中添加代码风格要求、Agent 在生成代码时能够更加定制化。您甚至可以告诉 Agent、每次在执行任务前都先阅读一遍指定目录下的所有 README 文档，进而更改 Agent 的行为。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/%E6%B7%BB%E5%8A%A0rules%E6%96%B9%E6%B3%95.png)

添加 rules 后，会自动出现 Rules 文件编辑界面，在此处写入文字，每次调用 Agent 智能体时，智能体将自动读取已写好的 rules 文件。进而增强对当前整个项目的理解能力，生成更规范、符合项目要求的代码和回答。

更多关于 rules 的使用方法可以参考如下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114628600270868&amp;bvid=BV1jJTszwE28&amp;cid=30301294053&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



#### 添加 MCP

用户可以使用 MCP 功能来给 Agent 增加额外的自定义工具。例如"Excel 读取工具"、"github 服务"、"bing 搜索服务"等。使得 Agent 具有自动操作并修改 Excel 等非代码文件的能力、自动调研开源框架和新技术栈的能力、联网搜索某新概念的能力等等。

关于 MCP 的详细使用方法、以及实战技巧可参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114992682637607&amp;bvid=BV1hztmzuELp&amp;cid=31567120097&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



通过 MCP 和 Rules 的组合使用，可以极大地提高 Agent 的能力，使得 Agent 能够像一个智能助手一样完成庞大项目的功能开发任务。

### AI 问答

#### 基础用法

点击首页左下角的 Chat 模式，开始进行对话。

![img](https://static.jyshare.com/images/re/fittencode/202509/js/chat%E6%A8%A1%E5%BC%8F.jpg)

当用户选中文件中的代码段再进行对话时，Fitten Code 会自动引用用户所选中的代码段，此时可直接针对选中代码段进行问询等操作。

#### 右键代码快速询问

用户可能选中代码后经常会进行一些高频的提问，例如"这段代码是什么意思"、"帮我给这段代码添加注释"、"帮我优化这段代码"等等。因此用户可以直接通过选中代码后右键，找到 FittenCode 右键选项点击即可立刻调用 FittenCode 智能对话。

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/js/%E5%8F%B3%E9%94%AE%E8%8F%9C%E5%8D%95.png)

通过这些常用对话的右键快速调用，可以极大地提高开发效率。

#### 常用语快速输入

Fitten Code 对话框中具有一项特色功能：常用语，它可以让用户快速地在对话框中输入用户经常重复输入的内容，进而构建一个更加强效的提示词、更加全面的上下文环境。

具体关于常用语的实战技巧可以观看如下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114652373587528&amp;bvid=BV12iTez3E9U&amp;cid=30402152983&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 250, 248); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



### 常见问题

如果 VSCode 远程服务器 remote 无法连接外网时，请点击左下角 `⚙` 按钮，再点击设置：

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/js/image29.png)

然后在设置页面点击右上角 \"打开设置(JSON)\":

![IMG_278](https://static.jyshare.com/images/re/fittencode/202509/js/image30.png)

最后只需在在弹出的 settings.json 文件中添加以下内容即可:

```
"remote.extensionKind": { "FittenTech.Fitten-Code": ["ui"] }
```

![IMG_279](https://static.jyshare.com/images/re/fittencode/202509/js/image31.png)

更多内容参考官网：https://code.fittentech.com/

支持以下 4 种编辑器与开发环境：

- [VS Code](https://code.fittentech.com/desc-vscode)：本文会详细介绍
- [JetBrains IDE 系列（包括 PyCharm）](https://code.fittentech.com/tutor_jetbrains_zh#1)
- [Visual Studio](https://code.fittentech.com/tutor_vs_zh#1)：本文会详细介绍
- [Vim](https://code.fittentech.com/tutor_vim_zh#1)

## Chrome 浏览器中执行 JavaScript

本章节为大家介绍如何在 Chrome 浏览器上进行 JavaScript 代码的运行与调试。

Chrome 是由 Google 开发的免费网页浏览器，对于前端开发来说（尤其是调试代码）非常方便。

Chrome 官网地址：https://www.google.com/intl/zh-CN/chrome/。

我们在 Chrome 浏览器中可以通过按下 **F12** 按钮或者右击页面，选择**"检查"**来开启开发者工具。

![img](https://www.runoob.com/wp-content/uploads/2020/11/2FC7724A-4281-41C0-94F5-0DAE2D9D7C14.jpg)

也可以在右上角菜单栏选择 **"更多工具"=》"开发者工具"** 来开启：

![img](https://www.runoob.com/wp-content/uploads/2020/11/62B70027-DD24-4F04-8040-2DB58D1EDCFC.jpg)

### 1、Console 窗口调试 JavaScript 代码

打开开发者工具后，我们可以在 Console 窗口调试 JavaScript代码，如下图：

![img](https://www.runoob.com/wp-content/uploads/2020/11/93B1E50A-D2D9-4FB4-B458-D50045FDE599.jpg)

上图中我们在 **>** 符号后输入我们要执行的代码 **console.log("runoob")**，按回车后执行。

我们也可以在其他地方复制一段代码过来执行，比如复制以下代码到 Console 窗口，按回车执行：

```javascript
console.log("runoob-1")
console.log("runoob-2")
```

![img](https://www.runoob.com/wp-content/uploads/2020/11/3F6D97EB-2E51-47AA-919D-79EE62DC14DA.jpg)

清空 Console 窗口到内容可以按以下按钮：

![img](https://www.runoob.com/wp-content/uploads/2020/11/C1A3FF50-1C1C-463E-B12C-D7D8735F6844.jpg)

------

### 2、Chrome snippets 小脚本

我们也可以在 Chrome 浏览器中创建一个脚本来执行，在开发者工具中点击 Sources 面板，选择 Snippets 选项卡，在导航器中右击鼠标，然后选择 Create new snippet 来新建一个脚本文件：

![img](https://www.runoob.com/wp-content/uploads/2020/11/8C18C75F-6C15-4B7F-8C66-122D1D23C14E.jpg)

如果你没看到 Snippets ，可以点下面板上到 **>>** 就能看到了。

![img](https://www.runoob.com/wp-content/uploads/2020/11/9F5F8D84-9C0D-4F6B-98AF-8B9349118297.jpg)

点击 Create new snippet 后，会自动创建一个文件，你只需在右侧窗口输入以下代码，然后按 Command+S（Mac）或 Ctrl+S（Windows 和 Linux）保存更改即可。

```javascript
console.log("runoob-1")
console.log("runoob-2")
```

保存后，右击文件名，选择 "Run" 执行代码：

![img](https://www.runoob.com/wp-content/uploads/2020/11/0DBBF606-1F97-4861-B690-1DBED83A0E5E.jpg)

## JavaScript 输出

------

JavaScript 没有任何打印或者输出的函数。

### JavaScript 显示数据

JavaScript 可以通过不同的方式来输出数据：

- 使用 **window.alert()** 弹出警告框。
- 使用 **document.write()** 方法将内容写到 HTML 文档中。
- 使用 **innerHTML** 写入到 HTML 元素。
- 使用 **console.log()** 写入到浏览器的控制台。

------

### 使用 window.alert()

你可以弹出警告框来显示数据：

**实例**

```html
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个页面</h1>
<p>我的第一个段落。</p>

<script>
window.alert(5 + 6);
</script>

</body>
</html>
```

------

### 操作 HTML 元素

如需从 JavaScript 访问某个 HTML 元素，您可以使用 document.getElementById(*id*) 方法。



请使用 "id" 属性来标识 HTML 元素，并 innerHTML 来获取或插入元素内容：

**实例**

```html
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p id="demo">我的第一个段落</p>

<script>
document.getElementById("demo").innerHTML = "段落已修改。";
</script>

</body>
</html>
```

以上 JavaScript 语句（在 <script> 标签中）可以在 web 浏览器中执行：

**document.getElementById("demo")** 是使用 id 属性来查找 HTML 元素的 JavaScript 代码 。

**innerHTML = "段落已修改。"** 是用于修改元素的 HTML 内容(innerHTML)的 JavaScript 代码。

------

**在本教程中**

在大多数情况下，在本教程中，我们将使用上面描述的方法来输出：

上面的例子直接把 id="demo" 的 <p> 元素写到 HTML 文档输出中：

------

### 写到 HTML 文档

出于测试目的，您可以将JavaScript直接写在HTML 文档中：

**实例**

```html
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p>我的第一个段落。</p>

<script>
document.write(Date());
</script>

</body>
</html>
```

| ![Note](https://www.runoob.com/images/lamp.jpg) | 使用 document.write() 可以向文档写入内容。如果在文档已完成加载后执行 document.write，整个 HTML 页面将被覆盖。 |
| ----------------------------------------------- | ------------------------------------------------------------ |
|                                                 |                                                              |



**实例**

```html
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<p>我的第一个段落。</p>

<button onclick="myFunction()">点我</button>

<script>
function myFunction() {
  document.write(Date());
}
</script>

</body>
</html>
```

### 写到控制台

如果您的浏览器支持调试，你可以使用 **console.log()** 方法在浏览器中显示 JavaScript 值。

浏览器中使用 F12 来启用调试模式， 在调试窗口中点击 "Console" 菜单。

**实例**

```javascript
<!DOCTYPE html>
<html>
<body>

<h1>我的第一个 Web 页面</h1>

<script>
a = 5;
b = 6;
c = a + b;
console.log(c);
</script>

</body>
</html>
```



实例 console 截图：

![img](https://www.runoob.com/wp-content/uploads/2013/08/console-log.jpg)

------

程序中调试是测试，查找及减少 bug(错误)的过程。

## JavaScript 语法

------

JavaScript 是一个程序语言。语法规则定义了语言结构。

------

### JavaScript 语法

JavaScript 是一个脚本语言。

它是一个轻量级，但功能强大的编程语言。

------

### JavaScript 字面量

在编程语言中，一般固定值称为字面量，如 3.14。

**数字（Number）字面量** 可以是整数或者是小数，或者是科学计数(e)。

```javascript
3.14

1001

123e5
```

**字符串（String）字面量** 可以使用单引号或双引号:

```javascript
"John Doe"

'John Doe'
```

**表达式字面量** 用于计算：

```javascript
5 + 6

5 * 10
```

**数组（Array）字面量** 定义一个数组：

```javascript
[40, 100, 1, 5, 25, 10]
```

**对象（Object）字面量** 定义一个对象：

```javascript
{firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"}
```

**函数（Function）字面量** 定义一个函数：

```javascript
function myFunction(a, b) { return a * b;}
```

------

### JavaScript 变量

在编程语言中，变量用于存储数据值。

JavaScript 使用关键字 **var** 来定义变量， 使用等号来为变量赋值：

```javascript
var x, length

x = 5

length = 6
```

变量可以通过变量名访问。在指令式语言中，变量通常是可变的。字面量是一个恒定的值。



| ![Note](https://www.runoob.com/images/lamp.jpg) | 变量是一个**名称**。字面量是一个**值**。 |
| ----------------------------------------------- | ---------------------------------------- |
|                                                 |                                          |

------

### JavaScript 操作符

JavaScript使用 **算术运算符** 来计算值:

```javascript
(5 + 6) * 10
```

JavaScript使用**赋值运算符**给变量赋值：

```javascript
x = 5
y = 6
z = (x + y) * 10
```

JavaScript语言有多种类型的运算符：

| 类型                   | 实例      | 描述                   |
| :--------------------- | :-------- | :--------------------- |
| 赋值，算术和位运算符   | = + - * / | 在 JS 运算符中描述     |
| 条件，比较及逻辑运算符 | == != < > | 在 JS 比较运算符中描述 |



------

### JavaScript 语句

在 HTML 中，JavaScript 语句用于向浏览器发出命令。

语句是用分号分隔：

```javascript
x = 5 + 6;
y = x * 10;
```

------

### JavaScript 关键字

JavaScript 关键字用于标识要执行的操作。

和其他任何编程语言一样，JavaScript 保留了一些关键字为自己所用。

**var** 关键字告诉浏览器创建一个新的变量：

```javascript
var x = 5 + 6;
var y = x * 10;
```

JavaScript 同样保留了一些关键字，这些关键字在当前的语言版本中并没有使用，但在以后 JavaScript 扩展中会用到。

以下是 JavaScript 中最重要的保留关键字（按字母顺序）：

| abstract | else       | instanceof | super        |
| -------- | ---------- | ---------- | ------------ |
|          |            |            |              |
| boolean  | enum       | int        | switch       |
|          |            |            |              |
| break    | export     | interface  | synchronized |
|          |            |            |              |
| byte     | extends    | let        | this         |
|          |            |            |              |
| case     | false      | long       | throw        |
|          |            |            |              |
| catch    | final      | native     | throws       |
|          |            |            |              |
| char     | finally    | new        | transient    |
|          |            |            |              |
| class    | float      | null       | true         |
|          |            |            |              |
| const    | for        | package    | try          |
|          |            |            |              |
| continue | function   | private    | typeof       |
|          |            |            |              |
| debugger | goto       | protected  | var          |
|          |            |            |              |
| default  | if         | public     | void         |
|          |            |            |              |
| delete   | implements | return     | volatile     |
|          |            |            |              |
| do       | import     | short      | while        |
|          |            |            |              |
| double   | in         | static     | with         |
|          |            |            |              |

------

### JavaScript 注释

不是所有的 JavaScript 语句都是"命令"。双斜杠 **//** 后的内容将会被浏览器忽略：

```javascript
// 我不会执行
```

------

### JavaScript 数据类型

JavaScript 有多种数据类型：数字，字符串，数组，对象等等：

```javascript
var length = 16;                  // Number 通过数字字面量赋值
var points = x * 10;               // Number 通过表达式字面量赋值
var lastName = "Johnson";             // String 通过字符串字面量赋值
var cars = ["Saab", "Volvo", "BMW"];       // Array 通过数组字面量赋值
var person = {firstName:"John", lastName:"Doe"}; // Object 通过对象字面量赋值
```

#### 数据类型的概念

编程语言中，数据类型是一个非常重要的内容。

为了可以操作变量，了解数据类型的概念非常重要。

如果没有使用数据类型，以下实例将无法执行：

16 + "Volvo"

16 加上 "Volvo" 是如何计算呢? 以上会产生一个错误还是输出以下结果呢？

"16Volvo"

你可以在浏览器尝试执行以上代码查看效果。

在接下来的章节中你将学到更多关于数据类型的知识。

------

### JavaScript 函数

JavaScript 语句可以写在函数内，函数可以重复引用：

**引用一个函数** = 调用函数(执行函数内的语句)。

```javascript
function myFunction(a, b) {
  return a * b;                // 返回 a 乘以 b 的结果
}
```

------

### JavaScript 字母大小写

JavaScript 对大小写是敏感的。

当编写 JavaScript 语句时，请留意是否关闭大小写切换键。

函数 **getElementById** 与 **getElementbyID** 是不同的。

同样，变量 **myVariable** 与 **MyVariable** 也是不同的。

------

### JavaScript 字符集

JavaScript 使用 Unicode 字符集。

Unicode 覆盖了所有的字符，包含标点等字符。

如需进一步了解，请学习我们的 [完整 Unicode 参考手册](https://www.runoob.com/charsets/ref-html-utf8.html)。

------

**JavaScript 中，常见的是驼峰法的命名规则，如 lastName (而不是lastname)。**