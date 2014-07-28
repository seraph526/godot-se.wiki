# 脚本

### 介绍

讲了许多关于不编辑就可以让用户制作游戏的工具.这是许多独立开发者的梦想,不学编程就可以制作游戏.这一需求已经存在了很长时间了,甚至是在公司内部,游戏设计者也希望更多的控制游戏的流程.

许多产品被制作出来承诺无编辑环境,但是往往结果都是不完美的,太复杂或跟传统的代码比没有效率.结果,编辑在这里停滞了很长一段时间.事实上,游戏引擎中通常的做法是增加一些工具以减少为特殊任务重新编码的数量,加快开发的速度.

在这个意义下,Godot为了这个目标做了一些有用的决定策略.首先也是最重要的场景系统.开始,它的目的还不是很明确,但是后来工作的很好.那就是让程序员从架构设计的代码中解放出来.

当使用场景系统设计游戏时,整个项目是碎片化的*补充*场景(不是各自独立的).各场景间相互补充,而不是各自独立.之后将会有大量的例子,但是要记住这非常重要.

为此有大量的专业编辑知识,这意味着一个不同于MVC的设计模式.Gosot允许放弃MVC模式的一些效率损失,取而代之的是*场景填充(scenes as a complement)*设计模式

Godot脚本也使用[extend](http://c2.com/cgi/wiki?EmbedVsExtend)模式,也就是说脚本可以继承自有可能的引擎类.

### GDScript
[GDScript](gdscript) (click link for reference)是动态类型脚本语言,以适应Godot引擎,设计它主要有以下几个目标:
*第一个,也是最重要的,让它变得简单,熟悉,尽可能的易学.
*使代码易读,让错误更安全.语法大部分是借鉴Python.

程序员通常要花几天去学习它,不超过两周就会适应它.
像其他动态类型语言一样,高产出(代码易学,可快速编写,没有编译等等)是以平衡效率为代价的,但是引擎中大部分核心代码是用C++编写的(Vector ops,phsics,math,indexing等等),对大部分类型的游戏来说保证足够的效率.

任何情况下,如果要求更高的运行效率,重要部分的代码可以用C++重写并且暴露给脚本.允许用C++的类替换GDScript类,而不用改变游戏的其他部分.


### 脚本化场景

在继续之前,确保已经阅读了[GDScript](gdscript)相关说明.它是一个简单的语言,说明非常短,看一下不用花太长时间.

#### 场景设置

教程以脚本化一个简单的GUI场景开始.使用增加节点对话框用下面提到的节点创建下面的结构:

*  Panel
    * Label
    * Button
它在场景树中的样子如图所示:

<p align="center"><img src="images/scriptscene.png"></p>
同时确保它看起来像是在2D编辑器中,所以它是有意义的:

<p align="center"><img src="images/scriptsceneimg.png"></p>
最后,保存场景,一个合适的名字可以是"sayhello.scn"

#### 填加脚本
选择Panel节点,然后点击"Add Script"图标:

<p align="center"><img src="images/addscript.png"></p>
会弹出脚本创建对话.这个对话框允许选择语言,类名等等.
GDScript在脚本文件中不使用类名.所以该区域不可编辑.
脚本要继承自"Panel"(因为这意味着继承的节点类型为Pannel,这里是自动由编辑器填充的).
选择脚本名称(如果你之前保存过场景,那么脚本会被自动命名为sayhello.gd),之后点击"Create"按扭.

<p align="center"><img src="images/scriptcreate.png"></p>
这些完成后,脚本就创建了,并且被填加到节点上.你可以在extra图标看到它,也可以在脚本属性找到:

<p align="center"><img src="images/scriptadded.png"></p>

要编辑脚本,点击上面的按扭(虽然,UI可以让你直接到脚本编辑器界面),以下是script的模板:

<p align="center"><img src="images/script_template.png"></p>
它里面没有很多东西.当节点(和它的子节点)进入激活的场景时会调用"_ready()"函数.(记住,这不是构造函数,构造函数是"_init()")

#### 信号处理

Signals are used mostly in GUI nodes, (although other nodes have them too). Signals are "emitted" when some specific kind of action happens, and can be connected to any function of any script instance. In this step, the "pressed" signal from the button will be connected to a custom function.

There is a GUI for connecting signals, just select the node and press the "Signals" button:

<p align="center"><img src="images/signals.png"></p>

Which will show the list of signals a Button can emit.

<p align="center"><img src="images/button_connections.png"></p>

But this example will not use it. We don't want to make things *too* easy. So please close that screen!
In any case, at this point it is clear that that we are interested in the "pressed" signal, so instead of doing it with the visual interface, the connection will be done using code. 

For this, there is a function that is probably the one that Godot programmers will use the most, this is [get_node](class_node#get_node)(). This function uses paths to fetch nodes in the current tree or anywhere in the scene, relative to the node holding the script.

To fetch the button, the following must be used:

```python

get_node("Button")

```

So, next, a callback will be added for when a button is pressed, that will change the label's text:

```python

func _on_button_pressed():	
	get_node("Label").set_text("HELLO!")

```

Finally, the button "pressed" signal will be connected to that callback in _ready(), by using [connect](class_object#connect)().

```python

func _ready():
	get_node("Button").connect("pressed",self,"_on_button_pressed")
```

The final script should look like this:

```python


extends Panel

# member variables here, example:

# var a=2
# var b="textvar"

func _on_button_pressed():
	get_node("Label").set_text("HELLO!")

func _ready():
	get_node("Button").connect("pressed",self,"_on_button_pressed")


```

Running the scene should have the expected result when pressing the button:

<p align="center"><img src="images/scripthello.png"></p>








 --- //[Juan Linietsky](reduzio@gmail.com) 2013/12/08 07:54//