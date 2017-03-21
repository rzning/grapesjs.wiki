# [GrapesJS API Reference]

## Contents

Documentation is still in progress and not yet complete
- 文档正在进行中，并没有完成



## [Editor]

```js
var editor = grapesjs.init({...});
```

> 编辑器类，包含你可能用来自定义编辑器或通过插件扩展它的顶层 API 。

- getConfig
- getHtml
- getCss
- getComponents
- setComponents
- getStyle
- setStyle
- getSelected
- runCommand
- stopCommand
- store
- load
- render

## [Panels]

```js
var panelManager = editor.Panels;
```

> 此模块用来管理编辑器内的面板和按钮。

- addButton
- addPanel
- getButton
- getPanel
- getPanels
- render

## [Commands]

```js
var commands = editor.Commands;
```

> 用来管理编辑器用到的所有命令。

- add
- get

## [Components]

```js
var domComponents = editor.DomComponents;
```

> 此模块用来管理画布上的组件。

- getWrapper
- getComponents
- addComponent
- clear
- load
- store
- render

## [StyleManager]

```js
var styleManager = editor.StyleManager;
```

> 通过样式管理器，你可以建立 CSS 属性的类别，这里每个类别被称为 sectors （部门），用来自定义组件和类。

- addSector
- getSector
- getSectors
- addProperty
- getProperty
- getProperties
- render

## [StorageManager]

```js
var storageManager = editor.StorageManager;
```

> 此模块用来管理编辑器的存储功能。

- isAutosave
- setAutosave
- getStepsBeforeSave
- setStepsBeforeSave
- getStorages
- getCurrent
- setCurrent
- add
- get
- store
- load

## [DeviceManager]

```js
var storageManager = editor.StorageManager;
```

> 设备管理器。

- add
- get
- getAll

## [BlockManager]

```js
var blockManager = editor.BlockManager;
```

> 块管理器用来管理各种可拖拽的内容块，方便模板的重用。

- add
- get
- getAll
- render

## [AssetManager]

```js
var assetManager = editor.AssetManager;
```

> 资产管理器。

- add
- get
- getAll

## [SelectorManager]

```js
var selectorManager = editor.SelectorManager;
```

> 在 GrapesJS 中选择器被用在 CSS 设计者定义内部规则和将组件归类。

- add
- get
- getAll

## [CssComposer]

```js
var cssComposer = editor.CssComposer;
```

> 此模块包含和管理画布上的模板的 CSS 规则。

- add
- get
- getAll
- load
- store

## [Modal]

```js
var modal = editor.Modal;
```

> 模态框组件。

- open
- close
- isOpen
- setTitle
- getTitle
- setContent
- getContent

[GrapesJS API Reference]: <https://github.com/artf/grapesjs/wiki/API-Reference>

[Editor]:          <https://github.com/artf/grapesjs/wiki/API-Editor>
[Panels]:          <https://github.com/artf/grapesjs/wiki/API-Panels>
[Commands]:        <https://github.com/artf/grapesjs/wiki/API-Commands>
[Components]:      <https://github.com/artf/grapesjs/wiki/API-Components>
[StyleManager]:    <https://github.com/artf/grapesjs/wiki/API-Style-Manager>
[StorageManager]:  <https://github.com/artf/grapesjs/wiki/API-Storage-Manager>
[DeviceManager]:   <https://github.com/artf/grapesjs/wiki/API-Device-Manager>
[BlockManager]:    <https://github.com/artf/grapesjs/wiki/API-Block-Manager>
[AssetManager]:    <https://github.com/artf/grapesjs/wiki/API-Asset-Manager>
[SelectorManager]: <https://github.com/artf/grapesjs/wiki/API-Selector-Manager>
[CssComposer]:     <https://github.com/artf/grapesjs/wiki/API-Css-Composer>
[Modal]:           <https://github.com/artf/grapesjs/wiki/API-Modal>
