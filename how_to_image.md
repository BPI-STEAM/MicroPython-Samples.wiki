
# Document

![logo](logo.jpg)

## Image

MicroPython 是一个好的艺术开发载体，你可以用5*5的led矩阵搞个大新闻，MicroPython给你大量控制显示的内容，所以你可以创建各种有趣的效果。
然后在我们开始项目之前，你需要知道，MicroPython提供内置的很多图片供你使用，比如如果你想显示一个笑脸的话，你可能需要这么做：
```
Python
from microbit import *
display.show(Image.HAPPY)
```
我假定你已经知道了第一行的用途，那么第二行其实就是使用了*display*对象去显示内置的image，我们想要展示的这个笑脸是*Image*对象的一部分，它的名字叫做*Happy*，我们要告诉*show*并将它放置在括弧内。
![png](howtoimage/emoj.jpg)

### 然后这里是内置的图片列表
- Image.HEART
- Image.HEART_SMALL
- Image.HAPPY
- Image.SMILE
- Image.SAD
- Image.CONFUSED
- Image.ANGRY
- Image.ASLEEP
- Image.SURPRISED
- Image.SILLY
- Image.FABULOUS
- Image.MEH
- Image.YES
- Image.NO
- Image.CLOCK12, Image.CLOCK11, Image.CLOCK10, Image.CLOCK9, Image.CLOCK8, Image.CLOCK7, Image.CLOCK6, Image.CLOCK5, Image.CLOCK4, Image.CLOCK3, Image.CLOCK2, Image.CLOCK1
- Image.ARROW_N, Image.ARROW_NE, Image.ARROW_E, Image.ARROW_SE, Image.ARROW_S, Image.ARROW_SW, Image.ARROW_W, Image.ARROW_NW
- Image.TRIANGLE
- Image.TRIANGLE_LEFT
- Image.CHESSBOARD
- Image.DIAMOND
- Image.DIAMOND_SMALL
- Image.SQUARE
- Image.SQUARE_SMALL
- Image.RABBIT
- Image.COW
- Image.MUSIC_CROTCHET
- Image.MUSIC_QUAVER
- Image.MUSIC_QUAVERS
- Image.PITCHFORK
- Image.XMAS
- Image.PACMAN
- Image.TARGET
- Image.TSHIRT
- Image.ROLLERSKATE
- Image.DUCK
- Image.HOUSE
- Image.TORTOISE
- Image.BUTTERFLY
- Image.STICKFIGURE
- Image.GHOST
- Image.SWORD
- Image.GIRAFFE
- Image.SKULL
- Image.UMBRELLA
- Image.SNAKE

这数量是十分多滴，那么看到这里，你就可以自己尝试像画个笑脸一样画一些其他的表情。希望你玩的开心哦

## *图片大diy*

当然，你肯定不会仅此满足，那么如何更进一步，创造自己的图片在micro:bit里面呢？
简单!!!
每一个*LED*在物理显示上可以被设置一个值，类似与高低电平，比如如果pixel设置成0，那么它的亮度就是0.然而如果它被设置成*9*，那么它就是最高的亮度。所以记住这句话，从0到9，亮度依次递增!
借用上面一句话，我们很容易创造一个我们想要的新图片。
```
Python
from microbit import *

boat = Image("05050:"
             "05050:"
             "05050:"
             "99999:"
             "09990")

display.show(boat)
```
![png](howtoimage/emoj2.jpg)
(当运行时候，你应该可以看到一张这样的图片！！)
那么现在你应该已经了解如何画图拉~你应该注意到每一行的结尾有一个*：*然后同时附上了双引号,与此同时，为每一个矩阵格子附上了亮度，创建一张image就是如此简单，嘿嘿
实际上，你并不需要写那么多行，如果你能保证每一行不出错，你可以这样写
```
Python
boat = Image("05050:05050:05050:99999:09990")
```
## 如何制作一个动画
### 待补充