# 实例化 (继续)

###概括
实例化有很多方便的用法.一目了然,使用实例,你可以:
*细分场景,使之易于管理.
*更加灵活的方法替代prefabs(可以工作在更多层级的功能更加强大的实例化).
*设计更加复杂的游戏流程甚至是UIs的方法(UI元素在Godot中也是节点).

###设计语言
但是,实例化场景真正强大的点在于它像一门优秀的设计语言一样工作.这使得Godot完全不同于其他的游戏引擎.整个引擎从底层都是围绕这一概念设计的.
用Godot制作游戏时,建议的方式是将其他的设计模式如MVC或Entity-Relationship diagrams放到一边.以更加自然的方式开始制作游戏.开始设想游戏中的可视化元素,那些不光可以被程序员命名,也可以被任何人命名的游戏元素.

如,这里是一个简单的射击类游戏的创意思路:

<p align="center"><img src="images/shooter_instancing.png"/></p>
任何类型的游戏都可以十分简单的想像出这样的图表.只要写下想法中的元素,然后用箭头标注所有权关系.
这个图表存在后,制作游戏基本就成了为这些节点创建场景,使用实例化(通过代码,之后会介绍,或者通过编辑器)表示所有权关系

编写游戏的大

Most of the time programming games (or software in general) is spent designing an architecture and fitting game components to that architecture. Designing based on scenes replaces that and makes development much faster and more straightforward, allowing to concentrate on the game itself. Scene/Instancing based design is extremely efficient at saving a large part of that work, since most of the components designed map directly to a scene. This way, none or little architectural code is needed.

The following is a more complex example, an open-world type of game with lots of assets and parts that interact: 

<p align="center"><img src="images/openworld_instancing.png"/></p>

Make some rooms with furniture, then connect them. Make a house later, and use those rooms are the interior.
The house can be part of a citadel, which has many houses. Finally the citadel can be put on the world map terrain. Add also guards and other NPCs to the citadel by previously creating their scenes. 

With Godot, games can grow as quickly as desired, as only more scenes have to be made and instanced. The editor UI is also designed to be operated by non programmers too, so an usual team development process involves 3D or 2D artists, level designers, game designers, animators, etc all working with the editor interface.

###Information Overload!

Do not worry to much, the important part of this tutorial is to create awareness on how scenes and instancing are used in real life. The best way to understand all this is to make some games. 

Everything will become very obvious when put to practice, so, please do not scratch your head and go on to the next tutorial!

