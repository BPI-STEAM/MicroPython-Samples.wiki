![logo](Home/logo.jpg)

# 使用 Python3 开发

## 固件介绍

&emsp;&emsp;基于标准 MicroPython 官方环境适配，无需重新烧写固件，即可在 BPI:Bit 中编写 Python 代码直接控制硬件外设，快速的验证与实现你所期望的功能。

&emsp;&emsp;本固件与官方开发保持一致，且 额外支持了SmartConfig一键配网 和 通过 WebDAV 的方式访问或开发 Python代码，此外还内置了许多与硬件相关的函数库扩充，更有浏览器网页在线编程的软固件，以及 Scratch1.6 和 Scratch2.0 的协议支持。

## 支持的应用功能一览

&emsp;&emsp;提供的 MicroPython 的语言环境支持绝大部分 Python3 的语法规则。所以可将大量 Python 代码拿来即用。

&emsp;&emsp;由于Esp32的均可支持绝大部分硬件外设，因此可以实现许多有意思的硬件功能，如下列图中所示，更为详细的说明介绍在右侧底部的最后一章。

![BpiBitVsc](GetStarted/BpiBitVsc.png)

&emsp;&emsp;此外也提供类似 FTP 文件传输 的 WebDAV 服务 和 设备一键配网 功能，默认启动，用户可自行选择关闭。 

# 初期的准备工作

1. 下载 开发套件

&emsp;&emsp;点击下载基础开发套件 [BPI-Bit-Python](https://codeload.github.com/junhuanchen/BPI-Bit-Python/zip/master)

2. 准备 无线路由

&emsp;&emsp;提供一个手机可以连接的 AP 热点路由器，推荐 Openwrt 或 支持 mdns 的路由器。 

3. 连接 硬件板子

- 板子 有线 连接（Serial）

&emsp;&emsp;准备较好的 Micro USB 线材连接板子（至少允许 500 mA电流通过）的数据线，然后连接板子到电脑上取电，你也可以使用其他方式供电，例如 电池座 或 底座外接电源，但首次使用推荐先连接电脑查看和了解串口输出信息。

&emsp;&emsp;当连接板子后，点此查看 [如何确认已经成功连接板子（图）]() 。

- 板子 无线 连接（WIFI）

&emsp;&emsp;使用 Android 手机安装套件提供的 SmartConfig 配网客户端，帮助固件连接 WIFI 热点，点击查看配网教程 [如何控制板子连接 WIFI （图文）]() ，如果是 IOS 系统需要自行到应用商店里下载。

4. 安装 编程软件

&emsp;&emsp;分别为有线编程和无线编程，有线编程推荐使用 [uPyCraft（下载）](https://github.com/DFRobot/uPyCraft) ，而无线编程推荐 [VS Code（下载）](https://code.visualstudio.com/) ，均支持 windows、linux、mac 平台系统。

5. 开始 运行程序

&emsp;&emsp;通过 串口 输入 Python 代码 运行程序，到此查看 [如何使用 uPyCraft 有线编程（图文）]()。

&emsp;&emsp;通过 网络 上传 Python 代码 运行程序，到此查看 [如何使用 VS Code 无线编程（图文）]()。

以上为推荐的入门流程，如果有更好的建议可以进一步到 issue 中提出。
