# 3D 场景导入

## 简介

大多游戏引擎只能导入3D物体,其中可能包括骨架或动画,之后的一些工作都是在引擎里完成的,如物体的放置,整个场景的动画等等.在Godot中,现有的节点系统和3D DCC软件很像(如Maya,3DS Max 或Blender),整个3D场景可以被完整的导入.此外,使用简单的标记系统,可以定义导入的物体为几个不同的部分,如碰撞,房间,车辆,车轮,LOD距离,广告牌等.

这使它具有一些有趣的功能:

* 导入简单的场景,操控的物体,动画等.
* 导入完整的场景.全部的场景可以在3D DCC软件中创建和更新,每次修改完毕后导入到Godot中,在引擎端只有很少的编辑工作要做.
* 全过场动画导入,包括多角色动画,灯光,摄相机运动等.
* 场景可以在引擎中进一步编辑和脚本化,可以加入渲染和环境效果,敌人的初始化等等.当源场景改变时,导入器会更新几何形状的变化,同时保持本地的变化(Godot编辑器是实时的)
* 当源场景改变时,纹理可以批量导入和更新.

这些可以通过简单的语言标记实现,稍后我们会详细介绍.

## 导入过程

导入从3D场景导入菜单开始:

<p align="center"><img src="images/3dimp_menu.png"></p>

这会打开可有能是所有导入对话框中最大的一个:

<p align="center"><img src="images/3dimp_dialog.png"></p>

它有很多选项,下面每个部分都会一一讲解到:

## 源&目标路径(Source & Target Paths)

要导入,需要两个选项.第一个是源.dae文件(Collada标准的.dae文件.更多的格式会被填加,但Collada是写此文章时最完善的开源格式).需要提供一个目标文件夹,以便可以导入场景.导入的场景会和源文件有同样的文件名,但后缀会是.scn,所以确保导出时你有好的命名.

材质将被拷贝和转换.在3D程序中材质通常是PNG或JPG文件.Godot将默认转换材质为视频内存压缩格式(s3tc,pvrtc,ericsson等等)以便提高效率和保存资源.

因为原始的材质,3D文件和材质通常不是必须的,建议将他们保存在项目文件夹之外.这里有一些如何更好的实现这些的建议,可以查看[版本控制&项目管理](tutorial_vercontrol)教程
这里提供了两种保存材质的选择.他们可以拷贝到和场景相同的目录,或者拷贝到普通的目录下(在项目设置中设置).如果你选择这项,请确保没有两张贴图使用一样的名字.

## 3D导入选项
这部分包含很多选项改变导入流程的工作方式.这些(如HDR)会在其他部分做详细说明,通常图案可以在以"-somthing"结尾的选项中可见,如:

*移除节点(-noimp)
*设置材质Alpha(-alpha)
*创建碰撞(-col)

这意味着物体在3D DCC软件中的名字需要在末尾追加这些选项,以便告诉导入器导入的是什么.导入时,Godot将把按着设置转换他们.

这里是场景在3D dcc中样子(使用blender),并且如何导入到Godot中的示例:

<p align="center"><img src="images/3dimp_blender.png"></p>

注意:
*摄相机正常导入
*创建一间屋子(-room)
*创建一个门户(-portal)
*面片填加静态碰撞(-col)
*灯光不被导入(-noimp)

##选项细节

接下来是大多数选项的列表和它们功能的细节.

#### 移除节点 (-noimp)
节点名字的末尾这个标记的,在导入时会被移除,不客它们是什么类型.事后删除他们是无意义的,因为如果源场景发生变化,它将被存储.
Node names that have this at the end will be removed at import time, mo matter their type. Erasing them afterwards is most of the times pointless because the will be restored if the source scene changes.

#### 导入动画

一些场景格式(.dae)支持一个或多个动画.如果这个选项被选中,一个[动画播放器](class_animationplayer)会被创建,而且其中包含动画
Some scene formats (.dae) support one or more animations. If this is checked, an [AnimationPlayer](class_animationplayer) node will be created, containing the animations.

#### Compress Geometry

This option (disabled -or more like, always enabled- at the moment at the time of writing this) will compress geometry so it takes less space and renders faster (at the cost of less precision). 

#### Force Generation of Tanget Arrays

The importer detects when you have used a normalmap texture, or when the source file contains tangent/binormal information. These arrays are needed for normalmapping to work, and most exporters know what they do when they export this. However, it might be possible to run into source scenes that do not have this information which, as a result, make normal-mapping not work. If you notice that normal-maps do not work when importing the scene, turn this on!

#### SRGB -> Linear of Diffuse Textures

When rendering using HDR (High Dynamic Range) it might be desirable to use linear-space textures to achieve a more real-life lighting. Otherwise, colors may saturate and contrast too much when exposure changes. This option must be used together with the SRGB option in [WorldEnvironment](class_worldenvironment). The texture import options also have the option to do this conversion, but if this one is turned on, conversion will always be done to diffuse textures (usually what is desired). For more information, read the [HDR Tutorial](tutorial_hdr).

#### Set alpha in materials (-alpha)

When working with most 3D dccs, its pretty obvious when a texture is transparent and has opacity and this rarely affects the workflow or final rendering. However, when dealing with real-time rendering, materials with alpha blending are usually less optimal to draw, so they must be explicitly marked as such. 

Originally Godot detected this based on whether if the source texture had an alpha channel, but most image manipulation apps like Photoshop or Gimp will export this channel anyway even if not used. Code was added later to check manually if there really was any transparency in the texture, but artists will anyway and very often lay uvmaps into opaque parts of a texture and leave unused areas (where no UV exists) transparent, making this detection worthless. 

Finally, it was decided that it's best to import everything as opaque and leave artists to fix materials that need transparency when it's obvious that they are not looking right (see the [Fixed Materials](tutorial_fixed_materials) tutorial). 

As a helper, since every 3D dcc allows naming the materials and keeping their name upon export, the (-alpha) modifier in their name will hint the 3D scene importer in Godot that this material will use the alpha channel for transparency.

#### Set Vert. Color in Materials (-vcol)

Most 3D DCCs support vertex color painting. This is generally applied as multiplication or screen blending. However, it is also often the case that your exporter will export this information as all 1s, or export it as something else and you will not realize it. Since most of the cases this option is not desired, just add this to any material to confirm that vertex colors are desired.

#### Create Collisions (-col, -colonly)

These will only work for Mesh nodes, If the "-col" option is detected, a child static collision node will be added, using the same geometry as the mesh.

However, it is often the case that the visual geometry is too complex or too un-smooth for collisions, which end up not working well. To solve this, the "-colonly" modifier exists, which will remove the mesh upon import and create a [StaticBody](class_staticbody) collision instead. This helps the visual mesh and actual collision to be separated.

#### Create Rooms (-room)

This is used to create a room. As a general rule, any node that is a child of this node will be considered inside the room (including portals). For more information about rooms/portals, look at the [Portals & Rooms](tutorial_portals_rooms) tutorial.

There are two ways in which this modifier can be used. The first is using a Dummy/Empty node in the 3D app with the "-room" tag. For this to work, the "interior" of the room must be closed (geometry of the childrens should contain walls, roof, floor, etc and the only holes to the outside should be covered with portals). The importer will then create a simplified version of the geometry for the room. 

The second way is to use the "-room" modifier on a mesh node. This will use the mesh as the base for the BSP tree that contains the room bounds. Make sure that the mesh shape is **closed**, all normals **point outside** and that the geometry is **not self-intersecting**, otherwise the bounds may be computed wrong (BSP Trees are too picky and difficult to work with, which is why they are barely used anymore..).

Anyway, the room will need portals, which are described next.

#### Create Portals (-portal)

Portals are the view to look outside a room. They are always some flat shape on the surface of a room. If the portal is left alone, it is used to activate occlusion when looking inside<->outside the room. Again, more information on the [Portals & Rooms](tutorial_portals_rooms) tutorial.

Basically, the conditions to make and import a portal from the 3D DCC are:

* It should be a child of a room.
* It should lay on the surface of the room (this doesn't need to be super exact, just make it as close as you can by eye and Godot will adjust it)
* It must be a flat, convex shape, any flat and convex shape is ok, no matter the axis or size.
* Normals for the flat shape faces must **all point towards the OUTSIDE** of the room.

Here is how it usually looks:

<p align="center"><img src="images/3dimp_portal.png"></p>

To connect to rooms, simply make two identical portals for both rooms and place them overlapped. This does not need to be perfectly exact, again, as Godot will fix it.

#### [..]

The rest of the tags in this section should be rather obvious, or will be documented/changed in the future.

## Animation Options

Some things to keep in mind when importing animations. 3D DCCs allow animating with curves for every x,y,z component, doing IK constraints and other stuff. When imported for real-time, animations are sampled (at small intervals) so all this information is lost. Sampled animations are fast to process, but can use considerable amounts of memory. 
Because of this, the "Optimize" option exists but, in some cases, this option might get to break an animation, so make it sure to disable if you see this.

Some animations are meant to be cycled (like walk animations) if this is the case, animation names that end in "-cycle" or "-loop" are automatically set to loop.

## Import Script

Creating a script to parse the imported scene is actually really simple. This is great for post processing, changing materials, doing funny stuff with the geometry, etc.

Create a script that basically looks like this:

```python

tool #needed so it runs in editor
extends EditorScenePostImport

func post_import(scene):
  #do your stuff here
  pass # scene contains the imported scene starting from the root node

```

The post_import function takes the imported scene as parameter (the paramenter is actually the root node of the scene).

## Update Logic

Other types of resources (like samples, meshes, fonts, images, etc) are re-imported entirely when changed and user changes are not kept.

Because of 3D Scenes can be really complex, they use a different update strategy. The user might have done local changes to take advantage of the engine features and it would be really frustrating if everything is lost on re-import because the source asset changed.

This led to the implementation of a special update strategy. The idea behind is that the user will not lose anything he or she did, and only added data or data that can't be edited inside Godot will be updated. 

It works like this:

#### Strategy

Upon changes on the source asset (ie: .dae), and on re-import, the editor will remember the way the scene originally was, and will track your local changes like renaming nodes, moving them or reparenting them. Finally, the following will be updated:

* Mesh Data will be replaced by the data from the updated scene.
* Materials will be kept if they were not modified by the user.
* Portal and Room shapes will be replaced by the ones from the updated scene.
* If the user moved a node inside Godot, the transform will be kept. If the user moved a node in the source asset, the transform will be replaced. Finally, if the node was moved in both places, the transform will be combined.

In general, if the user deletes anything from the imported scene (node, mesh, material, etc), updating the source asset will restore what was deleted. This is a good way to revert local changes to anything. If you really don't want a node anymore in the scene, either delete it from both places or add the "-noimp" tag to it in the source asset.

#### Fresh Re-Import

It can also happen that the source asset changed beyond recognition and a full fresh re-import is desired. If so, simply re-open the 3d scene import dialog from the Import -> Re-Import menu and perform re-import.