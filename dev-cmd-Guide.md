## GrapesJS Commands

分为两类命令，默认命令和自定义命令。

### :one: 目录结构

```
commands/
    config/
        config.js
    model/
        Command.js
        Commands.js
    view/
        CommandAbstract.js
        CreateComponent.js
        DeleteComponent.js
        ExportTemplate.js
        Fullscreen.js
        ImageComponent.js
        InsertCustom.js
        MoveComponent.js
        OpenBlocks.js
        OpenLayers.js
        OpenStyleManager.js
        OpenTraitManager.js
        Preview.js
        SelectComponent.js
        SelectPosition.js
        SwitchVisibility.js
        TextComponent.js
    main.js
```

### :two: 依赖关系

> 所有命令都继承自 **CommandAbstract**

- *:fa-pencil-square-o:* CreateComponent
    - SelectPosition
- *:fa-arrows:* MoveComponent
    - SelectPosition
    - SelectComponent


- SelectComponent
- DeleteComponent
    - SelectComponet
- ImageComponent
    - InsertCustom
        - CreateComponet
            - SelectPosition
- TextComponent
- InsertCustom


---

### :three: 命令列表

Var | Icon | Command | Description | Require
-|:-:|-|-|-
slc  | :fa-mouse-pointer: | select-comp | 选择元素 | SelectComponent
crc  | :fa-plus-square-o: | create-comp | 创建元素 | CreateComponent
mvc  | :fa-arrows:        | move-comp   | 移动元素 | MoveComponent
dlc  | :fa-trash-o:       | delete-comp | 删除元素 | DeleteComponent
txc  | :fa-font:          | text-comp   | 文本元素 | TextComponent
imc  | :fa-picture-o:     | image-comp  | 图片元素 | ImageComponent
-| | **options**
swv  | :fa-square-o:      | sw-visibility   | 显示轮廓 | SwitchVisibility
prv  | :fa-eye:           | preview         | 预览页面 | Preview
ful  | :fa-arrows-alt:    | fullscreen      | 全屏显示 | Fullscreen
expt | :fa-code:          | export-template | 显示代码 | ExportTemplate
-| | **views**
osm  | :fa-paint-brush:  | open-sm      | 样式管理 | OpenStyleManager
otm  | :fa-cog:          | open-tm      | 属性管理 | OpenTraitManager
ola  | :fa-bars:         | open-layers  | 层级管理 | OpenLayers
obl  | :fa-th-large:     | open-blocks  | 模块管理 | OpenBlocks

---

### :four: 初始化过程

下面以选择 DOM 元素 `SelectComponent` 命令为例，说明命令的初始化过程。

1. **在 `Editor#loadModule()` 中调用 `module:Commands#init()` 方法。**

```js
var M = new require('Commands')();
M.init(Object.create(cfg));
```

2. **在 `module:Commands#init()` 方法中，将 `module:SelectComponent` 导入 `module:Commands~defaultCommands` 数组。**

```js
defaultCommands['select-comp'] = require('./view/SelectComponent');
```

3. **在 `Editor#initialize()` 方法中调用 `module:Commands#onLoad()` 方法。其中数组 `Editor~toLoad` 中含有 `module:Commands` 对象。**

```js
this.get('toLoad').forEach(function(M){
    M.onLoad();
});
```

4. **在 `module:Commands#onLoad()` 方法中只是简单的调用 `module:Commands#loadDefaultCommands()` 方法。**

```js
onLoad: function() {
    this.loadDefaultCommands();
}
```

5. **在 `module:Commands#loadDefaultCommands()` 方法中遍历 `module:Commands~defaultCommands` 数组，调用 `module:Commands#add()` 方法。**

```js
for (var id in defaultCommands) {
    this.add(id, defaultCommands[id]);
}
```

6. **`module:Commands#add()` 方法实现说明**

> `module:Commands#add()` 方法的作用是，使其他命令模块都继承自 `module:CommandAbstract`，并将所有命令模块添加到 `module:Commands~commands` 数组中。
>
> 这里还是以 `module:SelectComponent` 为例来说明。首先调用 `module:CommandAbstract#initialize()` 方法进行基本的初始化操作，然后在 `module:CommandAbstract#initialize()` 方法的最后调用 `module:SelectComponet#init()` 方法进行进一步的初始化操作。
>
>这里为了防止子模块 `module:SelectComponent` 覆盖掉父模块 `module:CommandAbstract` 的 `initialize()` 方法，在继承之前，先删除掉 `module:SelectComponent#initialize()` 方法。

```js
/**
 * 向集合添加一个新的命令
 * @param {string} id 命令的名称
 * @param {Object} command 定义命令的对象
 */
var add = function(id, obj){
    delete obj.initialize;
    commands[id] = AbsCommands.extend(obj);
    return this;
};
```

