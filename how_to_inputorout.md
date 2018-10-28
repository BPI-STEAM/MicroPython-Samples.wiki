
# Document

![logo](logo.jpg)

## 如何控制输入输出！
在开发板有4个按钮，这些按钮加上金手指部分就是设备的输入输出口。简称I/O口
![message](io/io.png)
一些关键的接口相比其他是要更大一些,而且它的上面印有了标签：按照0/1/2/3V/GND的顺序分布在金手指上，而计算机总是从0开始计算，如果你把金手指接上转接器，那么其他更小的pin也就能用上了。
每一块开发板的接口 在micro：bit中被叫 pinN 对象，那个 N 代表接口的数值，所以0号接口也就叫做 pin0 对象。

是不是很好理解，嘻嘻！

这些对象每个都有不同的 方法 ，这些方法取决于这些pin能做什么！
# “害羞”的python
下面我们要写得一个案例，就非常有意思了，我们要触碰我们的设备按钮 让它做出反应，我们把这个设备拟人化，做出“人工智障"的第一步~（当然这肯定不是会学习的人工智能，ai部分对接我们之后内容会写），我们这里要让这个设备如同一个害羞的小家伙一样，触碰到它就会笑。
```python
from microbit import *

while True:
    if pin0.is_touched():
        display.show(Image.HAPPY)
    else:
        display.show(Image.SAD)
```
这个时候你需要一只手触摸 GND 标签的金手指,一只手放在0号标签上，我们就能看到设备”转悲为喜“了

# Bleeps and Bloops
我们接下来要使用一个简单的外设，压电式蜂鸣器。我们将把它和输出绑定在一起！
![message](io/Bleeps.png)
这个设备会高音发出哔哔声，你需要将蜂鸣器连接到电路中，这个时候你需要将设备的接口0和GND用上！
![message](io/pin.png)
当然拉，蜂鸣器正极接0号接口，负极接Gnd
然后是代码，下面的代码可以使蜂鸣器发声
```python
from microbit import *

pin0.write_digital(1)

```
这非常有意思，嗯唔，但是我们要它停下来啊，不然耳朵都要被这个吱吱的声音弄炸掉，那我们怎么做？让我们改进下我们的代码~
```python
from microbit import *

while True:
    pin0.write_digital(1)
    sleep(20)
    pin0.write_digital(0)
    sleep(480)
```
你看出代码的区别的么？记注要想打开电路世界的大门，就得知道，0是关闭 Off ，1是打开 On。
这段代码的作用大概是在发出20毫秒beep的声音，然后停止480毫秒，再次进入while结构的死循环体中，也就是每隔500毫秒哔一下子，这样我们就得到一个简单的节拍器拉！
