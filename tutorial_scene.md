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

Theory is boring, so let's change subject and go practical. Following a long tradition in tutorials, the first project will be a hello world. For this, the editor will be used.

When godot executable is run outside a project, the Project Manager appears. This helps developers manage their projects.

<p align="center"><img src="images/newproject.png"></p>

To create a new project, the "New Project" option must be used. Choose and create a path for the project and specify the project name:

<p align="center"><img src="images/newproj.png"></p>

### Editor

Once the "New Project" is created, the next step is opening it. This will open the Godot editor. Here is how the editor looks when freshly opened:

<p align="center"><img src="images/editor.png"></p>


As mentioned before, making games in Godot feels like being in a kitchen, so let's open the refrigerator and add some fresh nodes to the project. We'll begin with a Hello World! To do this, the "New Node" button must be pressed:

<p align="center"><img src="images/newnode.png"></p>


This will open the Create Node dialog, showing the long list of nodes that can be created:

<p align="center"><img src="images/createnode.png"></p>

From there, select the "Label" node first. Searching for it is probably the quickest way:

<p align="center"><img src="images/nodesearch.png"></p>
 
And finally, create the Label! A lot happens when Create is pressed:

<p align="center"><img src="images/addedlabel.png"></p>

First of all, the scene is changed to the 2D editor (because Label is a 2D Node type), and the Label appears, selected, at the top left corner of the viewport.
The node appears in the scene tree editor (box in the top right corner), and the label properties apear in the Inspector (box in the bottom right corner).

The next step, will be to change the "Text" Property of the label, let change it to "Hello, World!":

<p align="center"><img src="images/hw.png"></p>

Ok, everything's ready to run the scene! Press the PLAY SCENE Button on the top bar (or hit F6):

<p align="center"><img src="images/playscene.png"></p>

Aaaand.. Oops.

<p align="center"><img src="images/neversaved.png"></p>

Scenes need to be saved to be run, so save the scene to something like hello.scn in Scene -> Save:

<p align="center"><img src="images/savescene.png"></p>
 
And here's when something funny happens. The file dialog is a special file dialog, and only allows to save inside the project. `The project root is "res://" which means "resource path. This means that files can only be saved inside the project. For the future, when doing file operations in Godot, remember that "res://" is the resource path, and no matter the platform or install location, it is the way to locate where resource files are from inside the game.`

After saving the scene and pressing run scene again, the "Hello, World!" demo should finally execute:

<p align="center"><img src="images/helloworld.png"></p>

Success!!

### Configuring the Project

Ok, It's time to do some configuration to the project. Right now, the only way to run something is to execute the current scene. Projects, however, have several scenes so one of them must be set as the main scene. This scene is the one that will be loaded at the time the project is run. 

These settings are all stored in the engine.cfg file, which is a plaintext file in win.ini format, for easy editing. There are dozens of settings that can be set in that file to alter how a project executes, so to make matters simpler, a project setting dialog exists, which is sort of a frontend to editing engine.cfg

To access that dialog, simply go to Scene -> Project Settings.

Once the window opens, the task will be to select a main scene. This can be done easily by changing the application/main_scene property and selecting 'hello.scn'.

<p align="center"><img src="images/main_scene.png"></p>

With this change, pressing the regular Play button (or F5) will run the project, no matter which scene is being edited.

Going back to the project settings dialog. This dialog provides a lot of options that can be added to engine.cfg and show their default values. If the default value is ok, then there isn't any need to change it.
When a value is changed, a tick is marked to the left of the name. This means that the property will be saved to the engine.cfg file and remembered. 

As a side note, for future reference and a little out of context (this is the first tutorial after all!), it is also possible to add custom configuration options and read them in run-time using the [Globals](class_globals) singleton. 

### To Be Continued...

This tutorial talks about "Scene**s** and Node**s**", but so far there has been only **one** scene and **one** node! Don't worry, the next tutorial will deal with that...

