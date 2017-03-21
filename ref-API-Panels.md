# [GrapesJS API Panels]

## 面板

这个模块用来管理编辑器中的面板和按钮。

### 初始化

初始化编辑器时进行配置。

```js
var editor = grapesjs.init({
  ...
  panels: {
    defaults: [{
      id: 'main-toolbar',
      buttons: [{
        id: 'btn-id',
        className: 'some',
        attributes: {
          title: 'MyTitle'
        }
      }]
    }]
  }
  ...
});
```

配置项

- `defaults` [Array].<[Object]> 面板配置对象数组


### 获取实例

```js
var panelManager = editor.Panels;
```

### addPanel
使用 `addPanel()` 方法添加面板，参数为面板配置对象。

```js
var newPanel = panelManager.addPanel({
  id: 'myNewPanel',
  visible: true,
  buttons: [...]
});
```

### addButton

```js
var newButton = panelManager.addButton('myNewPanel',{
    id: 'myNewButton',
    className: 'someClass',
    command: 'someCommand',
    attributes: { title: 'Some title'},
    active: false
});
```

### getButton
从指定面板中获取指定按钮

```js
var button = panelManager.getButton('myPanel','myButton');
```

### getPanel
通过 id 获取面板

```js
var myPanel = panelManager.getPanel('myNewPanel');
```

### getPanels
获取所有面板对象

### render
渲染面板和按钮



[GrapesJS API Panels]: <https://github.com/artf/grapesjs/wiki/API-Panels>

[Object]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object>
[string]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String>
[Array]:   <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array>
[Boolean]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean>
