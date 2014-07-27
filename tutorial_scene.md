#场景和节点

### 介绍

<p align="center"><img src="images/chef.png"></p>
想像一个,你不再是一个游戏开发者,而是一名大厨!将时髦的衣服换成绒边帽和双排扣夹克.现在,你不做游戏,而是为你的客人烹饪新鲜美味的食物.
现在,一位大厨如何烹饪食物?分为两道工序,首先是材料,其次是准备工序的介绍.这样,每个人都可以按照食谱制作,并品尝你伟大的料理.

用Godot做游戏和做菜的感觉非常像.使用引擎就像置身于厨房中.在这间厨房里,"节点"就像是装满了要烹饪的原材料的冰箱.

有许多类型的节点,一些显示图片,另外一些播放声音,还有一些显示3D模型等等.有许多这样的节点

### 节点
让我们开始学习基础知识.节点是创建游戏的基本元素,它有以下几个特点:
*要定义一个名字
*有可编辑的属性
*逐帧运行以接收callback调用
*可以被继承(拥有更多的函数)
*可以作为其他节点的子节点

<p align="center"><img src="images/tree.png"></p>
最后一点很重要.节点可以拥有其他节点作为子节点.当我们按这种方式组织节点,节点便成了"tree".

在Godot中,按这种方式管理节点的方式成就了一个伟大的管理项目的工具.因为不同的节点有不同的函数,组合他们会创建更复杂的节函数.
这些可能你还不太清楚,没什么太深的理解.但是所有这些将来都会有所说明.现在最重要的是要记住 ,节点的存在,而且可以按上述的方式组织节点.
### 场景

<p align="center"><img src="images/scene.png"></p>
既然已经定义了节点的存在,下一步便是说明什么是场景.场景由一组节点构成,这些节点被分级管理(以树的形式).它有以下的特征:
*一个场景通常只有一个root节点
*场景可以被保存到磁盘并加载加来
*场景可以被*instanced*(后面会详细说明)
*运行一个游戏也就是运行了一个场景
*一个项目中可以有几个场景,但是要开始游戏,一定要先加载其中一个.
基本上,Godot编辑器就是一个"场景编辑器".它有许多工具用来编辑2D和3D场景以及用户界面,但所有的编辑器都是都是围绕编辑场景和节点展开的.
### 创建新项目
理论是枯燥的.让我们改变主题,实践一下.跟随一个传统的教程,第一个工程将是"helloworld".为此,将使用编辑器.
当Godot在项目外运行时,工程管理器将会出现.它帮助开发者管理他们的项目.

<p align="center"><img src="images/newproject.png"></p>
要创建一个新项目.要使用"new Project"选项.选择并创建项目路径和定义项目名称.

<p align="center"><img src="images/newproj.png"></p>

### 编辑器
新项目创建后,下一步就是打开它.这将打开Godot编辑器.下图是我们新打开时编辑器的样子.

<p align="center"><img src="images/editor.png"></p>
如前文所述,在Godot中制作游戏,就像置身于厨房.所以,让我们打开冰箱并填加一些新节点到场景中去.我们将以"HelloWorld"项目开始.按下"新节点"按扭:

<p align="center"><img src="images/newnode.png"></p>

这将打开节点创建对话框,它显示了所能创建的节点的长度列表:

<p align="center"><img src="images/createnode.png"></p>
这里,我们选择"Label",搜索节点通常更快捷一些.

<p align="center"><img src="images/nodesearch.png"></p>
 最后,创建Label!.当创建按扭被按下时,发生了很多事:

<p align="center"><img src="images/addedlabel.png"></p>

首先,场景变为2D编辑器(因为Label是2D节点类型),Label显示,被选中,在viewport的左上角.
节点出现在场景树编辑器中(在右上角),label属性出现在Inspector面板中(在右下角).
下一步,我们将改变label的"Text"属性,将其值改为"Hello World":

<p align="center"><img src="images/hw.png"></p>
OK,所有的事都准备好了,可以运行场景了!点击顶部的"PLAY SCENE"按扭(或者按F6):

<p align="center"><img src="images/playscene.png"></p>

哎呀

<p align="center"><img src="images/neversaved.png"></p>

运行前场景要先保存,选择Scene->Save,保存场景为"helllo.scn"一类的名字

<p align="center"><img src="images/savescene.png"></p>
这里有一些有趣的事情.文件对话框比较特别,它允许保存场景到工程内部.工程的根目录是"res://",它就是资源路径.也就是说,文件只能保存到项目内部.将来,当在Godot中做文件操作时,记住"res://"是资源路径,不管是什么平台或安装路径,这是从游戏内部定位资源的方法.
在保存了场景并按下run之后,"Hello World!"最终正常运行了:

<p align="center"><img src="images/helloworld.png"></p>
成功了!!

### 配置项目
好了,是时候对项目做一些配置了.现在,运行场景是唯一执行程序的方法.项目通常都有向个场景,所以要将它们中的一个设置为主场景.主场景将在项目运行时被第一个加载.
这些设置都被存储在engine.cfg文件中,这是一个纯文本的win.ini格式的文件,以便可以方便的编辑.还有很多选项可以设置以声明项目如何运行,为了让设置变得简单,可以通过项目设置对话框设置engine.cfg.

要访问此对话框,可通过Scene->Project Settings打开.
窗口打开后,任务是设置一个主场景.我们可以很容易的改变application/main_scene的属性,选择"hello.scn"为主场景

<p align="center"><img src="images/main_scene.png"></p>

修改后,点击"regular Play"按扭(或F5)会运行项目,无论当前是哪个场景被编辑.

Going back to the project settings dialog. This dialog provides a lot of options that can be added to engine.cfg and show their default values. If the default value is ok, then there isn't any need to change it.
When a value is changed, a tick is marked to the left of the name. This means that the property will be saved to the engine.cfg file and remembered. 

As a side note, for future reference and a little out of context (this is the first tutorial after all!), it is also possible to add custom configuration options and read them in run-time using the [Globals](class_globals) singleton. 

### To Be Continued...

This tutorial talks about "Scene**s** and Node**s**", but so far there has been only **one** scene and **one** node! Don't worry, the next tutorial will deal with that...

