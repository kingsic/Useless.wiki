## UIView与CALayer的主要区别:<br>
1、UIView 是可以响应事件的，但是 CALayer 不能响应事件<br>
2、UIView 主要负责管理显示内容，而 CALayer 主要负责渲染和呈现。如果没有 CALayer，我们是看不到内容的<br>
3、CALayer 内部维护着三份 layer tree，分别是 present tree(动画树)，modeLayer tree(模型树)，render tree(渲染树)，在做iOS动画的时候，我们修改动画的属性，在动画的其实是 CALayer 的 present Layer 的属性值，而最终展示在界面上的其实是提供 UIView 的 modelLayer

### UIView动画与CALayer核心动画的区别:<br>
UIView 封装的动画执行完毕之后不会反弹，CALayer 核心动画则会；另外 UIView 的动画期间可以处理用户事件，CALayer 核心动画则不能。例如：如果是通过 CALayer 核心动画改变 layer 的位置状态，表面上看虽然已经改变了，但是实际上它的位置是没有改变的

CALayer和UIView类似都拥有自己的树形结构，UIView包含很多subView，而CALayer是可以包含subLayer的，因此形成了图层树，CALayer层是可以嵌套的，可以向它的layer上添加subLayer，来完成某些特殊内容的显示

## 关联引申：
CALayer 是属于 Core Animation 部分的内容，包含在 QuartzCore 框架中，这是一个跨平台的框架，既可以用在iOS中又可以用在 Mac OS X 中；实际上 CALayer 只是捕获App所提供的内容，并缓存成bitmap（位图），当任何与 CALayer 关联的属性值发生变化时，Core Animation 就会将新的bitmap（位图）传给绘图硬件，并根据新的bitmap（位图）更新显示<br>
UIView 是iOS系统中界面元素的基础，所有的界面元素都是继承自 UIView 类，它真正的绘图部分，是由一个 CALayer 类来管理。每个 UIView 默认就包含一个 CALayer 属性，UIView 就像是一个 CALayer 的管理器，在 View 显示的时候，UIView 做为 CALayer 的 CALayerDelegate，UIView 的显示内容由内部的 CALayer 来显示。访问UIView的与绘图和跟坐标有关的属性，例如：frame、bounds 等，实际上内部都是在访问它所包含的 CALayer 的相关属性。有人说 UIView 就像一个画板，而 layer 就像画布，一个画板上可以有很多块画布，但是画布不能有画板
