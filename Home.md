![logo](./Image/logo.jpg)

# BPI:bit 轻松上手教程

[TOC]

## 0. 认识 BPI:bit 

本产品采用 ESP-WROOM-32 作为核心进行设计，支持蓝牙、BLE等多种通信方式。

- ESP-WROOM-32
- 448KB ROM
- 520KB RAM
- Wi-Fi & BLE

正面具有25颗（ 5 * 5 ）可编程 LED 灯，单GPIO控制，单颗 16777216 色显示；并且正面还具有 2 个用户可编程按键。

#### 1. 外设一览

![Interface](./Image/Interface.JPG)

#### 2. 引脚定义



| Pin Name | Analog Function1 | Analog Function2 | Function1 | Function2 | Power     |
| -------- | ---------------- | ---------------- | --------- | --------- | --------- |
| P3       | ADC2\_CH4        |                  | GPIO13    |           |           |
| P0       | ADC2\_CH8        | DAC\_1           | GPIO25    |           |           |
| P4       | ADC2\_CH3        |                  | GPIO15    |           |           |
| P5       | ADC1\_CH7        |                  | GPIO35    |           |           |
| P6       | ADC2\_CH5        |                  | GPIO12    |           |           |
| P7       | ADC2\_CH6        |                  | GPIO14    |           |           |
| P1       | ADC1\_CH4        |                  | GPIO32    |           |           |
| P8       |                  |                  | GPIO16    |           |           |
| P9       |                  |                  | GPIO17    |           |           |
| P10      | ADC2\_CH9        | DAC\_2           | GPIO26    |           |           |
| P11      | ADC2\_CH7        |                  | GPIO27    |           |           |
| P12      | ADC2\_CH2        |                  | GPIO02    |           |           |
| P2       | ADC1\_CH5        |                  | GPIO33    |           |           |
| P13      |                  |                  | GPIO18    | SPI\_SCK  |           |
| P14      |                  |                  | GPIO19    | SPI\_MISO |           |
| P15      |                  |                  | GPIO23    | SPI\_MOSI |           |
| P16      |                  |                  | GPIO05    | SPI\_SS   |           |
| 3V3      |                  |                  |           |           | POWER:3V3 |
| 3V3      |                  |                  |           |           | POWER:3V3 |
| 3V3      |                  |                  |           |           | POWER:3V3 |
| P19      |                  |                  | GPIO22    | I2C\_SCL  |           |
| P20      |                  |                  | GPIO21    | I2C\_SDA  |           |
| GND      |                  |                  |           |           | GROUND    |
| GND      |                  |                  |           |           | GROUND    |
| GND      |                  |                  |           |           | GROUND    |


#### 3. LED阵列编号

BPI:bit 板按照 5 * 5 排列方式焊接了25颗(编号0~24)1600万色全彩LED(WS2812)，所有的LED的控制仅使用一个引脚(GPIO4)即可完成全部控制，同时BPI:bit板还预留LED电源控制引脚(GPIO2)，可以通过拉低GPIO2的点位来关闭全部LED的电源。

LED序号排布方式如下( 5 * 5)：

| ↖  |  ↑  |  ↑  |  ↑  |  ↗ |
|-----|-----|-----|-----|-----|
| 20  | 15  | 10  | 5   | 0   |
| 21  | 16  | 11  | 6   | 1   |
| 22  | 17  | 12  | 7   | 2   |
| 23  | 18  | 13  | 8   | 3   |
| 24  | 19  | 14  | 9   | 4   |
| ↙  |  ↓  |  ↓  |  ↓  |  ↘ |
  

#### 3. 板上的其他定义

| Interface          | IO      | Mode                                |
|--------------------|---------|-------------------------------------|
| Light Sensor(L)    | GPIO 36 | Analog Input                        |
| Light Sensor(R)    | GPIO 39 | Analog Input                        |
| Temperature Sensor | GPIO 34 | Analog Input                        |
| Buzzer             | GPIO 25 | PWM(Digital Output) / Analog Output |
| RGB_LED            | GPIO 4  | Digital Output                      |
| MPU9250_SCL        | GPIO 22 | Digital Output                      |
| MPU9250_SDA        | GPIO 21 | Digital Output                      |
| MPU9250_INT        | GPIO 16 | Digital Input                       |
| R_LED(SPI_SCK)     | GPIO 18 | Digital Output                      |

## 1. 有线连接板子



#### 1. 连接板子

- 将板子通过 MicroUSB 线连接到你的电脑里，以下以 Windows10 为例。

- ![连接板子](./Image/home08.png)


#### 2. 查看驱动

- 进入 **设备管理器** 确认串口驱动（Serial）是否安装，进入方法如下。
  - （右键）此电脑 -> 属性 -> **设备管理器**
  - 开始菜单 -> （输入）**设备管理器**
  - 控制面板 -> （搜索）**设备管理器**

- ![查看驱动](./Image/home07.png)

- 可以看到 设备显示 **USB2.0-Serial** ，说明**未安装驱动**，若此前已安装驱动，可以跳至步骤 5 。


#### 3. 安装驱动

- 点此获取 [Serial CH341](http://www.wch.cn/downloads/file/5.html) 驱动，并按如下说明操作安装驱动

- 打开下载的 **CH341SER.ZIP** 压缩包，进入 **CH341SER** 文件夹，打开 **SETUP.EXE**，即可看到如下图。

- ![安装驱动](./Image/home06.png)

- 点击 **INSTALL** （安装），等待片刻即可完成安装。


#### 4. 确认串口

- 核对板子是否连接成功

- ![连接成功](./Image/home01.png)

- 可以看到原来的 **USB2.0-Serial** 消失了，取而代之的是 **USB-SERIAL CH340(COM3)**，这意味着你已经成功安装驱动，并且得到板子串口名称为（**COM3**），你可以通过各种串口工具来查看串口名（COM3）的板子传出的信息。


## 2. 获取开发套件



#### 1. 获取 开发套件

- [点击此处](https://codeload.github.com/BPI-STEAM/BPI-BIT-MicroPython/zip/master)直接下载目前最新的开发套件（约40M）。

- 后续更新在此获取 [BPI-BIT-MicroPython](https://github.com/BPI-STEAM/BPI-BIT-MicroPython) ，推荐使用 [GitHub-DeskTop](https://desktop.github.com) 工具随时同步更新套件。

- ![套件一览](./Image/home04.png)

- | 文件（夹）名称 | 其用途说明                                        |
  | -------------- | ------------------------------------------------- |
  | HowToCode      | 提供了 许多示例代码，可以让你参考学习或直接使用。 |
  | HowToFlash     | 提供了 烧写或修复的工具或脚本，可以简单维护硬件。 |
  | Tools          | 提供了 一些推荐或常用的工具，一般是不容易获取的。 |
  | main.py        | 板子标准启动脚本，一切开始的起点，上电会自动执行。                |
  | readme.py      | 标准使用说明文档引导。                            |
  | webdav.json    | VSCODE + WebDAV 开发模式。                        |
  | LICENSE        | 版权声明文件                                      |

- 如果在 maim.py 中写了死循环，则会影响软件连接板子的成功率，尤其是没有延时的 mian.py 死循环（在无线模式中将无法连接，这点需要注意，有线不成功则会进行板子的复位），因此 main.py 写死循环也没关系，但是体验会受到一些影响，只需要多次重试即可。

#### 2. 尝试 烧写板子

![烧写工具](./Image/home03.png)

##### 1. 擦除板子固件

- 遇到以下情况时，建议擦除一次板子。

  - 第一次使用该固件
  - 此前存在其他固件
  - 板子运行操作异常
  - 当不知所措的时候

- 以 Windows 为例，双击运行 **AutoErase.exe**，它会识别最新插入的板子的串口，并自动擦除该板子。

- ![擦除成功](./Image/home02.png)

- 以上即为成功擦除，如果失败请重试，仍然失败，请检查或设备的串口。


##### 2. 更新板子固件

- 遇到以下情况时，建议更新一次板子。

  - 擦除板子后
  - 需升级固件

- 以 Windows 为例，双击运行 **AutoFlash.exe**，它会识别最新插入的板子的串口，并自动将同一目录下的 **Firmware.bin** 固件文件烧写到板子当中。

- ![烧写成功](./Image/home05.png)

- 以上即为成功烧写，如果失败请重试，仍然失败，请检查或设备的串口。

- 更多细节可以查看[HowToFlash](https://github.com/BPI-STEAM/BPI-BIT-MicroPython/wiki/HowToFlash)。


## 3. Hello, World!  



**Hello World**是一个最著名的程序。对每一位程序员来说，这个程序几乎是每一门编程语言中的第一个示例程序。实际上，这个程序的功能只是告知计算机显示Hello World这句话。传统意义上，程序员一般用这个程序测试一种新的系统或编程语言。对程序员来说，看到这两个单词显示在电脑屏幕上，往往表示他们的代码已经能够编译、装载以及正常运行了，这个输出结果就是为了证明这一点，因此以下说明以此为例。 



#### 1. 使用 MpfShell 编程

- 提示，往下使用之前，请先烧写 MicroPython 固件。

##### 1. 通过 repl 运行程序

- ![](./Image/home00.png)

- （以 Windows 为例）双击运行 **Windows-Mpfshell.exe**。

- ![mpfshell0](./Image/mpfshell0.png)

- | 依次出现的颜色 | 解释其说明                                                   |
  | -------------- | ------------------------------------------------------------ |
  | 白色           | 显示所有支持的命令操作，上排命令表示有帮助说明，下排命令反之。 |
  | 黄色           | 以上为全部支持的命令，如果想知道` ls `的用法，输入` help ls `即可得知。 |
  | 蓝色           | 显示当前插入的板子的串口名，如图所示为 `com5`，可以输入`open com5`连接设备。 |

- 尝试连接设备，输入 `open com5`（可以简写为 `o com5`），如果没有反应，使用`CTRL + C`或右上角点红叉。

- ![mpfshell1](./Image/mpfshell1.png)

- 现在的提示：首次启动板子，若是使用了联网功能，如果灯还在滚动的时候连接了板子，可能会停止联网操作，所以当发现联网功能被停止了，需要手动在repl执行wifi.start()，或使用exec 执行该语句即可。

- 过去的提示：首次启动板子，第一次会连接失败，根据提示 `try again` 重试即可，因此要注意红色的提示信息。

- ![mpfshell2](./Image/mpfshell2.png)

- 当显示 `Connected to esp32` 时，就可以确认板子已成功连接。

- 此时再次输入 `repl`，进入基础编程环境，并写下你的第一段程序，例如：`print('Hello, World!')`。

- 提示：最新的固件在开机时的 REPL 可能会出现 `no found AP`，想要停止它可以输入`wifi.close()`，这不影响板子的外部操作，只是会影响 REPL 的输出位置，固件设定板子上电就会自动执行联网，其联网配置文件在内部的`smc_cfg.py`，由于每个人的环境不一样，所以默认的是连接`webduino.io/webduino`，它输出的讯息只会影响显示，不影响功能。

- ![mpfshell3](./Image/mpfshell3.png)

- 回显 `Hello, World!`，即说明你成功的运行了你的第一段程序，你也可以继续输入代码来测试。

- 更多的编程用法将在之后的章节中逐步涉及。


##### 2. 通过 main.py 运行程序

- 新建一个 main.py 文件，并写入以下内容。

  ```python 
  print('Hello, World!')
  ```

- 若是想使用 MpfShell 执行该文件，请将文件放到与 MpfShell 同一目录下。

- ![mpfshell4](./Image/mpfshell4.png)

- 接着再切换到 `MpfShell` 的程序区域，输入`runfile main.py`，或输入`rf main.py`，`runfile` 简写成 `rf`。

- ![mpfshell5](./Image/mpfshell5.png)

- 可以看到回显了`hello world`，说明你成功运行了程序。



#### 3. 使用 PyCharm 编程

使用方法在这里[Pycharm IDE 中 使用 Mpfshell 插件](https://github.com/BPI-STEAM/BPI-BIT-MicroPython/wiki/Pycharm)

#### 4. 详解开发环境和工具



##### 1. 什么是 repl？

REPL(Read-eval-print-loop)：交互式解析器

在REPL环境下，可以定义和运行变量、函数、对象。

REPL的常用命令：

- 启动 `MicroPython`，即进入了 REPL 环境。
- 退出：按 `Ctrl + C `中断 或 按`CTRL + D` 软复位。
- 点击 tab 可以打印出 Python 中的所有模块，或补全不完整的命令（输入过的历史命令）。
- 点击方向键 向上 或 向下 可以查看 **历史命令**。

常见使用场景：

- 在repl中想要输入 import 命令，只需要 输入 i + 按下 tab 键即可补全成 import，其他同理，使用的前提是此前输入过，因此不是所有命令都可以被补全。

- 在运行 python 代码时，希望能让它停下来，按下 `CTRL + C` 即可向解释器发送一个 KeyboardInterrupt 异常，此时解释器运行过程中如果未使用异常捕获处理该异常，则程序将会停止。


##### 2. 如何选择开发工具？

|   名称    | 描述                 | 优势                 | 劣势                                                         |
| :-------: | :------------------- | -------------------- | :----------------------------------------------------------- |
|  notepad  | 系统自带记事本       | 足够简单             | 远古高手才能用得起 XD                                        |
| notepad++ | 记事本升级版 | 支持代码识别和高亮   | 现代高手看代码用的 XD                                        |
| uPyCraft  | 跨平台简易开发环境   | 使用简单，适合新手   | 问题多，且缺少许多必要的编程功能，例如各种操作快捷键。       |
| MpfShell  | 跨平台简易交互工具   | 功能完整，拓展性强   | 缺乏编辑器支持，代码靠外部编辑器编写，例如： VSCODE 或 PyCharm。 |
|  VSCODE   | 跨平台代码编辑器     | 专业代码标准编程环境 | 缺乏板子的支持，需要配合工具运行代码，例如 ：MpfShell、RShell、PyLoader。 |
|  PyCharm  | 跨平台代码编辑器     | 专业代码标准编程环境 | 支持板子的直接操作，但配置稍微复杂了一些，要使用起来没有那么简单，相当于 Visual Studio IDE。 |

个人推荐 `MpfShell` + Pycharm ，理由是编写简单的代码用 `MpfShell` ，编写复杂的代码用 Pycharm ，无需额外配置任何东西，运行流畅，简单快捷。



## 4. 控制硬件外设



如果说 Hello World 对软件程序员来说是一种宗教般的编程开始，那么对在硬件程序员的人来说，Blink Led，亦如此，所有的硬件编程都是从点亮一盏灯开始的。

如此便开始准备我们的硬件了，我使用的是一个内测的 1.3 版本。它足够满足本章的要求，并且对于后续的板子来说，操作都是通用的。因此我们讲究循序渐进，先是一盏灯，再是一排灯。

![mpfshell8](./Image/mpfshell8.png)



#### 1. 点亮 LED 灯

1. 使用 repl

   - 进入 repl 模式

   - ![mpfshell6](./Image/mpfshell6.png)

   - 输入（选取文本复制后，在黑框里右键粘贴）

     ```python
     from machine import Pin
     ```

   - 再次输入

     ```python
     Pin(18, Pin.OUT).value(1)
     ```

   - ![mpfshell7](./Image/mpfshell7.png)

   - 确定即可看到面板上的灯有一盏亮起

   - ![mpfshell9](./Image/mpfshell9.png)

   - 为了进一步确认它是我们控制的灯

   - 输入

     ```python
     Pin(18, Pin.OUT).value(0)
     ```

   - ![mpfshell10](./Image/mpfshell10.png)

   - 这时就可以看到它灭了

   - ![mpfshell11](./Image/mpfshell11.png)

2. 使用 mian.py

   - 准备以下代码到 main.py 文件中，与上一个不同的是，这个效果是连续的，它将让灯亮起来后，等待一秒钟后灭了，由于展现的效果是连续的，没有办法通过图示来说明情况，所以自己动手试一试吧。

   - ```python
     from machine import Pin
     import time
     led = Pin(18, Pin.OUT) # get a led on gpio 18.
     print('turn on')
     led.value(1) # turn on
     print('sleep 1s')
     time.sleep(1) # sleep 1s
     print('turn off')
     led.value(0) # turn off
     ```

     ![mpfshell12](./Image/mpfshell12.png)

   - 若是觉得效果不明显，可以写成死循环来查看效果，注意使用` Ctrl + C `停下来，否则无法继续操作。

     ```python
     from machine import Pin
     import time
     led = Pin(18, Pin.OUT) # get a led on gpio 18.
     while True:
         print('turn on')
         led.value(1) # turn on
         print('sleep 1s')
         time.sleep(1) # sleep 1s
         print('turn off')
         led.value(0) # turn off
         print('sleep 1s')
         time.sleep(1) # sleep 1s
     ```

   - ![mpfshell13](./Image/mpfshell13.png)


#### 2. 控制全彩LED阵列螺旋闪烁



1. 学习点亮面板上的LED灯阵列（NeoPixel）

   - 准备以下代码到 main.py 中（\HowToCode\01.LEDs\rgb_lattice.py）

     ```python
     from display import BpiBitNeoPixel, NeoPixelPower
     NeoPixelPower(True)
     View = BpiBitNeoPixel()
     
     RGB = (10, 10, 10)
     View.LoadXY(2, 2, RGB)
     View.Show()
     ```

   - 使用 `runfile main.py` 执行即可。

   - ![mpfshell14](./Image/mpfshell14.png)

2. 标题效果的代码实现在`HowToCode\08.App\SpiralLed.py`，调用试试看效果吧。

   - ![mpfshell15](./Image/mpfshell15.png)


## 5. 实现基础算法



上章我们学会了一些基础的硬件控制后，就来补补我们的软件基础课程吧。



#### 1. 输入年份判断闰年

- **闰年**是公历中的名词。普通年:能被4整除但不能被100整除的年份为普通**闰年**。（如2004年就是**闰年**，1999年不是**闰年**）；世纪年:能被400整除的为世纪**闰年**。 

- 则有如下代码：（可以放在 main.py 中）

  ```python
  def is_leap_year(year):
  	if (year % 4) == 0 and (year % 100) != 0 or (year % 400) == 0:
  		print("{0} is leap year".format(year))
  	else:
  		print("{0} not is leap year".format(year))
  ```

- 先使用`runfile main.py` 将其运行到解释器中，再到 repl 中调用 `is_leap_year(int(input("input a leap year ")))`。

- ![mpfshell17](./Image/mpfshell17.png)

  - 可以看到 2004 is leap year，说明 2004 年是闰年。
  - 可以看到 1999 not is leap year，说明 1999 年不是闰年。
  - 可以看到 2000 is leap year，说明 2000 年是闰年。
  - 你也可以继续输入更多，让它回答你哪一年是闰年。

- 当在 REPL 时输入命令后，会提示你输入一个数值，输入后并按下确定键确认输入。


#### 2. 生成斐波那契数列

- 什么是**斐波那契数列**？它指的是，有这样一个数列 0, 1, 1, 2, 3, 5, 8, 13，特别指出：第0项是0，第1项是第一个1。从第三项开始，每一项都等于前两项之和。

- 则有如下代码：（可以放在 main.py 中）

  ```python
  def fab(n):
  	if n == 1:
  		return 0
  	if n == 2:
  		return 1
  	if n > 2:
  		return fab(n-1) + fab(n-2)
  
  def printfablist(n):
  	for i in range(1, n+1):
  		print(fab(i),end = ' ')
  	print('')
  ```

- 先使用`runfile main.py` 将其运行到解释器中，再到 `repl` 中调用 `printfablist(int(input('please input a number:')))`。

- ![mpfshell16](./Image/mpfshell16.png)

  - 可以自己试着运算 第一项 和 第二项 的关系。

- 当在 REPL 时输入命令后，会提示你输入一个数值，并按下确定输入，比如我输入了的 5，则依次输出 五个项的 斐波那契数列（0 1 1 2 3）。


## 6. 启动无线模式



#### 1. 连接 WIFI 热点

- 简单介绍一下，在配网模式下，如果从来没有配网过，板子最初会自动连接 WIFI 名称 ` webduino.io ` 密码 ` webduino ` 的 WIFI 热点。

- 如果附近没有该热点，将会输出`no AP found`，而我的环境里提前准备了这个热点，因此会得到一个IP地址`192.168.10.185`, 并且在 10 秒内没有连上 WIFI 就会停下来，此时认为连接失败，按Enter键继续输入命令即可（10秒是函数默认值，可以自己修改`wifi.start(10)`）。

- ![wifi02](./Image/wifi02.png)

- 当然，你的WIFI热点肯定不是这个，所以你现在可以按住 **A键** 后按下 **复位键** 启动进入配网模式，重新给板子连入其他WIFI，帮助板子连上指定 WIFI，进入`SmartConfig` 的配网模式，LED（18）将会亮起，LED（18）是前面章节点亮过的 LED 灯。

- ![wifi03](./Image/wifi03.png)

- 复位后看板子的 LED灯 长亮 即可确认进入了配网模式，如果有必要，你也可以在此时的串口查看输出对应的信息，注意在这个模式将无法正常使用`Mpfshell` 的 open ，这是因为此时板子已经无法响应串口的 REPL 操作了，因此你需要配网完成后再次使用`Mpfshell`。

- ![wifi05](./Image/wifi05.png)

- 如果期间工具运行出错，请使用其他串口工具查看输出信息，例如 Tools 目录下的 `Windows-ComDbg.zip` 。

- ![wifi06](./Image/wifi06.png)

- 确认进入了配网模式后，此时你需要使用一台安卓手机来安装套件提供的配网软件

- ![wifi04](./Image/wifi04.png)

- 以 `Android-SmartConfig.apk` 为例，先将手机连入WIFI，然后再将让板子也连入同一个WIFI，再到软件中输入所连WIFI的密码，这将告知板子，如何连接到该WIFI。

- ![wifi10](./Image/wifi10.png)

- 点击唯一的按钮启动配网，可以看到` repl `有对应信息输出，同时板子的 LED 灯也会跟着变化。

- ![wifi08](./Image/wifi08.png)

- 等待一会，如果卡在了配网模式没有成功，则会在两分钟内会自动重启。而当配网成功后，LED 灯会变成 **微亮**，此时 `repl` 会输出板子连上 WIFI 得到的 IP 地址，如下图为：`192.168.10.185`，并且 值得注意的是 3de1 就对应的是板子的名称，这个名称以后会用到。
i 
- ![wifi07](./Image/wifi07.png)

-  并且在手机上，也会看到板子的 IP 地址，此时板子已经完成了网络配置。

- ![wifi09](./Image/wifi09.png)

- 小提示：如果配网失败，请按以下流程排除问题。

  - 确认进入了 配网模式
  - 确认 WIIFI 热点密码无误
  - 确认配网过程中 REPL 输出的信息与图示相近
  - 确认 WIFI 射频 是 2.4Ghz
  - 更换配网环境，尤其是封闭式空间

##### 2. 手动联网模式

- 当你以上配网失败的时候，且找不到任何解决办法，你可以使用一般的联网流程，即手动输入 WIFI 名称和密码。

- 准备一个 `smc_cfg,py`, 其中内容为：

  ```python
  WIFI_SSID = '你的WIFI热点名称'
  WIFI_PSWD = '你的WIFI热点密码'
  ```

- 与 `mpfshell` 同一个目录中使用 `put smc_cfg.py`, 将其替换掉现在的 WIFI 连接配置。

- 你也可以直接在 `repl` 中输入 'wifi.network.smartcoinfig()'， 来手动启动配网模式，而不是使用开机按键触发。

#### 2. 无线使用REPL

- 注意，使用前确保允许应用通过网络防火墙，且电脑与板子连接处于同一网络下（同一个WIFI下）。

- 在这之前先进入 `repl` 输入 `import webrepl_setup ` 启动网络配置流程。

- 根据步骤依次为（e、1234、y）

  - 启动网络服务配置（启动输入 e，停止输入 d）
  - 设置网络连接密码（不少于4位，需输入两遍，由自己决定）
  - 是否需要重启板子（复位输入y，否则输入 n）
  - ![wifi01](./Image/wifi01.png)

- 此前我已经知道了板子现在的 IP为 `192.168.10.185`，如果不知道可以重新上电查看，接着使用`mpfshell` ，输入`ws:192.168.10.185,1234`， 其中`,1234`是我此前设定的连接密码（前一章），你也可以现在不输入，但待会也一样会提示你输入密码的。（注意是英文输入法的逗号）

- ![wifi11](./Image/wifi11.png)

- 可以看到已经连接成功，此时板子也可以透过无线来操作了，你也可以重启复位再试一次。

- 连接失败会有以下两种提示：

  - 连接远端无响应，提示`WebREPL Remote IP Does not respond`，分析的情况是一种可能是与板子不同属一个网络，另一种可能是各种软件或硬件防火墙挡住了。
  - 连接密码错误，提示`WebREPL Password Error`，重新输入密码即可，也许你连到别人的板子去了呢。
  - 出现问题时的操作，假设连不上，先用有线进去按 Ctrl + D 软复位核对连接，接着退出来换成无线连接。![wwifi12](./Image/wifi12.png)


#### 3. 无线使用WebDAV

- 在此之前我们需要先启动WebDAV服务，确认返回 True 即可，如果出现问题可以复位重试。
- ![webdav02](./Image/webdav02.png)
- 接着使用一些 WebDAV 工具来访问到板子的空间当中，这里使用`CarotDAV`来测试` Webdav `是否正常工作。
- ![webdav03](./Image/webdav03.png)
- 点击 `File` -> `New Connection` -> `WebDAV`。  
- ![webdav04](./Image/webdav04.png)
- 已知我手上的板子 IP 是`192.168.2.116`，而你要在此填入你的板子IP，而不是我的。
- ![webdav05](./Image/webdav05.png)
- 然后勾选一个选项，这个可以减少不必要的提示信息，当然你也可以不管。
- ![webdav06](./Image/webdav06.png)
- 最后你会看到你的板子的文件信息，并且可以将它当作一个网盘来操作。
- ![webdav07](./Image/webdav07.png)
- 关于 WebDAV 访问有很多更轻松、更好玩的的方式，在此就不展开了，想知道更多可以关注我的 GIT 。
  - 使用 `Rclone` 实现的板子的磁盘映射，可以把板子当做一个磁盘来操作。
  - 通过 `WebDav` 实现的在线网页代码编辑器，在网页上随时开始你的编程。
- 如果你想在无线环境下开始新的编程方式，你还需要启动一个功能，它可以设定指定的文件在修改后，会自动重新执行该文件，最终效果就是，你不需要再输入任何指令，只需要保存代码文件，代码就会自动重载执行。
- 最后你可以将上述代码写到 boot.py 文件之中，使得开机默认上电就能拥有 启动 `WebDav` 服务 和 检查文件修改后执行 的功能。
- [详情页面（暂无）]()。

## 7. 专业学习之路

至此，你已经掌握了许多简单的使用方法，但这样的你还只是“知其然而不知其所以然”，因此你需要静下来，好好体会一些基础知识的学习，才能做到知其所以然者也。

回到顶部的右侧导航栏查看或学习其他范例。
