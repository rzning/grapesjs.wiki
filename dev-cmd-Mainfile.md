# Commands 主文件

> ```
> commands / main.js
> ```

完成对命令模块的初始化操作。

Commands 成员 | type | modifier | description
-:|-|-|-
`c` | object | inline | 配置项
`commands` | object | inline | 自定义命令
`defaultCommands` | object | inline | 默认命令
`defaults` | module | inline | 默认配置项
`AbsCommands` | module | inline | 命令抽象类
`name` | string | private | 模块名称
`init` | function | private | 初始化方法
`onLoad` | function | private | 加载完成事件回调
`loadDefaultCommands` | function | private | 加载默认命令
`add` | function | public | 添加指定命令
`get` | function | public | 获取指定命令


```js
define(function(require) { 
    return function() {
        ...
        return {
            name:   'Commands',
            init:   function(config) {...},
            onload: function() {...},
            add:    function(id, obj) {...},
            get:    function(id) {...}
            loadDefaultCommands: function() {...}
        };
    };
});
```

#### 初始化函数 `Commands.init()`

在 `editor/model/Editor.js` 文件的 

Commands 模块的初始化配置项来自两个方面：

- `config` - 初始化时作为参数传入。
- `defaults` - 在 `config/config.js` 文件中定义。

`init()` 函数开头将上面两个配置项整合到对象 **`c`** 当中。 


```js
{
    init: function(config) {
    //----configuration begin
        c = config || {};               // c - property - 当前配置项
        for (var name in defaults) {    // defaults - require('./config/config')
            if (!(name in c))
                c[name] = defaults[name];
        }
        // 样式前缀处理
        var ppfx = c.pStylePrefix;
        if(ppfx)
            c.stylePrefix = ppfx + c.stylePrefix;
    //----configuration end
        
        // 添加配置项中的自定义命令
        // Load commands passed via configuration
        for( var k in c.defaults){
            var obj = c.defaults[k];
            if(obj.id)
            this.add(obj.id, obj);
        }
        
        // 添加默认命令
        defaultCommands['select-comp'] = require('./view/SelectComponent');
        defaultCommands['create-comp'] = require('./view/CreateComponent');
        defaultCommands['delete-comp'] = require('./view/DeleteComponent');
        defaultCommands['image-comp'] = require('./view/ImageComponent');
        defaultCommands['move-comp'] = require('./view/MoveComponent');
        defaultCommands['text-comp'] = require('./view/TextComponent');
        defaultCommands['insert-custom'] = require('./view/InsertCustom');
        defaultCommands['export-template'] = require('./view/ExportTemplate');
        defaultCommands['sw-visibility'] = require('./view/SwitchVisibility');
        defaultCommands['open-layers'] = require('./view/OpenLayers');
        defaultCommands['open-sm'] = require('./view/OpenStyleManager');
        defaultCommands['open-tm'] = require('./view/OpenTraitManager');
        defaultCommands['open-blocks'] = require('./view/OpenBlocks');
        defaultCommands.fullscreen = require('./view/Fullscreen');
        defaultCommands.preview = require('./view/Preview');
        //this.defaultCommands['resize-comp'] 	= require('./view/ResizeComponent');
        
        if(c.em)        // em - editorModel @ editor/model/Editor.js
            c.model = c.em.get('Canvas');   // Canvas - 面板模块
        
        return this;
        
    }
}
```
