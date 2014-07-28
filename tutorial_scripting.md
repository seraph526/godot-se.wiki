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
Programmers generally take a few days to learn it, and within two weeks feel comfortable with it.

As with most dynamically typed languages though, the higher productivity (code is easier to learn, faster to write, no compilation, etc) is balanced with a performance penalty, but most critical code is written in C++ already in the engine (vector ops, physics, math, indexing, etc), making the resulting performance more than enough for most types of games.

In any case, if more performance is required, critical sections can be rewritten in C++ and exposed transparently to the script. This allows for replacing a GDScript class with a C++ class without altering the rest of the game.

### Scripting a Scene

Before continuing, please make sure to read the [GDScript](gdscript) reference. It's a simple language and the reference is short, should not take more than a few minutes to glance.

#### Scene Setup

This tutorial will begin by scripting a simple GUI scene. Use the add node dialog to create the following hierarchy, with the following nodes:

*  Panel
    * Label
    * Button

It should look like this in the scene tree:

<p align="center"><img src="images/scriptscene.png"></p>

And try to make it look like this in the 2D editor, so it makes sense:

<p align="center"><img src="images/scriptsceneimg.png"></p>

Finally, save the scene, a fitting name could be "sayhello.scn"

#### Adding a Script

Select the Panel node, then press the "Add Script" Icon as follows:

<p align="center"><img src="images/addscript.png"></p>

The script creation diallog will popup. This dialog allows to select the language, class name, etc. 
GDScript does not use class names in script files, so that field is not editable.
The script should inherit from "Panel" (as it is meant to extend the node, which is of Panel type, this is automatically filled anyway).
Select the filename for the script (if you saved the scene previously, one will be automatically generated as sayhello.gd) and push "Create":

<p align="center"><img src="images/scriptcreate.png"></p>

Once this is done, the script will be created and added to the node. You can see this both as an extra icon in the node, as well as in the script property:

<p align="center"><img src="images/scriptadded.png"></p>


To edit the script, pushing the icon above should do it (although, the UI will take you directly to the Script editor screen). So, here's the template script:

<p align="center"><img src="images/script_template.png"></p>

There is not much in there. The "_ready()" function is called when the node (and all it's children) entered the active scene. (Remember, It's not a constructor, the constructor is "_init()" ). 

#### Handling a Signal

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
