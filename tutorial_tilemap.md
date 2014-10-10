# 创建瓦片地图 (Creating a Tilemap)

### 介绍
瓦片地图是一种方便快捷的制作2D游戏关卡的方法，一开始，从一堆有相关性的瓦片开始，把它们放到一个的网格下，每个瓦片根据需要使用:

<p align="center"><img src="images/tilemap.png"></p>
这些瓦片也可以填加碰撞，可以用在2D横屏游戏或竖屏游戏上。

### 制作瓦片集合 (Making a Tileset)
首先，我们要制作瓦片集合。这里有一些瓦片图。设计师通常喜欢将它们放到同一张图上。如果瓦片是各自独立的，也没有问题。

<p align="center"><img src="images/tileset.png"></p>
创建一个新的工程，将上面的图放到项目中。

### 创建瓦片集场景 (Create the TileSet Scene)
我们创建一个[TileSet](class_tileset)资源。当此资源导出时，要得到复杂的数据并存储它非常困难。

<p align="center"><img src="images/tileset_edit_resource.png"></p>
如果有足够的属性可以获取，经过努力的话，这种方式也可以工作，便是最简单的编辑和存瓦片集合的方法是使用导出工具。

### 瓦片集合场景 (TileSet Scene)
使用一个普通的节点或使用node2s创建一个场景。两种方法都会添加一个精灵到场景中。因为我们使用的瓦片的大小是50×50,激活捕捉选项是个不错的主意。

哪果资源图片中有不只一张瓦片，要使用精灵的region属性来调整要编辑哪个部分的瓦片被编辑。

最后，要确保精灵节点名字的正确性，在后续的瓦片集合的编辑中（如，添加碰撞，改变瓦片图区域等），要一直保证瓦片名字的正确和并注意更新。**这个名字是唯一的。**

听起来有很多的要求，这里是张所有这些相关东西的截图:

<p align="center"><img src="images/tile_example.png"></p>
继续添加瓦片，如果需要请调整偏移(如果你在一张图中使用多个瓦片的话)，除非你使用的每个瓦片都是一张图。再强调一次，通常名字是唯一的。

<p align="center"><img src="images/tile_example2.png"></p> 

### 碰撞 (Collision)
给瓦片添加碰撞，为每个精灵创建一个StaticBody2D的子节点。这是静态碰撞节点。然后，创建一个CollisionShape2D或CollisionPolygon作为StaticBody2D的子节点。之后是推荐的很容易的编辑方式：

<p align="center"><img src="images/tile_example3.png"></p> 
最后，编辑polygon,这使得瓦片具有碰撞特性。**记住使用捕捉!**.使用捕捉会确保碰撞网格被正确放置，使角色可以无缝的从一个瓦片走到另一个瓦片。同样**不要旋转或移动**碰撞或碰撞网格节点。保证它们相对于基父节点的偏移量(offset)是0,0,缩放(scale)是1,1,旋转(rotation)是０。

<p align="center"><img src="images/tile_example4.png"></p> 
直到我们添加完所有的碰撞。注意BG只是背景而已，所以不用理会。

<p align="center"><img src="images/tile_example5.png"></p> 
好了！至此，都做完了！为了接下来的工作保存你的场景，命名为"tileset_edit.scn"或其他类似的名字。

### 导出瓦片集 (Exporting a TileSet)
在编辑器中打开之前创建的场景，接下来就要创建瓦片集了。在场景菜单中选择Scene > Convert To > Tile Set:

<p align="center"><img src="images/tileset_export.png"></p> 
选择一个文件名，如"mytiles.res".确保勾选"Merge With Existing"选项。这样，每次瓦片集资源会被覆盖，已经存在的文件会被合并并更新(和唯一命名有关，所以，再强调一下，**命名瓦片属性***).

<p align="center"><img src="images/tileset_merge.png"></p> 

### 在瓦片地图中使用瓦片集合  (Using the TileSet in a TileMap)
创建一个场景，可以使用任意的节点或nod2d作为根节点，然后创建一个[TileMap](class_tilemap)作为子节点。

<p align="center"><img src="images/tilemap_scene.png"></p> 
找到此节点的tileset属性，设置为之前创建的瓦片集：

<p align="center"><img src="images/tileset_property.png"></p> 
同样，cell大小为"50",因为这个尺寸是瓦片的大小。Quadrant尺寸是一个调节值，它将使用16×16的瓦片绘制并切分瓦片地图。默认值通常是可以的，不需要更改，但在特殊的情况下可以用来调节性能(如果你知道要怎么做)。

### 编制世界地图 (Painting Your World)
要使用节点集，确保瓦片地图节点处于选中状态。一个红色的栅格会出现在屏幕上，允许在左侧选择瓦片并绘制场景。

<p align="center"><img src="images/tile_example6.png"></p> 
要避免误移动和选择节点（通常此类型的节点都比较大），建议使用锁定按钮锁定它:

<p align="center"><img src="images/tile_lock.png"></p> 

### 人工偏移和缩放 (Offset and Scaling Artifacts)
当为瓦片使用单一贴图时，缩放瓦片集(或者移动到没有像素)，都会导致如下问题（ filtering artifacts）：

<p align="center"><img src="images/tileset_filter.png"></p>
这个问题无法避免，因为这是硬件线性过滤的原因。所以，要避免这种情况出现，有一些工作要做，试试你觉着看起来不错的方法：
* 每张图片都是一个独立的文件，这会去掉所有的问题，但是这个方法工作量比较大，难于实现，所以首先考虑下述的方法。
* 取消tileset纹理或整个图片加载器的过滤(查看[Image Files](image_files) 资产管线教程)
* 开启像素捕捉（设置΅Scene -> Project Settings -> rasterizer/uxe_pixel_snap"为true)
* Viewport缩放通常可以帮助收缩地图(查看[Viewports](tutorial_viewports)教程)