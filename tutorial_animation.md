# 动画教程

### 介绍
这个教程讲述如何在Godot中制作动画。Godot动画系统是非常强大和灵活的。

开始，让我们使用上讲的的场景(splash screen).目标是填加一个简单的动画。这里是splash的下载地址:[robisplash.zip](media/robisplash.zip)

### 创建动画

首先，一个[AnimationPlayer](class_animationplayer)节点到场景中，使其成为background节点(root节点)的子节点：

<p align="center"><img src="images/animplayer.png"></p>
当动画节点类型被选中时，会出现动画编辑器：

<p align="center"><img src="images/animpanel.png"></p>
接下来，是时候创建动画了!点击animation按扭，将其命名为"intro"。

<p align="center"><img src="images/animnew.png"></p>
动画创建后，通过点击"edit"按扭来编辑它:

<p align="center"><img src="images/animedit.png"></p>

### 编辑动画

见证奇迹的时刻到了!点击"edit"按扭后，一些东西发生了改变，首先是出现在动画面板上方的动画编辑器。

<p align="center"><img src="images/animeditor.png"></p>
其次是，也是最重要的，属性面板进入了动画编辑模式。在这个模式下，出现了一个关键帧图标，它在每个属性编辑器的右侧。也就是说，在godot中，任何物体的任何属性都可以用来制作动画：

<p align="center"><img src="images/propertykeys.png"></p>


### 制作Logo出现动画

下一步，让logo从屏幕的顶部出现。选择动画播放器，编辑面板在手动隐藏之前一直保持开启状态(或者动画节点被删除)。使用这个功能，选择"logo"节点，移动到"pos"属性,向上移动，到达位置:114,-400.到达位置后，点击属性旁边的关键帧按扭：

<p align="center"><img src="images/keypress.png"></p>

因为是新的轨道，会出现对话框，询问是否创建它。点击确认!

<p align="center"><img src="images/addtrack.png?nolink |}

填加的关键帧会填加到动画播放编辑器：

<p align="center"><img src="images/keyadded.png"></p>
第二，移动编辑器指针到最后，在当前位置点击:

<p align="center"><img src="images/move_cursor.png"></p>
改变logo的位置到114,0,再次设置关键帧。设定完这两个关键帧后，动画就制作好了。

<p align="center"><img src="images/animation.png"></p>
点击动画面板上的play按扭，会使logo播放向下移动的动画。要测试，需要运行场景，autoplay按扭标记动画在场景开始时自动播放动画。

<p align="center"><img src="images/autoplay.png"></p>
最后，运行场景，动画效果如下图：

<p align="center"><img src="images/out.gif"></p>