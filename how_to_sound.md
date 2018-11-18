# Document

![](./head.jpg)

## 音乐

我们提供了一个 midi 播放功能模块，它可以对指定的 蜂鸣器 进行 PWM 输出，从而播放出音乐，虽然你可能并不需要知道这些。

咳咳，废话不多说，来点音乐，在板上已经预先接好了一个内置的蜂鸣器，其引脚位置为 25，如果你有一定的动手能力，可以看这个[视频教程（规划中）]()来学习如何自己接一个 蜂鸣器 来播放音乐。

题外话：注意，不要装压电式蜂鸣器，它只能播放单个声调。

使用代码如下（接口可参考 Microbit 文档）

```python
import music
music.play(music.NYAN)
```

可以看到有如下列表，这都是我们内置的音乐。

- music.DADADADUM
- music.ENTERTAINER
- music.PRELUDE
- music.ODE
- music.NYAN
- music.RINGTONE
- music.FUNK
- music.BLUES
- music.BIRTHDAY
- music.WEDDING
- music.FUNERAL
- music.PUNCHLINE
- music.PYTHON
- music.BADDY
- music.CHASE
- music.BA_DING
- music.WAWAWAWAA
- music.JUMP_UP
- music.JUMP_DOWN
- music.POWER_UP
- music.POWER_DOWN

挑选一些出来听听，应该会有你喜欢的

### 创建一首你自己的曲子

写下一段 Python 的列表 `["C4:4", "D4", "C", "E:8"]`，就代表一段音乐。

这要如何理解呢？

可以认为每一个元素都是一个音符，它的格式满足如下：

```python
NOTE[octave][:duration]
```

首先要有一丁点的乐理基本理解。

NOTE 指这一节点的音调，如 `"C"` 指 C 调。

octave 指这一节点的八度，也就是我们熟悉的 do re mi fa so la xi。

duration 指这一节点的拍子数，简单理解为该节点音符播放持续的时间。

举例来说：

`"C4:4"` 相当于 C 调下的 fa（C4），接着 :4 指持续四个拍子，默认的拍子时长是 125 ms，即播放时长（duration）为  0.5 ms。

如果你给节点 NOTE 命名为 R 那么在指定的时长里，喇叭就不会播放任何声音。

为了很好解释这些，我们来看如下一章节的案例。

#### 课外知识*

music 模块默认的拍子定位为 ticks=4, bmp=120，ticks 指某个音符的拍子类型缺省值，如：'C4' 且 ticks=4，相当于 'C4:4'，意味着这个节点在 bpm 的基准下播放的时长，而 bpm 指每分钟节拍数的单位，电子音乐当中正是依赖于用 BPM 数值的高低来描述不同音乐的速率。

根据公式可以算出基准的拍子 beats = 60(s) * 000 / 120 / ticks ，如果是默认值，则拍子单位时长为 60000/120/4 = 125 milliseconds。

### 案例：二只老虎

我们为了能够在板子上播放这首经典的两只老虎，准备了如下代码。

```python
import music

tune = ["C4:4", "D4:4", "E4:4", "C4:4", "C4:4", "D4:4", "E4:4", "C4:4",
        "E4:4", "F4:4", "G4:8", "E4:4", "F4:4", "G4:8"]
music.play(tune)
```

而且神奇的是并不只会这样哦，它还可以进一步简化作曲过程，比如说，现在的节点 'C4:4' 将会影响到之后的八度配置，直到有新的替换。
所以你可以这样写：

```python
import music

tune = ["C4:4", "D", "E", "C", "C", "D", "E", "C", "E", "F", "G:8",
        "E:4", "F", "G:8"]
music.play(tune)
```

是不是产生了同样的效果了呢？

### 声音效果

music 让你制作非音符的声音，比如下面这里我们就创建了一个警笛声

``` python
import music

while True:
    for freq in range(880, 1760, 16):
        music.pitch(freq, 6)
    for freq in range(1760, 880, -16):
        music.pitch(freq, 6)	
```

稍微注意了，music.pitch 方法是使用它的实例，它需要一个频率，440的频率相当于一场用来调音的音乐会a的频率。

另外，在这个案例中，range 函数是被用作生成一个数字的值，这些数字定义了音调的音高，这三个参数分别分开始值，结束值，以及梯度值。因此，这里第一个 range 的意思是。创造一个频率值从 880 开始，以 16 的跨度递增到 1760 ，而至于第二个 range 是说创造一个1760 以 16 的跨度来递减到 880 。这就使得我们可以发出 一上一下 像警笛一样的声音。

最后我们还使用了while Ture： 它会让这个警笛声一直持续下去的，是不是很有意思呢？

好的，讲到这里，这一章也就结束了，望你能够学有所成！！！

别忘了直接去看视频感受感受喔~！[点击视频（规划中）]()

![logo](./logo.jpg)
