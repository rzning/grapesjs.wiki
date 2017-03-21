# 选择 DOM 元素命令
## SelectComponent

```
commands/view/SelectComponent.js
```

---
## Tips

在成功选择一个 DOM 元素之后，会更新当前编辑器全局变量的 `editor.selectedComponent` 属性，其值为当前选中 DOM 元素对应的 `model:Component` 对象。

```js
var nMd = $(e.target).data('model');

this.editorModel.set('selectedComponent', nMd);
```