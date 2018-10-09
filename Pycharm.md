
# Document

![logo](Home/logo.jpg)

## 使用 Pycharm 编程

[TOC]

### 1. 安装 Python 3.6 
### 2. 安装 Pycharm IDE 社区版
### 3. 安装 Pycharm MicroPython 插件
### 4. 新建一个项目
### 5. 运行一个文件
### 6. 直接使用 Mpfshell 

##### 1. 认识 intellij-micropython-1.1.0 插件

- [官方介绍](http://plugins.jetbrains.com/plugin/9777-micropython) 

- [官方GIT](https://github.com/vlasovskikh/intellij-micropython) 

- 此前先安装 [JetBrains PyCharm Community Edition](http://www.jetbrains.com/pycharm/download/) 最新 2018 社区版可以免费使用，后[点此获取](https://raw.githubusercontent.com/BPI-STEAM/BPI-BIT-MicroPython/master/Tools/intellij-micropython-1.1.0.zip) intellij-micropython插件包，具体安装过程之后附图，需要在设置中 选择从本地硬盘安装插件。

- 这个插件版本和官方的不同，是基于我的 mpfshell 改的，也就是说，你只要知道原来的 mpfshell 有什么功能就可以了，它只是把输入命令的操作简化到图形按钮了。

##### 2. 安装 intellij-micropython-1.1.0 插件

- 进入 JetBrains PyCharm Community Edition 的 File -> Settings -> plugins -> Install plugins from disk

- ![pycharm04](./Image/pycharm04.png)

- 然后选择 下载好的 intellij-micropython-1.1.0.zip ，之后在 Settings 将会出现 MicroPython 的选项。

- ![pycharm05](./Image/pycharm05.png)

- 此时需要设置一下参数

##### 主要支持功能介绍

#### 0. 设置板子连接参数

- 如图设置的参数，选择esp8266（esp32），以及设置板子的路径，可以自己设置，相当于 mpfshell 的 open 参数。Detect可以自动查找插入的设备路径（在Windows不一定有效，因为没有用 Mpfshell 的接口），如果想要无线连接可以直接填 ws:192.168.1.1,1234 ( 和 mpfshell 一样)

- ![pycharm08](./Image/pycharm08.png)

#### 1. 进入 Mpfshell 或 Repl

- ![pycharm07](./Image/pycharm07.png)

#### 2. 设置 运行的文件

- 过去的提示：目前的运行操作出现失败重试即可，偶尔会发生，尤其是在 main.py 函数中，因为 main.py 上电会自动执行，影响了连接判断，所以可以用其他文件来执行，彼此间没有什么区别。

- 现在的提示：现在底层已经会自动重连设备了，如果运行过程中出错了的话，它会自动修复重新执行，所以在绝大多数情况下运行代码不会失败。

- 准备一个项目，并添加一个文件，如图。

- ![pycharm03](./Image/pycharm03.png)

- 先配置一下当前的文件，如图操作即可。

- ![pycharm03](./Image/pycharm10.png)

- 设置一下 Name 和 Path 就可以了。

- ![pycharm11](./Image/pycharm11.png)

- 选择配置的设备，然后点击一下绿三角形就运行了，红色方块表示停止运行，失败了重试即可。

- ![pycharm12](./Image/pycharm12.png)

- 运行效果如下

- ![pycharm09](./Image/pycharm09.png)

- 常见失败如下图，和mpfshell是一样的，因为底层一样。

- ![pycharm13](./Image/pycharm13.png)

[回到开头](#document)