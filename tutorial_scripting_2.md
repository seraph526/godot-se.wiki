# 脚本 (继续)

### 处理
Godot中的一些行为是通过callbacks或虚函数触发的,所以不需要写一直监测运行的代码.另外,许多事情可以由动画师来完成.

但是,通常还是要在每一帧运行一个脚本的情况.有两种运行模式,空闲处理和固定处理.

空闲处理通过 [Node.set_process](class_node#set_process)() 函数激活.激活后, [Node.set_process](class_node#set_process)() 每帧都会执行.

```python

func _ready():
	set_process(true)

func _process(delta):
	[dosomething..]

```
delta参数描述从上次调用_process()到现在过去的时间(以秒为单位的浮点类型)
固定处理类似,唯一的要求是要和物理引擎同步.
简单的测试这点的方法是创建一个只有一个Lable节点的场景,代码如下:

```python 
extends Label

var accum=0

func _ready():
	set_process(true)

func _process(delta):
	accum+=delta
	set_text(str(accum))

```
这会显示一个按秒增加的计算器.

### 组
节点可以被添加到组中(每个节点下,你想要多少都可以).这对于管理大场景来说是简单而且有效的功能.有两种方法做这个,第一种方法是通过UI,从组按扭实现:

<p align="center"><img src="images/groups.png"></p>
第二种方法是通过代码.这是一个有用的例子,如,标记场景,谁是敌人. 

```python 

func _ready():
	add_to_group("enemies")

```
这种方式,如果玩家潜行到秘密基地,如果被发现,所有的组中的敌人都会被警报.
This way, if the player, sneaking into the secret base, is discovered, all enemies can be notified about the alarm sounding, by using [SceneMainLoop.call_group](class_scenemainloop#call_group)():

```python 

func _on_discovered():

	get_scene().call_group(0,"guards","player_was_discovered")

```

The above code calls the function "player_was_discovered" on every member of the group "guards".
Optionally, it is possible to get the full list of "guards" nodes by calling [SceneMainLoop.get_nodes_in_group](class_scenemainloop#get_nodes_in_group)():

```python

var guards = get_scene().get_nodes_in_group("guards")

```

More will be added about [SceneMainLoop](class_scenemainloop) later.


### Notifications

Godot has a system of notifications. This is usually not needed to be used from scripting, as it's too low level and virtual functions are provided for most of them. It's just good to know they exists. Simply add a [Object._notification](class_object#_notification)() function in your script:

```python

func _notification(what):
     if (what==NOTIFICATION_READY):
        print("This is the same as overriding _ready()...")
     elif (what==NOTIFICATION_PROCESS):     
        var delta = get_process_time()
        print("This is the same as overriding _process()...")
        
```

The documentation of each class in the [class list](class_class_list) shows the notifications it can receive. However, again, for most cases script provides simpler overrideable functions.

### Overrideable Functions

As mentioned before, it's better to use these functions. Nodes provide many useful overrideable functions, which are described as follows:

```python

func _enter_scene():
   pass # When the node enters the active scene, this function is called. Children nodes have not entered the active scene yet. In general, it's better to use _ready() for most cases.

func _ready():
   pass # This function is called after _enter_scene, but it ensures that all children nodes have also entered the active scene, and they are all functional.
   
func _exit_scene():
   pass # When the node exists the active scene, this function is called. Children nodes have all exited the active scene at this point.
   
func _process(delta):
   pass # When set_process() is enabled, this is called every frame

func _fixed_process(delta):
   pass # When set_fixed_process() is enabled, this is called every physics frame
   
func _paused():
   pass #Called when game is paused, after this call, the node will not receive any more process callbacks
   
func _unpaused():
   pass #Called when game is unpaused   
   
```

### Creating Nodes

To create a node from code, just call the .new() method, (like for any other class based datatype). Example:

```python
var s
func _ready():
   s = Sprite.new() # create a new sprite!
   add_child(s) #add it as a child of this node
```

To delete a node, be it inside or outside the scene, free() must be used:

```python
func _someaction():
   s.free() # immediately removes the node from the scene and frees it
```

When a node is freed, it also frees all it's children nodes. Because of this, manually deleting nodes is much simpler than it appears. Just free the base node and everything else in the sub-tree goes away with it.

However, it might happen very often that we might want to delete a node that is currently "blocked" this means, the node is emitting a signal or calling a function. This will result in crashing the game. Running Godot in the debugger often will catch this case and warn you about it.

The safest way to delete a node is by using [queue_free](class_node#queue_free)() instead. This erases the node during idle, safely.

```python
func _someaction():
   s.queue_free() # remove the node and delete it while nothing is happening
```

### Instancing Scenes

Instancing a scene from code is pretty easy and done in two steps. The first one is to load the scene from disk.

```python
var scene = load("res://myscene.scn") # will load when the script is instanced
```

Preloading it can be more convenient sometimes, as it happens at parse time.

```python
var scene = preload("res://myscene.scn") # will load when parsing the script
```

But 'scene' is still not a node containing subnodes. It's packed in a special resource called [PackedScene](class_packedscene). To create the actual node, the function [PackedScene.instance](class_packedscene#instance)() must be called. This will return the tree of nodes that can be added to the active scene:

```python
var node = scene.instance()
add_child(node)
```

The advantage of this two-step process is that a packed scene may be kept loaded and ready to use, so it can be used to create as many instances as desired. This is specially useful, for example, to instance several enemies, bullets, etc. quickly in the active scene.


    
