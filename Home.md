# [GrapesJS Home](https://github.com/artf/grapesjs/wiki)

## 入门

本页将介绍 GrapesJS 的一些主要选项以及它是如何工作的,能够帮助你创建自己的自定义编辑器。

一个简单的 GrapesJS 示例可能是这样的：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>GrapesJS</title>
  <link rel="stylesheet" href="css/grapes.min.css" />
  <script src="js/jquery-2.2.3.min.js" ></script>
  <script src="js/grapes.min.js" ></script>
</head>
<body>

  <div id="gjs"></div>

<script type="text/javascript">
  var editor = grapesjs.init({
    container : '#gjs',
    components: '<div class="txt-red">Hello world!</div>',
    style: '.txt-red{color: red}',
  });
</script>
</body>
</html>
```

- **引入 jquery.min.js** - grapesJS 依赖 jQuery
- **引入 grapes.min.css 和 grapes.min.js**
- **创建 GrapesJS 容器** - 页面中的一个块级元素
- **初始化 GrapesJS 对象** - 通过 grapesjs.init() 函数

通过简短的几行代码和默认配置，效果如下图所示。

![default-gjs]

### 默认界面功能布局

在默认配置下，整个页面分左中右三个功能区块。中间为设计器的主编辑区域（下图的黄色区域），两侧为常用工具栏选项（下图的蓝色区域）。

![canvas-panels]

左侧工具栏的上部按钮用来创建和管理你的块级元素，下部按钮用来显示块级元素的轮廓和导出生成的代码。

右侧为样式管理器和布局管理器，可通过其上部的两个按钮进行切换。在样式管理器区域还包含了类管理器，方便对元素类的编辑。

当你激活了左侧工具栏的选择组件按钮（:fa-mouse-pointer:鼠标指针图标）并在中间编辑区域选中一个块级元素，则在右侧会显示对应的类和样式编辑器选项。布局管理器可以帮助我们更容易的管理元素的层次结构。

如果你想扩展已经实例化的编辑器，你可以点击下面链接。

> **参见** | [API Reference]

或通过相同的 API 创建插件。

> **参见** | [Creating plugins]

### 从零开始

当然，所有这些东西(面板、按钮、命令等)只是默认设置，你完全可以重写它们或添加更多其他的组件。

在你创建之前应该知道，GrapesJS UI 基本上是由 canvas (画布) 和 panels (面板) 构成的。

在本指南中，我们将关注如何从零开始使用自定义 UI来初始化此编辑器。



### 基本工具栏面板


```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  //-------------------->
  panels: {
    defaults: [{
      id: 'commands'
    }]
  }
  //<--------------------
});
```

我们以 id 形式在窗口左侧添加了一个 `commands` 工具栏面板，事实上只不过是一个空的 div 块。

![new-panel]

点击下面链接获取更多编辑器配置相关细节。


> **参见** | [Editor API Reference]



### 添加按钮

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    defaults: [{
      id: 'commands',
      //-------------------->
      buttons: [{
        id: 'smile',
        className: 'fa fa-smile-o',
        attributes: { title: 'Smile' }
      }]
      //<--------------------
    }]
  }
});
```

刷新页面可以看到左侧面板多了一个按钮。类 `fa fa-smile-o` 来自 **FontAwesome** 字体库，因此一定要确保字体文件放到了正确的目录。

要确保字体文件放到 grapes.min.css 文件的上级目录的 fonts 下。

```
|
+-- css
|   +-- grapes.min.css
|
+-- fonts
    +-- FontAwesome.otf
    +-- fontawesome-webfont.eot
    +-- fontawesome-webfont.svg
    +-- fontawesome-webfont.ttf
    +-- fontawesome-webfont.woff
    +-- fontawesome-webfont.woff2
```

![new-btn]

这个按钮很开心很好看，但是它是无效的，因为你没有给它分配任何命令。

点击下面链接获取更多面板（Panels）和按钮（Buttons）详细信息。

> **参见** | [Panels API Reference]


### 指定命令

指定命令，也就是为按钮添加单击事件响应处理函数

在为按钮指定命令之前，你需要定义一个或使用默认的内建命令。点击下面链接获取内建命令详细列表

> **参见** | [Built-in commands]


在本例中我们会新建一个命令。

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    defaults: [{
      id: 'commands',
      buttons: [{
        id: 'smile',
        className: 'fa fa-smile-o',
        attributes: { title: 'Smile' },
        //-------------------->
        command: 'onSmileClick'
        //<--------------------
      }]
    }]
  },
  //-------------------->
  commands: {
    defaults: [{
      id: 'onSmileClick',
      run: function(editor, senderBtn) {
        alert('Hello GrapesJS!');
        senderBtn.set('active', false);
      },
      stop: function(editor, senderBtn) {
        // TODO ...
      }
    }]
  }
  //<--------------------
});
```
在 panels 配置项中的按钮添加 `command` 属性，其值与 commands 配置项中的 `id` 属性对应。

![btn-clicked]


> **参见** | [Commands API Reference]


## 组件

组件为画布中通过命令绘制或者直接通过配置注入的元素。简言之组件代表了我们的 HTML 文档的结构。

### 通过配置添加组件



```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    //...
  },
  commands: {
    //...
  },
  //-------------------->
  storage: { // 禁用默认本地存储，如果你已经使用了GrapesJS
    type: 'none'
  },
  components: '<div style="width:300px;min-height:100px;margin:0 auto;"></div>'
            + '<div style="width:400px;min-height:100px;margin:0 auto;"></div>'
            + '<div style="width:500px;min-height:100px;margin:0 auto;"></div>'
  //<--------------------
});
```

我们添加了3个简单的组件,并赋予了一些基本样式。

刷新页面，你只能看到同样的空白页，此时你只需要突出显示他们。

### 添加功能按钮

在面板中添加功能按钮用于显示画布中组件的轮廓。

```js

var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    defaults: [{
      id: 'commands',
      buttons: [{
        id: 'smile',
        className: 'fa fa-smile-o',
        attributes: { title: 'Smile' },
        command: 'onSmileClick'
      //-------------------->
      },{
        id: 'vis',
        className: 'fa fa-eye',
        command: 'sw-visibility',
        context: 'some-context',
        active: true
      //<--------------------
      }]
    }]
  },
  commands: {
    //...
  },
  storage: { type: 'none' },
  components: '...'
});
```

![blocks3]


你可以添加其他命令与画布控件交互。

点击下面链接获取更多内建命令信息。

> **参见** | [Built-in commands]

点击下面链接获取更多组件信息。

> **参见** | [Components API Reference]

## 样式管理器

任何HTML结构要求，在某一场景下都要有一个合适的样式。为了满足这一需求，样式管理器（Style Manager）作为 GrapesJS 的内置功能被添加。

样式管理器由根据 CSS 属性的类型分组的区块（sectors）构成。

比如你可以添加包含 `width` 和 `height` 属性的**尺寸**（Dimension）区块，再比如包含 `font-size` 和 `color` 属性的**字体**（Typography）区块。

怎样组织区块完全有你决定。在深入配置样式管理器之前你需要知道它不是默认加载的，所以让我们看看怎样启用它。

我们使用内建命令 `open-sm` 启用出现在样式管理器中的模块，它将作为一个按钮添加到另一个面板。

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    defaults: [{
      id: 'commands',
      buttons: [
        //...
      ]
    //-------------------->
    },{
      id: 'views',
      buttons: [{
        id: 'open-style-manager',
        className: 'fa fa-paint-brush',
        command: 'open-sm',
        active: true
      }]
    //<--------------------
    }]
  },
  commands: {
    //...
  },
  storage: { type: 'none' },
  components: '...'
});
```

如果你使用 id 属性为 `views` 的面板（panels）则此面板默认出现在窗口的右上部。

![enabled-sm]


正如你所看到的，样式管理器已经启用，但在使用之前必须在画布上选择一个元素。为此你可以添加一个调用内置命令 `select-comp` 的按钮在左侧主菜单栏区域。

### 添加选中元素按钮

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    defaults: [{
      id: 'commands',
      buttons: [{
        id: 'smile',
        //...
      },{
        id: 'vis',
        //...
      //-------------------->
      },{
        id: 'select',
        className: 'fa fa-mouse-pointer',
        command: 'select-comp'
      //<--------------------
      }]
    },{
      id: 'views',
      buttons: [
        //...
      ]
    }]
  },
  commands: {
    //...
  },
  storage: { type: 'none' },
  components: '...'
});
```

选择一个组件，将会在右侧样式管理器中显示相应的样式属性以及编辑相应的类属性。

![default-sm]

为了解 GrapesJS 内部不同的配置，我们将重写所有默认分区，来创建一个自定义面板。

**添加样式管理器分区**

我们使用 `buildProps` 放置几块分区，来帮助我们组织样式属性。

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    //...
  },
  commands: {
    //...
  },
  storage: { type: 'none' },
  components: '...',
  //-------------------->
  styleManager: {
    sectors: [{
      name: 'Dimension',
      buildProps: ['width', 'min-height']
    },{
      name: 'Extra',
      buildProps: ['background-color', 'box-shadow']
    }]
  }
  //<--------------------
});

```

![style-comp]


您可以点击下面链接查看 `buildProps` 可用的属性的列表


> **参见** | [Built-in properties]


当然我们在没有 `buildProps` 的帮助下也能实现相同的配置。

**自定义样式编辑器**

```js
var editor = grapesjs.init({
  container : '#gjs',
  height: '100%',
  panels: {
    //...
  },
  commands: {
    //...
  },
  storage: { type: 'none' },
  components: '...',
  styleManager: {
    sectors: [{
      name: 'Dimension',
      //-------------------->
      properties: [{
        name: 'Width',      // 显示名称
        property: 'width',  // CSS 属性
        type: 'integer',    // 值类型
        units: ['px', '%'], // 计量单位
        defaults: 'auto',   // 默认值
        min: 0   // 最小值，适用于 'integer' 类型
      },{
      	name: 'Minimum height',
      	property: 'min-height',
      	type: 'select',
      	defaults: '100px',
      	// 选项列表，只适用于 'select' 和 'radio' 类型
      	list: [{
      	  value: '100px',
      	  name: '100'
      	},{
      	  value: '200px',
      	  name: '200'
      	},{
      	  value: '300px',
      	  name: '300'
      	}]
      }]
      //<--------------------
    },{
      name: 'Extra',
      open: false,   //  初始为非展开状态
      //-------------------->
      properties: [{
        name: 'background',
        property: 'background-color',
        type: 'color',
        defaults: 'none'
      },{
        name: 'box shadow',
        property: 'box-shadow',
        type: 'stack',
        preview: true,
        // 嵌套属性列表，只适用于 'stack'（堆叠） 和 'composite'（混合） 类型
        properties: [{
          name: 'Shadow type',
          // stack/composite 类型的嵌套属性不要求有一个严格的 'property' 名称，
          // 因为它们将合并到父属性中，如 'box-shadow: X Y ...;'
          property: 'shadow-type',
          type: 'select',
          defaults: '',
          list: [{
            value: '',
            name: 'Outside'
          },{
            value: 'inset',
            name: 'Inside'
          }]
        },{
          name: 'X position',
          property: 'shadow-x',
          type: 'integer',
          units: ['px', '%'],
          defaults: 0
        },{
          name: 'Y position',
          property: 'shadow-y',
          type: 'integer',
          units: ['px', '%'],
          defaults: 0
        },{
          name: 'Blur',
          property: 'shadow-blur',
          type: 'integer',
          units: ['px'],
          defaults: 0,
          min: 0
        },{
          name: 'Spread',
          property: 'shadow-spread',
          type: 'integer',
          units: ['px'],
          defaults: 0
        },{
          name: 'Color',
          property: 'shadow-color',
          type: 'color',
          defaults: 'black'
        }]
      }]
      //<--------------------
    }]
  }
});
```


> **参见** | [Style Manager API Reference]


[-]:---------------------------------------------------
[GrapesJS home]: https://github.com/artf/grapesjs/wiki


[default-gjs]:   https://raw.githubusercontent.com/wiki/artf/grapesjs/img/default-gjs.jpg
[canvas-panels]: https://raw.githubusercontent.com/wiki/artf/grapesjs/img/canvas-panels.jpg
[new-panel]:   https://raw.githubusercontent.com/wiki/artf/grapesjs/img/new-panel.png
[new-btn]:     https://raw.githubusercontent.com/wiki/artf/grapesjs/img/new-btn.png
[btn-clicked]: https://raw.githubusercontent.com/wiki/artf/grapesjs/img/btn-clicked.png
[blocks3]:     https://raw.githubusercontent.com/wiki/artf/grapesjs/img/blocks3.jpg
[enabled-sm]:  https://raw.githubusercontent.com/wiki/artf/grapesjs/img/enabled-sm.jpg
[default-sm]:  https://raw.githubusercontent.com/wiki/artf/grapesjs/img/default-sm.jpg
[style-comp]:  https://raw.githubusercontent.com/wiki/artf/grapesjs/img/style-comp.jpg

[API Reference]:               https://github.com/artf/grapesjs/wiki/API-Reference
[Creating plugins]:            https://github.com/artf/grapesjs/wiki/Creating-plugins
[Editor API Reference]:        https://github.com/artf/grapesjs/wiki/API-Editor
[Panels API Reference]:        https://github.com/artf/grapesjs/wiki/API-Panels
[Commands API Reference]:      https://github.com/artf/grapesjs/wiki/API-Commands
[Components API Reference]:    https://github.com/artf/grapesjs/wiki/API-Components
[Style Manager API Reference]: https://github.com/artf/grapesjs/wiki/API-Style-Manager
[Built-in commands]:           https://github.com/artf/grapesjs/wiki/Built-in-commands
[Built-in properties]:         https://github.com/artf/grapesjs/wiki/Built-in-properties

## *= = END = =*