# GrapesJS 默认命令选项

### 概述

在目前版本 `v0.3.27` 与早些版本中，对选择 DOM 元素命令（`select-comp` @ `SelectComponent`） 的处理不太一样。

在早些版本中使用一个固定的按钮 :fa-mouse-pointer: 来进行切换。

在当前版本中，隐藏了这个 :fa-mouse-pointer: 按钮，使之成为一个默认命令，编辑器被加载时 `select-comp` 命令已经使能，可以直接选取画布（Canvas）中的 DOM 元素。

当取消其他命令时，GrapesJS 会自动使能 `select-comp` 命令。


### 实现

首先，在全局配置文件 `editor/config/config.js` 加入默认命令选项：

```js
defaultCommand: 'select-comp'
```

---

在 `editor/model/Editor.js` 中定义了两个方法用于运行和停止默认命令：

- `runDefault()`
- `stopDefault()`


```js
runDefault: function(){
    // 获取默认命令
    var command = this.get('Commands').get(this.config.defaultCommand);
    if(!command || this.defaultRunning)
        return;
    // 运行默认命令
    command.stop(this, this);
    command.run(this, this);
    // 使能默认命令执行标志
    this.defaultRunning = 1;
},

stopDefault: function(){
    // 获取默认命令
    var command = this.get('Commands').get(this.config.defaultCommand);
    if(!command)
        return;
    // 停止默认命令
    command.stop(this, this);
    // 撤销默认命令执行标志
    this.defaultRunning = 0;
}
```
