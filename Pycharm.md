
# Document

![logo](Home/logo.jpg)

## 使用 Pycharm 编程

[TOC]

### 1. 安装 Python 3.6 



- 获取 [Python ](https://www.python.org/downloads/) 最新版本（3.6 +)
- 使用 windows 系统 [点此下载](https://www.python.org/ftp/python/3.7.0/python-3.7.0.exe ) 
- 安装界面设置如下![](Pycharm/02.png)
- 此时系统已经拥有了Python。

### 2. 安装 Pycharm 社区版
- 获取 [Pycharm ](https://www.python.org/downloads/) 最新版本（2018.3 +)
- 使用 windows 系统 [点此下载](https://download.jetbrains.8686c.com/python/Pycharm-community-2018.2.3.exe ) (community版免费使用)
- 安装完成打开即可，按默认的设置一路进入到以下界面即可。
- ![](Pycharm/03.png)

### 3. 新建一个项目

- 点击 Create New Project 弹出以下界面。
- ![](Pycharm/05.png)
- 如果没有安装Python则是以下界面
- ![](Pycharm/04.png)
- 最后可以看到项目已经建立完成。
- ![](Pycharm/06.png)
- 更多方法可以参考 [Pycharm]( http://www.jetbrains.com/help/Pycharm/meet-Pycharm.html) 的官方文档

### 4. 安装 MicroPython 插件

- 在 [Tools](https://github.com/BPI-STEAM/BPI-BIT-MicroPython/tree/master/Tools) 目录下存放着 [intellij-micropython-1.1.0.zip](https://github.com/BPI-STEAM/BPI-BIT-MicroPython/blob/master/Tools/intellij-micropython-1.1.0.zip) 插件文件，关于该插件的资料在 [官方介绍](http://plugins.jetbrains.com/plugin/9777-micropython)  和 [官方GIT](https://github.com/vlasovskikh/intellij-micropython) 
- 下载好 `intellij-micropython-1.1.0` 插件，放在你知道的地方，进入 JetBrains Pycharm Community Edition 的 File -> Settings -> plugins -> Install plugins from disk
- ![](Pycharm/07.png)
- ![](Pycharm/08.png)
- 提示：我提供的这个插件是修改过底层的接口版本，并且还未接入到官方商店，所以仍和原版的插件同名，因此 IDE 提示插件需要升级或是其他修复的时候，会被替换回原版，遇到这种情况的时候，忽视了就好，之后更换插件名重新发布了就可以在商店里直接联网下载获得。
- ![](Pycharm/09.png)

### 5. 运行一个文件

- 安装好插件后，在项目中启动它。
- ![](Pycharm/10.png)
- 你可以在设置里搜索 `MicroPython`得到以上页面。
- ![](Pycharm/11.png)
- 现在启动它，依次点开如图设置，Enable MicroPython support。 
- ![](Pycharm/12.png)
- 选择 ESP8266 （ESP32）配置设备类型，再点击 Detect 可以自动判断你连接的板子的路径（或名称）。
- ![](Pycharm/13.png)
- Detect 不一定会判断设备成功，如果出现自动失败识别，则需要你自己填入自己板子的串口名称（包括路径），或是其他连接参数，比如 ：ws:192.168.1.1,1234，这和 `mpfshell` 的 open 是一样的。
- ![](Pycharm/14.png)
- 此时已经设定好板子的连接参数了，现在可以在untitled处右键新建一个python文件。
- ![](Pycharm/15.png)
- 在右侧代码编辑框中写入一句`print(helloworld!)`。
- ![](Pycharm/16.png)
- 第一次使用的时候，会提示你需要安装依赖项，因此点击消息的 Install requirements 即可在后台自动下载安装。
- ![](Pycharm/17.png)
- 耐心等待一会就可以了。
- ![](Pycharm/18.png)
- 安装完成会提示。
- ![](Pycharm/19.png)
- 现在我们可以运行 main.py 文件了，在编辑框的任意地方右键显示菜单选取 Run 'Flash main.py'，即可自动生成运行文件配置并在板子中运行。
- ![](Pycharm/20.png)
- 

### 6. 直接使用 Mpfshell 



### 7. 废弃草稿

##### 1. 认识 intellij-micropython-1.1.0 插件

- [官方介绍](http://plugins.jetbrains.com/plugin/9777-micropython) 

- [官方GIT](https://github.com/vlasovskikh/intellij-micropython) 

- 此前先安装 [JetBrains Pycharm Community Edition](http://www.jetbrains.com/Pycharm/download/) 最新 2018 社区版可以免费使用，后[点此获取](https://raw.githubusercontent.com/BPI-STEAM/BPI-BIT-MicroPython/master/Tools/intellij-micropython-1.1.0.zip) intellij-micropython插件包，具体安装过程之后附图，需要在设置中 选择从本地硬盘安装插件。

- 这个插件版本和官方的不同，是基于我的 mpfshell 改的，也就是说，你只要知道原来的 mpfshell 有什么功能就可以了，它只是把输入命令的操作简化到图形按钮了。

##### 2. 安装 intellij-micropython-1.1.0 插件

- 进入 JetBrains Pycharm Community Edition 的 File -> Settings -> plugins -> Install plugins from disk

- ![Pycharm04](./Image/Pycharm04.png)

- 然后选择 下载好的 intellij-micropython-1.1.0.zip ，之后在 Settings 将会出现 MicroPython 的选项。

- ![Pycharm05](./Image/Pycharm05.png)

- 此时需要设置一下参数

##### 主要支持功能介绍

#### 0. 设置板子连接参数

- 如图设置的参数，选择esp8266（esp32），以及设置板子的路径，可以自己设置，相当于 mpfshell 的 open 参数。Detect可以自动查找插入的设备路径（在Windows不一定有效，因为没有用 Mpfshell 的接口），如果想要无线连接可以直接填 ws:192.168.1.1,1234 ( 和 mpfshell 一样)

- ![Pycharm08](./Image/Pycharm08.png)

#### 1. 进入 Mpfshell 或 Repl

- ![Pycharm07](./Image/Pycharm07.png)

#### 2. 设置 运行的文件

- 过去的提示：目前的运行操作出现失败重试即可，偶尔会发生，尤其是在 main.py 函数中，因为 main.py 上电会自动执行，影响了连接判断，所以可以用其他文件来执行，彼此间没有什么区别。

- 现在的提示：现在底层已经会自动重连设备了，如果运行过程中出错了的话，它会自动修复重新执行，所以在绝大多数情况下运行代码不会失败。

- 准备一个项目，并添加一个文件，如图。

- ![Pycharm03](./Image/Pycharm03.png)

- 先配置一下当前的文件，如图操作即可。

- ![Pycharm03](./Image/Pycharm10.png)

- 设置一下 Name 和 Path 就可以了。

- ![Pycharm11](./Image/Pycharm11.png)

- 选择配置的设备，然后点击一下绿三角形就运行了，红色方块表示停止运行，失败了重试即可。

- ![Pycharm12](./Image/Pycharm12.png)

- 运行效果如下

- ![Pycharm09](./Image/Pycharm09.png)

- 常见失败如下图，和mpfshell是一样的，因为底层一样。

- ![Pycharm13](./Image/Pycharm13.png)

[回到开头](#document)