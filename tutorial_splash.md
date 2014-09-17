# 启动画面（Splash Screen）

### 教程
这是一篇用于巩固GUI子系统如何工作知识点的教程。目标是创建一个简单的，静态的，启动画面。
下面是要用到的文件：

<p align="center"><img src="robisplash_assets.zip|}}


### 设置
创建一个场景，分辨率为800×450,设置如下：

<p align="center"><img src="images/robisplashscene.png"></p>
<p align="center"><img src="images/robisplashpreview.png"></p>
节点"background"和"logo"是 [TextureFrame](class_textureframe)类型。它有一个特别的属性用于设置纹理显示，只要加载相应的文件即可。

<p align="center"><img src="images/texframe.png"></p>
节点"start"是 [TextureButton](class_texturebutton)类型，它需要几张不同状态的图片，但在这个示例中，只设置normal和pressed状态：

<p align="center"><img src="images/texbutton.png"></p>
最后，节点"copyright"是[Label](class_label)节点。Labels可以通过下述方式设置自定义字体：

<p align="center"><img src="images/label.png"></p>
说明一下，字体是从TTF格式导入来的.有一篇特别的字体导入教程 [specific tutorial](import_fonts)

