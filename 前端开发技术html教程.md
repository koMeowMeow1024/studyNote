# 前端开发技术html教程

## 一.HTML 教程

### HTML 教程- (HTML5 标准)

![img](https://www.runoob.com/wp-content/uploads/2013/06/image-icon.png)

超文本标记语言（英语：HyperText Markup Language，简称：HTML）是一种用于创建网页的标准标记语言。

您可以使用 HTML 来建立自己的 WEB 站点，HTML 运行在浏览器上，由浏览器来解析。

在本教程中，您将学习如何使用 HTML 来创建站点。

HTML 很容易学习！相信您能很快学会它！

**HTML 实例**

本教程包含了数百个 HTML 实例。

使用本站的编辑器，您可以轻松实现在线修改 HTML，并查看实例运行结果。

> **注意：**对于中文网页需要使用 **<meta charset="utf-8">** 声明编码，否则会出现乱码。有些浏览器(如 360 浏览器)会设置 GBK 为默认编码，则你需要设置为 **<meta charset="gbk">。**

**实例**

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>菜鸟教程(runoob.com)</title>
</head>
<body>
    <h1>我的第一个标题</h1>
    <p>我的第一个段落。</p>
</body>
</html>

------

### HTML文档的后缀名

- **.html**
- **.htm**

以上两种后缀名没有区别，都可以使用。

[开始学习HTML!](https://www.runoob.com/html/html-intro.html)

### HTML 实例

在 HTML 手册中包含了数百个在线实例，您可以在线编辑并查看运行结果。

[查看 HTML 实例！](https://www.runoob.com/html/html-examples.html)

### HTML 参考手册

在菜鸟教程中，我们提供了完整的 HTML 参考手册，其中包括标签、属性、颜色、实体等等。

[HTML 参考手册](https://www.runoob.com/tags/html-reference.html)

### HTML/CSS/JS 在线工具

HTML/CSS/JS 在线工具可以在线编辑 HTML、CSS、JS 代码，并实时查看效果，你也可以将优质代码保存分享：https://www.jyshare.com/front-end/61

## 二.HTML 简介

**HTML 实例**

```html
<!DOCTYPE html> 
<html> 
    <head> 
        <meta charset="utf-8"> 
        <title>菜鸟教程(runoob.com)</title> 
    </head> 
    <body>  
        <h1>我的第一个标题</h1>  
        <p>我的第一个段落。</p>  
    </body> 
</html>
```

**实例解析**

![img](https://www.runoob.com/wp-content/uploads/2013/06/02A7DD95-22B4-4FB9-B994-DDB5393F7F03.jpg)

![image-20260308091347322](C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260308091347322.png)

- **<!DOCTYPE html>** 声明为 HTML5 文档
- **<html>** 元素是 HTML 页面的根元素
- **<head>** 元素包含了文档的元（meta）数据，如 **<meta charset="utf-8">** 定义网页编码格式为 **utf-8**。
- **<title>** 元素描述了文档的标题
- **<body>** 元素包含了可见的页面内容
- **<h1>** 元素定义一个大标题
- **<p>** 元素定义一个段落

**注：**在浏览器的页面上使用键盘上的 **F12** 按键开启调试模式，就可以看到组成标签。

![img](https://www.runoob.com/wp-content/uploads/2013/06/e71109f9f9773f265d347f270e6cafb2.png)

![image-20260308091518288](C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260308091518288.png)

------

### 什么是 HTML?

HTML 是用来描述网页的一种语言。

- HTML 指的是超文本标记语言: **H**yper**T**ext **M**arkup **L**anguage
- HTML 不是一种编程语言，而是一种**标记**语言
- 标记语言是一套**标记标签** (markup tag)
- HTML 使用标记标签来**描述**网页
- HTML 文档包含了HTML **标签**及**文本**内容
- HTML文档也叫做 **web 页面**

------

### HTML 标签

HTML 标记标签通常被称为 HTML 标签 (HTML tag)。

- HTML 标签是由*尖括号*包围的关键词，比如 <html>
- HTML 标签通常是*成对出现*的，比如 <b> 和 </b>
- 标签对中的第一个标签是*开始标签*，第二个标签是*结束标签*
- 开始和结束标签也被称为*开放标签*和*闭合标签*

**<标签>内容</标签>**

------

### HTML 元素

"HTML 标签" 和 "HTML 元素" 通常都是描述同样的意思.

但是严格来讲, 一个 HTML 元素包含了开始标签与结束标签，如下实例:

HTML 元素:

<p>这是一个段落。</p>

------

### Web 浏览器

Web浏览器（如谷歌浏览器，Internet Explorer，Firefox，Safari）是用于读取HTML文件，并将其作为网页显示。

浏览器并不是直接显示的HTML标签，但可以使用标签来决定如何展现HTML页面的内容给用户：

![image-20260308091652358](C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260308091652358.png)

![img](https://www.runoob.com/wp-content/uploads/2013/06/html-first.png)

------

### HTML 网页结构

下面是一个可视化的HTML页面结构：

<html>

<head>

<title>页面标题</title>

</head>

<body>

<h1>这是一个标题</h1>

<p>这是一个段落。</p>

<p>这是另外一个段落。</p>

</body>

</html>

![image-20260308091820084](C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260308091820084.png)

| 注意 | 只有 <body> 区域 (白色部分) 才会在浏览器中显示。 |
| ---- | ------------------------------------------------ |
|      |                                                  |



------

### HTML版本

从初期的网络诞生后，已经出现了许多HTML版本:

| 版本      | 发布时间 |
| :-------- | :------- |
| HTML      | 1991     |
| HTML+     | 1993     |
| HTML 2.0  | 1995     |
| HTML 3.2  | 1997     |
| HTML 4.01 | 1999     |
| XHTML 1.0 | 2000     |
| HTML5     | 2012     |
| XHTML5    | 2013     |



------

### <!DOCTYPE> 声明

<!DOCTYPE>声明有助于浏览器中正确显示网页。

网络上有很多不同的文件，如果能够正确声明HTML的版本，浏览器就能正确显示网页内容。

doctype 声明是不区分大小写的，以下方式均可：

```html
<!DOCTYPE html>

<!DOCTYPE HTML>

<!doctype html>

<!Doctype Html>
```

------

### 通用声明

#### HTML5

<!DOCTYPE html>

```html
<!DOCTYPE html>
```

#### HTML 4.01

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
```

#### XHTML 1.0

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

查看完整网页声明类型 [DOCTYPE 参考手册](https://www.runoob.com/tags/tag-doctype.html)。

------

### 中文编码

目前在大部分浏览器中，直接输出中文会出现中文乱码的情况，这时候我们就需要在头部将字符声明为 UTF-8 或 GBK。

**HTML 实例**

<!DOCTYPE html> <html> <head> <meta charset="UTF-8"> <title> 页面标题</title> </head> <body>  <h1>我的第一个标题</h1>  <p>我的第一个段落。</p>  </body> </html>

## 三.HTML 编辑器

------

### HTML 编辑器推荐

可以使用专业的 HTML 编辑器来编辑 HTML，菜鸟教程为大家推荐几款常用的编辑器：

- VS Code：https://code.visualstudio.com/
- Qoder：https://qoder.com/
- Trae：https://www.runoob.com/w3cnote/trae-tutorial.html
- Sublime Text：[http://www.sublimetext.com/](https://www.sublimetext.com/)
- 在线编辑器：https://www.jyshare.com/front-end/61/

你可以从以上软件的官网中下载对应的软件，按步骤安装即可。

接下来我们将为大家演示如何使用 VS Code 工具来创建 HTML 文件。

------

### VS Code

Visual Studio Code（简称 VS Code）是一个由微软开发，同时支持 Windows 、 Linux 和 macOS 等操作系统且开放源代码的代码编辑器，编辑器中内置了扩展程序管理的功能。

VS Code 安装教程参考：https://www.runoob.com/vscode/vscode-tutorial.html

### 步骤 1: 新建 HTML 文件

在 VS Code 安装完成后，选择" 文件(F)->新建文件(N) "，在新建的文件中输入以下代码：

**<代码>**

<!DOCTYPE html> <html> <head> <meta charset="utf-8"> <title>菜鸟教程(runoob.com)</title> </head> <body>  <h1>我的第一个标题</h1>  <p>我的第一个段落。</p>  </body> </html>

**<代码>**

![img](https://www.runoob.com/wp-content/uploads/2013/06/EAD13C0B-0BE9-411E-8E2A-23600B0BEF9B.jpg)



### 步骤 2: 另存为 HTML 文件

然后选择" 文件(F)->另存为(A) "，文件名为 runoob.html:

![img](https://www.runoob.com/wp-content/uploads/2013/06/vscode-save.png)

当您保存 HTML 文件时，既可以使用 **.htm** 也可以使用 **.html** 扩展名。两者没有区别，完全根据您的喜好，我建议统一用 **.html**。

在一个容易记忆的文件夹中保存这个文件，比如 **runoob**

### 步骤 3: 在浏览器中运行这个 HTML 文件

然后鼠标右击编辑器上的文件名，选择在默认浏览器打开（也可以其他的浏览器）:

![img](https://www.runoob.com/wp-content/uploads/2013/06/D9121495-3CB2-432F-82BE-6EB8828D0022.jpg)

> **注：**vscode 中使用浏览器打开 html 文件需要 安装 **"open in browser"** 扩展。

运行显示结果类似如下:

![img](https://www.runoob.com/wp-content/uploads/2013/06/html3.jpg)

> VS Code 可以安装 **Live Preview** 插件来实时预览编写的代码：
>
> ![img](https://www.runoob.com/wp-content/uploads/2013/06/vs-0923-1.png)
>
> 在编辑窗口右击鼠标，选择 **Show Preview** 选项：
>
> ![img](https://www.runoob.com/wp-content/uploads/2013/06/vs-0923-2.png)
>
> 显示结果：
>
> ![img](https://www.runoob.com/wp-content/uploads/2013/06/vs-0923-3.png)
>
> 这样我们就可以在编辑代码过程中实时预览到效果了。

## 四.HTML AI 编程助手

AI 技术的飞速发展正在深刻改变开发者的工作方式。在 HTML 网页开发中，我们常常被大量细微却高频的重复操作降低效率。因此，AI 的出现可以改变我们的编程方式与提高效率。

AI 对我们来说就是一个可靠的编程助手，给我们提供了实时的建议和解决方案，无论是根据图片生成前端页面、快速修复错误，或者查找关键文档和资源，AI 作为编程助手都能让你事半功倍。

今天为大家推荐一款 VSCode 的插件 Fitten Code，Fitten Code 是由非十大模型驱动的 AI 编程助手，它可以通过 Agent 智能体自动完成大型项目中的功能、自动生成代码，提升开发效率，帮您调试 Bug，节省您的时间，另外还可以对话聊天，解决您编程碰到的问题。

![img](https://static.jyshare.com/images/re/fittencode/202509/html/image1.png)

以上是使用 Fitten Code 的 Agent 功能实现的后台管理网站页面的效果。只需要输入简单的命令就能轻松搭建复杂且自由的 HTML 结构！

除此之外，Fitten Code 免费且还支持 80 多种语言：Python、C++、Javascript、Typescript、Java 等，能够满足不同身份背景的开发者使用。

目前对于 HTML 语言，Fitten Code 支持在多种文本编辑器或 IDE 上使用，接下来我们来详细看看 VS Code 上的安装与使用：

### 1、安装

如果您已经安装 VS Code 且版本大于等于 1.68.0，请直接跳过此步骤，否则请点击[[下载\]](https://code.visualstudio.com/download)前往官网下载安装 VS Code。

打开 VS Code，点击左侧 Extensions（扩展）按钮：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/html/image2.png)

在搜索框中搜索关键字 Fitten Code：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/html/image3.png)

在搜索结果中点击 Install：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/html/image4.png)

登录注册后即可开始使用：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/html/image5.jpg)

### 2、智能补全

打开代码文件，输入一段代码，Fitten Code 就会为您自动补全代码：

![img](https://static.jyshare.com/images/re/fittencode/202509/html/image6.png)

按下 `tab` 键接受所有补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/html/image7.png)

按下 `Ctrl + →` 键(mac 系统为 `Command + →`)接收单个词补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/html/image8.png)

按下 `Esc` 键取消补全建议

代码智能补全分为三种：普通补全、整项目感知补全、编辑式补全。

具体更详细的补全用法的技巧可详见以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

### 3、Agent 自主编程智能体

自主编程智能体具备强大的主动执行能力：

- 根据任务需求智能调用工具，主动分析背景信息；
- 自主拆解复杂问题，通过多步骤迭代精准完成任务；
- 显著提升编程自动化效率与精细度。

在使用该功能时，用户只需要输入需要完成的开发任务，例如"将顶部导航栏的颜色改为黑色"、"修改按钮将其改为下拉框组件"
等，智能体就可以根据任务调用不同工具，例如："读取文件夹"、"读取文件"、"修改文件"等逐步完成开发任务。

可以使用此 Agent 模式，让其逐渐优化文件夹和代码结构，提高项目的可维护性。

![img](https://static.jyshare.com/images/re/fittencode/202509/html/agent%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95.jpg)

在 Agent 执行的过程中，涉及到创建和修改文件、执行终端命令的操作时，点击"同意"或"拒绝"即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/html/%E5%90%8C%E6%84%8F%E6%88%96%E6%8B%92%E7%BB%9D.jpg)

需要和智能体结束对话时，点击右上角菜单中的："回到首页" 即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/go/%E5%9B%9E%E5%88%B0%E9%A6%96%E9%A1%B5.jpg)

更多关于 Agent 的使用技巧和方法可以参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

#### 添加 Rules

在开发程序时，用户项目往往有着各种各样的要求，例如 `html文件命名统一采用大驼峰`、`必须使用语义化标签，禁止滥用div标签`、`必须在 <head> 中设置正确的 <title> 和 <meta name="description">` 等等要求，如果 Agent 不知道用户项目定制化的特殊要求，用户可以将这些要求写入规则文件，进而增强 Agent 的代码生成规范和行为规范。

例如：在 Rules 中添加项目的背景介绍和技术栈，Agent 在执行文件创建、重命名时能够更加符合项目规范。或者在 Rules 中添加代码风格要求、Agent 在生成代码时能够更加定制化。您甚至可以告诉 Agent、每次在执行任务前都先阅读一遍指定目录下的所有 README 文档，进而更改 Agent 的行为。

![img](https://static.jyshare.com/images/re/fittencode/202509/html/%E6%B7%BB%E5%8A%A0rules%E6%96%B9%E6%B3%95.png)

添加 rules 后，会自动出现 Rules 文件编辑界面，在此处写入文字，每次调用 Agent 智能体时，智能体将自动读取已写好的 rules 文件。进而增强对当前整个项目的理解能力，生成更规范、符合项目要求的代码和回答。

更多关于 rules 的使用方法可以参考如下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114628600270868&amp;bvid=BV1jJTszwE28&amp;cid=30301294053&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

#### 添加 MCP

用户可以使用 MCP 功能来给 Agent 增加额外的自定义工具。例如"Excel 读取工具"、"github 服务"、"bing 搜索服务"等。使得 Agent 具有自动操作并修改 Excel 等非代码文件的能力、自动调研开源框架和新技术栈的能力、联网搜索某新概念的能力等等。

关于 MCP 的详细使用方法、以及实战技巧可参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114992682637607&amp;bvid=BV1hztmzuELp&amp;cid=31567120097&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

通过 MCP 和 Rules 的组合使用，可以极大地提高 Agent 的能力，使得 Agent 能够像一个智能助手一样完成庞大项目的功能开发任务。

### AI 问答

#### 基础用法

点击首页左下角的 Chat 模式，开始进行对话。

![img](https://static.jyshare.com/images/re/fittencode/202509/html/chat%E6%A8%A1%E5%BC%8F.jpg)

当用户选中文件中的代码段再进行对话时，Fitten Code 会自动引用用户所选中的代码段，此时可直接针对该代码段进行问询等操作：

![img](https://static.jyshare.com/images/re/fittencode/202509/html/chat%E6%A8%A1%E5%BC%8F%E9%80%89%E4%B8%AD%E4%BB%A3%E7%A0%81.png)

#### 右键代码快速询问

用户可能选中代码后经常会进行一些高频的提问，例如"这段代码是什么意思"、"帮我给这段代码添加注释"、"帮我优化这段代码"等等。因此用户可以直接通过选中代码后右键，找到 FittenCode 右键选项点击即可立刻调用 FittenCode 智能对话。

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/html/%E5%8F%B3%E9%94%AE%E8%8F%9C%E5%8D%95.png)

通过这些常用对话的右键快速调用，可以极大地提高开发效率。

#### 常用语快速输入

Fitten Code 对话框中具有一项特色功能：常用语，它可以让用户快速地在对话框中输入用户经常重复输入的内容，进而构建一个更加强效的提示词、更加全面的上下文环境。

具体关于常用语的实战技巧可以观看如下视频：



### 常见问题

如果 VSCode 远程服务器 remote 无法连接外网时，请点击左下角 `⚙` 按钮，再点击设置：

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/html/image26.png)

然后在设置页面点击右上角 \"打开设置(JSON)\":

![IMG_278](https://static.jyshare.com/images/re/fittencode/202509/html/image27.png)

最后只需在在弹出的 settings.json 文件中添加以下内容即可:

```
"remote.extensionKind": { "FittenTech.Fitten-Code": ["ui"] }
```

![IMG_279](https://static.jyshare.com/images/re/fittencode/202509/html/image28.png)

更多内容参考官网：https://code.fittentech.com/

支持以下 4 种编辑器与开发环境：

- [VS Code](https://code.fittentech.com/desc-vscode)：本文会详细介绍
- [JetBrains IDE 系列（包括 PyCharm）](https://code.fittentech.com/tutor_jetbrains_zh#1)
- [Visual Studio](https://code.fittentech.com/tutor_vs_zh#1)：本文会详细介绍
- [Vim](https://code.fittentech.com/tutor_vim_zh#1)

## 五.HTML 基础- 4个实例

------

不要担心本章中您还没有学过的例子。

您将在下面的章节中学到它们。

------

### HTML 标题

HTML 标题（Heading）是通过<h1> - <h6> 标签来定义的。

**实例**

```html
<h1>这是一个标题</h1> <h2>这是一个标题</h2> <h3>这是一个标题</h3>
```

------

### HTML 段落

HTML 段落是通过标签 <p> 来定义的。

**实例**

<p>这是一个段落。</p> <p>这是另外一个段落。</p>

------

### HTML 链接

HTML 链接是通过标签 <a> 来定义的。

**实例**

```html
<a href="https://www.runoob.com">这是一个链接</a>
[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_basic_link)
```

**提示:**在 href 属性中指定链接的地址。

(您将在本教程稍后的章节中学习更多有关属性的知识)。

------

### HTML 图像

HTML 图像是通过标签 <img> 来定义的.

**实例**

```html
<img src="/images/logo.png" width="258" height="39" />[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_basic_img)
```

**注意：** 图像的名称和尺寸是以属性的形式提供的。

## 六.HTML 元素

------

HTML 文档由 HTML 元素定义。

------

### HTML 元素

| 开始标签 *             | 元素内容     | 结束标签 * |
| :--------------------- | :----------- | :--------- |
| <p>                    | 这是一个段落 | </p>       |
| <a href="default.htm"> | 这是一个链接 | </a>       |
| <br>                   | 换行         |            |

*****开始标签常被称为**起始标签（opening tag）**，结束标签常称为**闭合标签（closing tag）**。

------

### HTML 元素语法

- HTML 元素以**开始标签**起始
- HTML 元素以**结束标签**终止
- **元素的内容**是开始标签与结束标签之间的内容
- 某些 HTML 元素具有**空内容（empty content）**
- 空元素**在开始标签中进行关闭**（以开始标签的结束而结束）
- 大多数 HTML 元素可拥有**属性**

**注释:** 您将在本教程的下一章中学习更多有关属性的内容。

------

### 嵌套的 HTML 元素

大多数 HTML 元素可以嵌套（HTML 元素可以包含其他 HTML 元素）。

HTML 文档由相互嵌套的 HTML 元素构成。

------

### HTML 文档实例

```html
<!DOCTYPE html>
<html>

<body>
<p>这是第一个段落。</p>
</body>

</html>
```

以上实例包含了三个 HTML 元素。

------

### HTML 实例解析

#### **1.p元素**



<p>这是第一个段落。</p>



这个 <p> 元素定义了 HTML 文档中的一个段落。
这个元素拥有一个开始标签 <p> 以及一个结束标签 </p>.
元素内容是: 这是第一个段落。

#### 2.**body 元素:**

```html
<body>

<p>这是第一个段落。</p>

</body>
```

<body> 元素定义了 HTML 文档的主体。
这个元素拥有一个开始标签 <body> 以及一个结束标签 </body>。
元素内容是另一个 HTML 元素（p 元素）。

#### **3.html 元素：**

```html
<html>

<body>
<p>这是第一个段落。</p>
</body>

</html>
```

<html> 元素定义了整个 HTML 文档。
这个元素拥有一个开始标签 <html> ，以及一个结束标签 </html>.
元素内容是另一个 HTML 元素（body 元素）。

------

**不要忘记结束标签**

即使您忘记了使用结束标签，大多数浏览器也会正确地显示 HTML：

<p>这是一个段落<p>这是一个段落

以上实例在浏览器中也能正常显示，因为关闭标签是可选的。

但不要依赖这种做法。忘记使用结束标签会产生不可预料的结果或错误。

------

### HTML 空元素

没有内容的 HTML 元素被称为空元素。空元素是在开始标签中关闭的。

<br> 就是没有关闭标签的空元素（<br> 标签定义换行）。

在 XHTML、XML 以及未来版本的 HTML 中，所有元素都必须被关闭。

在开始标签中添加斜杠，比如 <br />，是关闭空元素的正确方法，HTML、XHTML 和 XML 都接受这种方式。

即使 <br> 在所有浏览器中都是有效的，但使用 <br /> 其实是更长远的保障。

------

### HTML 提示：使用小写标签

HTML 标签对大小写不敏感：<P> 等同于 <p>。许多网站都使用大写的 HTML 标签。

本教程使用的是小写标签，因为万维网联盟（W3C）在 HTML 4 中**推荐**使用小写，而在未来 (X)HTML 版本中**强制**使用小写。

## 七.HTML 属性

------

属性是 HTML 元素提供的附加信息。

属性通常出现在 HTML 标签的开始标签中，用于定义元素的行为、样式、内容或其他特性。

属性总是以 **name="value"** 的形式写在标签内，**name** 是属性的名称，**value** 是属性的值。

------

### HTML 属性

- HTML 元素可以设置**属性**
- 属性可以在元素中添加**附加信息**
- 属性一般描述于**开始标签**
- 属性总是以名称/值对的形式出现，**比如：name="value"**。

------

### 属性实例

HTML 链接由 <a> 标签定义。链接的地址在 **href 属性**中指定：

**实例**

```html
<a href="http://www.runoob.com">这是一个链接</a>
```

------

### HTML 属性常用引用属性值

属性值应该始终被包括在引号内。

双引号是最常用的，不过使用单引号也没有问题。

使用双引号：

```
<a href="https://www.runoob.com">Link</a>
```

使用单引号：

```
<a href='https://www.runoob.com'>Link</a>
```

属性值包含引号： [Link](https://www.runoob.com/?q='search')

> ![Remark](https://www.runoob.com/images/lamp.gif)**提示:** 在某些个别的情况下，比如属性值本身就含有双引号，那么您必须使用单引号，例如：
>
> ```
> name='John "ShotGun" Nelson'
> ```
>
> 或者：
>
> ```
> <a href="https://www.runoob.com?q='search'">Link</a>
> ```

------

### HTML 提示：使用小写属性

属性和属性值对大小写不敏感。

不过，万维网联盟在其 HTML 4 推荐标准中推荐小写的属性/属性值。

而新版本的 (X)HTML 要求使用小写属性。

------

### HTML 属性参考手册

查看完整的HTML属性列表: [HTML 标签参考手册](https://www.runoob.com/tags/html-reference.html)。

下面列出了适用于大多数 HTML 元素的属性：

| 属性名        | 适用元素                                          | 说明                                                         |
| :------------ | :------------------------------------------------ | :----------------------------------------------------------- |
| `id`          | 所有元素                                          | 为元素指定唯一的标识符。                                     |
| `class`       | 所有元素                                          | 为元素指定一个或多个类名，用于 CSS 或 JavaScript 选择。      |
| `style`       | 所有元素                                          | 直接在元素上应用 CSS 样式。                                  |
| `title`       | 所有元素                                          | 为元素提供额外的提示信息，通常在鼠标悬停时显示。             |
| `data-*`      | 所有元素                                          | 用于存储自定义数据，通常通过 JavaScript 访问。               |
| `href`        | `<a>`, `<link>`                                   | 指定链接的目标 URL。                                         |
| `src`         | `<img>`, `<script>`, `<iframe>`                   | 指定外部资源（如图片、脚本、框架）的 URL。                   |
| `alt`         | `<img>`                                           | 为图像提供替代文本，当图像无法显示时显示。                   |
| `type`        | `<input>`, `<button>`                             | 指定输入控件的类型（如 `text`, `password`, `checkbox` 等）。 |
| `value`       | `<input>`, `<button>`, `<option>`                 | 指定元素的初始值。                                           |
| `disabled`    | 表单元素                                          | 禁用元素，使其不可交互。                                     |
| `checked`     | `<input type="checkbox">`, `<input type="radio">` | 指定复选框或单选按钮是否被选中。                             |
| `placeholder` | `<input>`, `<textarea>`                           | 在输入框中显示提示文本。                                     |
| `target`      | `<a>`, `<form>`                                   | 指定链接或表单提交的目标窗口或框架（如 `_blank` 表示新标签页）。 |
| `readonly`    | 表单元素                                          | 使输入框只读。                                               |
| `required`    | 表单元素                                          | 指定输入字段为必填项。                                       |
| `autoplay`    | `<audio>`, `<video>`                              | 自动播放媒体。                                               |
| `onclick`     | 所有元素                                          | 当用户点击元素时触发 JavaScript 事件。                       |
| `onmouseover` | 所有元素                                          | 当用户将鼠标悬停在元素上时触发 JavaScript 事件。             |
| `onchange`    | 表单元素                                          | 当元素的值发生变化时触发 JavaScript 事件。                   |

#### 全局属性

全局属性是所有 HTML 元素都可以使用的属性。

**id**：为元素指定唯一的标识符。

```
<div id="header">This is the header</div>
```

**class**：为元素指定一个或多个类名，用于 CSS 或 JavaScript 选择。

```
<p class="text highlight">This is a highlighted text.</p>
```

**style**：用于直接在元素上应用 CSS 样式。

```
<p style="color: blue; font-size: 14px;">This is a styled paragraph.</p>
```

**title**：为元素提供额外的提示信息，通常在鼠标悬停时显示。

```
<abbr title="HyperText Markup Language">HTML</abbr>
```

**data-\***：用于存储自定义数据，通常通过 JavaScript 访问。

```
<div data-user-id="12345">User Info</div>
```

#### 特定元素的属性

某些属性仅适用于特定的 HTML 元素。

**`href`**（用于 `<a>` 和 `<link>` 元素）：指定链接的目标 URL。

```
<a href="https://www.example.com">Visit Example</a>
```

**`src`**（用于 `<img>`, `<script>`, `<iframe>` 等元素）：指定外部资源的 URL。

```
<img src="image.jpg" alt="An example image">
```

alt（用于 `<img>` 元素）：为图像提供替代文本，当图像无法显示时显示。

```
<img src="image.jpg" alt="An example image">
```

**`type`**（用于 `<input>` 和 `<button>` 元素）：指定输入控件的类型。

```
<input type="text" placeholder="Enter your name">
```

**`value`**（用于 `<input>`, `<button>`, `<option>` 等元素）：指定元素的初始值。

```
<input type="text" value="Default Value">
```

disabled（用于表单元素）：禁用元素，使其不可交互。

```
<input type="text" disabled>
```

**`checked`**（用于 `<input type="checkbox">` 和 `<input type="radio">`）：指定复选框或单选按钮是否被选中。

```
<input type="checkbox" checked>
```

**`placeholder`**（用于 `<input>` 和 `<textarea>` 元素）：在输入框中显示提示文本。

```
<input type="text" placeholder="Enter your email">
```

**`target`**（用于 `<a>` 和 `<form>` 元素）：指定链接或表单提交的目标窗口或框架。

```
<a href="https://www.example.com" target="_blank">Open in new tab</a>
```

#### 布尔属性

布尔属性是指不需要值的属性，它们的存在即表示 true，不存在则表示 false。

**disabled**：禁用元素。

```
<input type="text" disabled>
```

**readonly**：使输入框只读。

```
<input type="text" readonly>
```

**required**：指定输入字段为必填项。

```
<input type="text" required>
```

**`autoplay`**（用于 `<audio>` 和 `<video>` 元素）：自动播放媒体。

```
<video src="video.mp4" autoplay></video>
```

#### 自定义属性

HTML5 引入了 **data-\*** 属性，允许开发者自定义属性来存储额外的数据。

**data-\***：用于存储自定义数据，通常通过 JavaScript 访问。

```
<div data-user-id="12345" data-role="admin">User Info</div>
```

#### 事件处理属性

HTML 元素可以通过事件处理属性来响应特定的事件，如点击、鼠标悬停等。

**onclick**：当用户点击元素时触发。

```
<button onclick="alert('Button clicked!')">Click Me</button>
```

**onmouseover**：当用户将鼠标悬停在元素上时触发。

```
<div onmouseover="this.style.backgroundColor='yellow'">Hover over me</div>
```

**onchange**：当元素的值发生变化时触发。

```
<input type="text" onchange="alert('Value changed!')">
```

更多标准属性说明： [HTML 标准属性参考手册](https://www.runoob.com/tags/ref-standardattributes.html).

## 八.HTML 标题

------

在 HTML 文档中，标题很重要。

------

### HTML 标题

标题（Heading）是通过 <h1> - <h6> 标签进行定义的。

<h1> 定义最大的标题。 <h6> 定义最小的标题。

**实例**

<h1>这是一个标题。</h1> <h2>这是一个标题。</h2> <h3>这是一个标题。</h3>

**注释:** 浏览器会自动地在标题的前后添加空行。

------

### 标题很重要

请确保将 HTML 标题 标签只用于标题。不要仅仅是为了生成**粗体**或**大号**的文本而使用标题。

搜索引擎使用标题为您的网页的结构和内容编制索引。

因为用户可以通过标题来快速浏览您的网页，所以用标题来呈现文档结构是很重要的。

应该将 h1 用作主标题（最重要的），其后是 h2（次重要的），再其次是 h3，以此类推。

------

### HTML 水平线

<hr> 标签在 HTML 页面中创建水平线。

hr 元素可用于分隔内容。

**实例**

<p>这是一个段落。</p> <hr> <p>这是一个段落。</p> <hr> <p>这是一个段落。</p>

------

### HTML 注释

可以将注释插入 HTML 代码中，这样可以提高其可读性，使代码更易被人理解。浏览器会忽略注释，也不会显示它们。

注释写法如下:

**实例**

```html
<!-- 这是一个注释 -->
```

**注释:** 开始括号之后（左边的括号）需要紧跟一个叹号 **!** (英文标点符号)，结束括号之前（右边的括号）不需要，合理地使用注释可以对未来的代码编辑工作产生帮助。

------

### HTML 提示 - 如何查看源代码

你是否看过一些网页然后惊叹它是如何实现的。

如果您想找到其中的奥秘，只需要单击右键，然后选择"查看源文件"（IE）或"查看页面源代码"（Firefox），其他浏览器的做法也是类似的。这么做会打开一个包含页面 HTML 代码的窗口。

### HTML 标签参考手册

菜鸟教程的标签参考手册提供了有关这些标题及其属性的更多信息。

您将在本教程下面的章节中学到更多有关 HTML 标签和属性的知识。

| 标签                                             | 描述           |
| :----------------------------------------------- | :------------- |
| [](https://www.runoob.com/tags/tag-html.html)    | 定义 HTML 文档 |
| [](https://www.runoob.com/tags/tag-body.html)    | 定义文档的主体 |
| [ - ](https://www.runoob.com/tags/tag-hn.html)   | 定义 HTML 标题 |
| [](https://www.runoob.com/tags/tag-hr.html)      | 定义水平线     |
| [](https://www.runoob.com/tags/tag-comment.html) | 定义注释       |

## 九.HTML 段落

------

HTML 可以将文档分割为若干段落。

------

### HTML 段落

段落是通过 <p> 标签定义的。

**实例**



<p>这是一个段落 </p> <p>这是另一个段落</p>



**注意：**浏览器会自动地在段落的前后添加空行。（</p> 是块级元素）

------

### 不要忘记结束标签

即使忘了使用结束标签，大多数浏览器也会正确地将 HTML 显示出来：

**实例**



<p>这是一个段落 <p>这是另一个段落



上面的例子在大多数浏览器中都没问题，但不要依赖这种做法。忘记使用结束标签会产生意想不到的结果和错误。

**注释:** 在未来的 HTML 版本中，不允许省略结束标签。

------

### HTML 折行

如果您希望在不产生一个新段落的情况下进行换行（新行），请使用 **<br>**br 标签：

**实例**

<p>这个<br>段落<br>演示了分行的效果</p>

<br /> br元素是一个空的 HTML 元素。由于关闭标签没有任何意义，因此它没有结束标签。

------

### HTML 输出- 使用提醒

我们无法确定 HTML 被显示的确切效果。屏幕的大小，以及对窗口的调整都可能导致不同的结果。

对于 HTML，您无法通过在 HTML 代码中添加额外的空格或换行来改变输出的效果。

当显示页面时，浏览器会移除源代码中多余的空格和空行。所有连续的空格或空行都会被算作一个空格。需要注意的是，HTML 代码中的所有连续的空行（换行）也被显示为一个空格。

（这个例子演示了一些 HTML 格式化方面的问题）

**本站实例**

[HTML 段落](https://www.runoob.com/try/try.php?filename=tryhtml_paragraphs1)
如何在浏览器中显示 HTML 段落。

[换行](https://www.runoob.com/try/try.php?filename=tryhtml_paragraphs)
在 HTML 文档中使用换行。

[在 HTML 代码中的排版一首唐诗](https://www.runoob.com/try/try.php?filename=tryhtml_poem)
浏览器在显示 HTML 时，会省略源代码中多余的空白字符（空格或回车等）。

**更多实例**

[更多段落](https://www.runoob.com/try/try.php?filename=tryhtml_paragraphs2)
段落的默认行为。

------

### HTML 标签参考手册

菜鸟教程的标签参考手册提供了有关 HTML 元素及其属性的更多信息。

| 标签                                        | 描述                 |
| :------------------------------------------ | :------------------- |
| [](https://www.runoob.com/tags/tag-p.html)  | 定义一个段落         |
| [](https://www.runoob.com/tags/tag-br.html) | 插入单个折行（换行） |

## 十.HTML 文本格式化

### HTML 文本格式化

**加粗文本**

*斜体文本*

```
电脑自动输出
```

这是 下标 和 上标

------

### HTML 格式化标签

HTML 使用标签 <b>("bold") 与 <i>("italic") 对输出的文本进行格式, 如：**粗体** or *斜体*

这些HTML标签被称为格式化标签（请查看底部完整标签参考手册）。

| **通常标签 <strong> 替换加粗标签 <b> 来使用, <em> 替换 <i>标签使用。**  然而，这些标签的含义是不同的：  <b> 与<i> 定义粗体或斜体文本。  <strong> 或者 <em>意味着你要呈现的文本是重要的，所以要突出显示。现今所有主要浏览器都能渲染各种效果的字体。不过，未来浏览器可能会支持更好的渲染效果。 |
| ------------------------------------------------------------ |
|                                                              |

**在线实例**

[文本格式化](https://www.runoob.com/try/try.php?filename=tryhtml_formattingch)
此例演示如何在一个 HTML 文件中对文本进行格式化

[预格式文本](https://www.runoob.com/try/try.php?filename=tryhtml_pre)
此例演示如何使用 pre 标签对空行和空格进行控制。

["计算机输出"标签](https://www.runoob.com/try/try.php?filename=tryhtml_computeroutput)
此例演示不同的"计算机输出"标签的显示效果。

[地址](https://www.runoob.com/try/try.php?filename=tryhtml_address)
此例演示如何在 HTML 文件中写地址。

[缩写和首字母缩写](https://www.runoob.com/try/try.php?filename=tryhtml_abbr)
此例演示如何实现缩写或首字母缩写。

[文字方向](https://www.runoob.com/try/try.php?filename=tryhtml_bdo)
此例演示如何改变文字的方向。

[块引用](https://www.runoob.com/try/try.php?filename=tryhtml_q)
此例演示如何实现长短不一的引用语。

[删除字效果和插入字效果](https://www.runoob.com/try/try.php?filename=tryhtml_del)
此例演示如何标记删除文本和插入文本。

------

### HTML 文本格式化标签

| 标签                                                     | 描述         |
| :------------------------------------------------------- | :----------- |
| [](https://www.runoob.com/tags/tag-b.html)//*<b>         | 定义粗体文本 |
| [](https://www.runoob.com/tags/tag-em.html)//*<em>       | 定义着重文字 |
| [](https://www.runoob.com/tags/tag-i.html)//*<i>         | 定义斜体字   |
| [](https://www.runoob.com/tags/tag-small.html)<small>    | 定义小号字   |
| [](https://www.runoob.com/tags/tag-strong.html)<strong>  | 定义加重语气 |
| [](https://www.runoob.com/tags/tag-sub.html)<sub>        | 定义下标字   |
| [](https://www.runoob.com/html/m/tags/tag-sup.html)<sup> | 定义上标字   |
| [](https://www.runoob.com/tags/tag-ins.html)<ins>        | 定义插入字   |
| [](https://www.runoob.com/tags/tag-del.html)<del>        | 定义删除字   |

### HTML "计算机输出" 标签

| 标签                                                | 描述               |
| :-------------------------------------------------- | :----------------- |
| [](https://www.runoob.com/tags/tag-code.html)<code> | 定义计算机代码     |
| [](https://www.runoob.com/tags/tag-kbd.html)<kbd>   | 定义键盘码         |
| [](https://www.runoob.com/tags/tag-samp.html)<samp> | 定义计算机代码样本 |
| [](https://www.runoob.com/tags/tag-var.html)<var>   | 定义变量           |
| [](https://www.runoob.com/tags/tag-pre.html)<pre>   | 定义预格式文本     |

### HTML 引文, 引用, 及标签定义

| 标签                                                         | 描述               |
| :----------------------------------------------------------- | :----------------- |
| [](https://www.runoob.com/tags/tag-abbr.html)<abbr>          | 定义缩写           |
| [](https://www.runoob.com/tags/tag-address.html)<address>    | 定义地址           |
| [](https://www.runoob.com/tags/tag-bdo.html)<bdo>            | 定义文字方向       |
| [](https://www.runoob.com/tags/tag-blockquote.html)<blockquote> | 定义长的引用       |
| [](https://www.runoob.com/tags/tag-q.html)<q>                | 定义短的引用语     |
| [](https://www.runoob.com/tags/tag-cite.html)<cite>          | 定义引用、引证     |
| [](https://www.runoob.com/tags/tag-dfn.html)<dfn>            | 定义一个定义项目。 |

## 十一.HTML 链接

------

HTML 链接（Anchor）是网页之间跳转的核心部分。

HTML 使用链接与网络上的另一个文档相连。

HTML中的链接是一种用于在不同网页之间导航的元素。

链接通常用于将一个网页与另一个网页或资源（如文档、图像、音频文件等）相关联。

链接允许用户在浏览网页时单击文本或图像来跳转到其他位置，从而实现网页之间的互联。

HTML 链接 通过 [****](https://www.runoob.com/tags/tag-a.html) 标签创建，通常用于将用户从一个页面导航到另一个页面、从一个部分跳转到页面中的另一个部分、下载文件、打开电子邮件应用程序或执行 JavaScript 函数等。

### 基本语法

```
<a href="URL">链接文本</a>
```

- `<a>` 标签：定义了一个超链接（anchor）。它是 HTML 中用来创建可点击链接的主要标签。
- `href` 属性：指定目标 URL，当点击链接时，浏览器将导航到此 URL。

以下实例演示来如何在 HTML 文档中创建链接：

**实例**

<a href="/index.html">本文本</a> 是一个指向本网站中的一个页面的链接。</p><p><a href="https://www.microsoft.com/">本文本</a> 是一个指向万维网上的页面的链接。</p>

------

### HTML 超链接（链接）

HTML使用标签 **<a>** 来设置超文本链接。

超链接可以是一个字，一个词，或者一组词，也可以是一幅图像，您可以点击这些内容来跳转到新的文档或者当前文档中的某个部分。

当您把鼠标指针移动到网页中的某个链接上时，箭头会变为一只小手。

在标签 **<a>** 中使用了 **href** 属性来描述链接的地址。

默认情况下，链接将以以下形式出现在浏览器中：

- 一个未访问过的链接显示为蓝色字体并带有下划线。
- 访问过的链接显示为紫色并带有下划线。
- 点击链接时，链接显示为红色并带有下划线。

> 注意：如果为这些超链接设置了 CSS 样式，展示样式会根据 CSS 的设定而显示。

------

### HTML 链接属性

href 属性描述了链接的目标。

#### 1、href：定义链接目标。

这是超链接最重要的属性，用来指定链接的目的地，可以是另一个网页、文件、邮件、电话号码或 JavaScript。

**实例**

<a href="https://www.example.com">访问 Example</a>

#### 2、target：定义链接的打开方式。

- `_blank`: 在新窗口或新标签页中打开链接。
- `_self`: 在当前窗口或标签页中打开链接（默认）。
- `_parent`: 在父框架中打开链接。
- `_top`: 在整个窗口中打开链接，取消任何框架。

**实例**

<a href="https://www.example.com" target="_blank" rel="noopener">新窗口打开 Example</a>

#### 3、rel：定义链接与目标页面的关系。

**nofollow**: 表示搜索引擎不应跟踪该链接，常用于外部链接。

**noopener** 和 **noreferrer**: 防止在新标签中打开链接时的安全问题，尤其是使用 **target="_blank"** 时。

- `noopener`: 防止新的浏览上下文（页面）访问`window.opener`属性和`open`方法。
- `noreferrer`: 不发送referer header（即不告诉目标网站你从哪里来的）。
- `noopener noreferrer`: 同时使用`noopener`和`noreferrer`。例子: `<a href="https://www.example.com" rel="noopener noreferrer">安全链接</a>`

**实例**

<a href="https://www.example.com" target="_blank" rel="noopener noreferrer">安全链接</a>

#### 4、download：提示浏览器下载链接目标而不是导航到该目标。

如果指定了文件名，浏览器会提示下载并保存为指定文件名。

例如：

**实例**

<a href="file.pdf" download="example.pdf">下载文件</a>

#### 5、title：定义链接的额外信息，当鼠标悬停在链接上时显示的工具提示。

**实例**

<a href="https://www.example.com" title="访问 Example 网站">访问 Example</a>

#### 6、id：用于链接锚点，通常在同一页面中跳转到某个特定位置。

**实例**

*<!-- 链接到页面中的某个部分 -->*
<**a** href="#section1">跳转到第1部分</**a**>
<**div** id="section1">这是第1部分</**div**>

#### 7、hreflang: 指定链接的目标URL的语言

**实例**

<a href="https://www.example.com/es" hreflang="es">访问西班牙语网站</a>

#### 8、type: 指定链接资源的MIME类型

**实例**

<a href="style.css" type="text/css">样式表</a>

#### 9、class: 用于指定元素的类名（CSS中定义）

**实例**

<a href="https://www.example.com" class="external-link">外部链接</a>

#### 10、style: 直接在元素上定义CSS样式

**实例**

<a href="https://www.example.com" style="color: red;">红色链接</a>

------

**实例**

```
<a href="https://www.runoob.com/">访问菜鸟教程</a>
```

上面这行代码显示为：[访问菜鸟教程](https://www.runoob.com/)

点击这个超链接会把用户带到菜鸟教程的首页。

**提示:** *"链接文本"* 不必一定是文本。图片或其他 HTML 元素都可以成为链接。

**文本链接：**最常见的链接类型是文本链接，它使用 <a> 元素将一段文本转化为可点击的链接，例如：

```
<a href="https://www.example.com">访问示例网站</a>
```

**图像链接：**您还可以使用图像作为链接。在这种情况下，<a> 元素包围着 <img> 元素。例如：

```
<a href="https://www.example.com">
  <img src="example.jpg" alt="示例图片">
</a>
```

**锚点链接：**除了链接到其他网页外，您还可以在同一页面内创建内部链接，这称为锚点链接。要创建锚点链接，需要在目标位置使用 <a> 元素定义一个标记，并使用#符号引用该标记。例如：

```
<a href="#section2">跳转到第二部分</a>
<!-- 在页面中的某个位置 -->
<a name="section2"></a>
```

**下载链接：**如果您希望链接用于下载文件而不是导航到另一个网页，可以使用 download 属性。例如：

```
<a href="document.pdf" download>下载文档</a>
```

------

### HTML 链接 - target 属性

使用 target 属性，你可以定义被链接的文档在何处显示。

下面的这行会在新窗口打开文档：

**实例**

<a href="https://www.runoob.com/" target="_blank" rel="noopener noreferrer">访问网站!</a>

------

### HTML 链接- id 属性

id 属性可用于创建一个 HTML 文档书签。

**提示:** 书签不会以任何特殊方式显示，即在 HTML 页面中是不显示的，所以对于读者来说是隐藏的。

**实例**

在HTML文档中插入ID:

```
<a id="tips">有用的提示部分</a>
```

在HTML文档中创建一个链接到"有用的提示部分(id="tips"）"：

```
<a href="#tips">访问有用的提示部分</a>
```

或者，从另一个页面创建一个链接到"有用的提示部分(id="tips"）"：

```
<a href="https://www.runoob.com/html/html-links.html#tips">
访问有用的提示部分</a>
```

------

### 空链接

以下是常见的几种设置空链接的方法，以及它们之间的区别：

| 方法                        | 作用                       | 是否会跳转 | 场景适用性                   |
| :-------------------------- | :------------------------- | :--------- | :--------------------------- |
| `href="#"`                  | 导航到页面顶部             | 是         | 占位符，捕获点击事件         |
| `href="javascript:void(0)"` | 阻止默认行为，不刷新页面   | 否         | 阻止跳转，配合 JS 使用       |
| `href=""`                   | 刷新当前页面               | 是         | 需要页面刷新时               |
| `href="about:blank"`        | 打开空白页面               | 是         | 新窗口打开空白页面           |
| `role="button"`             | 链接表现为按钮，无默认行为 | 否         | 配合 JS 实现按钮功能，无跳转 |

------

### 基本的注意事项 - 有用的提示

**注释：** 请始终将正斜杠添加到子文件夹。假如这样书写链接：href="https://www.runoob.com/html"，就会向服务器产生两次 HTTP 请求。这是因为服务器会添加正斜杠到这个地址，然后创建一个新的请求，就像这样：href="https://www.runoob.com/html/"。

**更多实例**

[图片链接](https://www.runoob.com/try/try.php?filename=tryhtml_imglink)
如何使用图片链接。

[在当前页面链接到指定位置](https://www.runoob.com/try/try.php?filename=tryhtml_link_locations&basepath=0)
如何使用书签

[跳出框架](https://www.runoob.com/try/try.php?filename=tryhtml_frame_getfree)
本例演示如何跳出框架，假如你的页面被固定在框架之内。

[创建电子邮件链接](https://www.runoob.com/try/try.php?filename=tryhtml_mailto)
本例演示如何链接到一个邮件。（本例在安装邮件客户端程序后才能工作。）

[创建电子邮件链接 2](https://www.runoob.com/try/try.php?filename=tryhtml_mailto2)
本例演示更加复杂的邮件链接。

------

### HTML 链接标签

| 标签                                          | 描述             |
| :-------------------------------------------- | :--------------- |
| [](https://www.runoob.com/tags/tag-a.html)<a> | 定义一个超级链接 |

## 十二.HTML **head标签**

**查看在线实例**

[ - 定义了HTML文档的标题](https://www.runoob.com/try/try.php?filename=tryhtml_title)
使用 <title> 标签定义HTML文档的标题

[ - 定义了所有链接的URL](https://www.runoob.com/try/try.php?filename=tryhtml_base)
使用 <base> 定义页面中所有链接默认的链接目标地址。

<meta> - 提供了HTML文档的meta标记使用 <meta> 元素来描述HTML文档的描述，关键词，作者，字符集等。

------

### HTML head 元素

<head> 元素包含了所有的头部标签元素。在 <head>元素中你可以插入脚本（scripts）, 样式文件（CSS），及各种meta信息。

可以添加在头部区域的元素标签为: <title>, <style>, <meta>, <link>, <script>, <noscript> 和 <base>。

------

### HTML title 元素

<title> 标签定义了不同文档的标题。

<title> 在 HTML/XHTML 文档中是必需的。

<title> 元素:

- 定义了浏览器工具栏的标题
- 当网页添加到收藏夹时，显示在收藏夹中的标题
- 显示在搜索引擎结果页面的标题

一个简单的 HTML 文档:

**实例**

<!DOCTYPE html> <html> <head>  <meta charset="utf-8">  <title>文档标题</title> </head>  <body> 文档内容...... </body>  </html>



------

### HTML base 元素

<base> 标签描述了基本的链接地址/链接目标，该标签作为HTML文档中所有的链接标签的默认链接:

**实例**

<head> <base href="http://www.runoob.com/images/" target="_blank"> </head>

------

### HTML link 元素

<link> 标签定义了文档与外部资源之间的关系。

<link> 标签通常用于链接到样式表:

**实例**

<head> <link rel="stylesheet" type="text/css" href="mystyle.css"> </head>



------

### HTML style 元素

<style> 标签定义了HTML文档的样式文件引用地址.

在<style> 元素中你也可以直接添加样式来渲染 HTML 文档:

**实例**

<head> <style type="text/css"> body {    background-color:yellow; } p {    color:blue } </style> </head>



------

### HTML meta 元素

meta标签描述了一些基本的元数据。

<meta> 标签提供了元数据.元数据也不显示在页面上，但会被浏览器解析。

META 元素通常用于指定网页的描述，关键词，文件的最后修改时间，作者，和其他元数据。

元数据可以使用于浏览器（如何显示内容或重新加载页面），搜索引擎（关键词），或其他Web服务。

<meta> 一般放置于 <head> 区域

**meta 标签- 使用实例**

为搜索引擎定义关键词:

```
<meta name="keywords" content="HTML, CSS, XML, XHTML, JavaScript">
```

为网页定义描述内容:

```
<meta name="description" content="免费 Web & 编程 教程">
```

定义网页作者:

```
<meta name="author" content="Runoob">
```

每30秒钟刷新当前页面:

```
<meta http-equiv="refresh" content="30">
```



------

### HTML script 元素

<script>标签用于加载脚本文件，如： JavaScript。

<script> 元素在以后的章节中会详细描述。

------

### HTML head 头元素

| 标签                                                  | 描述                               |
| :---------------------------------------------------- | :--------------------------------- |
| [](https://www.runoob.com/tags/tag-head.html)head     | 定义了文档的信息                   |
| [](https://www.runoob.com/tags/tag-title.html)title   | 定义了文档的标题                   |
| [](https://www.runoob.com/tags/tag-base.html)base     | 定义了页面链接标签的默认链接地址   |
| [](https://www.runoob.com/tags/tag-link.html)link     | 定义了一个文档和外部资源之间的关系 |
| [](https://www.runoob.com/tags/tag-meta.html)meta     | 定义了HTML文档中的元数据           |
| [](https://www.runoob.com/tags/tag-script.html)script | 定义了客户端的脚本文件             |
| [](https://www.runoob.com/tags/tag-style.html)style   | 定义了HTML文档的样式文件           |

## 十三.HTML 样式- CSS

------

CSS (Cascading Style Sheets) 用于渲染HTML元素标签的样式。

<img src="C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260315085845126.png" alt="image-20260315085845126" style="zoom: 50%;" />

**尝试一下 - 实例**

[HTML使用样式](https://www.runoob.com/try/try.php?filename=tryhtml_style)
本例演示如何使用添加到 <head> 部分的样式信息对 HTML 进行格式化。

[本例演示如何使用样式属性做一个没有下划线的链接。](https://www.runoob.com/try/try.php?filename=tryhtml_linknoline)
如何使用 style 属性制作一个没有下划线的链接。

[链接到一个外部样式表](https://www.runoob.com/try/try.php?filename=tryhtml_link)
本例演示如何 标签链接到一个外部样式表。

------

### 如何使用CSS

CSS 是在 HTML 4 开始使用的,是为了更好的渲染HTML元素而引入的.

CSS 可以通过以下方式添加到HTML中:

- 内联样式- 在HTML元素中使用"style" **属性**
- 内部样式表 -在HTML文档头部 <head> 区域使用<style> **元素** 来包含CSS
- 外部引用 - 使用外部 CSS **文件**

最好的方式是通过外部引用CSS文件.

在本站的HTML教程中我们使用了内联CSS样式来介绍实例，这是为了简化的例子，也使得你能更容易在线编辑代码并在线运行实例。

你可以通过本站的 [CSS 教程](https://www.runoob.com/css/css-tutorial.html) 学习更多的 CSS 知识。

------

### 内联样式

当特殊的样式需要应用到个别元素时，就可以使用内联样式。 使用内联样式的方法是在相关的标签中使用样式属性。样式属性可以包含任何 CSS 属性。以下实例显示出如何改变段落的颜色和左外边距。

```
<p style="color:blue;margin-left:20px;">这是一个段落。</p>
```

学习更多样式，请访问 [CSS 教程](https://www.runoob.com/css/).

------

### HTML样式实例 - 背景颜色

背景色属性（background-color）定义一个元素的背景颜色：

**实例**

<body style="background-color:yellow;"> 

<h2 style="background-color:red;">这是一个标题</h2> 

<p style="background-color:green;">这是一个段落。</p> 
</body>

早期背景色属性（background-color）是使用 bgcolor 属性定义。

[尝试一下: 旧版HTML来设置背景方式](https://www.runoob.com/try/try.php?filename=tryhtml_bodybgcol)

------

### HTML 样式实例 - 字体, 字体颜色 ，字体大小

我们可以使用font-family（字体），color（颜色），和font-size（字体大小）属性来定义字体的样式:

**实例**

```html
<h1 style="font-family:verdana;">一个标题</h1> 
<p style="font-family:arial;color:red;font-size:20px;">一个段落。</p>
```

现在通常使用font-family（字体），color（颜色），和font-size（字体大小）属性来定义文本样式，而不是使用<font>标签。

------

### HTML 样式实例 - 文本对齐方式

使用 text-align（文字对齐）属性指定文本的水平与垂直对齐方式：

**实例**

<h1 style="text-align:center;">居中对齐的标题</h1> <p>这是一个段落。</p>


[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_headeralign)

文本对齐属性 text-align取代了旧标签 <center> 。

[尝试一下](https://www.runoob.com/try/try.php?filename=tryhtml_header)

------

### 内部样式表

当单个文件需要特别样式时，就可以使用内部样式表。你可以在<head> 部分通过 <style>标签定义内部样式表:

```
<head>
<style type="text/css">
body {background-color:yellow;}
p {color:blue;}
</style>
</head>
```

------

### 外部样式表

当样式需要被应用到很多页面的时候，外部样式表将是理想的选择。使用外部样式表，你就可以通过更改一个文件来改变整个站点的外观。

```
<head>
<link rel="stylesheet" type="text/css" href="mystyle.css">
</head>
```

------

### HTML 样式标签

| 标签                                                | 描述             |
| :-------------------------------------------------- | :--------------- |
| [](https://www.runoob.com/tags/tag-style.html)style | 定义文本样式     |
| [](https://www.runoob.com/tags/tag-link.html)link   | 定义资源引用地址 |



------

### 已弃用的标签和属性

在HTML 4, 原来支持定义HTML元素样式的标签和属性已被弃用。这些标签将不支持新版本的HTML标签。

不建议使用的标签有: <font>, <center>, <strike>

不建议使用的属性: color 和 bgcolor.

## 补充：css选择器

CSS选择器是样式应用的基础，掌握常用选择器能精准控制页面元素。以下是按功能分类的常用选择器总结。

---

### 1. 基本选择器

| 选择器           | 语法      | 说明                       | 示例                          |
| ---------------- | --------- | -------------------------- | ----------------------------- |
| **通配符**       | `*`       | 选中所有元素               | `* { margin: 0; }`            |
| **元素（类型）** | `element` | 选中指定标签的所有实例     | `p { color: red; }`           |
| **类**           | `.class`  | 选中所有具有该类的元素     | `.box { border: 1px solid; }` |
| **ID**           | `#id`     | 选中具有该ID的**唯一**元素 | `#header { height: 60px; }`   |

---

### 2. 组合选择器（基于关系）

| 选择器       | 语法    | 说明                         | 示例                          |
| ------------ | ------- | ---------------------------- | ----------------------------- |
| **后代**     | `A B`   | 选中A内部所有B（任意层级）   | `div p` 选中div内所有段落     |
| **子代**     | `A > B` | 选中A的直接子元素B           | `ul > li` 只选中ul下的直接li  |
| **相邻兄弟** | `A + B` | 选中紧跟在A后面的第一个兄弟B | `h2 + p` 选中h2后的第一个段落 |
| **通用兄弟** | `A ~ B` | 选中A后面所有兄弟B（同层级） | `h2 ~ p` 选中h2之后的所有段落 |

---

### 3. 属性选择器

| 选择器         | 语法               | 说明                           | 示例                                   |
| -------------- | ------------------ | ------------------------------ | -------------------------------------- |
| **存在**       | `[attr]`           | 选中具有该属性的元素（不论值） | `[disabled]` 选中所有禁用元素          |
| **等于**       | `[attr="value"]`   | 属性值完全等于value            | `[target="_blank"]` 在新窗口打开的链接 |
| **开头**       | `[attr^="value"]`  | 属性值以value开头              | `a[href^="https"]` 安全链接            |
| **结尾**       | `[attr$="value"]`  | 属性值以value结尾              | `a[href$=".pdf"]` PDF链接              |
| **包含**       | `[attr*="value"]`  | 属性值任意位置包含value        | `img[title*="logo"]` 标题含logo的图片  |
| **连字符**     | `[attr\|="value"]` | 属性值等于value或以value-开头  | `[lang\|="en"]` 匹配en、en-US等        |
| **忽略大小写** | `[attr="value" i]` | 属性值不区分大小写（CSS4）     | `[title*="logo" i]`                    |

---

### 4. 伪类（以冒号 `:` 开头，表示元素的状态或位置）

#### 4.1 动态伪类（用户交互）

| 选择器     | 说明                 | 示例                                        |
| ---------- | -------------------- | ------------------------------------------- |
| `:link`    | 未访问的链接         | `a:link { color: blue; }`                   |
| `:visited` | 已访问的链接         | `a:visited { color: purple; }`              |
| `:hover`   | 鼠标悬停             | `button:hover { background: gray; }`        |
| `:active`  | 激活瞬间（点击时）   | `button:active { transform: scale(0.98); }` |
| `:focus`   | 获得焦点（输入框等） | `input:focus { border: 2px solid blue; }`   |

#### 4.2 结构型伪类

| 选择器               | 说明                     | 示例                              |
| -------------------- | ------------------------ | --------------------------------- |
| `:first-child`       | 父元素的第一个子元素     | `li:first-child`                  |
| `:last-child`        | 父元素的最后一个子元素   | `li:last-child`                   |
| `:nth-child(n)`      | 父元素的第n个子元素      | `tr:nth-child(odd)` 奇数行        |
| `:nth-last-child(n)` | 从后往前第n个子元素      | `li:nth-last-child(2)` 倒数第二个 |
| `:first-of-type`     | 同类型中的第一个         | `p:first-of-type`                 |
| `:last-of-type`      | 同类型中的最后一个       | `p:last-of-type`                  |
| `:nth-of-type(n)`    | 同类型中的第n个          | `p:nth-of-type(2)` 第二个段落     |
| `:only-child`        | 父元素唯一的子元素       | `span:only-child`                 |
| `:only-of-type`      | 父元素中该类型的唯一元素 | `p:only-of-type`                  |
| `:empty`             | 没有子元素和文本         | `div:empty { display: none; }`    |

#### 4.3 表单伪类

| 选择器                        | 说明                | 示例                                              |
| ----------------------------- | ------------------- | ------------------------------------------------- |
| `:enabled`                    | 可用的表单元素      | `input:enabled`                                   |
| `:disabled`                   | 禁用的表单元素      | `button:disabled { opacity: 0.5; }`               |
| `:checked`                    | 选中的单选框/复选框 | `input[type="checkbox"]:checked`                  |
| `:required`                   | 必填项              | `input:required { border-left: 2px solid red; }`  |
| `:optional`                   | 非必填项            | `input:optional { border-left: 2px solid gray; }` |
| `:valid` / `:invalid`         | 根据验证状态        | `input:valid { border-color: green; }`            |
| `:in-range` / `:out-of-range` | 数值在/不在范围内   | `input[type="number"]:out-of-range`               |

#### 4.4 否定伪类

| 选择器           | 说明                       | 示例                                            |
| ---------------- | -------------------------- | ----------------------------------------------- |
| `:not(selector)` | 选中不符合给定选择器的元素 | `.item:not(:last-child)` 除最后一个外的所有item |

#### 4.5 其他常用伪类

| 选择器               | 说明                   | 示例                              |
| -------------------- | ---------------------- | --------------------------------- |
| `:target`            | 当前URL锚点指向的元素  | `:target { background: yellow; }` |
| `:root`              | 文档根元素（`<html>`） | `:root { --main-color: #333; }`   |
| `:lang(language)`    | 指定语言的元素         | `p:lang(fr)` 法语段落             |
| `:is()` / `:where()` | 选择器分组（CSS4）     | `:is(header, main) p` 简化书写    |

---

### 5. 伪元素（以双冒号 `::` 开头，表示元素的特定部分）

| 选择器           | 说明                     | 示例                                   |
| ---------------- | ------------------------ | -------------------------------------- |
| `::before`       | 元素内容前插入生成内容   | `.box::before { content: "★"; }`       |
| `::after`        | 元素内容后插入生成内容   | `.clearfix::after { clear: both; }`    |
| `::first-letter` | 块级元素的首字母         | `p::first-letter { font-size: 200%; }` |
| `::first-line`   | 块级元素的首行           | `p::first-line { font-weight: bold; }` |
| `::selection`    | 用户选中的文本           | `::selection { background: yellow; }`  |
| `::placeholder`  | 输入框的占位文本         | `input::placeholder { color: gray; }`  |
| `::marker`       | 列表项标记（如项目符号） | `li::marker { color: red; }`           |

---

### 6. 选择器列表（分组）

用逗号 `,` 将多个选择器分隔，同时应用相同样式。

```css
h1, h2, .title {
    font-family: Arial, sans-serif;
}
```

---

### 7. 优先级（权重）简述

- **!important** > 行内样式 > ID选择器 > 类/属性/伪类 > 元素/伪元素 > 通配符
- 组合选择器的权重按各部件累加计算。

---

掌握这些选择器，可以应对绝大多数样式需求。实际使用时建议结合浏览器开发者工具调试。

## 十四.HTML 图像

**实例**

### Norwegian Mountain Trip

![Pulpit Rock](https://www.runoob.com/images/pulpit.jpg)



**在线实例**

[插入图像](https://www.runoob.com/try/try.php?filename=tryhtml_images)
本例演示如何在网页中显示图像。

[从不同的位置插入图片](https://www.runoob.com/try/try.php?filename=tryhtml_images2)
本例演示如何将其他文件夹或服务器的图片显示到网页中。

**相对地址**是相对于当前 HTML 文件所在文件夹的位置来写图片路径，比如 `photo.jpg` 表示同一文件夹下的图片，`images/photo.jpg` 表示子文件夹里的图片。这种写法简洁、便于项目整体移动，是开发中最常用的方式。

**绝对地址**则包含了完整的协议和域名（如 `https://example.com/photo.jpg`）或本地盘符（如 `C:\Users\photo.jpg`）。网络绝对地址适合引用外部资源，但依赖对方服务器；本地绝对地址基本不在网页中使用，因为换电脑或上传服务器后就会失效。建议新手练习时统一将图片和网页放在同一个文件夹，直接用文件名引用。

------

### HTML 图像- 图像标签（ <img>）和源属性（Src）

在 HTML 中，图像由<img> 标签定义。

<img> 是空标签，意思是说，它只包含属性，并且没有闭合标签。

要在页面上显示图像，你需要使用源属性（src）。src 指 "source"。源属性的值是图像的 URL 地址。

**定义图像的语法是：**

<img src="url" alt="some_text">

URL 指存储图像的位置。如果名为 "pulpit.jpg" 的图像位于 www.runoob.com 的 images 目录中，那么其 URL 为 [http://www.runoob.com/images/pulpit.jpg](https://www.runoob.com/images/pulpit.jpg)。

浏览器将图像显示在文档中图像标签出现的地方。如果你将图像标签置于两个段落之间，那么浏览器会首先显示第一个段落，然后显示图片，最后显示第二段。

------

### HTML 图像- Alt属性

alt 属性用来为图像定义一串预备的可替换的文本。

替换文本属性的值是用户定义的。

<img src="boat.gif" alt="Big Boat">

在浏览器无法载入图像时，替换文本属性告诉读者她们失去的信息。此时，浏览器将显示这个替代性的文本而不是图像。为页面上的图像都加上替换文本属性是个好习惯，这样有助于更好的显示信息，并且对于那些使用纯文本浏览器的人来说是非常有用的。

------

### HTML 图像- 设置图像的高度与宽度

height（高度） 与 width（宽度）属性用于设置图像的高度与宽度。

属性值默认单位为像素:

<img src="pulpit.jpg" alt="Pulpit rock" width="304" height="228">

**提示:** 指定图像的高度和宽度是一个很好的习惯。如果图像指定了高度宽度，页面加载时就会保留指定的尺寸。如果没有指定图片的大小，加载页面时有可能会破坏HTML页面的整体布局。

------

### 基本的注意事项 - 有用的提示：

**注意:** 假如某个 HTML 文件包含十个图像，那么为了正确显示这个页面，需要加载 11 个文件。加载图片是需要时间的，所以我们的建议是：慎用图片。

**注意:** 加载页面时，要注意插入页面图像的路径，如果不能正确设置图像的位置，浏览器无法加载图片，图像标签就会显示一个破碎的图片。

### 更多实例

[排列图片](https://www.runoob.com/try/try.php?filename=tryhtml_image_align)
本例演示如何在文字中排列图像。

[浮动图像](https://www.runoob.com/try/try.php?filename=tryhtml_image_float)
本例演示如何使图片浮动至段落的左边或右边。

[设置图像链接](https://www.runoob.com/try/try.php?filename=tryhtml_imglink)
本例演示如何将图像作为一个链接使用。

[创建图像映射](https://www.runoob.com/try/try.php?filename=tryhtml_areamap)
本例显示如何创建带有可供点击区域的图像地图。其中的每个区域都是一个超级链接。

------

### HTML 图像标签

| 标签                                          | 描述                       |
| :-------------------------------------------- | :------------------------- |
| [](https://www.runoob.com/tags/tag-img.html)  | 定义图像                   |
| [](https://www.runoob.com/tags/tag-map.html)  | 定义图像地图               |
| [](https://www.runoob.com/tags/tag-area.html) | 定义图像地图中的可点击区域 |

## 十五.HTML 表格

------

HTML 表格由 **<table>** 标签来定义。

HTML 表格是一种用于展示结构化数据的标记语言元素。

每个表格均有若干行（由 **<tr>** 标签定义），每行被分割为若干单元格（由 **<td>** 标签定义），表格可以包含标题行（**<th>**）用于定义列的标题。

- **tr**：tr 是 table row 的缩写，表示表格的一行。
- **td**：td 是 table data 的缩写，表示表格的数据单元格。
- **th**：th 是 table header的缩写，表示表格的表头单元格。

数据单元格可以包含文本、图片、列表、段落、表单、水平线、表格等等。

HTML 表格生成器：https://www.jyshare.com/front-end/7688/。

**以下是一个简单的 HTML 表格实例:**

**实例**

<table>  <thead>    <tr>      <th>列标题1</th>      <th>列标题2</th>      <th>列标题3</th>    </tr>  </thead>  <tbody>    <tr>      <td>行1，列1</td>      <td>行1，列2</td>      <td>行1，列3</td>    </tr>    <tr>      <td>行2，列1</td>      <td>行2，列2</td>      <td>行2，列3</td>    </tr>  </tbody></table>

以上的表格实例代码中，<table> 元素表示整个表格，它包含两个主要部分：<thead> 和 <tbody>。

- **<thead > 用于定义表格的标题部分:** 在 <thead > 中，使用 <th > 元素定义列的标题，以上实例中列标题分别为"列标题1"，"列标题2"和"列标题3"。
- **<tbody > 用于定义表格的主体部分:** 在 <tbody > 中，使用 <tr > 元素定义行，并在每行中使用 <td > 元素定义单元格数据，以上实例中有两行数据，每行包含三个单元格。

通过使用 <th > 元素定义列标题，可以使其在表格中以粗体显示，与普通单元格区分开来。

HTML 表格还可以具有其他部分，如 <tfoot > （表格页脚）和 <caption > （表格标题），<tfoot > 可用于在表格的底部定义摘要、统计信息等内容。 <caption > 可用于为整个表格定义标题。

HTML 表格还支持合并单元格和跨行/跨列的操作，以及其他样式和属性的应用，以满足各种需求。

我们也可以使用 CSS 来进一步自定义表格的样式和外观。

**在线实例**

**实例**

<h4>一列:</h4> <table border="1">   <tr>     <td>100</td>   </tr> </table>   <h4>一行三列:</h4> <table border="1">   <tr>     <td>100</td>     <td>200</td>     <td>300</td>   </tr> </table>   <h4>两行三列:</h4> <table border="1">   <tr>     <td>100</td>     <td>200</td>     <td>300</td>   </tr>   <tr>     <td>400</td>     <td>500</td>     <td>600</td>   </tr> </table>


[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_tables)

（可以在本页底端找到更多实例。）

**表格实例**

**实例**

<table border="1">     <tr>         <td>row 1, cell 1</td>         <td>row 1, cell 2</td>     </tr>     <tr>         <td>row 2, cell 1</td>         <td>row 2, cell 2</td>     </tr> </table>

在浏览器显示如下：:

![img](https://www.runoob.com/wp-content/uploads/2013/07/4AEE0F4B-669C-4BBC-BEC4-6953E1B0E278.jpg)

------

### HTML 表格和边框属性

如果不定义边框属性，表格将不显示边框。有时这很有用，但是大多数时候，我们希望显示边框。

使用边框属性来显示一个带有边框的表格：

**实例**

<table border="1">     <tr>         <td>Row 1, cell 1</td>         <td>Row 1, cell 2</td>     </tr> </table>

------

### HTML 表格表头

表格的表头使用 <th> 标签进行定义。

大多数浏览器会把表头显示为粗体居中的文本：

**实例**

<table border="1">     <tr>         <th>Header 1</th>         <th>Header 2</th>     </tr>     <tr>         <td>row 1, cell 1</td>         <td>row 1, cell 2</td>     </tr>     <tr>         <td>row 2, cell 1</td>         <td>row 2, cell 2</td>     </tr> </table>

在浏览器显示如下：

![img](https://www.runoob.com/wp-content/uploads/2013/07/CB476DA7-7279-4892-A424-657772E385BA.jpg)

**更多实例**

[没有边框的表格](https://www.runoob.com/try/try.php?filename=tryhtml_tables3)
本例演示一个没有边框的表格。

[表格中的表头(Heading)](https://www.runoob.com/try/try.php?filename=tryhtml_table_headers)
本例演示如何显示表格表头。

[带有标题的表格](https://www.runoob.com/try/try.php?filename=tryhtml_tables2)
本例演示一个带标题 (caption) 的表格

[跨行或跨列的表格单元格](https://www.runoob.com/try/try.php?filename=tryhtml_table_span)
本例演示如何定义跨行或跨列的表格单元格。

[表格内的标签](https://www.runoob.com/try/try.php?filename=tryhtml_table_elements)
本例演示如何在不同的元素内显示元素。

[单元格边距(Cell padding)](https://www.runoob.com/try/try.php?filename=tryhtml_table_cellpadding)
本例演示如何使用 Cell padding 来创建单元格内容与其边框之间的空白。

[单元格间距(Cell spacing)](https://www.runoob.com/try/try.php?filename=tryhtml_table_cellspacing)
本例演示如何使用 Cell spacing 增加单元格之间的距离。

[漂亮的表格](https://www.jyshare.com/codedemo/3187)

------

### HTML 表格标签

| 标签                                                     | 描述                 |
| :------------------------------------------------------- | :------------------- |
| [](https://www.runoob.com/tags/tag-table.html)<table>    | 定义表格             |
| ](https://www.runoob.com/tags/tag-th.html)<th>           | 定义表格的表头       |
| <tr>                                                     | 定义表格的行         |
| ](https://www.runoob.com/tags/tag-td.html)<td>           | 定义表格单元         |
| ](https://www.runoob.com/tags/tag-caption.html)<caption> | 定义表格标题         |
| <colgroup>                                               | 定义表格列的组       |
| <col>                                                    | 定义用于表格列的属性 |
| <thead>                                                  | 定义表格的页眉       |
| <tbody>                                                  | 定义表格的主体       |
| <tfoot>                                                  | 定义表格的页脚       |

## 十六.HTML 列表

------

HTML 支持有序、无序和定义列表:

**HTML 列表**

| 有序列表       |
| -------------- |
| 1.第一个列表项 |
| 2.第二个列表项 |
| 3.第三个列表项 |

------

**无序列表**

- 列表项
- 列表项
- 列表项

[无序列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists4)
本例演示无序列表。

[有序列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists)
本例演示有序列表。

（可以在本页底端找到更多实例。）

------

### HTML无序列表

无序列表是一个项目的列表，此列项目使用粗体圆点（典型的小黑圆圈）进行标记。

无序列表使用 <ul> 标签

<ul>
<li>Coffee</li>
<li>Milk</li>
</ul>

浏览器显示如下：

- Coffee
- Milk

------

### HTML 有序列表

同样，有序列表也是一列项目，列表项目使用数字进行标记。 有序列表始于 <ol> 标签。每个列表项始于 <li> 标签。

列表项使用数字来标记。

<ol>
<li>Coffee</li>
<li>Milk</li>
</ol>

浏览器中显示如下：

1. Coffee
2. Milk

------

### HTML 自定义列表

自定义列表不仅仅是一列项目，而是项目及其注释的组合。

自定义列表以 <dl> 标签开始。每个自定义列表项以 <dt> 开始。每个自定义列表项的定义以 <dd> 开始。

<dl>
<dt>Coffee</dt>
<dd>- black hot drink</dd>
<dt>Milk</dt>
<dd>- white cold drink</dd>
</dl>

浏览器显示如下：

- Coffee

  - black hot drink

- Milk

  - white cold drink

------

### 注意事项 - 有用提示

**提示:** 列表项内部可以使用段落、换行符、图片、链接以及其他列表等等。

**更多实例**

[不同类型的有序列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists_ordered)
本例演示不同类型的有序列表。

[不同类型的无序列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists_unordered)
本例演示不同类型的无序列表。

[嵌套列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists2)
本例演示如何嵌套列表。

[嵌套列表 2](https://www.runoob.com/try/try.php?filename=tryhtml_nestedlists2)
本例演示更复杂的嵌套列表。

[自定义列表](https://www.runoob.com/try/try.php?filename=tryhtml_lists3)
本例演示一个定义列表。

------

### HTML 列表标签

| 标签                                            | 描述                 |
| :---------------------------------------------- | :------------------- |
| [](https://www.runoob.com/tags/tag-ol.html)<ol> | 定义有序列表         |
| [](https://www.runoob.com/tags/tag-ul.html)<ul> | 定义无序列表         |
| [](https://www.runoob.com/tags/tag-li.html)<li> | 定义列表项           |
| [](https://www.runoob.com/tags/tag-dl.html)<dl> | 定义列表             |
| [](https://www.runoob.com/tags/tag-dt.html)<dt> | 自定义列表项目       |
| [](https://www.runoob.com/tags/tag-dd.html)<dd> | 定义自定列表项的描述 |

**注解：**

ul是unordered lists的缩写 (无序列表)

li是list item的缩写 （列表项目）

ol是ordered lists的缩写（有序列表）

dl是definition lists的英文缩写 (自定义列表)

dt是definition term的缩写 (自定义列表组)

dd是definition description的缩写（自定义列表描述）

nl是navigation lists的英文缩写 （导航列表）

tr是table row的缩写 （表格中的一行）

th是table header cell的缩写 （表格中的表头）

td是table data cell的缩写 （表格中的一个单元格）

## 十七.HTML div 和 span

------

HTML 可以通过 <div> 和 <span>将元素组合起来。

------

### HTML 区块元素

大多数 HTML 元素被定义为**块级元素**或**内联元素**。

块级元素在浏览器显示时，通常会以新行来开始（和结束）。

实例: <h1>, <p>, <ul>, <table>

------

### HTML 内联元素

内联元素在显示时通常不会以新行开始。

实例: <b>, <td>, <a>, <img>

------

### HTML <div> 元素

HTML <div> 元素是块级元素，它可用于组合其他 HTML 元素的容器。

<div> 元素没有特定的含义。除此之外，由于它属于块级元素，浏览器会在其前后显示折行。

如果与 CSS 一同使用，<div> 元素可用于对大的内容块设置样式属性。

<div> 元素的另一个常见的用途是文档布局。它取代了使用表格定义布局的老式方法。使用 <table> 元素进行文档布局不是表格的正确用法。<table> 元素的作用是显示表格化的数据。

------

### HTML <span> 元素

HTML <span> 元素是内联元素，可用作文本的容器

<span> 元素也没有特定的含义。

当与 CSS 一同使用时，<span> 元素可用于为部分文本设置样式属性。

------

### HTML 分组标签

| 标签                                                | 描述                                        |
| :-------------------------------------------------- | :------------------------------------------ |
| [](https://www.runoob.com/tags/tag-div.html)<div>   | 定义了文档的区域，块级 (block-level)        |
| [](https://www.runoob.com/tags/tag-span.html)<span> | 用来组合文档中的行内元素， 内联元素(inline) |

## 十八.HTML 布局

------

网页布局对改善网站的外观非常重要。

请慎重设计您的网页布局。

**在线实例**

[使用  元素的网页布局](https://www.runoob.com/try/try.php?filename=tryhtml_layout_divs)
如何使用 <div> 元素添加布局。

[使用  元素的网页布局](https://www.runoob.com/try/try.php?filename=tryhtml_layout_tables)
如何使用 <table> 元素添加布局。

------

### 网站布局

大多数网站会把内容安排到多个列中（就像杂志或报纸那样）。

大多数网站可以使用 <div> 或者 <table> 元素来创建多列。CSS 用于对元素进行定位，或者为页面创建背景以及色彩丰富的外观。

| 虽然我们可以使用HTML table标签来设计出漂亮的布局，但是table标签是不建议作为布局工具使用的 - 表格不是布局工具。 |
| ------------------------------------------------------------ |
|                                                              |

------

### HTML 布局 - 使用 div 元素

div 元素是用于分组 HTML 元素的块级元素。

下面的例子使用五个 div 元素来创建多列布局：

**实例**

<!DOCTYPE html> 
<html> 
    <head>  
        <meta charset="utf-8">  
        <title>菜鸟教程(runoob.com)</title>  
    </head> 
    <body>   
        <div id="container" style="width:500px">   
            <div id="header" style="background-color:#FFA500;"> 
                <h1 style="margin-bottom:0;">主要的网页标题</h1>
            </div>   
            <div id="menu" style="background-color:#FFD700;height:200px;width:100px;float:left;"> 
           <b>菜单</b>
           <br> 
            HTML
           <br> 
               CSS
           <br> 
                JavaScript
            </div>   
            <div id="content" style="background-color:#EEEEEE;height:200px;width:400px;float:left;"> 内容在这里</div>   
            <div id="footer" style="background-color:#FFA500;clear:both;text-align:center;"> 版权 © runoob.com</div>   
        </div>   
    </body> 
</html>




上面的 HTML 代码会产生如下结果：

![img](https://www.runoob.com/wp-content/uploads/2013/07/26291745-6A59-45C0-847E-322B55AB6339.jpg)

------

### HTML 布局 - 使用表格

使用 HTML <table> 标签是创建布局的一种简单的方式。

大多数站点可以使用 <div> 或者 <table> 元素来创建多列。CSS 用于对元素进行定位，或者为页面创建背景以及色彩丰富的外观。

| ![lamp](https://www.runoob.com/images/lamp.jpg) | 即使可以使用 HTML 表格来创建漂亮的布局，但设计表格的目的是呈现表格化数据 - 表格不是布局工具！ |
| ----------------------------------------------- | ------------------------------------------------------------ |
|                                                 |                                                              |

下面的例子使用三行两列的表格 - 第一和最后一行使用 colspan 属性来横跨两列：

**实例**

<!DOCTYPE html> <html> <head>  <meta charset="utf-8">  <title>菜鸟教程(runoob.com)</title>  </head> <body>   <table width="500" border="0"> <tr> <td colspan="2" style="background-color:#FFA500;"> <h1>主要的网页标题</h1> </td> </tr>   <tr> <td style="background-color:#FFD700;width:100px;"> <b>菜单</b><br> HTML<br> CSS<br> JavaScript </td> <td style="background-color:#eeeeee;height:200px;width:400px;"> 内容在这里</td> </tr>   <tr> <td colspan="2" style="background-color:#FFA500;text-align:center;"> 版权 © runoob.com</td> </tr> </table>   </body> </html>


[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_layout_tables)

上面的 HTML 代码会产生以下结果：

![img](https://www.runoob.com/wp-content/uploads/2013/07/F3B0C373-35D3-4DA4-8449-A7C08E83AC97.jpeg)



------

### HTML 布局 - 有用的提示

**Tip:** 使用 CSS 最大的好处是，如果把 CSS 代码存放到外部样式表中，那么站点会更易于维护。通过编辑单一的文件，就可以改变所有页面的布局。如需学习更多有关 CSS 的知识，请访问我们的[CSS 教程](https://www.runoob.com/css/css-tutorial.html)。

**Tip:** 由于创建高级的布局非常耗时，使用模板是一个快速的选项。通过搜索引擎可以找到很多免费的网站模板（您可以使用这些预先构建好的网站布局，并优化它们）。

------

### HTML 布局标签

| 标签                                              | 描述                                  |
| :------------------------------------------------ | :------------------------------------ |
| [](https://www.runoob.com/tags/tag-div.html)div   | 定义文档区块，块级(block-level)       |
| [](https://www.runoob.com/tags/tag-span.html)span | 定义 span，用来组合文档中的行内元素。 |

## 十九.HTML 表单和输入

------

HTML 表单用于收集用户的输入信息。

HTML 表单表示文档中的一个区域，此区域包含交互控件，将用户收集到的信息发送到 Web 服务器。

HTML 表单通常包含各种输入字段、复选框、单选按钮、下拉列表等元素。

以下是一个简单的HTML表单的例子：

- `<form>` 元素用于创建表单，`action` 属性定义了表单数据提交的目标 URL，`method` 属性定义了提交数据的 HTTP 方法（这里使用的是 "post"）。
- `<label>` 元素用于为表单元素添加标签，提高可访问性。
- `<input>` 元素是最常用的表单元素之一，它可以创建文本输入框、密码框、单选按钮、复选框等。`type` 属性定义了输入框的类型，`id` 属性用于关联 `<label>` 元素，`name` 属性用于标识表单字段。
- `<select>` 元素用于创建下拉列表，而 `<option>` 元素用于定义下拉列表中的选项。

**实例**

<form action="/" method="post">    
    <!-- 文本输入框 -->    
    <label for="name">用户名:</label>    <input type="text" id="name" name="name" required>    
    <br>    
    <!-- 密码输入框 -->    
    <label for="password">密码:</label>    <input type="password" id="password" name="password" required>    
    <br>    
    <!-- 单选按钮 -->    
    <label>性别:</label>    <input type="radio" id="male" name="gender" value="male" checked>    
    <label for="male">男</label>    <input type="radio" id="female" name="gender" value="female">    
    <label for="female">女</label>    
    <br>    
    <!-- 复选框 -->    <input type="checkbox" id="subscribe" name="subscribe" checked>    
    <label for="subscribe">订阅推送信息</label>    <br>    
    <!-- 下拉列表 -->    
    <label for="country">国家:</label>    <select id="country" name="country">        <option value="cn">CN</option>        <option value="usa">USA</option>        <option value="uk">UK</option>    
    </select>    
    <br>    
    <!-- 提交按钮 -->    <input type="submit" value="提交">
</form>

**在线实例**

**实例**

以下实例创建了一个表单，包含两个输入框：

```python
<form action="">
First name: <input type="text" name="firstname"><br>
Last name: <input type="text" name="lastname">
</form>
```

**实例**

以下实例创建了一个表单，包含一个普通输入框和一个密码输入框：

```python
<form action="">
Username: <input type="text" name="user">
    <br>
Password: <input type="password" name="password">
</form>
```

（在本页底端可以找到更多实例。）

------

### HTML 表单

表单是一个包含表单元素的区域。

表单元素是允许用户在表单中输入内容，比如：文本域（textarea）、下拉列表（select）、单选框（radio-buttons）、复选框（checkbox） 等等。

我们可以使用 **<form>** 标签来创建表单:

**实例**

```python
<form>
.
input 元素
.
</form>
```

------

### HTML 表单 - 输入元素

多数情况下被用到的表单标签是输入标签 **<input>**。

输入类型是由 **type** 属性定义。

接下来我们介绍几种常用的输入类型。

------

### 文本域（Text Fields）

文本域通过 **<input type="text">** 标签来设定，当用户要在表单中键入字母、数字等内容时，就会用到文本域。

**实例**

```python
<form>
First name: <input type="text" name="firstname"><br>
Last name: <input type="text" name="lastname">
</form>
```

浏览器显示如下：

First name: 
Last name: 

**注意:**表单本身并不可见。同时，在大多数浏览器中，文本域的默认宽度是 20 个字符。

------

### 密码字段

密码字段通过标签 **<input type="password">** 来定义:

**实例**

```python
<form>
Password: <input type="password" name="pwd">
</form>
```

浏览器显示效果如下:

Password: 

**注意：**密码字段字符不会明文显示，而是以星号 ***** 或圆点 **.** 替代。

------

### 单选按钮（Radio Buttons）

**<input type="radio">** 标签定义了表单的单选框选项:

**实例**

```python
<form action="">
<input type="radio" name="sex" value="male">男<br>
<input type="radio" name="sex" value="female">女
</form>
```

浏览器显示效果如下:

男
女

------

### 复选框（Checkboxes）

**<input type="checkbox">** 定义了复选框。

复选框可以选取一个或多个选项：

**实例**

```python
<form>
<input type="checkbox" name="vehicle[]" value="Bike">我喜欢自行车<br>
<input type="checkbox" name="vehicle[]" value="Car">我喜欢小汽车
</form>
```

浏览器显示效果如下:

我喜欢自行车
我喜欢小汽车

------

### 提交按钮(Submit)

**<input type="submit">** 定义了提交按钮。

当用户单击确认按钮时，表单的内容会被传送到服务器。表单的动作属性 **action** 定义了服务端的文件名。

**action** 属性会对接收到的用户输入数据进行相关的处理:

**实例**

```python
<form name="input" action="html_form_action.php" method="get">
Username: <input type="text" name="user">
<input type="submit" value="Submit">
</form>
```

浏览器显示效果如下:

Username: 

假如您在上面的文本框内键入几个字母，然后点击确认按钮，那么输入数据会传送到 **html_form_action.php** 文件，该页面将显示出输入的结果。

以上实例中有一个 method 属性，它用于定义表单数据的提交方式，可以是以下值：

- **post**：指的是 HTTP POST 方法，表单数据会包含在表单体内然后发送给服务器，用于提交敏感数据，如用户名与密码等。
- **get**：默认值，指的是 HTTP GET 方法，表单数据会附加在 **action** 属性的 URL 中，并以 **?**作为分隔符，一般用于不敏感信息，如分页等。例如：https://www.runoob.com/?page=1，这里的 page=1 就是 get 方法提交的数据。

**实例**

```python
<!-- 以下表单使用 GET 请求发送数据到当前的 URL，method 默认为 GET。 --><form>  <label>Name:    <input name="submitted-name" autocomplete="name">  </label>  <button>Save</button></form><!-- 以下表单使用 POST 请求发送数据到当前的 URL。 --><form method="post">  <label>Name:    <input name="submitted-name" autocomplete="name">  </label>  <button>Save</button></form><!-- 表单使用 fieldset, legend, 和 label 标签 --><form method="post">  <fieldset>    <legend>Title</legend>    <label><input type="radio" name="radio"> Select me</label>  </fieldset></form>
```

------

**更多实例**

[单选按钮(Radio buttons)](https://www.runoob.com/try/try.php?filename=tryhtml_radio)
本例演示如何在 HTML 中创建单选按钮。

[复选框(Checkboxes)](https://www.runoob.com/try/try.php?filename=tryhtml_checkbox)
本例演示如何在 HTML 页中创建复选框。用户可以选中或取消选取复选框。

[简单的下拉列表](https://www.runoob.com/try/try.php?filename=tryhtml_select2)
本例演示如何在 HTML 页面中创建简单的下拉列表框。下拉列表框是一个可选列表。

[预选下拉列表](https://www.runoob.com/try/try.php?filename=tryhtml_select3)
本例演示如何创建一个简单的带有预选值的下拉列表。

[文本域(Textarea)](https://www.runoob.com/try/try.php?filename=tryhtml_textarea)
本例演示如何创建文本域（多行文本输入控件）。用户可在文本域中写入文本。可写入字符的字数不受限制。

[创建按钮](https://www.runoob.com/try/try.php?filename=tryhtml_button)
本例演示如何创建按钮。你可以对按钮上的文字进行自定义。

**表单实例**

[带边框的表单](https://www.runoob.com/try/try.php?filename=tryhtml_legend)
本例演示如何在数据周围绘制一个带标题的框。

[带有输入框和确认按钮的表单](https://www.runoob.com/try/try.php?filename=tryhtml_form_submit)
本例演示如何向页面添加表单。此表单包含两个输入框和一个确认按钮。

[带有复选框的表单](https://www.runoob.com/try/try.php?filename=tryhtml_form_checkbox)
此表单包含两个复选框和一个确认按钮。

[带有单选按钮的表单](https://www.runoob.com/try/try.php?filename=tryhtml_form_radio)
此表单包含两个单选框和一个确认按钮。

[从表单发送电子邮件](https://www.runoob.com/try/try.php?filename=tryhtml_form_mail)
此例演示如何从表单发送电子邮件。

------

### HTML 表单标签

**New** : HTML5新标签

| 标签                                                      | 描述                                         |
| :-------------------------------------------------------- | :------------------------------------------- |
| [](https://www.runoob.com/tags/tag-form.html)form         | 定义供用户输入的表单                         |
| [](https://www.runoob.com/tags/tag-input.html)input       | 定义输入域                                   |
| [](https://www.runoob.com/tags/tag-textarea.html)textarea | 定义文本域 (一个多行的输入控件)              |
| [](https://www.runoob.com/tags/tag-label.html)label       | 定义了 <input> 元素的标签，一般为输入标题    |
| [](https://www.runoob.com/tags/tag-fieldset.html)fieldset | 定义了一组相关的表单元素，并使用外框包含起来 |
| [](https://www.runoob.com/tags/tag-legend.html)legend     | 定义了 <fieldset> 元素的标题                 |
| [](https://www.runoob.com/tags/tag-select.html)select     | 定义了下拉选项列表                           |
| [](https://www.runoob.com/tags/tag-optgroup.html)optgroup | 定义选项组                                   |
| [](https://www.runoob.com/tags/tag-option.html)option     | 定义下拉列表中的选项                         |
| [](https://www.runoob.com/tags/tag-button.html)button     | 定义一个点击按钮                             |
| [](https://www.runoob.com/tags/tag-datalist.html)datalist | 指定一个预先定义的输入控件选项列表           |
| [](https://www.runoob.com/tags/tag-keygen.html)keygen     | 定义了表单的密钥对生成器字段                 |
| [](https://www.runoob.com/tags/tag-output.html)output     | 定义一个计算结果                             |

## 二十.HTML 框架

------

通过使用框架，你可以在同一个浏览器窗口中显示不止一个页面。

<iframe src="https://www.runoob.com/" height="300px" width="99%" style="border: 0px; margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: &quot;Helvetica Neue&quot;, Helvetica, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, &quot;Noto Sans CJK SC&quot;, &quot;WenQuanYi Micro Hei&quot;, Arial, sans-serif; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(250, 252, 253); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></iframe>



------

**iframe语法:**

```
<iframe src="URL"></iframe>
```

该URL指向不同的网页。

------

### iframe - 设置高度与宽度

height 和 width 属性用来定义iframe标签的高度与宽度。

属性默认以像素为单位, 但是你可以指定其按比例显示 (如："80%")。

**实例**

<iframe src="demo_iframe.htm" width="200" height="200"></iframe>

### iframe - 移除边框

frameborder 属性用于定义iframe表示是否显示边框。

设置属性值为 "0" 移除iframe的边框:

**实例**

<iframe src="demo_iframe.htm" frameborder="0"></iframe>

### 使用 iframe 来显示目标链接页面

iframe 可以显示一个目标链接的页面

目标链接的属性必须使用 iframe 的属性，如下实例:

**实例**

<iframe src="demo_iframe.htm" name="iframe_a"></iframe> <p><a href="https://www.runoob.com" target="iframe_a" rel="noopener">RUNOOB.COM</a></p>

### HTML iframe 标签

| 标签                                            | 说明                 |
| :---------------------------------------------- | :------------------- |
| [](https://www.runoob.com/tags/tag-iframe.html) | 定义一个内联的iframe |

## 二十一.HTML 颜色

------

HTML 颜色由红色、绿色、蓝色混合而成。

------

### 颜色值

HTML 颜色由一个十六进制符号来定义，这个符号由红色、绿色和蓝色的值组成（RGB）。

每种颜色的最小值是0（十六进制：#00）。最大值是255（十六进制：#FF）。

这个表格给出了由三种颜色混合而成的具体效果：

**颜色值**

| 颜色(Color) | 颜色十六进制(Color HEX) | 颜色RGB(Color RGB) |
| :---------- | :---------------------- | :----------------- |
|             | #000000                 | rgb(0,0,0)         |
|             | #FF0000                 | rgb(255,0,0)       |
|             | #00FF00                 | rgb(0,255,0)       |
|             | #0000FF                 | rgb(0,0,255)       |
|             | #FFFF00                 | rgb(255,255,0)     |
|             | #00FFFF                 | rgb(0,255,255)     |
|             | #FF00FF                 | rgb(255,0,255)     |
|             | #C0C0C0                 | rgb(192,192,192)   |
|             | #FFFFFF                 | rgb(255,255,255)   |

### 1600万种不同颜色

三种颜色 红，绿，蓝的组合从0到255，一共有1600万种不同颜色(256 x 256 x 256)。

在下面的颜色表中你会看到不同的结果，从0到255的红色，同时设置绿色和蓝色的值为0,随着红色的值变化，不同的值都显示了不同的颜色。

| Red Light | Color HEX | Color RGB    |
| :-------- | :-------- | :----------- |
|           | #000000   | rgb(0,0,0)   |
|           | #080000   | rgb(8,0,0)   |
|           | #100000   | rgb(16,0,0)  |
|           | #180000   | rgb(24,0,0)  |
|           | #200000   | rgb(32,0,0)  |
|           | #280000   | rgb(40,0,0)  |
|           | #300000   | rgb(48,0,0)  |
|           | #380000   | rgb(56,0,0)  |
|           | #400000   | rgb(64,0,0)  |
|           | #480000   | rgb(72,0,0)  |
|           | #500000   | rgb(80,0,0)  |
|           | #580000   | rgb(88,0,0)  |
|           | #600000   | rgb(96,0,0)  |
|           | #680000   | rgb(104,0,0) |
|           | #700000   | rgb(112,0,0) |
|           | #780000   | rgb(120,0,0) |
|           | #800000   | rgb(128,0,0) |
|           | #880000   | rgb(136,0,0) |
|           | #900000   | rgb(144,0,0) |
|           | #980000   | rgb(152,0,0) |
|           | #A00000   | rgb(160,0,0) |
|           | #A80000   | rgb(168,0,0) |
|           | #B00000   | rgb(176,0,0) |
|           | #B80000   | rgb(184,0,0) |
|           | #C00000   | rgb(192,0,0) |
|           | #C80000   | rgb(200,0,0) |
|           | #D00000   | rgb(208,0,0) |
|           | #D80000   | rgb(216,0,0) |
|           | #E00000   | rgb(224,0,0) |
|           | #E80000   | rgb(232,0,0) |
|           | #F00000   | rgb(240,0,0) |
|           | #F80000   | rgb(248,0,0) |
|           | #FF0000   | rgb(255,0,0) |

### 灰暗色调

以下展示了黑色到灰色的渐变

| Gray Shades | Color HEX | Color RGB        |
| :---------- | :-------- | :--------------- |
|             | #000000   | rgb(0,0,0)       |
|             | #080808   | rgb(8,8,8)       |
|             | #101010   | rgb(16,16,16)    |
|             | #181818   | rgb(24,24,24)    |
|             | #202020   | rgb(32,32,32)    |
|             | #282828   | rgb(40,40,40)    |
|             | #303030   | rgb(48,48,48)    |
|             | #383838   | rgb(56,56,56)    |
|             | #404040   | rgb(64,64,64)    |
|             | #484848   | rgb(72,72,72)    |
|             | #505050   | rgb(80,80,80)    |
|             | #585858   | rgb(88,88,88)    |
|             | #606060   | rgb(96,96,96)    |
|             | #686868   | rgb(104,104,104) |
|             | #707070   | rgb(112,112,112) |
|             | #787878   | rgb(120,120,120) |
|             | #808080   | rgb(128,128,128) |
|             | #888888   | rgb(136,136,136) |
|             | #909090   | rgb(144,144,144) |
|             | #989898   | rgb(152,152,152) |
|             | #A0A0A0   | rgb(160,160,160) |
|             | #A8A8A8   | rgb(168,168,168) |
|             | #B0B0B0   | rgb(176,176,176) |
|             | #B8B8B8   | rgb(184,184,184) |
|             | #C0C0C0   | rgb(192,192,192) |
|             | #C8C8C8   | rgb(200,200,200) |
|             | #D0D0D0   | rgb(208,208,208) |
|             | #D8D8D8   | rgb(216,216,216) |
|             | #E0E0E0   | rgb(224,224,224) |
|             | #E8E8E8   | rgb(232,232,232) |
|             | #F0F0F0   | rgb(240,240,240) |
|             | #F8F8F8   | rgb(248,248,248) |
|             | #FFFFFF   | rgb(255,255,255) |



------

### Web安全色?

数年以前，当大多数计算机仅支持 256 种颜色的时候，一系列 216 种 Web 安全色作为 Web 标准被建议使用。其中的原因是，微软和 Mac 操作系统使用了 40 种不同的保留的固定系统颜色（双方大约各使用 20 种）。

我们不确定如今这么做的意义有多大，因为越来越多的计算机有能力处理数百万种颜色，不过做选择还是你自己。

最初，216 跨平台 web 安全色被用来确保：当计算机使用 256 色调色板时，所有的计算机能够正确地显示所有的颜色。

| 000000 | 000033 | 000066 | 000099 | 0000CC | 0000FF |
| ------ | ------ | ------ | ------ | ------ | ------ |
| 003300 | 003333 | 003366 | 003399 | 0033CC | 0033FF |
| 006600 | 006633 | 006666 | 006699 | 0066CC | 0066FF |
| 009900 | 009933 | 009966 | 009999 | 0099CC | 0099FF |
| 00CC00 | 00CC33 | 00CC66 | 00CC99 | 00CCCC | 00CCFF |
| 00FF00 | 00FF33 | 00FF66 | 00FF99 | 00FFCC | 00FFFF |
| 330000 | 330033 | 330066 | 330099 | 3300CC | 3300FF |
| 333300 | 333333 | 333366 | 333399 | 3333CC | 3333FF |
| 336600 | 336633 | 336666 | 336699 | 3366CC | 3366FF |
| 339900 | 339933 | 339966 | 339999 | 3399CC | 3399FF |
| 33CC00 | 33CC33 | 33CC66 | 33CC99 | 33CCCC | 33CCFF |
| 33FF00 | 33FF33 | 33FF66 | 33FF99 | 33FFCC | 33FFFF |
| 660000 | 660033 | 660066 | 660099 | 6600CC | 6600FF |
| 663300 | 663333 | 663366 | 663399 | 6633CC | 6633FF |
| 666600 | 666633 | 666666 | 666699 | 6666CC | 6666FF |
| 669900 | 669933 | 669966 | 669999 | 6699CC | 6699FF |
| 66CC00 | 66CC33 | 66CC66 | 66CC99 | 66CCCC | 66CCFF |
| 66FF00 | 66FF33 | 66FF66 | 66FF99 | 66FFCC | 66FFFF |
| 990000 | 990033 | 990066 | 990099 | 9900CC | 9900FF |
| 993300 | 993333 | 993366 | 993399 | 9933CC | 9933FF |
| 996600 | 996633 | 996666 | 996699 | 9966CC | 9966FF |
| 999900 | 999933 | 999966 | 999999 | 9999CC | 9999FF |
| 99CC00 | 99CC33 | 99CC66 | 99CC99 | 99CCCC | 99CCFF |
| 99FF00 | 99FF33 | 99FF66 | 99FF99 | 99FFCC | 99FFFF |
| CC0000 | CC0033 | CC0066 | CC0099 | CC00CC | CC00FF |
| CC3300 | CC3333 | CC3366 | CC3399 | CC33CC | CC33FF |
| CC6600 | CC6633 | CC6666 | CC6699 | CC66CC | CC66FF |
| CC9900 | CC9933 | CC9966 | CC9999 | CC99CC | CC99FF |
| CCCC00 | CCCC33 | CCCC66 | CCCC99 | CCCCCC | CCCCFF |
| CCFF00 | CCFF33 | CCFF66 | CCFF99 | CCFFCC | CCFFFF |
| FF0000 | FF0033 | FF0066 | FF0099 | FF00CC | FF00FF |
| FF3300 | FF3333 | FF3366 | FF3399 | FF33CC | FF33FF |
| FF6600 | FF6633 | FF6666 | FF6699 | FF66CC | FF66FF |
| FF9900 | FF9933 | FF9966 | FF9999 | FF99CC | FF99FF |
| FFCC00 | FFCC33 | FFCC66 | FFCC99 | FFCCCC | FFCCFF |
| FFFF00 | FFFF33 | FFFF66 | FFFF99 | FFFFCC | FFFFFF |

## 二十二.HTML 颜色名

------

**目前所有浏览器都支持以下颜色名。**

141个颜色名称是在HTML和CSS颜色规范定义的（17标准颜色，再加124）。下表列出了所有颜色的值，包括十六进制值。

**提示:** 17标准颜色：黑色，蓝色，水，紫红色，灰色，绿色，石灰，栗色，海军，橄榄，橙，紫，红，白，银，蓝绿色，黄色。点击其中一个颜色名称（或一个十六进制值）就可以查看与不同文字颜色搭配的背景颜色。

------

### 按颜色名排序

[按十六进制的值排序](https://www.runoob.com/html/html-colorvalues.html)

单击一个颜色名或者 16 进制值，就可以查看与不同文字颜色搭配的背景颜色。

| 颜色名                                                       | HEX                                                        | Color |
| :----------------------------------------------------------- | :--------------------------------------------------------- | :---- |
| [AliceBlue](https://www.runoob.com/try/color.php?color=AliceBlue) | [#F0F8FF](https://www.runoob.com/try/color.php?hex=F0F8FF) |       |
| [AntiqueWhite](https://www.runoob.com/try/color.php?color=AntiqueWhite) | [#FAEBD7](https://www.runoob.com/try/color.php?hex=FAEBD7) |       |
| [Aqua](https://www.runoob.com/try/color.php?color=Aqua)      | [#00FFFF](https://www.runoob.com/try/color.php?hex=00FFFF) |       |
| [Aquamarine](https://www.runoob.com/try/color.php?color=Aquamarine) | [#7FFFD4](https://www.runoob.com/try/color.php?hex=7FFFD4) |       |
| [Azure](https://www.runoob.com/try/color.php?color=Azure)    | [#F0FFFF](https://www.runoob.com/try/color.php?hex=F0FFFF) |       |
| [Beige](https://www.runoob.com/try/color.php?color=Beige)    | [#F5F5DC](https://www.runoob.com/try/color.php?hex=F5F5DC) |       |
| [Bisque](https://www.runoob.com/try/color.php?color=Bisque)  | [#FFE4C4](https://www.runoob.com/try/color.php?hex=FFE4C4) |       |
| [Black](https://www.runoob.com/try/color.php?color=Black)    | [#000000](https://www.runoob.com/try/color.php?hex=000000) |       |
| [BlanchedAlmond](https://www.runoob.com/try/color.php?color=BlanchedAlmond) | [#FFEBCD](https://www.runoob.com/try/color.php?hex=FFEBCD) |       |
| [Blue](https://www.runoob.com/try/color.php?color=Blue)      | [#0000FF](https://www.runoob.com/try/color.php?hex=0000FF) |       |
| [BlueViolet](https://www.runoob.com/try/color.php?color=BlueViolet) | [#8A2BE2](https://www.runoob.com/try/color.php?hex=8A2BE2) |       |
| [Brown](https://www.runoob.com/try/color.php?color=Brown)    | [#A52A2A](https://www.runoob.com/try/color.php?hex=A52A2A) |       |
| [BurlyWood](https://www.runoob.com/try/color.php?color=BurlyWood) | [#DEB887](https://www.runoob.com/try/color.php?hex=DEB887) |       |
| [CadetBlue](https://www.runoob.com/try/color.php?color=CadetBlue) | [#5F9EA0](https://www.runoob.com/try/color.php?hex=5F9EA0) |       |
| [Chartreuse](https://www.runoob.com/try/color.php?color=Chartreuse) | [#7FFF00](https://www.runoob.com/try/color.php?hex=7FFF00) |       |
| [Chocolate](https://www.runoob.com/try/color.php?color=Chocolate) | [#D2691E](https://www.runoob.com/try/color.php?hex=D2691E) |       |
| [Coral](https://www.runoob.com/try/color.php?color=Coral)    | [#FF7F50](https://www.runoob.com/try/color.php?hex=FF7F50) |       |
| [CornflowerBlue](https://www.runoob.com/try/color.php?color=CornflowerBlue) | [#6495ED](https://www.runoob.com/try/color.php?hex=6495ED) |       |
| [Cornsilk](https://www.runoob.com/try/color.php?color=Cornsilk) | [#FFF8DC](https://www.runoob.com/try/color.php?hex=FFF8DC) |       |
| [Crimson](https://www.runoob.com/try/color.php?color=Crimson) | [#DC143C](https://www.runoob.com/try/color.php?hex=DC143C) |       |
| [Cyan](https://www.runoob.com/try/color.php?color=Cyan)      | [#00FFFF](https://www.runoob.com/try/color.php?hex=00FFFF) |       |
| [DarkBlue](https://www.runoob.com/try/color.php?color=DarkBlue) | [#00008B](https://www.runoob.com/try/color.php?hex=00008B) |       |
| [DarkCyan](https://www.runoob.com/try/color.php?color=DarkCyan) | [#008B8B](https://www.runoob.com/try/color.php?hex=008B8B) |       |
| [DarkGoldenRod](https://www.runoob.com/try/color.php?color=DarkGoldenRod) | [#B8860B](https://www.runoob.com/try/color.php?hex=B8860B) |       |
| [DarkGray](https://www.runoob.com/try/color.php?color=DarkGray) | [#A9A9A9](https://www.runoob.com/try/color.php?hex=A9A9A9) |       |
| [DarkGreen](https://www.runoob.com/try/color.php?color=DarkGreen) | [#006400](https://www.runoob.com/try/color.php?hex=006400) |       |
| [DarkKhaki](https://www.runoob.com/try/color.php?color=DarkKhaki) | [#BDB76B](https://www.runoob.com/try/color.php?hex=BDB76B) |       |
| [DarkMagenta](https://www.runoob.com/try/color.php?color=DarkMagenta) | [#8B008B](https://www.runoob.com/try/color.php?hex=8B008B) |       |
| [DarkOliveGreen](https://www.runoob.com/try/color.php?color=DarkOliveGreen) | [#556B2F](https://www.runoob.com/try/color.php?hex=556B2F) |       |
| [DarkOrange](https://www.runoob.com/try/color.php?color=DarkOrange) | [#FF8C00](https://www.runoob.com/try/color.php?hex=FF8C00) |       |
| [DarkOrchid](https://www.runoob.com/try/color.php?color=DarkOrchid) | [#9932CC](https://www.runoob.com/try/color.php?hex=9932CC) |       |
| [DarkRed](https://www.runoob.com/try/color.php?color=DarkRed) | [#8B0000](https://www.runoob.com/try/color.php?hex=8B0000) |       |
| [DarkSalmon](https://www.runoob.com/try/color.php?color=DarkSalmon) | [#E9967A](https://www.runoob.com/try/color.php?hex=E9967A) |       |
| [DarkSeaGreen](https://www.runoob.com/try/color.php?color=DarkSeaGreen) | [#8FBC8F](https://www.runoob.com/try/color.php?hex=8FBC8F) |       |
| [DarkSlateBlue](https://www.runoob.com/try/color.php?color=DarkSlateBlue) | [#483D8B](https://www.runoob.com/try/color.php?hex=483D8B) |       |
| [DarkSlateGray](https://www.runoob.com/try/color.php?color=DarkSlateGray) | [#2F4F4F](https://www.runoob.com/try/color.php?hex=2F4F4F) |       |
| [DarkTurquoise](https://www.runoob.com/try/color.php?color=DarkTurquoise) | [#00CED1](https://www.runoob.com/try/color.php?hex=00CED1) |       |
| [DarkViolet](https://www.runoob.com/try/color.php?color=DarkViolet) | [#9400D3](https://www.runoob.com/try/color.php?hex=9400D3) |       |
| [DeepPink](https://www.runoob.com/try/color.php?color=DeepPink) | [#FF1493](https://www.runoob.com/try/color.php?hex=FF1493) |       |
| [DeepSkyBlue](https://www.runoob.com/try/color.php?color=DeepSkyBlue) | [#00BFFF](https://www.runoob.com/try/color.php?hex=00BFFF) |       |
| [DimGray](https://www.runoob.com/try/color.php?color=DimGray) | [#696969](https://www.runoob.com/try/color.php?hex=696969) |       |
| [DodgerBlue](https://www.runoob.com/try/color.php?color=DodgerBlue) | [#1E90FF](https://www.runoob.com/try/color.php?hex=1E90FF) |       |
| [FireBrick](https://www.runoob.com/try/color.php?color=FireBrick) | [#B22222](https://www.runoob.com/try/color.php?hex=B22222) |       |
| [FloralWhite](https://www.runoob.com/try/color.php?color=FloralWhite) | [#FFFAF0](https://www.runoob.com/try/color.php?hex=FFFAF0) |       |
| [ForestGreen](https://www.runoob.com/try/color.php?color=ForestGreen) | [#228B22](https://www.runoob.com/try/color.php?hex=228B22) |       |
| [Fuchsia](https://www.runoob.com/try/color.php?color=Fuchsia) | [#FF00FF](https://www.runoob.com/try/color.php?hex=FF00FF) |       |
| [Gainsboro](https://www.runoob.com/try/color.php?color=Gainsboro) | [#DCDCDC](https://www.runoob.com/try/color.php?hex=DCDCDC) |       |
| [GhostWhite](https://www.runoob.com/try/color.php?color=GhostWhite) | [#F8F8FF](https://www.runoob.com/try/color.php?hex=F8F8FF) |       |
| [Gold](https://www.runoob.com/try/color.php?color=Gold)      | [#FFD700](https://www.runoob.com/try/color.php?hex=FFD700) |       |
| [GoldenRod](https://www.runoob.com/try/color.php?color=GoldenRod) | [#DAA520](https://www.runoob.com/try/color.php?hex=DAA520) |       |
| [Gray](https://www.runoob.com/try/color.php?color=Gray)      | [#808080](https://www.runoob.com/try/color.php?hex=808080) |       |
| [Green](https://www.runoob.com/try/color.php?color=Green)    | [#008000](https://www.runoob.com/try/color.php?hex=008000) |       |
| [GreenYellow](https://www.runoob.com/try/color.php?color=GreenYellow) | [#ADFF2F](https://www.runoob.com/try/color.php?hex=ADFF2F) |       |
| [HoneyDew](https://www.runoob.com/try/color.php?color=HoneyDew) | [#F0FFF0](https://www.runoob.com/try/color.php?hex=F0FFF0) |       |
| [HotPink](https://www.runoob.com/try/color.php?color=HotPink) | [#FF69B4](https://www.runoob.com/try/color.php?hex=FF69B4) |       |
| [IndianRed ](https://www.runoob.com/try/color.php?color=IndianRed) | [#CD5C5C](https://www.runoob.com/try/color.php?hex=CD5C5C) |       |
| [Indigo ](https://www.runoob.com/try/color.php?color=Indigo) | [#4B0082](https://www.runoob.com/try/color.php?hex=4B0082) |       |
| [Ivory](https://www.runoob.com/try/color.php?color=Ivory)    | [#FFFFF0](https://www.runoob.com/try/color.php?hex=FFFFF0) |       |
| [Khaki](https://www.runoob.com/try/color.php?color=Khaki)    | [#F0E68C](https://www.runoob.com/try/color.php?hex=F0E68C) |       |
| [Lavender](https://www.runoob.com/try/color.php?color=Lavender) | [#E6E6FA](https://www.runoob.com/try/color.php?hex=E6E6FA) |       |
| [LavenderBlush](https://www.runoob.com/try/color.php?color=LavenderBlush) | [#FFF0F5](https://www.runoob.com/try/color.php?hex=FFF0F5) |       |
| [LawnGreen](https://www.runoob.com/try/color.php?color=LawnGreen) | [#7CFC00](https://www.runoob.com/try/color.php?hex=7CFC00) |       |
| [LemonChiffon](https://www.runoob.com/try/color.php?color=LemonChiffon) | [#FFFACD](https://www.runoob.com/try/color.php?hex=FFFACD) |       |
| [LightBlue](https://www.runoob.com/try/color.php?color=LightBlue) | [#ADD8E6](https://www.runoob.com/try/color.php?hex=ADD8E6) |       |
| [LightCoral](https://www.runoob.com/try/color.php?color=LightCoral) | [#F08080](https://www.runoob.com/try/color.php?hex=F08080) |       |
| [LightCyan](https://www.runoob.com/try/color.php?color=LightCyan) | [#E0FFFF](https://www.runoob.com/try/color.php?hex=E0FFFF) |       |
| [LightGoldenRodYellow](https://www.runoob.com/try/color.php?color=LightGoldenRodYellow) | [#FAFAD2](https://www.runoob.com/try/color.php?hex=FAFAD2) |       |
| [LightGray](https://www.runoob.com/try/color.php?color=LightGray) | [#D3D3D3](https://www.runoob.com/try/color.php?hex=D3D3D3) |       |
| [LightGreen](https://www.runoob.com/try/color.php?color=LightGreen) | [#90EE90](https://www.runoob.com/try/color.php?hex=90EE90) |       |
| [LightPink](https://www.runoob.com/try/color.php?color=LightPink) | [#FFB6C1](https://www.runoob.com/try/color.php?hex=FFB6C1) |       |
| [LightSalmon](https://www.runoob.com/try/color.php?color=LightSalmon) | [#FFA07A](https://www.runoob.com/try/color.php?hex=FFA07A) |       |
| [LightSeaGreen](https://www.runoob.com/try/color.php?color=LightSeaGreen) | [#20B2AA](https://www.runoob.com/try/color.php?hex=20B2AA) |       |
| [LightSkyBlue](https://www.runoob.com/try/color.php?color=LightSkyBlue) | [#87CEFA](https://www.runoob.com/try/color.php?hex=87CEFA) |       |
| [LightSlateGray](https://www.runoob.com/try/color.php?color=LightSlateGray) | [#778899](https://www.runoob.com/try/color.php?hex=778899) |       |
| [LightSteelBlue](https://www.runoob.com/try/color.php?color=LightSteelBlue) | [#B0C4DE](https://www.runoob.com/try/color.php?hex=B0C4DE) |       |
| [LightYellow](https://www.runoob.com/try/color.php?color=LightYellow) | [#FFFFE0](https://www.runoob.com/try/color.php?hex=FFFFE0) |       |
| [Lime](https://www.runoob.com/try/color.php?color=Lime)      | [#00FF00](https://www.runoob.com/try/color.php?hex=00FF00) |       |
| [LimeGreen](https://www.runoob.com/try/color.php?color=LimeGreen) | [#32CD32](https://www.runoob.com/try/color.php?hex=32CD32) |       |
| [Linen](https://www.runoob.com/try/color.php?color=Linen)    | [#FAF0E6](https://www.runoob.com/try/color.php?hex=FAF0E6) |       |
| [Magenta](https://www.runoob.com/try/color.php?color=Magenta) | [#FF00FF](https://www.runoob.com/try/color.php?hex=FF00FF) |       |
| [Maroon](https://www.runoob.com/try/color.php?color=Maroon)  | [#800000](https://www.runoob.com/try/color.php?hex=800000) |       |
| [MediumAquaMarine](https://www.runoob.com/try/color.php?color=MediumAquaMarine) | [#66CDAA](https://www.runoob.com/try/color.php?hex=66CDAA) |       |
| [MediumBlue](https://www.runoob.com/try/color.php?color=MediumBlue) | [#0000CD](https://www.runoob.com/try/color.php?hex=0000CD) |       |
| [MediumOrchid](https://www.runoob.com/try/color.php?color=MediumOrchid) | [#BA55D3](https://www.runoob.com/try/color.php?hex=BA55D3) |       |
| [MediumPurple](https://www.runoob.com/try/color.php?color=MediumPurple) | [#9370DB](https://www.runoob.com/try/color.php?hex=9370DB) |       |
| [MediumSeaGreen](https://www.runoob.com/try/color.php?color=MediumSeaGreen) | [#3CB371](https://www.runoob.com/try/color.php?hex=3CB371) |       |
| [MediumSlateBlue](https://www.runoob.com/try/color.php?color=MediumSlateBlue) | [#7B68EE](https://www.runoob.com/try/color.php?hex=7B68EE) |       |
| [MediumSpringGreen](https://www.runoob.com/try/color.php?color=MediumSpringGreen) | [#00FA9A](https://www.runoob.com/try/color.php?hex=00FA9A) |       |
| [MediumTurquoise](https://www.runoob.com/try/color.php?color=MediumTurquoise) | [#48D1CC](https://www.runoob.com/try/color.php?hex=48D1CC) |       |
| [MediumVioletRed](https://www.runoob.com/try/color.php?color=MediumVioletRed) | [#C71585](https://www.runoob.com/try/color.php?hex=C71585) |       |
| [MidnightBlue](https://www.runoob.com/try/color.php?color=MidnightBlue) | [#191970](https://www.runoob.com/try/color.php?hex=191970) |       |
| [MintCream](https://www.runoob.com/try/color.php?color=MintCream) | [#F5FFFA](https://www.runoob.com/try/color.php?hex=F5FFFA) |       |
| [MistyRose](https://www.runoob.com/try/color.php?color=MistyRose) | [#FFE4E1](https://www.runoob.com/try/color.php?hex=FFE4E1) |       |
| [Moccasin](https://www.runoob.com/try/color.php?color=Moccasin) | [#FFE4B5](https://www.runoob.com/try/color.php?hex=FFE4B5) |       |
| [NavajoWhite](https://www.runoob.com/try/color.php?color=NavajoWhite) | [#FFDEAD](https://www.runoob.com/try/color.php?hex=FFDEAD) |       |
| [Navy](https://www.runoob.com/try/color.php?color=Navy)      | [#000080](https://www.runoob.com/try/color.php?hex=000080) |       |
| [OldLace](https://www.runoob.com/try/color.php?color=OldLace) | [#FDF5E6](https://www.runoob.com/try/color.php?hex=FDF5E6) |       |
| [Olive](https://www.runoob.com/try/color.php?color=Olive)    | [#808000](https://www.runoob.com/try/color.php?hex=808000) |       |
| [OliveDrab](https://www.runoob.com/try/color.php?color=OliveDrab) | [#6B8E23](https://www.runoob.com/try/color.php?hex=6B8E23) |       |
| [Orange](https://www.runoob.com/try/color.php?color=Orange)  | [#FFA500](https://www.runoob.com/try/color.php?hex=FFA500) |       |
| [OrangeRed](https://www.runoob.com/try/color.php?color=OrangeRed) | [#FF4500](https://www.runoob.com/try/color.php?hex=FF4500) |       |
| [Orchid](https://www.runoob.com/try/color.php?color=Orchid)  | [#DA70D6](https://www.runoob.com/try/color.php?hex=DA70D6) |       |
| [PaleGoldenRod](https://www.runoob.com/try/color.php?color=PaleGoldenRod) | [#EEE8AA](https://www.runoob.com/try/color.php?hex=EEE8AA) |       |
| [PaleGreen](https://www.runoob.com/try/color.php?color=PaleGreen) | [#98FB98](https://www.runoob.com/try/color.php?hex=98FB98) |       |
| [PaleTurquoise](https://www.runoob.com/try/color.php?color=PaleTurquoise) | [#AFEEEE](https://www.runoob.com/try/color.php?hex=AFEEEE) |       |
| [PaleVioletRed](https://www.runoob.com/try/color.php?color=PaleVioletRed) | [#DB7093](https://www.runoob.com/try/color.php?hex=DB7093) |       |
| [PapayaWhip](https://www.runoob.com/try/color.php?color=PapayaWhip) | [#FFEFD5](https://www.runoob.com/try/color.php?hex=FFEFD5) |       |
| [PeachPuff](https://www.runoob.com/try/color.php?color=PeachPuff) | [#FFDAB9](https://www.runoob.com/try/color.php?hex=FFDAB9) |       |
| [Peru](https://www.runoob.com/try/color.php?color=Peru)      | [#CD853F](https://www.runoob.com/try/color.php?hex=CD853F) |       |
| [Pink](https://www.runoob.com/try/color.php?color=Pink)      | [#FFC0CB](https://www.runoob.com/try/color.php?hex=FFC0CB) |       |
| [Plum](https://www.runoob.com/try/color.php?color=Plum)      | [#DDA0DD](https://www.runoob.com/try/color.php?hex=DDA0DD) |       |
| [PowderBlue](https://www.runoob.com/try/color.php?color=PowderBlue) | [#B0E0E6](https://www.runoob.com/try/color.php?hex=B0E0E6) |       |
| [Purple](https://www.runoob.com/try/color.php?color=Purple)  | [#800080](https://www.runoob.com/try/color.php?hex=800080) |       |
| [Red](https://www.runoob.com/try/color.php?color=Red)        | [#FF0000](https://www.runoob.com/try/color.php?hex=FF0000) |       |
| [RosyBrown](https://www.runoob.com/try/color.php?color=RosyBrown) | [#BC8F8F](https://www.runoob.com/try/color.php?hex=BC8F8F) |       |
| [RoyalBlue](https://www.runoob.com/try/color.php?color=RoyalBlue) | [#4169E1](https://www.runoob.com/try/color.php?hex=4169E1) |       |
| [SaddleBrown](https://www.runoob.com/try/color.php?color=SaddleBrown) | [#8B4513](https://www.runoob.com/try/color.php?hex=8B4513) |       |
| [Salmon](https://www.runoob.com/try/color.php?color=Salmon)  | [#FA8072](https://www.runoob.com/try/color.php?hex=FA8072) |       |
| [SandyBrown](https://www.runoob.com/try/color.php?color=SandyBrown) | [#F4A460](https://www.runoob.com/try/color.php?hex=F4A460) |       |
| [SeaGreen](https://www.runoob.com/try/color.php?color=SeaGreen) | [#2E8B57](https://www.runoob.com/try/color.php?hex=2E8B57) |       |
| [SeaShell](https://www.runoob.com/try/color.php?color=SeaShell) | [#FFF5EE](https://www.runoob.com/try/color.php?hex=FFF5EE) |       |
| [Sienna](https://www.runoob.com/try/color.php?color=Sienna)  | [#A0522D](https://www.runoob.com/try/color.php?hex=A0522D) |       |
| [Silver](https://www.runoob.com/try/color.php?color=Silver)  | [#C0C0C0](https://www.runoob.com/try/color.php?hex=C0C0C0) |       |
| [SkyBlue](https://www.runoob.com/try/color.php?color=SkyBlue) | [#87CEEB](https://www.runoob.com/try/color.php?hex=87CEEB) |       |
| [SlateBlue](https://www.runoob.com/try/color.php?color=SlateBlue) | [#6A5ACD](https://www.runoob.com/try/color.php?hex=6A5ACD) |       |
| [SlateGray](https://www.runoob.com/try/color.php?color=SlateGray) | [#708090](https://www.runoob.com/try/color.php?hex=708090) |       |
| [Snow](https://www.runoob.com/try/color.php?color=Snow)      | [#FFFAFA](https://www.runoob.com/try/color.php?hex=FFFAFA) |       |
| [SpringGreen](https://www.runoob.com/try/color.php?color=SpringGreen) | [#00FF7F](https://www.runoob.com/try/color.php?hex=00FF7F) |       |
| [SteelBlue](https://www.runoob.com/try/color.php?color=SteelBlue) | [#4682B4](https://www.runoob.com/try/color.php?hex=4682B4) |       |
| [Tan](https://www.runoob.com/try/color.php?color=Tan)        | [#D2B48C](https://www.runoob.com/try/color.php?hex=D2B48C) |       |
| [Teal](https://www.runoob.com/try/color.php?color=Teal)      | [#008080](https://www.runoob.com/try/color.php?hex=008080) |       |
| [Thistle](https://www.runoob.com/try/color.php?color=Thistle) | [#D8BFD8](https://www.runoob.com/try/color.php?hex=D8BFD8) |       |
| [Tomato](https://www.runoob.com/try/color.php?color=Tomato)  | [#FF6347](https://www.runoob.com/try/color.php?hex=FF6347) |       |
| [Turquoise](https://www.runoob.com/try/color.php?color=Turquoise) | [#40E0D0](https://www.runoob.com/try/color.php?hex=40E0D0) |       |
| [Violet](https://www.runoob.com/try/color.php?color=Violet)  | [#EE82EE](https://www.runoob.com/try/color.php?hex=EE82EE) |       |
| [Wheat](https://www.runoob.com/try/color.php?color=Wheat)    | [#F5DEB3](https://www.runoob.com/try/color.php?hex=F5DEB3) |       |
| [White](https://www.runoob.com/try/color.php?color=White)    | [#FFFFFF](https://www.runoob.com/try/color.php?hex=FFFFFF) |       |
| [WhiteSmoke](https://www.runoob.com/try/color.php?color=WhiteSmoke) | [#F5F5F5](https://www.runoob.com/try/color.php?hex=F5F5F5) |       |
| [Yellow](https://www.runoob.com/try/color.php?color=Yellow)  | [#FFFF00](https://www.runoob.com/try/color.php?hex=FFFF00) |       |
| [YellowGreen](https://www.runoob.com/try/color.php?color=YellowGreen) | [#9ACD32](https://www.runoob.com/try/color.php?hex=9ACD32) |       |

## 二十三.HTML 颜色值

颜色由红(R)、绿(G)、蓝(B)组成。

------

### 颜色值

颜色值由十六进制来表示红、绿、蓝（RGB）。

每个颜色的最低值为 0(十六进制为 00)，最高值为 255(十六进制为FF)。

十六进制值的写法为 # 号后跟三个或六个十六进制字符。

三位数表示法为：#RGB，转换为6位数表示为：#RRGGBB。

**颜色实例**

| 颜色 | 3位十六进制颜色值 | 6位十六进制颜色值 | RGB              |
| :--- | :---------------- | :---------------- | :--------------- |
|      | #000              | #000000           | rgb(0,0,0)       |
|      | #F00              | #FF0000           | rgb(255,0,0)     |
|      | #0F0              | #00FF00           | rgb(0,255,0)     |
|      | #00F              | #0000FF           | rgb(0,0,255)     |
|      | #FF0              | #FFFF00           | rgb(255,255,0)   |
|      | #0FF              | #00FFFF           | rgb(0,255,255)   |
|      | #F0F              | #FF00FF           | rgb(255,0,255)   |
|      | #888              | #888888           | rgb(136,136,136) |
|      | #FFF              | #FFFFFF           | rgb(255,255,255) |

------

### 通过十六进制（Hex）的颜色值排序

[查看以颜色名称排序的颜色列表](https://www.runoob.com/html/html-colornames.html)

| 颜色名                                                       | HEX                                                        | Color |
| :----------------------------------------------------------- | :--------------------------------------------------------- | :---- |
| [Black](https://www.runoob.com/try/color.php?color=Black)    | [#000000](https://www.runoob.com/try/color.php?hex=000000) |       |
| [Navy](https://www.runoob.com/try/color.php?color=Navy)      | [#000080](https://www.runoob.com/try/color.php?hex=000080) |       |
| [DarkBlue](https://www.runoob.com/try/color.php?color=DarkBlue) | [#00008B](https://www.runoob.com/try/color.php?hex=00008B) |       |
| [MediumBlue](https://www.runoob.com/try/color.php?color=MediumBlue) | [#0000CD](https://www.runoob.com/try/color.php?hex=0000CD) |       |
| [Blue](https://www.runoob.com/try/color.php?color=Blue)      | [#0000FF](https://www.runoob.com/try/color.php?hex=0000FF) |       |
| [DarkGreen](https://www.runoob.com/try/color.php?color=DarkGreen) | [#006400](https://www.runoob.com/try/color.php?hex=006400) |       |
| [Green](https://www.runoob.com/try/color.php?color=Green)    | [#008000](https://www.runoob.com/try/color.php?hex=008000) |       |
| [Teal](https://www.runoob.com/try/color.php?color=Teal)      | [#008080](https://www.runoob.com/try/color.php?hex=008080) |       |
| [DarkCyan](https://www.runoob.com/try/color.php?color=DarkCyan) | [#008B8B](https://www.runoob.com/try/color.php?hex=008B8B) |       |
| [DeepSkyBlue](https://www.runoob.com/try/color.php?color=DeepSkyBlue) | [#00BFFF](https://www.runoob.com/try/color.php?hex=00BFFF) |       |
| [DarkTurquoise](https://www.runoob.com/try/color.php?color=DarkTurquoise) | [#00CED1](https://www.runoob.com/try/color.php?hex=00CED1) |       |
| [MediumSpringGreen](https://www.runoob.com/try/color.php?color=MediumSpringGreen) | [#00FA9A](https://www.runoob.com/try/color.php?hex=00FA9A) |       |
| [Lime](https://www.runoob.com/try/color.php?color=Lime)      | [#00FF00](https://www.runoob.com/try/color.php?hex=00FF00) |       |
| [SpringGreen](https://www.runoob.com/try/color.php?color=SpringGreen) | [#00FF7F](https://www.runoob.com/try/color.php?hex=00FF7F) |       |
| [Aqua](https://www.runoob.com/try/color.php?color=Aqua)      | [#00FFFF](https://www.runoob.com/try/color.php?hex=00FFFF) |       |
| [Cyan](https://www.runoob.com/try/color.php?color=Cyan)      | [#00FFFF](https://www.runoob.com/try/color.php?hex=00FFFF) |       |
| [MidnightBlue](https://www.runoob.com/try/color.php?color=MidnightBlue) | [#191970](https://www.runoob.com/try/color.php?hex=191970) |       |
| [DodgerBlue](https://www.runoob.com/try/color.php?color=DodgerBlue) | [#1E90FF](https://www.runoob.com/try/color.php?hex=1E90FF) |       |
| [LightSeaGreen](https://www.runoob.com/try/color.php?color=LightSeaGreen) | [#20B2AA](https://www.runoob.com/try/color.php?hex=20B2AA) |       |
| [ForestGreen](https://www.runoob.com/try/color.php?color=ForestGreen) | [#228B22](https://www.runoob.com/try/color.php?hex=228B22) |       |
| [SeaGreen](https://www.runoob.com/try/color.php?color=SeaGreen) | [#2E8B57](https://www.runoob.com/try/color.php?hex=2E8B57) |       |
| [DarkSlateGray](https://www.runoob.com/try/color.php?color=DarkSlateGray) | [#2F4F4F](https://www.runoob.com/try/color.php?hex=2F4F4F) |       |
| [LimeGreen](https://www.runoob.com/try/color.php?color=LimeGreen) | [#32CD32](https://www.runoob.com/try/color.php?hex=32CD32) |       |
| [MediumSeaGreen](https://www.runoob.com/try/color.php?color=MediumSeaGreen) | [#3CB371](https://www.runoob.com/try/color.php?hex=3CB371) |       |
| [Turquoise](https://www.runoob.com/try/color.php?color=Turquoise) | [#40E0D0](https://www.runoob.com/try/color.php?hex=40E0D0) |       |
| [RoyalBlue](https://www.runoob.com/try/color.php?color=RoyalBlue) | [#4169E1](https://www.runoob.com/try/color.php?hex=4169E1) |       |
| [SteelBlue](https://www.runoob.com/try/color.php?color=SteelBlue) | [#4682B4](https://www.runoob.com/try/color.php?hex=4682B4) |       |
| [DarkSlateBlue](https://www.runoob.com/try/color.php?color=DarkSlateBlue) | [#483D8B](https://www.runoob.com/try/color.php?hex=483D8B) |       |
| [MediumTurquoise](https://www.runoob.com/try/color.php?color=MediumTurquoise) | [#48D1CC](https://www.runoob.com/try/color.php?hex=48D1CC) |       |
| [Indigo ](https://www.runoob.com/try/color.php?color=Indigo) | [#4B0082](https://www.runoob.com/try/color.php?hex=4B0082) |       |
| [DarkOliveGreen](https://www.runoob.com/try/color.php?color=DarkOliveGreen) | [#556B2F](https://www.runoob.com/try/color.php?hex=556B2F) |       |
| [CadetBlue](https://www.runoob.com/try/color.php?color=CadetBlue) | [#5F9EA0](https://www.runoob.com/try/color.php?hex=5F9EA0) |       |
| [CornflowerBlue](https://www.runoob.com/try/color.php?color=CornflowerBlue) | [#6495ED](https://www.runoob.com/try/color.php?hex=6495ED) |       |
| [MediumAquaMarine](https://www.runoob.com/try/color.php?color=MediumAquaMarine) | [#66CDAA](https://www.runoob.com/try/color.php?hex=66CDAA) |       |
| [DimGray](https://www.runoob.com/try/color.php?color=DimGray) | [#696969](https://www.runoob.com/try/color.php?hex=696969) |       |
| [SlateBlue](https://www.runoob.com/try/color.php?color=SlateBlue) | [#6A5ACD](https://www.runoob.com/try/color.php?hex=6A5ACD) |       |
| [OliveDrab](https://www.runoob.com/try/color.php?color=OliveDrab) | [#6B8E23](https://www.runoob.com/try/color.php?hex=6B8E23) |       |
| [SlateGray](https://www.runoob.com/try/color.php?color=SlateGray) | [#708090](https://www.runoob.com/try/color.php?hex=708090) |       |
| [LightSlateGray](https://www.runoob.com/try/color.php?color=LightSlateGray) | [#778899](https://www.runoob.com/try/color.php?hex=778899) |       |
| [MediumSlateBlue](https://www.runoob.com/try/color.php?color=MediumSlateBlue) | [#7B68EE](https://www.runoob.com/try/color.php?hex=7B68EE) |       |
| [LawnGreen](https://www.runoob.com/try/color.php?color=LawnGreen) | [#7CFC00](https://www.runoob.com/try/color.php?hex=7CFC00) |       |
| [Chartreuse](https://www.runoob.com/try/color.php?color=Chartreuse) | [#7FFF00](https://www.runoob.com/try/color.php?hex=7FFF00) |       |
| [Aquamarine](https://www.runoob.com/try/color.php?color=Aquamarine) | [#7FFFD4](https://www.runoob.com/try/color.php?hex=7FFFD4) |       |
| [Maroon](https://www.runoob.com/try/color.php?color=Maroon)  | [#800000](https://www.runoob.com/try/color.php?hex=800000) |       |
| [Purple](https://www.runoob.com/try/color.php?color=Purple)  | [#800080](https://www.runoob.com/try/color.php?hex=800080) |       |
| [Olive](https://www.runoob.com/try/color.php?color=Olive)    | [#808000](https://www.runoob.com/try/color.php?hex=808000) |       |
| [Gray](https://www.runoob.com/try/color.php?color=Gray)      | [#808080](https://www.runoob.com/try/color.php?hex=808080) |       |
| [SkyBlue](https://www.runoob.com/try/color.php?color=SkyBlue) | [#87CEEB](https://www.runoob.com/try/color.php?hex=87CEEB) |       |
| [LightSkyBlue](https://www.runoob.com/try/color.php?color=LightSkyBlue) | [#87CEFA](https://www.runoob.com/try/color.php?hex=87CEFA) |       |
| [BlueViolet](https://www.runoob.com/try/color.php?color=BlueViolet) | [#8A2BE2](https://www.runoob.com/try/color.php?hex=8A2BE2) |       |
| [DarkRed](https://www.runoob.com/try/color.php?color=DarkRed) | [#8B0000](https://www.runoob.com/try/color.php?hex=8B0000) |       |
| [DarkMagenta](https://www.runoob.com/try/color.php?color=DarkMagenta) | [#8B008B](https://www.runoob.com/try/color.php?hex=8B008B) |       |
| [SaddleBrown](https://www.runoob.com/try/color.php?color=SaddleBrown) | [#8B4513](https://www.runoob.com/try/color.php?hex=8B4513) |       |
| [DarkSeaGreen](https://www.runoob.com/try/color.php?color=DarkSeaGreen) | [#8FBC8F](https://www.runoob.com/try/color.php?hex=8FBC8F) |       |
| [LightGreen](https://www.runoob.com/try/color.php?color=LightGreen) | [#90EE90](https://www.runoob.com/try/color.php?hex=90EE90) |       |
| [MediumPurple](https://www.runoob.com/try/color.php?color=MediumPurple) | [#9370DB](https://www.runoob.com/try/color.php?hex=9370DB) |       |
| [DarkViolet](https://www.runoob.com/try/color.php?color=DarkViolet) | [#9400D3](https://www.runoob.com/try/color.php?hex=9400D3) |       |
| [PaleGreen](https://www.runoob.com/try/color.php?color=PaleGreen) | [#98FB98](https://www.runoob.com/try/color.php?hex=98FB98) |       |
| [DarkOrchid](https://www.runoob.com/try/color.php?color=DarkOrchid) | [#9932CC](https://www.runoob.com/try/color.php?hex=9932CC) |       |
| [YellowGreen](https://www.runoob.com/try/color.php?color=YellowGreen) | [#9ACD32](https://www.runoob.com/try/color.php?hex=9ACD32) |       |
| [Sienna](https://www.runoob.com/try/color.php?color=Sienna)  | [#A0522D](https://www.runoob.com/try/color.php?hex=A0522D) |       |
| [Brown](https://www.runoob.com/try/color.php?color=Brown)    | [#A52A2A](https://www.runoob.com/try/color.php?hex=A52A2A) |       |
| [DarkGray](https://www.runoob.com/try/color.php?color=DarkGray) | [#A9A9A9](https://www.runoob.com/try/color.php?hex=A9A9A9) |       |
| [LightBlue](https://www.runoob.com/try/color.php?color=LightBlue) | [#ADD8E6](https://www.runoob.com/try/color.php?hex=ADD8E6) |       |
| [GreenYellow](https://www.runoob.com/try/color.php?color=GreenYellow) | [#ADFF2F](https://www.runoob.com/try/color.php?hex=ADFF2F) |       |
| [PaleTurquoise](https://www.runoob.com/try/color.php?color=PaleTurquoise) | [#AFEEEE](https://www.runoob.com/try/color.php?hex=AFEEEE) |       |
| [LightSteelBlue](https://www.runoob.com/try/color.php?color=LightSteelBlue) | [#B0C4DE](https://www.runoob.com/try/color.php?hex=B0C4DE) |       |
| [PowderBlue](https://www.runoob.com/try/color.php?color=PowderBlue) | [#B0E0E6](https://www.runoob.com/try/color.php?hex=B0E0E6) |       |
| [FireBrick](https://www.runoob.com/try/color.php?color=FireBrick) | [#B22222](https://www.runoob.com/try/color.php?hex=B22222) |       |
| [DarkGoldenRod](https://www.runoob.com/try/color.php?color=DarkGoldenRod) | [#B8860B](https://www.runoob.com/try/color.php?hex=B8860B) |       |
| [MediumOrchid](https://www.runoob.com/try/color.php?color=MediumOrchid) | [#BA55D3](https://www.runoob.com/try/color.php?hex=BA55D3) |       |
| [RosyBrown](https://www.runoob.com/try/color.php?color=RosyBrown) | [#BC8F8F](https://www.runoob.com/try/color.php?hex=BC8F8F) |       |
| [DarkKhaki](https://www.runoob.com/try/color.php?color=DarkKhaki) | [#BDB76B](https://www.runoob.com/try/color.php?hex=BDB76B) |       |
| [Silver](https://www.runoob.com/try/color.php?color=Silver)  | [#C0C0C0](https://www.runoob.com/try/color.php?hex=C0C0C0) |       |
| [MediumVioletRed](https://www.runoob.com/try/color.php?color=MediumVioletRed) | [#C71585](https://www.runoob.com/try/color.php?hex=C71585) |       |
| [IndianRed ](https://www.runoob.com/try/color.php?color=IndianRed) | [#CD5C5C](https://www.runoob.com/try/color.php?hex=CD5C5C) |       |
| [Peru](https://www.runoob.com/try/color.php?color=Peru)      | [#CD853F](https://www.runoob.com/try/color.php?hex=CD853F) |       |
| [Chocolate](https://www.runoob.com/try/color.php?color=Chocolate) | [#D2691E](https://www.runoob.com/try/color.php?hex=D2691E) |       |
| [Tan](https://www.runoob.com/try/color.php?color=Tan)        | [#D2B48C](https://www.runoob.com/try/color.php?hex=D2B48C) |       |
| [LightGray](https://www.runoob.com/try/color.php?color=LightGray) | [#D3D3D3](https://www.runoob.com/try/color.php?hex=D3D3D3) |       |
| [Thistle](https://www.runoob.com/try/color.php?color=Thistle) | [#D8BFD8](https://www.runoob.com/try/color.php?hex=D8BFD8) |       |
| [Orchid](https://www.runoob.com/try/color.php?color=Orchid)  | [#DA70D6](https://www.runoob.com/try/color.php?hex=DA70D6) |       |
| [GoldenRod](https://www.runoob.com/try/color.php?color=GoldenRod) | [#DAA520](https://www.runoob.com/try/color.php?hex=DAA520) |       |
| [PaleVioletRed](https://www.runoob.com/try/color.php?color=PaleVioletRed) | [#DB7093](https://www.runoob.com/try/color.php?hex=DB7093) |       |
| [Crimson](https://www.runoob.com/try/color.php?color=Crimson) | [#DC143C](https://www.runoob.com/try/color.php?hex=DC143C) |       |
| [Gainsboro](https://www.runoob.com/try/color.php?color=Gainsboro) | [#DCDCDC](https://www.runoob.com/try/color.php?hex=DCDCDC) |       |
| [Plum](https://www.runoob.com/try/color.php?color=Plum)      | [#DDA0DD](https://www.runoob.com/try/color.php?hex=DDA0DD) |       |
| [BurlyWood](https://www.runoob.com/try/color.php?color=BurlyWood) | [#DEB887](https://www.runoob.com/try/color.php?hex=DEB887) |       |
| [LightCyan](https://www.runoob.com/try/color.php?color=LightCyan) | [#E0FFFF](https://www.runoob.com/try/color.php?hex=E0FFFF) |       |
| [Lavender](https://www.runoob.com/try/color.php?color=Lavender) | [#E6E6FA](https://www.runoob.com/try/color.php?hex=E6E6FA) |       |
| [DarkSalmon](https://www.runoob.com/try/color.php?color=DarkSalmon) | [#E9967A](https://www.runoob.com/try/color.php?hex=E9967A) |       |
| [Violet](https://www.runoob.com/try/color.php?color=Violet)  | [#EE82EE](https://www.runoob.com/try/color.php?hex=EE82EE) |       |
| [PaleGoldenRod](https://www.runoob.com/try/color.php?color=PaleGoldenRod) | [#EEE8AA](https://www.runoob.com/try/color.php?hex=EEE8AA) |       |
| [LightCoral](https://www.runoob.com/try/color.php?color=LightCoral) | [#F08080](https://www.runoob.com/try/color.php?hex=F08080) |       |
| [Khaki](https://www.runoob.com/try/color.php?color=Khaki)    | [#F0E68C](https://www.runoob.com/try/color.php?hex=F0E68C) |       |
| [AliceBlue](https://www.runoob.com/try/color.php?color=AliceBlue) | [#F0F8FF](https://www.runoob.com/try/color.php?hex=F0F8FF) |       |
| [HoneyDew](https://www.runoob.com/try/color.php?color=HoneyDew) | [#F0FFF0](https://www.runoob.com/try/color.php?hex=F0FFF0) |       |
| [Azure](https://www.runoob.com/try/color.php?color=Azure)    | [#F0FFFF](https://www.runoob.com/try/color.php?hex=F0FFFF) |       |
| [SandyBrown](https://www.runoob.com/try/color.php?color=SandyBrown) | [#F4A460](https://www.runoob.com/try/color.php?hex=F4A460) |       |
| [Wheat](https://www.runoob.com/try/color.php?color=Wheat)    | [#F5DEB3](https://www.runoob.com/try/color.php?hex=F5DEB3) |       |
| [Beige](https://www.runoob.com/try/color.php?color=Beige)    | [#F5F5DC](https://www.runoob.com/try/color.php?hex=F5F5DC) |       |
| [WhiteSmoke](https://www.runoob.com/try/color.php?color=WhiteSmoke) | [#F5F5F5](https://www.runoob.com/try/color.php?hex=F5F5F5) |       |
| [MintCream](https://www.runoob.com/try/color.php?color=MintCream) | [#F5FFFA](https://www.runoob.com/try/color.php?hex=F5FFFA) |       |
| [GhostWhite](https://www.runoob.com/try/color.php?color=GhostWhite) | [#F8F8FF](https://www.runoob.com/try/color.php?hex=F8F8FF) |       |
| [Salmon](https://www.runoob.com/try/color.php?color=Salmon)  | [#FA8072](https://www.runoob.com/try/color.php?hex=FA8072) |       |
| [AntiqueWhite](https://www.runoob.com/try/color.php?color=AntiqueWhite) | [#FAEBD7](https://www.runoob.com/try/color.php?hex=FAEBD7) |       |
| [Linen](https://www.runoob.com/try/color.php?color=Linen)    | [#FAF0E6](https://www.runoob.com/try/color.php?hex=FAF0E6) |       |
| [LightGoldenRodYellow](https://www.runoob.com/try/color.php?color=LightGoldenRodYellow) | [#FAFAD2](https://www.runoob.com/try/color.php?hex=FAFAD2) |       |
| [OldLace](https://www.runoob.com/try/color.php?color=OldLace) | [#FDF5E6](https://www.runoob.com/try/color.php?hex=FDF5E6) |       |
| [Red](https://www.runoob.com/try/color.php?color=Red)        | [#FF0000](https://www.runoob.com/try/color.php?hex=FF0000) |       |
| [Fuchsia](https://www.runoob.com/try/color.php?color=Fuchsia) | [#FF00FF](https://www.runoob.com/try/color.php?hex=FF00FF) |       |
| [Magenta](https://www.runoob.com/try/color.php?color=Magenta) | [#FF00FF](https://www.runoob.com/try/color.php?hex=FF00FF) |       |
| [DeepPink](https://www.runoob.com/try/color.php?color=DeepPink) | [#FF1493](https://www.runoob.com/try/color.php?hex=FF1493) |       |
| [OrangeRed](https://www.runoob.com/try/color.php?color=OrangeRed) | [#FF4500](https://www.runoob.com/try/color.php?hex=FF4500) |       |
| [Tomato](https://www.runoob.com/try/color.php?color=Tomato)  | [#FF6347](https://www.runoob.com/try/color.php?hex=FF6347) |       |
| [HotPink](https://www.runoob.com/try/color.php?color=HotPink) | [#FF69B4](https://www.runoob.com/try/color.php?hex=FF69B4) |       |
| [Coral](https://www.runoob.com/try/color.php?color=Coral)    | [#FF7F50](https://www.runoob.com/try/color.php?hex=FF7F50) |       |
| [DarkOrange](https://www.runoob.com/try/color.php?color=DarkOrange) | [#FF8C00](https://www.runoob.com/try/color.php?hex=FF8C00) |       |
| [LightSalmon](https://www.runoob.com/try/color.php?color=LightSalmon) | [#FFA07A](https://www.runoob.com/try/color.php?hex=FFA07A) |       |
| [Orange](https://www.runoob.com/try/color.php?color=Orange)  | [#FFA500](https://www.runoob.com/try/color.php?hex=FFA500) |       |
| [LightPink](https://www.runoob.com/try/color.php?color=LightPink) | [#FFB6C1](https://www.runoob.com/try/color.php?hex=FFB6C1) |       |
| [Pink](https://www.runoob.com/try/color.php?color=Pink)      | [#FFC0CB](https://www.runoob.com/try/color.php?hex=FFC0CB) |       |
| [Gold](https://www.runoob.com/try/color.php?color=Gold)      | [#FFD700](https://www.runoob.com/try/color.php?hex=FFD700) |       |
| [PeachPuff](https://www.runoob.com/try/color.php?color=PeachPuff) | [#FFDAB9](https://www.runoob.com/try/color.php?hex=FFDAB9) |       |
| [NavajoWhite](https://www.runoob.com/try/color.php?color=NavajoWhite) | [#FFDEAD](https://www.runoob.com/try/color.php?hex=FFDEAD) |       |
| [Moccasin](https://www.runoob.com/try/color.php?color=Moccasin) | [#FFE4B5](https://www.runoob.com/try/color.php?hex=FFE4B5) |       |
| [Bisque](https://www.runoob.com/try/color.php?color=Bisque)  | [#FFE4C4](https://www.runoob.com/try/color.php?hex=FFE4C4) |       |
| [MistyRose](https://www.runoob.com/try/color.php?color=MistyRose) | [#FFE4E1](https://www.runoob.com/try/color.php?hex=FFE4E1) |       |
| [BlanchedAlmond](https://www.runoob.com/try/color.php?color=BlanchedAlmond) | [#FFEBCD](https://www.runoob.com/try/color.php?hex=FFEBCD) |       |
| [PapayaWhip](https://www.runoob.com/try/color.php?color=PapayaWhip) | [#FFEFD5](https://www.runoob.com/try/color.php?hex=FFEFD5) |       |
| [LavenderBlush](https://www.runoob.com/try/color.php?color=LavenderBlush) | [#FFF0F5](https://www.runoob.com/try/color.php?hex=FFF0F5) |       |
| [SeaShell](https://www.runoob.com/try/color.php?color=SeaShell) | [#FFF5EE](https://www.runoob.com/try/color.php?hex=FFF5EE) |       |
| [Cornsilk](https://www.runoob.com/try/color.php?color=Cornsilk) | [#FFF8DC](https://www.runoob.com/try/color.php?hex=FFF8DC) |       |
| [LemonChiffon](https://www.runoob.com/try/color.php?color=LemonChiffon) | [#FFFACD](https://www.runoob.com/try/color.php?hex=FFFACD) |       |
| [FloralWhite](https://www.runoob.com/try/color.php?color=FloralWhite) | [#FFFAF0](https://www.runoob.com/try/color.php?hex=FFFAF0) |       |
| [Snow](https://www.runoob.com/try/color.php?color=Snow)      | [#FFFAFA](https://www.runoob.com/try/color.php?hex=FFFAFA) |       |
| [Yellow](https://www.runoob.com/try/color.php?color=Yellow)  | [#FFFF00](https://www.runoob.com/try/color.php?hex=FFFF00) |       |
| [LightYellow](https://www.runoob.com/try/color.php?color=LightYellow) | [#FFFFE0](https://www.runoob.com/try/color.php?hex=FFFFE0) |       |
| [Ivory](https://www.runoob.com/try/color.php?color=Ivory)    | [#FFFFF0](https://www.runoob.com/try/color.php?hex=FFFFF0) |       |
| [White](https://www.runoob.com/try/color.php?color=White)    | [#FFFFFF](https://www.runoob.com/try/color.php?hex=FFFFFF) |       |

## 二十三.HTML 脚本

------

JavaScript 使 HTML 页面具有更强的动态和交互性。

**在线实例**

[插入一段脚本](https://www.runoob.com/try/try.php?filename=tryhtml_script)
如何将脚本插入 HTML 文档。

[使用  标签](https://www.runoob.com/try/try.php?filename=tryhtml_noscript)
如何应对不支持脚本或禁用脚本的浏览器。

------

### HTML script 标签

<script> 标签用于定义客户端脚本，比如 JavaScript。

<script> 元素既可包含脚本语句，也可通过 src 属性指向外部脚本文件。

JavaScript 最常用于图片操作、表单验证以及内容动态更新。

下面的脚本会向浏览器输出"Hello World!"：

**实例**

<script> document.write("Hello World!"); </script>


[尝试一下 »](https://www.runoob.com/try/try.php?filename=tryhtml_script)

![Remark](https://www.runoob.com/images/lamp.gif)**Tip:** 学习更多关于Javascript教程，请查看[JavaScript 教程](https://www.runoob.com/js/js-tutorial.html)!

------

## 二十四.HTML noscript 标签

<noscript> 标签提供无法使用脚本时的替代内容，比方在浏览器禁用脚本时，或浏览器不支持客户端脚本时。

<noscript>元素可包含普通 HTML 页面的 body 元素中能够找到的所有元素。

只有在浏览器不支持脚本或者禁用脚本时，才会显示 <noscript> 元素中的内容：

**实例**

<script> document.write("Hello World!") </script> <noscript>抱歉，你的浏览器不支持 JavaScript!</noscript>

------

### JavaScript体验(来自本站javascript教程)

JavaScript实例代码:

**JavaScript可以直接在HTML输出:**

document.write("<p>这是一个段落。</p>");

### JavaScript事件响应:

<button type="button" onclick="myFunction()">点我！</button>

### JavaScript处理 HTML 样式:

document.getElementById("demo").style.color="#ff0000";

------

### HTML 脚本标签

| 标签                                                      | 描述                 |
| :-------------------------------------------------------- | :------------------- |
| [](https://www.runoob.com/tags/tag-script.html)script     | 定义了客户端脚本     |
| [](https://www.runoob.com/tags/tag-noscript.html)noscript | 定义了不支持脚本浏览 |

## 二十五.HTML 字符实体

------

HTML 中的预留字符必须被替换为字符实体。

一些在键盘上找不到的字符也可以使用字符实体来替换。

------

### HTML 实体

在 HTML 中，某些字符是预留的。

在 HTML 中不能使用小于号（<）和大于号（>），这是因为浏览器会误认为它们是标签。

如果希望正确地显示预留字符，我们必须在 HTML 源代码中使用字符实体（character entities）。 字符实体类似这样：

&*entity_name*;

或

&#*entity_number*;

如需显示小于号，我们必须这样写：**<** 或 **<** 或 **<**

![Remark](https://www.runoob.com/images/lamp.gif)**提示：** 使用实体名而不是数字的好处是，名称易于记忆。不过坏处是，浏览器也许并不支持所有实体名称（对实体数字的支持却很好）。

------

### 不间断空格(Non-breaking Space)

HTML 中的常用字符实体是不间断空格(&nbsp;)。

浏览器总是会截短 HTML 页面中的空格。如果您在文本中写 10 个空格，在显示该页面之前，浏览器会删除它们中的 9 个。如需在页面中增加空格的数量，您需要使用 &nbsp; 字符实体。

------

### 结合音标符

发音符号是加到字母上的一个"glyph(字形)"。

一些变音符号, 如 尖音符 ( ̀) 和 抑音符 ( ́) 。

变音符号可以出现字母的上面和下面，或者字母里面，或者两个字母间。

变音符号可以与字母、数字字符的组合来使用。

以下是一些实例:

| 音标符 | 字符 | Construct | 输出结果 |
| :----- | :--- | :-------- | :------- |
| ̀       | a    | a&#768;   | à        |
| ́       | a    | a&#769;   | á        |
| ̂       | a    | a&#770;   | â        |
| ̃       | a    | a&#771;   | ã        |
| ̀       | O    | O&#768;   | Ò        |
| ́       | O    | O&#769;   | Ó        |
| ̂       | O    | O&#770;   | Ô        |
| ̃       | O    | O&#771;   | Õ        |



------

### HTML字符实体

 实体名称对大小写敏感！

| 显示结果 | 描述        | 实体名称          | 实体编号 |
| :------- | :---------- | :---------------- | :------- |
|          | 空格        | &nbsp;            | &#160;   |
| <        | 小于号      | &lt;              | &#60;    |
| >        | 大于号      | &gt;              | &#62;    |
| &        | 和号        | &amp;             | &#38;    |
| "        | 引号        | &quot;            | &#34;    |
| '        | 撇号        | &apos; (IE不支持) | &#39;    |
| ￠       | 分          | &cent;            | &#162;   |
| £        | 镑          | &pound;           | &#163;   |
| ¥        | 人民币/日元 | &yen;             | &#165;   |
| €        | 欧元        | &euro;            | &#8364;  |
| §        | 小节        | &sect;            | &#167;   |
| ©        | 版权        | &copy;            | &#169;   |
| ®        | 注册商标    | &reg;             | &#174;   |
| ™        | 商标        | &trade;           | &#8482;  |
| ×        | 乘号        | &times;           | &#215;   |
| ÷        | 除号        | &divide;          | &#247;   |

虽然 html 不区分大小写，但实体字符对大小写敏感。

查看本站完整的HTML实体：请点击 [HTML 实体参考手册](https://www.runoob.com/tags/ref-entities.html)。

## 二十六.HTML 统一资源定位器(Uniform Resource Locators)

------

URL 是一个网页地址。

URL可以由字母组成，如"runoob.com"，或互联网协议（IP）地址： 192.68.20.50。大多数人进入网站使用网站域名来访问，因为 名字比数字更容易记住。

------

### URL - 统一资源定位器

Web浏览器通过URL从Web服务器请求页面。

当您点击 HTML 页面中的某个链接时，对应的 <a> 标签指向万维网上的一个地址。

一个统一资源定位器(URL) 用于定位万维网上的文档。

一个网页地址实例: http://www.runoob.com/html/html-tutorial.html 语法规则:

**scheme`://`host.domain`:`port`/`path`/`filename**

说明:

- - scheme - 定义因特网服务的类型。最常见的类型是 http
  - host - 定义域主机（http 的默认主机是 www）
  - domain - 定义因特网域名，比如 runoob.com
  - :port - 定义主机上的端口号（http 的默认端口号是 80）
  - path - 定义服务器上的路径（如果省略，则文档必须位于网站的根目录中）。
  - filename - 定义文档/资源的名称

------

### 常见的 URL Scheme

以下是一些URL scheme：

| Scheme | 访问               | 用于...                             |
| :----- | :----------------- | :---------------------------------- |
| http   | 超文本传输协议     | 以 http:// 开头的普通网页。不加密。 |
| https  | 安全超文本传输协议 | 安全网页，加密所有信息交换。        |
| ftp    | 文件传输协议       | 用于将文件下载或上传至网站。        |
| file   |                    | 您计算机上的文件。                  |

------

### URL 字符编码

URL 只能使用 [ASCII 字符集](https://www.runoob.com/tags/html-ascii.html).

来通过因特网进行发送。由于 URL 常常会包含 ASCII 集合之外的字符，URL 必须转换为有效的 ASCII 格式。

URL 编码使用 "%" 其后跟随两位的十六进制数来替换非 ASCII 字符。

URL 不能包含空格。URL 编码通常使用 + 来替换空格。

------

**在线实例**

如果您点击下面的"提交"按钮，浏览器会在发送输入之前对其进行 URL 编码。服务器上的页面会显示出接收到的输入。

```python
<html>

<head>

<meta http-equiv="Content-Type" content="text/html;charset=utf-8">

</head>

<body>


<h2>接收到的输入如下：</h2>


text=runoob.com

<p>该页面是从服务器为您返回的。服务器已经处理了您的输入，并返回结果。</p>


<p>讲解服务器如何处理输入已经超出了 HTML 教程的范畴。如果您希望学习更多有关处理表单输入的知识，请阅读我们的 PHP 和 ASP 教程。</p>


<p>请使用浏览器中的后退按钮返回刚才的例子。</p>


</body>

</html>
```

试着输入一些字符，然后再次点击提交按钮。

------

### URL 编码实例

| 字符 | URL 编码 |
| :--- | :------- |
| €    | %80      |
| £    | %A3      |
| ©    | %A9      |
| ®    | %AE      |
| À    | %C0      |
| Á    | %C1      |
| Â    | %C2      |
| Ã    | %C3      |
| Ä    | %C4      |
| Å    | %C5      |

如需完整的 URL 编码参考，请访问我们的 [URL 编码参考手册](https://www.runoob.com/tags/html-urlencode.html)。

## 二十七.HTML 速查列表

------

HTML 速查列表. 你可以打印它，以备日常使用。

------

### HTML 基本文档

```python
<!DOCTYPE html> 
<html> 
<head> 
<title>文档标题</title> 
</head> 
<body> 
可见文本... 
</body> 
</html>
```

------

### 基本标签（Basic Tags）

<h1>最大的标题</h1> <h2> . . . </h2> <h3> . . . </h3> <h4> . . . </h4> <h5> . . . </h5> <h6>最小的标题</h6>   <p>这是一个段落。</p> <br> （换行） <hr> （水平线） <!-- 这是注释 -->

------

### 文本格式化（Formatting）

```python
<b>粗体文本</b>
<code>计算机代码</code> 
<em>强调文本</em>
<i>斜体文本</i> 
<kbd>键盘输入</kbd>  
<pre>预格式化文本</pre> 
<small>更小的文本</small> 
<strong>重要的文本</strong>   
<abbr> （缩写） 
<address> （联系信息） 
<bdo> （文字方向） 
<blockquote> （从另一个源引用的部分） 
<cite> （工作的名称） 
<del> （删除的文本） 
<ins> （插入的文本） 
<sub> （下标文本） 
<sup> （上标文本）
```

------

### 链接（Links）

普通的链接：<a href="http://www.example.com/">链接文本</a> 图像链接： <a href="http://www.example.com/"><img src="URL" alt="替换文本"></a> 邮件链接： <a href="mailto:webmaster@example.com">发送e-mail</a> 书签： <a id="tips">提示部分</a> <a href="#tips">跳到提示部分</a>

------

### 图片（Images）

<img src="URL" alt="替换文本" height="42" width="42">

------

### 样式/区块（Styles/Sections）

```python
### 

<style type="text/css">

h1 {color:red;} p {color:blue;}

</style> <div>文档中的块级元素</div> <span>文档中的内联元素
```

------

### 无序列表

```python
<ul>    
<li>项目</li>    
<li>项目</li> 
</ul>
```

------

### 有序列表

```python
<ol>    
<li>第一项</li>    
<li>第二项</li> 
</ol>
```

------

### 定义列表

```python
<dl>  
<dt>项目 1</dt>    
<dd>描述项目 1</dd>  
<dt>项目 2</dt>    
<dd>描述项目 2</dd> 
</dl>
```

------

### 表格（Tables）

<table border="1">   <tr>     <th>表格标题</th>     <th>表格标题</th>   </tr>   <tr>     <td>表格数据</td>     <td>表格数据</td>   </tr> </table>

------

### 框架（Iframe）

<iframe src="demo_iframe.htm"></iframe>

------

### 表单（Forms）

```python
<form action="demo_form.php" method="post/get"> <input type="text" name="email" size="40" maxlength="50"> 
<input type="password"> 
<input type="checkbox" checked="checked"> 
<input type="radio" checked="checked"> 
<input type="submit" value="Send"> 
<input type="reset"> 
<input type="hidden"> 
<select> 
<option>苹果</option> 
<option selected="selected">香蕉</option> <option>樱桃</option> 
</select> 
<textarea name="comment" rows="60" cols="20"></textarea>  
</form>
```

------

### 实体（Entities）

```python
&lt; 等同于 < 
&gt; 等同于 > 
&#169; 等同于 ©
```

## 二十八.HTML 标签简写及全称

下表列出了 HTML 标签简写及全称：

| 标签        | 英文全称                  | 中文说明                       |
| :---------- | :------------------------ | :----------------------------- |
| a           | Anchor                    | 锚                             |
| abbr        | Abbreviation              | 缩写词                         |
| acronym     | Acronym                   | 取首字母的缩写词               |
| address     | Address                   | 地址                           |
| alt         | alter                     | 替用(一般是图片显示不出的提示) |
| b           | Bold                      | 粗体（文本）                   |
| bdo         | Bi-Directional Override   | 文本显示方向                   |
| big         | Big                       | 变大（文本）                   |
| blockquote  | Block Quotation           | 区块引用语                     |
| br          | Break                     | 换行                           |
| cell        | cell                      | 巢                             |
| cellpadding | cellpadding               | 巢补白                         |
| cellspacing | cellspacing               | 巢空间                         |
| center      | Centered                  | 居中（文本）                   |
| cite        | Citation                  | 引用                           |
| code        | Code                      | 源代码（文本）                 |
| dd          | Definition Description    | 定义描述                       |
| del         | Deleted                   | 删除（的文本）                 |
| dfn         | Defines a Definition Term | 定义定义条目                   |
| div         | Division                  | 分隔                           |
| dl          | Definition List           | 定义列表                       |
| dt          | Definition Term           | 定义术语                       |
| em          | Emphasized                | 加重（文本）                   |
| font        | Font                      | 字体                           |
| h1~h6       | Header 1 to Header 6      | 标题1到标题6                   |
| hr          | Horizontal Rule           | 水平尺                         |
| href        | hypertext reference       | 超文本引用                     |
| i           | Italic                    | 斜体（文本）                   |
| iframe      | Inline frame              | 定义内联框架                   |
| ins         | Inserted                  | 插入（的文本）                 |
| kbd         | Keyboard                  | 键盘（文本）                   |
| li          | List Item                 | 列表项目                       |
| nl          | navigation lists          | 导航列表                       |
| ol          | Ordered List              | 排序列表                       |
| optgroup    | Option group              | 定义选项组                     |
| p           | Paragraph                 | 段落                           |
| pre         | Preformatted              | 预定义格式（文本 ）            |
| q           | Quotation                 | 引用语                         |
| rel         | Reload                    | 加载                           |
| s/ strike   | Strikethrough             | 删除线                         |
| samp        | Sample                    | 示例（文本                     |
| small       | Small                     | 变小（文本）                   |
| span        | Span                      | 范围                           |
| src         | Source                    | 源文件链接                     |
| strong      | Strong                    | 加重（文本）                   |
| sub         | Subscripted               | 下标（文本）                   |
| sup         | Superscripted             | 上标（文本）                   |
| td          | table data cell           | 表格中的一个单元格             |
| th          | table header cell         | 表格中的表头                   |
| tr          | table row                 | 表格中的一行                   |
| tt          | Teletype                  | 打印机（文本）                 |
| u           | Underlined                | 下划线（文本）                 |
| ul          | Unordered List            | 不排序列表                     |
| var         | Variable                  | 变量（文本）                   |

# CSS教程

## CSS 教程

![img](https://www.runoob.com/wp-content/uploads/2013/07/css-logo.png)

**CSS** (Cascading Style Sheets，层叠样式表），是一种用来为结构化文档（如 HTML 文档或 XML 应用）添加样式（字体、间距和颜色等）的计算机语言，**CSS** 文件扩展名为 **.css**。

通过使用 **CSS** 我们可以大大提升网页开发的工作效率！

在我们的 **CSS** 教程中，您会学到如何使用 CSS 同时控制多重网页的样式和布局。

**CSS3** 现在已被大部分现代浏览器支持，而下一版的 **CSS4** 仍在开发中。

**各章节实例**

本 CSS 教程包含了数百个 CSS 在线实例

通过本站的在线编辑器，你可以在线编辑 CSS，并且可以在线查看修改后的效果。

**CSS 实例**

```html
body {    
	background-color:#d0e4fe; 
} 
h1 {    
	color:orange;    
	text-align:center; 
	} 
p {    
	font-family:"Times New Roman";    
	font-size:20px; 
}
```

**CSS 实例**

css 在线150个实例，通过本站编辑器，你可以学习在线查看修改后css的运行效果。

### HTML/CSS/JS 在线工具

HTML/CSS/JS 在线工具可以在线编辑 HTML、CSS、JS 代码，并实时查看效果，你也可以将优质代码保存分享：https://c.runoob.com/front-end/61

### CSS 参考手册

其他更完整的CSS属性、选择器的语法，浏览器支持等资料.

[CSS 属性](https://www.runoob.com/cssref/css-reference.html)

[CSS 选择器参考手册](https://www.runoob.com/cssref/css-selectors.html)

[CSS 声音参考手册](https://www.runoob.com/cssref/css-ref-aural.html)

[CSS 单位](https://www.runoob.com/cssref/css-units.html)

[CSS 颜色参考手册](https://www.runoob.com/cssref/css-colors.html)

## CSS 简介

------

### 你需要具备的知识

在继续学习之前，你需要对下面的知识有基本的了解：

- HTML / XHTML

如果你希望首先学习这些项目，请在 [首页](https://www.runoob.com/) 访问相关教程。

------

### 什么是 CSS?

- CSS 指层叠样式表 (**C**ascading **S**tyle **S**heets)
- 样式定义**如何显示** HTML 元素
- 样式通常存储在**样式表**中
- 把样式添加到 HTML 4.0 中，是为了**解决内容与表现分离的问题**
- **外部样式表**可以极大提高工作效率
- 外部样式表通常存储在 **CSS 文件**中
- 多个样式定义可**层叠**为一个

------

### CSS 实例

一个HTML文档可以显示不同的样式: [查看CSS是如何工作的](https://www.runoob.com/try/demo_source/demo_default.htm)

------

### 样式解决了一个很大的问题

HTML 标签原本被设计为用于定义文档内容，如下实例：

```html
<h1>这是一个标题</h1>
<p>这是一个段落。</p>
```

样式表定义如何显示 HTML 元素，就像 HTML 中的字体标签和颜色属性所起的作用那样。样式通常保存在外部的 .css 文件中。我们只需要编辑一个简单的 CSS 文档就可以改变所有页面的布局和外观。

## CSS 编辑器

可以使用专业的 CSS 编辑器来编辑 CSS，为大家推荐几款常用的编辑器：

- VS Code：https://code.visualstudio.com/
- **阿里 Qoder：**[https://qoder.com/](https://qoder.com/users/sign-up?referral_code=whhACoCj9WryAtAh2HAqjvE2ppbzwWtz)
- Sublime Text：[http://www.sublimetext.com/](https://www.sublimetext.com/)
- 在线编辑器：https://www.jyshare.com/front-end/61/

你可以从以上软件的官网中下载对应的软件，按步骤安装即可。

接下来我们将为大家演示如何使用 VS Code 工具来创建 CSS 文件。

------

### VS Code

Visual Studio Code（简称 VS Code）是一个由微软开发，同时支持 Windows 、 Linux 和 macOS 等操作系统且开放源代码的代码编辑器，编辑器中内置了扩展程序管理的功能。

VS Code 安装教程参考：https://www.runoob.com/vscode/vscode-tutorial.html

**安装必备插件 (Extensions):**
点击 VS Code 左侧边栏的方块图标（Extensions），搜索并安装以下两个插件，它们对新手至关重要：

- **Live Server:** 允许你在浏览器中实时预览网页，保存代码后浏览器会自动刷新。
- **HTML CSS Support:** 增强 CSS 的智能提示。

![img](https://www.runoob.com/wp-content/uploads/2025/12/css-editor-0.png)

#### 第一步: 建立项目结构

在你的电脑上创建一个名为 **my-first-css** 的文件夹

在 VS Code 中打开： 点击 VS Code 左上角的 File -> Open Folder...，选择刚才的文件夹。

- 在左侧资源管理器空白处右键，新建文件 index.html (这是网页骨架)。
- 再次右键，新建文件 style.css (这是网页的皮肤)。

![img](https://www.runoob.com/wp-content/uploads/2025/12/css-editor-1.png)

#### 第二步：编写 HTML 骨架

CSS 必须依附于 HTML 存在，以下是 index.html 文件代码。

在 `<body>` 标签内输入以下代码，并**一定要加上 `<link>` 标签来关联 CSS 文件**：

<!DOCTYPE html> <html> <head>     <meta charset="UTF-8">     <meta name="viewport" content="width=device-width, initial-scale=1.0">     <title>我的 CSS 练习</title>     <link rel="stylesheet" href="style.css"> </head> <body>       <div class="card">         <h1>Hello, CSS!</h1>         <p>这是我用 VS Code 写的第一个样式卡片。</p>         <button>点击我</button>     </div>   </body> </html>

![img](https://www.runoob.com/wp-content/uploads/2025/12/css-editor-2.png)

#### 第三步：编写 CSS 样式

在 style.css 文件中输入以下代码:

**实例**

```html
/\ 给整个页面加个背景色 \*/
body {
  background-color: #f0f2f5;
  font-family: 'Segoe UI', sans-serif;
  display: flex;
  justify-content: center; */\* 水平居中 \*/*
  align-items: center;   */\* 垂直居中 \*/*
  height: 100vh;      */\* 占满屏幕高度 \*/*
  margin: 0;
}

*/\* 设计卡片样式 \*/*
.card {
  background-color: white;
  width: 300px;
  padding: 30px;
  border-radius: 15px;    */\* 圆角 \*/*
  box-shadow: 0 4px 15px rgba(0,0,0,0.1); */\* 阴影 \*/*
  text-align: center;
}

*/\* 标题颜色 \*/*
h1 {
  color: #333;
}

*/\* 按钮样式 \*/*
button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s; */\* 动画过渡 \*/*
}

*/\* 鼠标悬停在按钮上的效果 \*/*
button:hover {
  background-color: #0056b3;
}


```

#### 第四步：运行与预览

1. 回到 `index.html` 文件。
2. 在编辑区任意位置点击 **鼠标右键**。
3. 选择 **"Open with Live Server"**。

![img](https://www.runoob.com/wp-content/uploads/2025/12/css-editor-3.png)

此时，你的默认浏览器会自动弹出，你应该能看到一个居中的白色卡片，上面有标题和按钮。当你把鼠标放在按钮上时，颜色会变深。

运行显示结果类似如下:

![img](https://www.runoob.com/wp-content/uploads/2025/12/css-editor-4.png)

## CSS AI 编程

AI 技术的飞速发展正在深刻改变开发者的工作方式。在 HTML 网页开发中，我们常常被大量细微却高频的重复操作降低效率。因此，AI 的出现可以改变我们的编程方式与提高效率。

AI 对我们来说就是一个可靠的编程助手，给我们提供了实时的建议和解决方案，无论是根据图片生成前端页面、快速修复错误，或者查找关键文档和资源，AI 作为编程助手都能让你事半功倍。

今天为大家推荐一款 VSCode 的插件 Fitten Code，Fitten Code 是由非十大模型驱动的 AI 编程助手，它可以通过 Agent 智能体自动完成大型项目中的功能、自动生成代码，提升开发效率，帮您调试 Bug，节省您的时间，另外还可以对话聊天，解决您编程碰到的问题。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/image1.png)

以上是使用 Fitten Code 的 Agent 功能实现的后台管理网站页面的效果。只需要输入简单的命令就能轻松搭建复杂且自由的 HTML 结构！

除此之外，Fitten Code 免费且还支持 80 多种语言：Python、C++、Javascript、Typescript、Java 等，能够满足不同身份背景的开发者使用。

目前对于 HTML 语言，Fitten Code 支持在多种文本编辑器或 IDE 上使用，接下来我们来详细看看 VS Code 上的安装与使用：

------

### 1、安装

如果您已经安装 VS Code 且版本大于等于 1.68.0，请直接跳过此步骤，否则请点击[[下载\]](https://code.visualstudio.com/download)前往官网下载安装 VS Code。

打开 VS Code，点击左侧 Extensions（扩展）按钮：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/css/image2.png)

在搜索框中搜索关键字 Fitten Code：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/css/image3.png)

在搜索结果中点击 Install：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/css/image4.png)

登录注册后即可开始使用：

![IMG_256](https://static.jyshare.com/images/re/fittencode/202509/css/image5.jpg)

------

### 2、智能补全

打开代码文件，输入一段代码，Fitten Code 就会为您自动补全代码：

![img](https://static.jyshare.com/images/re/fittencode/202509/css/image6.png)

按下 `tab` 键接受所有补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/css/image7.png)

按下 `Ctrl + →` 键(mac 系统为 `Command + →`)接收单个词补全建议：

![img](https://static.jyshare.com/images/re/fittencode/202509/css/image8.png)

按下 `Esc` 键取消补全建议

代码智能补全分为三种：普通补全、整项目感知补全、编辑式补全。

具体更详细的补全用法的技巧可详见以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

------

### 3、Agent 自主编程智能体

自主编程智能体具备强大的主动执行能力：

- 根据任务需求智能调用工具，主动分析背景信息；
- 自主拆解复杂问题，通过多步骤迭代精准完成任务；
- 显著提升编程自动化效率与精细度。

在使用该功能时，用户只需要输入需要完成的开发任务，例如"将顶部导航栏的颜色改为黑色"、"整个项目的css文件全部重构为scss" 等，智能体就可以根据任务调用不同工具，例如："读取文件夹"、"读取文件"、"修改文件"等逐步完成开发任务。

可以使用此 Agent 模式，让其逐渐优化文件夹和代码结构，提高项目的可维护性。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/agent%E5%9F%BA%E7%A1%80%E7%94%A8%E6%B3%95.jpg)

在 Agent 执行的过程中，涉及到创建和修改文件、执行终端命令的操作时，点击"同意"或"拒绝"即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/%E5%90%8C%E6%84%8F%E6%88%96%E6%8B%92%E7%BB%9D.jpg)

需要和智能体结束对话时，点击右上角菜单中的："回到首页" 即可。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/%E5%9B%9E%E5%88%B0%E9%A6%96%E9%A1%B5.jpg)

更多关于 Agent 的使用技巧和方法可以参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114828198876326&amp;bvid=BV1o7GGzkEvH&amp;cid=30956650875&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

#### 添加 Rules

在开发程序时，用户项目往往有着各种各样的要求，例如 `项目采用LESS编译css样式，不要修改css文件`、`绝对禁止使用 !important 来覆盖样式`、等等要求，如果 Agent 不知道用户项目定制化的特殊要求，用户可以将这些要求写入规则文件，进而增强 Agent 的代码生成规范和行为规范。

例如：在 Rules 中添加项目的背景介绍和技术栈，Agent 在执行文件创建、重命名时能够更加符合项目规范。或者在 Rules 中添加代码风格要求、Agent 在生成代码时能够更加定制化。您甚至可以告诉 Agent、每次在执行任务前都先阅读一遍指定目录下的所有 README 文档，进而更改 Agent 的行为。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/%E6%B7%BB%E5%8A%A0rules%E6%96%B9%E6%B3%95.png)

添加 rules 后，会自动出现 Rules 文件编辑界面，在此处写入文字，每次调用 Agent 智能体时，智能体将自动读取已写好的 rules 文件。进而增强对当前整个项目的理解能力，生成更规范、符合项目要求的代码和回答。

更多关于 rules 的使用方法可以参考如下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114628600270868&amp;bvid=BV1jJTszwE28&amp;cid=30301294053&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

#### 添加 MCP

用户可以使用 MCP 功能来给 Agent 增加额外的自定义工具。例如"Excel 读取工具"、"github 服务"、"bing 搜索服务"等。使得 Agent 具有自动操作并修改 Excel 等非代码文件的能力、自动调研开源框架和新技术栈的能力、联网搜索某新概念的能力等等。

关于 MCP 的详细使用方法、以及实战技巧可参考以下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114992682637607&amp;bvid=BV1hztmzuELp&amp;cid=31567120097&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>

通过 MCP 和 Rules 的组合使用，可以极大地提高 Agent 的能力，使得 Agent 能够像一个智能助手一样完成庞大项目的功能开发任务。

------

### AI 问答

#### 基础用法

点击首页左下角的 Chat 模式，开始进行对话。

![img](https://static.jyshare.com/images/re/fittencode/202509/css/chat%E6%A8%A1%E5%BC%8F.jpg)

当用户选中文件中的代码段再进行对话时，Fitten Code 会自动引用用户所选中的代码段，此时可直接针对该代码段进行问询等操作：

![img](https://static.jyshare.com/images/re/fittencode/202509/css/chat%E6%A8%A1%E5%BC%8F%E9%80%89%E4%B8%AD%E4%BB%A3%E7%A0%81.png)

#### 右键代码快速询问

用户可能选中代码后经常会进行一些高频的提问，例如"这段代码是什么意思"、"帮我给这段代码添加注释"、"帮我优化这段样式"等等。因此用户可以直接通过选中代码后右键，找到 FittenCode 右键选项点击即可立刻调用 FittenCode 智能对话。

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/css/%E5%8F%B3%E9%94%AE%E8%8F%9C%E5%8D%95.png)

通过这些常用对话的右键快速调用，可以极大地提高开发效率。

#### 常用语快速输入

Fitten Code 对话框中具有一项特色功能：常用语，它可以让用户快速地在对话框中输入用户经常重复输入的内容，进而构建一个更加强效的提示词、更加全面的上下文环境。

具体关于常用语的实战技巧可以观看如下视频：

<iframe src="https://player.bilibili.com/player.html?isOutside=true&amp;aid=114652373587528&amp;bvid=BV12iTez3E9U&amp;cid=30402152983&amp;p=1" width="100%" scrolling="no" frameborder="no" allowfullscreen="true" style="border: 0px; margin: 0px; padding: 0px; min-height: 360px; height: 56.25vw; max-height: 720px;"></iframe>



------

### 常见问题

如果 VSCode 远程服务器 remote 无法连接外网时，请点击左下角 `⚙` 按钮，再点击设置：

![IMG_277](https://static.jyshare.com/images/re/fittencode/202509/css/image26.png)

然后在设置页面点击右上角 \"打开设置(JSON)\":

![IMG_278](https://static.jyshare.com/images/re/fittencode/202509/css/image27.png)

最后只需在在弹出的 settings.json 文件中添加以下内容即可:

```
<ol><li><code><span>"remote.extensionKind"</span><span>:</span><span> </span><span>{</span><span> </span><span>"FittenTech.Fitten-Code"</span><span>:</span><span> </span><span>[</span><span>"ui"</span><span>]</span><span> </span><span>}</span></code></li></ol>
```

![IMG_279](https://static.jyshare.com/images/re/fittencode/202509/css/image28.png)

更多内容参考官网：https://code.fittentech.com/

支持以下 4 种编辑器与开发环境：

- [VS Code](https://code.fittentech.com/desc-vscode)：本文会详细介绍
- [JetBrains IDE 系列（包括 PyCharm）](https://code.fittentech.com/tutor_jetbrains_zh#1)
- [Visual Studio](https://code.fittentech.com/tutor_vs_zh#1)：本文会详细介绍
- [Vim](https://code.fittentech.com/tutor_vim_zh#1)



## CSS 语法

------

**实例**

- 查看 [实例 1](https://www.runoob.com/try/try.php?filename=ex1)
- 查看 [实例 2](https://www.runoob.com/try/try.php?filename=ex2)

------

**CSS 实例**

CSS 规则由两个主要的部分构成：选择器，以及一条或多条声明:

![img](https://www.runoob.com/wp-content/uploads/2013/07/632877C9-2462-41D6-BD0E-F7317E4C42AC.jpg)

选择器通常是您需要改变样式的 HTML 元素。

每条声明由一个属性和一个值组成。

属性（property）是您希望设置的样式属性（style attribute）。每个属性有一个值。属性和值被冒号分开。

------

**CSS 实例**

CSS声明总是以分号 **;** 结束，声明总以大括号 **{}** 括起来:

```html
p {color:red;text-align:center;}
```

为了让CSS可读性更强，你可以每行只描述一个属性:

**实例**

```html
p {    color:red;    text-align:center; }
```

------

### CSS 注释

注释是用来解释你的代码，并且可以随意编辑它，浏览器会忽略它。

CSS注释以 **/\*** 开始, 以 ***/** 结束, 实例如下:

**实例**

```html
/*这是个注释*/ 
p {    
	text-align:center;    
	/*这是另一个注释*/    
	color:black;    
	font-family:arial; 
}
```

## CSS id 和 class

------

### id 和 class 选择器

如果你要在HTML元素中设置CSS样式，你需要在元素中设置"id" 和 "class"选择器。

------

### id 选择器

id 选择器可以为标有特定 id 的 HTML 元素指定特定的样式。

HTML元素以id属性来设置id选择器,CSS 中 id 选择器以 "#" 来定义。

以下的样式规则应用于元素属性 id="para1":

**实例**

```html
\#para1 {    text-align:center;    color:red; }
```

![Remark](https://www.runoob.com/images/lamp.gif) ID属性不要以数字开头，数字开头的ID在 Mozilla/Firefox 浏览器中不起作用。

------

### class 选择器

class 选择器用于描述一组元素的样式，class 选择器有别于id选择器，class可以在多个元素中使用。

class 选择器在 HTML 中以 class 属性表示, 在 CSS 中，类选择器以一个点 **.** 号显示：

在以下的例子中，所有拥有 center 类的 HTML 元素均为居中。

**实例**

```html
.center {text-align:center;}
```

你也可以指定特定的 HTML 元素使用 class。

在以下实例中, 所有的 p 元素使用 class="center" 让该元素的文本居中:

**实例**

```html
p.center {text-align:center;}
```

多个 class 选择器可以使用空格分开：

**实例**

```html
.center { text-align:center; } .color { color:#ff0000; }
```

![Remark](https://www.runoob.com/images/lamp.gif) 类名的第一个字符不能使用数字！它无法在 Mozilla 或 Firefox 中起作用。

## CSS 创建

------

当读到一个样式表时，浏览器会根据它来格式化 HTML 文档。

------

### 如何插入样式表

插入样式表的方法有三种:

- 外部样式表(External style sheet)
- 内部样式表(Internal style sheet)
- 内联样式(Inline style)

------

### 外部样式表

当样式需要应用于很多页面时，外部样式表将是理想的选择。在使用外部样式表的情况下，你可以通过改变一个文件来改变整个站点的外观。每个页面使用 <link> 标签链接到样式表。 <link> 标签在（文档的）头部：

<head> <link rel="stylesheet" type="text/css" href="mystyle.css"> </head>

浏览器会从文件 mystyle.css 中读到样式声明，并根据它来格式文档。

外部样式表可以在任何文本编辑器中进行编辑。文件不能包含任何的 html 标签。样式表应该以 .css 扩展名进行保存。下面是一个样式表文件的例子：

hr {color:sienna;} p {margin-left:20px;} body {background-image:url("/images/back40.gif");}

> ![Remark](https://www.runoob.com/images/lamp.gif) 不要在属性值与单位之间留有空格（如："margin-left: 20 px" ），正确的写法是 "margin-left: 20px" 。

------

### 内部样式表

当单个文档需要特殊的样式时，就应该使用内部样式表。你可以使用 <style> 标签在文档头部定义内部样式表，就像这样:

<head> <style> hr {color:sienna;} p {margin-left:20px;} body {background-image:url("images/back40.gif");} </style> </head>



------

### 内联样式

由于要将表现和内容混杂在一起，内联样式会损失掉样式表的许多优势。请慎用这种方法，例如当样式仅需要在一个元素上应用一次时。

要使用内联样式，你需要在相关的标签内使用样式（style）属性。Style 属性可以包含任何 CSS 属性。本例展示如何改变段落的颜色和左外边距：

<p style="color:sienna;margin-left:20px">这是一个段落。</p>

------

### 多重样式

如果某些属性在不同的样式表中被同样的选择器定义，那么属性值将从更具体的样式表中被继承过来。 

例如，外部样式表拥有针对 h3 选择器的三个属性：

```html
h3 {    
	color:red;    
	text-align:left;    
	font-size:8pt; 
	}
```

而内部样式表拥有针对 h3 选择器的两个属性：

```html
h3 {    
	text-align:right;    
	font-size:20pt; 
}
```

假如拥有内部样式表的这个页面同时与外部样式表链接，那么 h3 得到的样式是：

```html
color:red; text-align:right; font-size:20pt;
```

即颜色属性将被继承于外部样式表，而文字排列（text-alignment）和字体尺寸（font-size）会被内部样式表中的规则取代。

------

### 多重样式优先级

样式表允许以多种方式规定样式信息。样式可以规定在单个的 HTML 元素中，在 HTML 页的头元素中，或在一个外部的 CSS 文件中。甚至可以在同一个 HTML 文档内部引用多个外部样式表。

一般情况下，优先级如下：

**（内联样式）Inline style > （内部样式）Internal style sheet >（外部样式）External style sheet > 浏览器默认样式**

[style.css](https://static.jyshare.com/assets/css/css-howto/style.css) 文件样式代码如下：

```html
h3 {
    color:blue;
}
```

**实例**

<head>    <!-- 外部样式 style.css -->    <link rel="stylesheet" type="text/css" href="style.css"/>    <!-- 设置：h3{color:blue;} -->    <style type="text/css">      /* 内部样式 */      h3{color:green;}    </style> </head> <body>    <h3>显示绿色，是内部样式</h3> </body>


[尝试一下 »](https://www.runoob.com/try/try.php?filename=css-howto)

**注意：**如果外部样式放在内部样式的后面，则外部样式将覆盖内部样式，实例如下：

**实例**

<head>    <!-- 设置：h3{color:blue;} -->    <style type="text/css">      /* 内部样式 */      h3{color:green;}    </style>    <!-- 外部样式 style.css -->    <link rel="stylesheet" type="text/css" href="style.css"/> </head> <body>    <h3>显示蓝色，是外部样式</h3> </body>

## CSS 背景

CSS 背景属性用于定义HTML元素的背景。

CSS 属性定义背景效果:

- background-color
- background-image
- background-repeat
- background-attachment
- background-position

### 背景颜色

background-color 属性定义了元素的背景颜色.

页面的背景颜色使用在body的选择器中:

**实例**

```html
body {background-color:#b0c4de;}
```

CSS中，颜色值通常以以下方式定义:

- 十六进制 - 如："#ff0000"
- RGB - 如："rgb(255,0,0)"
- 颜色名称 - 如："red"

以下实例中, h1, p, 和 div 元素拥有不同的背景颜色:

**实例**

```html
h1 {background-color:#6495ed;}
p {background-color:#e0ffff;}
div {background-color:#b0c4de;}
```

------

### 背景图像

background-image 属性描述了元素的背景图像.

默认情况下，背景图像进行平铺重复显示，以覆盖整个元素实体.

页面背景图片设置实例:

**实例**

```html
body {background-image:url('paper.gif');}
```

下面是一个例子是一个糟糕的文字和背景图像组合。文本可读性差:

**实例**

```html
body {background-image:url('bgdesert.jpg');}
```

------

### 背景图像 - 水平或垂直平铺

默认情况下 background-image 属性会在页面的水平或者垂直方向平铺。

一些图像如果在水平方向与垂直方向平铺，这样看起来很不协调，如下所示: 

**实例**

```html
body
{
background-image:url('gradient2.png');
}
```

如果图像只在水平方向平铺 (repeat-x), 页面背景会更好些:

**实例**

```html
body
{
background-image:url('gradient2.png');
background-repeat:repeat-x;
}
```

------

### 背景图像- 设置定位与不平铺

![Remark](https://www.runoob.com/images/lamp.gif) 让背景图像不影响文本的排版

如果你不想让图像平铺，你可以使用 background-repeat 属性:

**实例**

```html
body
{
	background-image:url('img_tree.png');
	background-repeat:no-repeat;
}
```

以上实例中，背景图像与文本显示在同一个位置，为了让页面排版更加合理，不影响文本的阅读，我们可以改变图像的位置。

可以利用 background-position 属性改变图像在背景中的位置:

**实例**

```html
body
{
	background-image:url('img_tree.png');
	background-repeat:no-repeat;
	background-position:right top;
}
```

------

### 背景- 简写属性

在以上实例中我们可以看到页面的背景颜色通过了很多的属性来控制。

为了简化这些属性的代码，我们可以将这些属性合并在同一个属性中.

背景颜色的简写属性为 "background":

**实例**

```html
body {background:#ffffff url('img_tree.png') no-repe

at right top;}
```

当使用简写属性时，属性值的顺序为：:

- background-color
- background-image
- background-repeat
- background-attachment
- background-position

以上属性无需全部使用，你可以按照页面的实际需要使用.

这个实例使用了先前介绍的CSS，你可以查看相应实例: [CSS 实例](https://www.runoob.com/try/try.php?filename=trycss_background_shorthand2)

**更多实例**

[如何设置固定的背景图像](https://www.runoob.com/try/try.php?filename=trycss_background-attachment)
本例演示如何设置固定的背景图像。图像不会随着页面的其他部分滚动。

------

### CSS 背景属性

| Property                                                     | 描述                                         |
| :----------------------------------------------------------- | :------------------------------------------- |
| [background](https://www.runoob.com/cssref/css3-pr-background.html) | 简写属性，作用是将背景属性设置在一个声明中。 |
| [background-attachment](https://www.runoob.com/cssref/pr-background-attachment.html) | 背景图像是否固定或者随着页面的其余部分滚动。 |
| [background-color](https://www.runoob.com/cssref/pr-background-color.html) | 设置元素的背景颜色。                         |
| [background-image](https://www.runoob.com/cssref/pr-background-image.html) | 把图像设置为背景。                           |
| [background-position](https://www.runoob.com/cssref/pr-background-position.html) | 设置背景图像的起始位置。                     |
| [background-repeat](https://www.runoob.com/cssref/pr-background-repeat.html) | 设置背景图像是否及如何重复。                 |

## CSS 文本格式

### 文本颜色

颜色属性被用来设置文字的颜色。

颜色是通过CSS最经常的指定：

- 十六进制值 - 如: **＃FF0000**
- 一个RGB值 - 如: **RGB(255,0,0)**
- 颜色的名称 - 如: **red**

参阅 [CSS 颜色值](https://www.runoob.com/cssref/css-colors-legal.html) 查看完整的颜色值。

一个网页的背景颜色是指在主体内的选择：

**实例**

```html
body {color:red;} h1 {color:#00ff00;} h2 {color:rgb(255,0,0);}
```

![Remark](https://www.runoob.com/images/lamp.gif) 对于W3C标准的CSS：如果你定义了颜色属性，你还必须定义背景色属性。

------

### 文本的对齐方式

文本排列属性是用来设置文本的水平对齐方式。

文本可居中或对齐到左或右,两端对齐.

当text-align设置为"justify"，每一行被展开为宽度相等，左，右外边距是对齐（如杂志和报纸）。

**实例**

```html
h1 {text-align:center;} p.date {text-align:right;} p.main {text-align:justify;}
```

------

### 文本修饰

text-decoration 属性用来设置或删除文本的装饰。

从设计的角度看 text-decoration属性主要是用来删除链接的下划线：

**实例**

```html
a {text-decoration:none;}
```

也可以这样装饰文字：

**实例**

```html
h1 {
	text-decoration:overline;
} 
h2 {
	text-decoration:line-through;
} 
h3 {
	text-decoration:underline;
}
```

![Remark](https://www.runoob.com/images/lamp.gif) 我们不建议强调指出不是链接的文本，因为这常常混淆用户。

------

### 文本转换

文本转换属性是用来指定在一个文本中的大写和小写字母。

可用于所有字句变成大写或小写字母，或每个单词的首字母大写。

**实例**

```html
p.uppercase {
	text-transform:uppercase;
	} 
p.lowercase {
	text-transform:lowercase;
} 
p.capitalize {
	text-transform:capitalize;
}
```

------

### 文本缩进

文本缩进属性是用来指定文本的第一行的缩进。

**实例**

```html
p {text-indent:50px;}
```

### 更多实例

[指定字符之间的空间](https://www.runoob.com/try/try.php?filename=trycss_letter-spacing)
这个例子演示了如何增加或减少字符之间的空间。

[指定行与行之间的空间](https://www.runoob.com/try/try.php?filename=trycss_line-height)
这个例子演示了如何指定在一个段落中行之间的空间

[设置元素的文本方向](https://www.runoob.com/try/try.php?filename=trycss_text-direction)
这个例子演示了如何改变元素的文本方向。

[增加单词之间的空白空间](https://www.runoob.com/try/try.php?filename=trycss_text-word-spacing)
这个例子演示了如何增加一个段落中的单词之间的空白空间。

[在元素内禁用文字不换行](https://www.runoob.com/try/try.php?filename=trycss_text-white-space)
这个例子演示了如何禁用一个元素内的文字不换行。

[垂直对齐图像](https://www.runoob.com/try/try.php?filename=trycss_vertical-align)
这个例子演示了如何设置文本的垂直对齐图像。

[添加文本阴影](https://www.runoob.com/try/try.php?filename=trycss_text-shadow)
这个例子演示了如何设置文本阴影。

------

### 所有CSS文本属性。

| 属性                                                         | 描述                     |
| :----------------------------------------------------------- | :----------------------- |
| [color](https://www.runoob.com/cssref/pr-text-color.html)    | 设置文本颜色             |
| [direction](https://www.runoob.com/cssref/pr-text-direction.html) | 设置文本方向。           |
| [letter-spacing](https://www.runoob.com/cssref/pr-text-letter-spacing.html) | 设置字符间距             |
| [line-height](https://www.runoob.com/cssref/pr-dim-line-height.html) | 设置行高                 |
| [text-align](https://www.runoob.com/cssref/pr-text-text-align.html) | 对齐元素中的文本         |
| [text-decoration](https://www.runoob.com/cssref/pr-text-text-decoration.html) | 向文本添加修饰           |
| [text-indent](https://www.runoob.com/cssref/pr-text-text-indent.html) | 缩进元素中文本的首行     |
| [text-shadow](https://www.runoob.com/cssref/css3-pr-text-shadow.html) | 设置文本阴影             |
| [text-transform](https://www.runoob.com/cssref/pr-text-text-transform.html) | 控制元素中的字母         |
| [unicode-bidi](https://www.runoob.com/cssref/pr-text-unicode-bidi.html) | 设置或返回文本是否被重写 |
| [vertical-align](https://www.runoob.com/cssref/pr-pos-vertical-align.html) | 设置元素的垂直对齐       |
| [white-space](https://www.runoob.com/cssref/pr-text-white-space.html) | 设置元素中空白的处理方式 |
| [word-spacing](https://www.runoob.com/cssref/pr-text-word-spacing.html) | 设置字间距               |

## CSS 字体

------

CSS字体属性定义字体，加粗，大小，文字样式。

------

### serif和sans-serif字体之间的区别

![Serif vs. Sans-serif](https://www.runoob.com/images/serif.gif)

![Remark](https://www.runoob.com/images/lamp.gif) 在计算机屏幕上，sans-serif字体被认为是比serif字体容易阅读

------

### CSS字型

在CSS中，有两种类型的字体系列名称：

- **通用字体系列** - 拥有相似外观的字体系统组合（如 "Serif" 或 "Monospace"）
- **特定字体系列** - 一个特定的字体系列（如 "Times" 或 "Courier"）

| Generic family | 字体系列                   | 说明                                        |
| :------------- | :------------------------- | :------------------------------------------ |
| Serif          | Times New Roman Georgia    | Serif字体中字符在行的末端拥有额外的装饰     |
| Sans-serif     | Arial Verdana              | "Sans"是指无 - 这些字体在末端没有额外的装饰 |
| Monospace      | Courier New Lucida Console | 所有的等宽字符具有相同的宽度                |



------

### 字体系列

font-family 属性设置文本的字体系列。

font-family 属性应该设置几个字体名称作为一种"后备"机制，如果浏览器不支持第一种字体，他将尝试下一种字体。

**注意**: 如果字体系列的名称超过一个字，它必须用引号，如Font Family："宋体"。

多个字体系列是用一个逗号分隔指明：

**实例**

```html
p{font-family:"Times New Roman", Times, serif;}
```

对于较常用的字体组合，可以看看这里 [Web安全字体组合](https://www.runoob.com/cssref/css-websafe-fonts.html)。

------

### 字体样式

主要是用于指定斜体文字的字体样式属性。

这个属性有三个值：

- 正常 - 正常显示文本
- 斜体 - 以斜体字显示的文字
- 倾斜的文字 - 文字向一边倾斜（和斜体非常类似，但不太支持）

**实例**

```html
p.normal {font-style:normal;}
p.italic {font-style:italic;}
p.oblique {font-style:oblique;}
```

------

### 字体大小

font-size 属性设置文本的大小。

能否管理文字的大小，在网页设计中是非常重要的。但是，你不能通过调整字体大小使段落看上去像标题，或者使标题看上去像段落。

请务必使用正确的HTML标签，就<h1> - <h6>表示标题和<p>表示段落：

字体大小的值可以是绝对或相对的大小。

绝对大小：

- 设置一个指定大小的文本
- 不允许用户在所有浏览器中改变文本大小
- 确定了输出的物理尺寸时绝对大小很有用

相对大小：

- 相对于周围的元素来设置大小
- 允许用户在浏览器中改变文字大小

![Remark](https://www.runoob.com/images/lamp.gif) 如果你不指定一个字体的大小，默认大小和普通文本段落一样，是16像素（16px=1em）。

------

### 设置字体大小像素

设置文字的大小与像素，让您完全控制文字大小：

**实例**

```html
h1 {font-size:40px;}
h2 {font-size:30px;}
p {font-size:14px;}
```

上面的例子可以在 Internet Explorer 9, Firefox, Chrome, Opera, 和 Safari 中通过缩放浏览器调整文本大小。

虽然可以通过浏览器的缩放工具调整文本大小，但是，这种调整是整个页面，而不仅仅是文本

------

### 用em来设置字体大小

为了避免Internet Explorer 中无法调整文本的问题，许多开发者使用 em 单位代替像素。

em的尺寸单位由W3C建议。

1em和当前字体大小相等。在浏览器中默认的文字大小是16px。

因此，1em的默认大小是16px。可以通过下面这个公式将像素转换为em：**px/16=em**

**实例**

```html
h1 {font-size:2.5em;} /* 40px/16=2.5em */
h2 {font-size:1.875em;} /* 30px/16=1.875em */
p {font-size:0.875em;} /* 14px/16=0.875em */
```

在上面的例子，em的文字大小是与前面的例子中像素一样。不过，如果使用 em 单位，则可以在所有浏览器中调整文本大小。

不幸的是，仍然是IE浏览器的问题。调整文本的大小时，会比正常的尺寸更大或更小。

------

### 使用百分比和EM组合

在所有浏览器的解决方案中，设置 <body>元素的默认字体大小的是百分比：

**实例**

```html
body {font-size:100%;}
h1 {font-size:2.5em;}
h2 {font-size:1.875em;}
p {font-size:0.875em;}
```

我们的代码非常有效。在所有浏览器中，可以显示相同的文本大小，并允许所有浏览器缩放文本的大小。

### 更多实例

[设置字体加粗](https://www.runoob.com/try/try.php?filename=trycss_font-weight)
这个例子演示了如何设置字体的加粗。

[可以设置字体的转变](https://www.runoob.com/try/try.php?filename=trycss_font-variant)
这个例子演示了如何设置字体的转变。

[在一个声明中的所有字体属性](https://www.runoob.com/try/try.php?filename=trycss_font)
本例演示如何使用简写属性将字体属性设置在一个声明之内。

------

### 所有CSS字体属性

| Property                                                     | 描述                                 |
| :----------------------------------------------------------- | :----------------------------------- |
| [font](https://www.runoob.com/cssref/pr-font-font.html)      | 在一个声明中设置所有的字体属性       |
| [font-family](https://www.runoob.com/cssref/pr-font-font-family.html) | 指定文本的字体系列                   |
| [font-size](https://www.runoob.com/cssref/pr-font-font-size.html) | 指定文本的字体大小                   |
| [font-style](https://www.runoob.com/cssref/pr-font-font-style.html) | 指定文本的字体样式                   |
| [font-variant](https://www.runoob.com/cssref/pr-font-font-variant.html) | 以小型大写字体或者正常字体显示文本。 |
| [font-weight](https://www.runoob.com/cssref/pr-font-weight.html) | 指定字体的粗细。                     |

## CSS 链接

------

不同的链接可以有不同的样式。

------

### 链接样式

链接的样式，可以用任何CSS属性（如颜色，字体，背景等）。

特别的链接，可以有不同的样式，这取决于他们是什么状态。

这四个链接状态是：

- a:link - 正常，未访问过的链接
- a:visited - 用户已访问过的链接
- a:hover - 当用户鼠标放在链接上时
- a:active - 链接被点击的那一刻

**实例**

```html
a:link {color:#000000;}      
/* 未访问链接*/ 
a:visited {color:#00FF00;}  
/* 已访问链接 */ 
a:hover {color:#FF00FF;}  
/* 鼠标移动到链接上 */ 
a:active {color:#0000FF;}  
/* 鼠标点击时 */
```

https://www.runoob.com/try/try.php?filename=trycss_link)

当设置为若干链路状态的样式，也有一些顺序规则：

- a:hover 必须跟在 a:link 和 a:visited后面
- a:active 必须跟在 a:hover后面

------

### 常见的链接样式

根据上述链接的颜色变化的例子，看它是在什么状态。

让我们通过一些其他常见的方式转到链接样式：

### 文本修饰

text-decoration 属性主要用于删除链接中的下划线：

**实例**

```html
a:link {text-decoration:none;} 
a:visited {text-decoration:none;} 
a:hover {text-decoration:underline;} 
a:active {text-decoration:underline;}
```

### 背景颜色

背景颜色属性指定链接背景色：

**实例**

```html
a:link {background-color:#B2FF99;} 
a:visited {background-color:#FFFF85;} 
a:hover {background-color:#FF704D;} 
a:active {background-color:#FF704D;}
```

### 更多实例

[添加不同样式的超链接](https://www.runoob.com/try/try.php?filename=trycss_link2)
这个例子演示了如何为超链接添加其他样式。

[高级 - 创建链接框](https://www.runoob.com/try/try.php?filename=trycss_link_advanced)
这个例子演示了一个更高级的例子，我们结合若干CSS属性显示为方框

## CSS 列表

------

CSS 列表属性作用如下：

- 设置不同的列表项标记为有序列表
- 设置不同的列表项标记为无序列表
- 设置列表项标记为图像

------

### 列表

在 HTML中，有两种类型的列表：

- 无序列表 **ul** - 列表项标记用特殊图形（如小黑点、小方框等）
- 有序列表 **ol** - 列表项的标记有数字或字母

使用 CSS，可以列出进一步的样式，并可用图像作列表项标记。

#### 无序列表如下所示:

- Coffee
- Tea
- Coca Cola

- Coffee
- Tea
- Coca Cola

#### 有序列表如下所示:

1. Coffee
2. Tea
3. Coca Cola

1. Coffee
2. Tea
3. Coca Cola

------

### 不同的列表项标记

list-style-type属性指定列表项标记的类型是：

**实例**

```html
ul.a {list-style-type: circle;} 
ul.b {list-style-type: square;}  
ol.c {list-style-type: upper-roman;} 
ol.d {list-style-type: lower-alpha;}
```

一些值是无序列表，以及有些是有序列表。

------

### 作为列表项标记的图像

要指定列表项标记的图像，使用列表样式图像属性：

**实例**

```html
ul {    list-style-image: url('sqpurple.gif'); }
```

上面的例子在所有浏览器中显示并不相同，IE 和 Opera 显示图像标记比火狐，Chrome 和 Safari更高一点点。

如果你想在所有的浏览器放置同样的形象标志，就应使用浏览器兼容性解决方案，过程如下

### 浏览器兼容性解决方案

同样在所有的浏览器，下面的例子会显示的图像标记：

**实例**

```html
ul {    
	list-style-type: none;    
	padding: 0px;    
	margin: 0px; 
} 
ul li {    
	background-image: url(sqpurple.gif);    
	background-repeat: no-repeat;    
	background-position: 0px 5px;     
	padding-left: 14px;  
}
```

例子解释：

- ul:
  - 设置列表类型为没有列表项标记
  - 设置填充和边距 0px（浏览器兼容性）
- ul 中所有 li:
  - 设置图像的 URL，并设置它只显示一次（无重复）
  - 您需要的定位图像位置（左 0px 和上下 5px）
  - 用 padding-left 属性把文本置于列表中

------

### 列表 - 简写属性

在单个属性中可以指定所有的列表属性。这就是所谓的简写属性。

为列表使用简写属性，列表样式属性设置如下：

**实例**

```html
ul {    
	list-style: square url("sqpurple.gif"); 
}
```

可以按顺序设置如下属性：

- list-style-type
- list-style-position (有关说明，请参见下面的CSS属性表)
- list-style-image

如果上述值丢失一个，其余仍在指定的顺序，就没关系。

### 更多实例

[所有不同的列表项标记](https://www.runoob.com/try/try.php?filename=trycss_list-style-type_all)
这个例子演示了所有不同的 CSS 列表项标记。

------

### 移除默认设置

list-style-type:none 属性可以用于移除小标记。默认情况下列表 <ul> 或 <ol> 还设置了内边距和外边距，可使用 `margin:0` 和 `padding:0` 来移除:

**实例**

```html
ul {  
	list-style-type: none;  
	margin: 0;  
	padding: 0; 
	}
```

------

### 所有的CSS列表属性

| 属性                                                         | 描述                                               |
| :----------------------------------------------------------- | :------------------------------------------------- |
| [list-style](https://www.runoob.com/cssref/pr-list-style.html) | 简写属性。用于把所有用于列表的属性设置于一个声明中 |
| [list-style-image](https://www.runoob.com/cssref/pr-list-style-image.html) | 将图像设置为列表项标志。                           |
| [list-style-position](https://www.runoob.com/cssref/pr-list-style-position.html) | 设置列表中列表项标志的位置。                       |
| [list-style-type](https://www.runoob.com/cssref/pr-list-style-type.html) | 设置列表项标志的类型。                             |

## CSS 表格

------

使用 CSS 可以使 HTML 表格更美观。

| Company                      | Contact            | Country |
| :--------------------------- | :----------------- | :------ |
| Alfreds Futterkiste          | Maria Anders       | Germany |
| Berglunds snabbköp           | Christina Berglund | Sweden  |
| Centro comercial Moctezuma   | Francisco Chang    | Mexico  |
| Ernst Handel                 | Roland Mendel      | Austria |
| Island Trading               | Helen Bennett      | UK      |
| Königlich Essen              | Philip Cramer      | Germany |
| Laughing Bacchus Winecellars | Yoshi Tannamuri    | Canada  |
| Magazzini Alimentari Riuniti | Giovanni Rovelli   | Italy   |
| North/South                  | Simon Crowther     | UK      |
| Paris spécialités            | Marie Bertrand     | France  |
| The Big Cheese               | Liz Nixon          | USA     |
| Vaffeljernet                 | Palle Ibsen        | Denmark |

------

### 表格边框

指定CSS表格边框，使用border属性。

下面的例子指定了一个表格的Th和TD元素的黑色边框：

**实例**

```html
table, th, td {    
	border: 1px solid black; 
}
```

请注意，在上面的例子中的表格有双边框。这是因为表和th/ td元素有独立的边界。

为了显示一个表的单个边框，使用 border-collapse属性。

### 折叠边框

border-collapse 属性设置表格的边框是否被折叠成一个单一的边框或隔开：

**实例**

```html
table {    
	border-collapse:collapse; 
	} 
table,th, td {    
	border: 1px solid black; 
	}
```

### 表格宽度和高度

Width和height属性定义表格的宽度和高度。

下面的例子是设置100％的宽度，50像素的th元素的高度的表格：

**实例**

```html
 table  {    
 	width:100%; 
 } 
 th {    
 	height:50px; 
 	}
```

------

### 表格文字对齐

表格中的文本对齐和垂直对齐属性。

text-align属性设置水平对齐方式，向左，右，或中心：

**实例**

```html
td {    
	text-align:right; 
	}
```

垂直对齐属性设置垂直对齐，比如顶部，底部或中间：

**实例**

```html
td {    
	height:50px;    
	vertical-align:bottom; 
	}
```

------

### 表格填充

如需控制边框和表格内容之间的间距，应使用td和th元素的填充属性：

**实例**

```html
td {    
	padding:15px; 
}
```

### 表格颜色

下面的例子指定边框的颜色，和th元素的文本和背景颜色：

**实例**

```html
table, td, th {    
	border:1px solid green; 
	} 
th {    
	background-color:green;    
	color:white; 
	}
```

更多实例

[制作一个个性表格](https://www.runoob.com/try/try.php?filename=trycss_table_fancy)
这个例子演示了如何创建一个个性的表格。

[设置表格标题的位置](https://www.runoob.com/try/try.php?filename=trycss_table_caption-side)
这个例子演示了如何定位表格标题。

## CSS 盒子模型

------

### CSS 盒子模型(Box Model)

所有HTML元素可以看作盒子，在CSS中，"box model"这一术语是用来设计和布局时使用。

CSS盒模型本质上是一个盒子，封装周围的HTML元素，它包括：边距，边框，填充，和实际内容。

盒模型允许我们在其它元素和周围元素边框之间的空间放置元素。

下面的图片说明了盒子模型(Box Model)：


![CSS box-model](https://www.runoob.com/images/box-model.gif)

不同部分的说明：

- **Margin(外边距)** - 清除边框外的区域，外边距是透明的。
- **Border(边框)** - 围绕在内边距和内容外的边框。
- **Padding(内边距)** - 清除内容周围的区域，内边距是透明的。
- **Content(内容)** - 盒子的内容，显示文本和图像。

为了正确设置元素在所有浏览器中的宽度和高度，你需要知道的盒模型是如何工作的。

------

### 元素的宽度和高度

![Remark](https://www.runoob.com/images/lamp.gif)**重要:** 当您指定一个 CSS 元素的宽度和高度属性时，你只是设置内容区域的宽度和高度。要知道，完整大小的元素，你还必须添加内边距，边框和外边距。

下面的例子中的元素的总宽度为 450px：

**实例**

```html
div {    
	width: 300px;    
	border: 25px solid green;    
	padding: 25px;    
	margin: 25px; 
	}
```

让我们自己算算：
300px (宽)
\+ 50px (左 + 右填充)
\+ 50px (左 + 右边框)
\+ 50px (左 + 右边距)
= 450px

试想一下，你只有 250 像素的空间。让我们设置总宽度为 250 像素的元素:

**实例**

```html
div {    
	width: 220px;    
	padding: 10px;    
	border: 5px solid gray;    
	margin: 0;  
}
```

最终元素的总宽度计算公式是这样的：

总元素的宽度=宽度+左填充+右填充+左边框+右边框+左边距+右边距

元素的总高度最终计算公式是这样的：

总元素的高度=高度+顶部填充+底部填充+上边框+下边框+上边距+下边距

------

### 浏览器的兼容性问题

一旦为页面设置了恰当的 DTD，大多数浏览器都会按照上面的图示来呈现内容。然而 IE 5 和 6 的呈现却是不正确的。根据 W3C 的规范，元素内容占据的空间是由 width 属性设置的，而内容周围的 padding 和 border 值是另外计算的。不幸的是，IE5.X 和 6 在怪异模式中使用自己的非标准模型。这些浏览器的 width 属性不是内容的宽度，而是内容、内边距和边框的宽度的总和。

虽然有方法解决这个问题。但是目前最好的解决方案是回避这个问题。也就是，不要给元素添加具有指定宽度的内边距，而是尝试将内边距或外边距添加到元素的父元素和子元素。

IE8 及更早IE版本不支持设置填充的宽度和边框的宽度属性。

解决IE8及更早版本不兼容问题可以在HTML页面声明 <!DOCTYPE html>即可。

## CSS 边框

CSS 边框（Border）是用于定义元素边框样式的属性。

边框可以应用于任何 HTML 元素，用于增强视觉效果、分隔内容或突出显示元素。

CSS 边框属性主要包括边框宽度、边框样式、边框颜色以及简写属性。

------

### CSS 边框属性

CSS边框属性允许你指定一个元素边框的样式和颜色。

![image-20260425162625809](C:\Users\1\AppData\Roaming\Typora\typora-user-images\image-20260425162625809.png)

### 边框样式

边框样式属性指定要显示什么样的边界。

**border-style** 属性用于指定要显示的边框类型。

允许的值如下：

- dotted：定义点状边框。
- dashed：定义虚线边框。
- solid：定义实线边框。
- double：定义双线边框。
- groove：定义三维沟槽边框。效果取决于 border-color 的值。
- ridge：定义三维脊状边框。效果取决于 border-color 的值。
- inset：定义三维嵌入边框。效果取决于 border-color 的值。
- outset：定义三维突出边框。效果取决于 border-color 的值。
- none：定义无边框。
- hidden：定义隐藏边框。

#### border-style 演示:

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8"> 
<title>菜鸟教程(runoob.com)</title> 
<style>
p.none {border-style:none;}
p.dotted {border-style:dotted;}
p.dashed {border-style:dashed;}
p.solid {border-style:solid;}
p.double {border-style:double;}
p.groove {border-style:groove;}
p.ridge {border-style:ridge;}
p.inset {border-style:inset;}
p.outset {border-style:outset;}
p.hidden {border-style:hidden;}
p.mix {border-style: dotted dashed solid double;}
</style>
</head>
    <body>
    	<p class="none">无边框。</p>
		<p class="dotted">虚线边框。</p>
<p class="dashed">虚线边框。</p>
<p class="solid">实线边框。</p>
<p class="double">双边框。</p>
<p class="groove"> 凹槽边框。</p>
<p class="ridge">垄状边框。</p>
<p class="inset">嵌入边框。</p>
<p class="outset">外凸边框。</p>
<p class="hidden">隐藏边框。</p>
<p class="mix">混合边框</p>
        </body>
</html>

------

### 边框宽度

您可以通过 border-width 属性为边框指定宽度。

为边框指定宽度有两种方法：可以指定长度值，比如 2px 或 0.1em(单位为 px, pt, cm, em 等)，或者使用 3 个关键字之一，它们分别是 thick 、medium（默认值） 和 thin。

**注意：**CSS 没有定义 3 个关键字的具体宽度，所以一个用户可能把 thick 、medium 和 thin 分别设置为等于 5px、3px 和 2px，而另一个用户则分别设置为 3px、2px 和 1px。

**实例**

```html
p.one {    
	border-style:solid;    
	border-width:5px; 
	} 
p.two {    
	border-style:solid;    
	border-width:medium; 
	}
### 
```

### 边框颜色

border-color属性用于设置边框的颜色。可以设置的颜色：

- name - 指定颜色的名称，如 "red"
- RGB - 指定 RGB 值, 如 "rgb(255,0,0)"
- Hex - 指定16进制值, 如 "#ff0000"

您还可以设置边框的颜色为"transparent"。

**注意：** border-color单独使用是不起作用的，必须得先使用border-style来设置边框样式。

**实例**

```html
p.one {    
	border-style:solid;    
	border-color:red; 
	} 
	p.two {    
		border-style:solid;    
		border-color:#98bf21; 
		}
```

### 边框-单独设置各边

在CSS中，可以指定不同的侧面不同的边框：

**实例**

```html
p {    
	border-top-style:dotted;    
	border-right-style:solid;    
	border-bottom-style:dotted;    
	border-left-style:solid; 
	}
```

上面的例子也可以设置一个单一属性：

**实例**

```html
border-style:dotted solid;
```

border-style属性可以有1-4个值：

- border-style:dotted solid double dashed;
  - 上边框是 dotted
  - 右边框是 solid
  - 底边框是 double
  - 左边框是 dashed
- border-style:dotted solid double;
  - 上边框是 dotted
  - 左、右边框是 solid
  - 底边框是 double
- border-style:dotted solid;
  - 上、底边框是 dotted
  - 右、左边框是 solid
- border-style:dotted;
  - 四面边框是 dotted

上面的例子用了border-style。然而，它也可以和border-width 、 border-color一起使用。

------

### 边框-简写属性

上面的例子用了很多属性来设置边框。

你也可以在一个属性中设置边框。

你可以在"border"属性中设置：

- border-width
- border-style (required)
- border-color

**实例**

```html
border:5px solid red;
```

**更多实例**

[所有边框属性在一个声明之中](https://www.runoob.com/try/try.php?filename=trycss_border-top)
本例演示用简写属性来将所有四个边框属性设置于同一声明中。

[设置下边框的样式](https://www.runoob.com/try/try.php?filename=trycss_border-bottom-style)
本例演示如何设置下边框的样式。

[设置左边框的宽度](https://www.runoob.com/try/try.php?filename=trycss_border-left-width)
本例演示如何设置左边框的宽度。

[设置四个边框的颜色](https://www.runoob.com/try/try.php?filename=trycss_border-color)
本例演示如何设置四个边框的颜色。可以设置一到四个颜色。

[设置右边框的颜色](https://www.runoob.com/try/try.php?filename=trycss_border-right-color)
本例演示如何设置右边框的颜色。

[设置渐变色边框](https://www.runoob.com/try/try.php?filename=trycss_border_gradient)
本例演示如何设置渐变色边框。

------

### CSS 边框属性

| 属性                                                         | 描述                                                         |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| [border](https://www.runoob.com/cssref/pr-border.html)       | 简写属性，用于把针对四个边的属性设置在一个声明。             |
| [border-style](https://www.runoob.com/cssref/pr-border-style.html) | 用于设置元素所有边框的样式，或者单独地为各边设置边框样式。   |
| [border-width](https://www.runoob.com/cssref/pr-border-width.html) | 简写属性，用于为元素的所有边框设置宽度，或者单独地为各边边框设置宽度。 |
| [border-color](https://www.runoob.com/cssref/pr-border-color.html) | 简写属性，设置元素的所有边框中可见部分的颜色，或为 4 个边分别设置颜色。 |
| [border-bottom](https://www.runoob.com/cssref/pr-border-bottom.html) | 简写属性，用于把下边框的所有属性设置到一个声明中。           |
| [border-bottom-color](https://www.runoob.com/cssref/pr-border-bottom-color.html) | 设置元素的下边框的颜色。                                     |
| [border-bottom-style](https://www.runoob.com/cssref/pr-border-bottom-style.html) | 设置元素的下边框的样式。                                     |
| [border-bottom-width](https://www.runoob.com/cssref/pr-border-bottom-width.html) | 设置元素的下边框的宽度。                                     |
| [border-left](https://www.runoob.com/cssref/pr-border-left.html) | 简写属性，用于把左边框的所有属性设置到一个声明中。           |
| [border-left-color](https://www.runoob.com/cssref/pr-border-left-color.html) | 设置元素的左边框的颜色。                                     |
| [border-left-style](https://www.runoob.com/cssref/pr-border-left-style.html) | 设置元素的左边框的样式。                                     |
| [border-left-width](https://www.runoob.com/cssref/pr-border-left-width.html) | 设置元素的左边框的宽度。                                     |
| [border-right](https://www.runoob.com/cssref/pr-border-right.html) | 简写属性，用于把右边框的所有属性设置到一个声明中。           |
| [border-right-color](https://www.runoob.com/cssref/pr-border-right-color.html) | 设置元素的右边框的颜色。                                     |
| [border-right-style](https://www.runoob.com/cssref/pr-border-right-style.html) | 设置元素的右边框的样式。                                     |
| [border-right-width](https://www.runoob.com/cssref/pr-border-right-width.html) | 设置元素的右边框的宽度。                                     |
| [border-top](https://www.runoob.com/cssref/pr-border-top.html) | 简写属性，用于把上边框的所有属性设置到一个声明中。           |
| [border-top-color](https://www.runoob.com/cssref/pr-border-top-color.html) | 设置元素的上边框的颜色。                                     |
| [border-top-style](https://www.runoob.com/cssref/pr-border-top-style.html) | 设置元素的上边框的样式。                                     |
| [border-top-width](https://www.runoob.com/cssref/pr-border-top-width.html) | 设置元素的上边框的宽度。                                     |
| [border-radius](https://www.runoob.com/cssref/css3-pr-border-radius.html) | 设置圆角的边框。                                             |