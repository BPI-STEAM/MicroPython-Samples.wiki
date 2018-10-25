
# Document

![logo](logo.jpg)

## Image

MicroPython 是一个好的艺术开发载体，你可以用6*6的led矩阵搞个大新闻，MicroPython给你大量控制显示的内容，所以你可以创建各种有趣的效果。
然后在我们开始项目之前，你需要知道，MicroPython提供内置的很多图片供你使用，比如如果你想显示一个笑脸的话，你可能需要这么做：
```
from microbit import *
display.show(Image.HAPPY)
```
我假定你已经知道了第一行的用途，那么第二行就是使用了*display*对象去显示内置的image，我们想要展示的这个笑脸是*Image*对象的一部分，它的名字叫做*Happy*，我们要告诉*show*并将它放置在括弧内。
![png](howtoimage/emoj.jpg)
###然后这里是内置的图片列表
-Image.HEART
-Image.HEART_SMALL
-Image.HAPPY
-Image.SMILE
-Image.SAD
-Image.CONFUSED
-Image.ANGRY
-Image.ASLEEP
-Image.SURPRISED
-Image.SILLY
-Image.FABULOUS
-Image.MEH
-Image.YES
-Image.NO
-Image.CLOCK12, Image.CLOCK11, Image.CLOCK10, Image.CLOCK9, Image.CLOCK8, Image.CLOCK7, Image.CLOCK6, Image.CLOCK5, Image.CLOCK4, Image.CLOCK3, Image.CLOCK2, Image.CLOCK1
-Image.ARROW_N, Image.ARROW_NE, Image.ARROW_E, Image.ARROW_SE, Image.ARROW_S, Image.ARROW_SW, Image.ARROW_W, Image.ARROW_NW
-Image.TRIANGLE
-Image.TRIANGLE_LEFT
-Image.CHESSBOARD
-Image.DIAMOND
-Image.DIAMOND_SMALL
-Image.SQUARE
-Image.SQUARE_SMALL
-Image.RABBIT
-Image.COW
-Image.MUSIC_CROTCHET
-Image.MUSIC_QUAVER
-Image.MUSIC_QUAVERS
-Image.PITCHFORK
-Image.XMAS
-Image.PACMAN
-Image.TARGET
-Image.TSHIRT
-Image.ROLLERSKATE
-Image.DUCK
-Image.HOUSE
-Image.TORTOISE
-Image.BUTTERFLY
-Image.STICKFIGURE
-Image.GHOST
-Image.SWORD
-Image.GIRAFFE
-Image.SKULL
-Image.UMBRELLA
-Image.SNAKE

#待补充