#初始化

###基本原理

有一个小型的场景,有些节点在场景中,可能有很多小的项目都可以正常工作,但当项目成长时,越来越多的节点被使用,它很快就会变得难以管理.为了解决这个问题,Godot允许项目被划分为不同的场景.这和其他的一些游戏引擎的工作方式不一样.事实上,差别很大.所以请不要跳过这篇教程.

重申一下:场景是节点的集合,按照trew的结构组织,只能有一个单独的节点做为这个树的根结点.

<p align="center"><img src="images/tree.png"/></p>
在Godot中,场景可以创建并保存到磁盘上.任意场景都可以创建和并按你希望的形式保存.

<p align="center"><img src="images/instancingpre.png"/></p>
之后,当编辑一个存在的场景或新场景时,其他场景可以被初始化为此场景的一部分.

<p align="center"><img src="images/instancing.png"/></p>
上图中,场景B被加载并初始化为场景A中的一个实例,开始可能会觉得奇怪,但当看完这篇教程时会完全了解是什么回事.

###初始化, Step by Step
要学习如何初始化,让我们从下载一个[pre-made souene](media/instancing.zip).
解压下载的场景到任意我们喜欢的路径下.然后,使用import选项加载到项目管理器

<p align="center"><img src="images/importproject.png"/></p>
定位到你的项目,打开"engine.cfg"文件.新的项目会出现在项目列表中.要管理这个项目,可以点击"Edit"选项.
这个项目包含两个场景"ball.scn"和"container.scn".ball场景只是一个带有物体属性的球,container场景有一个很好的碰撞形状.球会被限制指定的区域中.

<p align="center"><img src="images/ballscene.png"></p>
<p align="center"><img src="images/contscene.png"/></p>
打开container场景,选择根节点:

<p align="center"><img src="images/controot.png"/></p>
之后,点击"+"按扭,这就是初始化按扭!

<p align="center"><img src="images/continst.png"/></p>
选择ball场景(ball.scn),球会出现在origin(0,0)位置,围绕场景中心移动ball,如下:

<p align="center"><img src="images/continstanced.png"/></p>

点击"Play"按扭,瞧!

<p align="center"><img src="images/playinst.png"/></p>

初始化的小球都落到底部的陷阱中

###多一些
场景中可以有任意多个初始化实例,试下创建更多的球,或者复制(ctrl-D或复制按扭):

<p align="center"><img src="images/instmany.png"/></p>

Then try running the scene again:

<p align="center"><img src="images/instmanyrun.png"/></p>

Cool, huh? This is how instancing works.

###Editing Instances

Select one of the many copies of the balls and go to the property editor. Let's make it bounce a lot more, so look for the bounce parameter and set it to 1.0:

<p align="center"><img src="images/instedit.png"/></p>

The next it will happen is that a green "revert" button appears. When this button is present, it means we modified a property from the instanced scene to override for a specific value in this instance. Even if that property is modified in the original scene, the custom value will always overwrite it. Pressing the revert button will restore the property to the original value that came from the scene.

###Conclusion

Instancing seems handy, but there is more to it than it meets the eye! The next part of the instancing tutorial should cover the rest..


