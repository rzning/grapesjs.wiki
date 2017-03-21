# [GrapesJS API Components]

## 组件

### 初始化

```js
var editor = grapesjs.init({
  ...
  domComponents: {
    defaults: '<div>Hello world!</div>'
  }
  ...
});
```

### 获取实例

```js
var ComponentsService = editor.DomComponents;
```

### addComponent

- 配置项
    - `tagName` [string]
        - 标签名
        - Tag name
        - (optional, default 'div')
    - `type` [string]
        - 组件类型
        - Type of the component. Available: ''(default), 'text', 'image'
        - (optional, default '')
    - `removable` [boolean]
        - 可移除
        - If component is removable
        - (optional, default true)
    - `movable` [boolean]
        - 可移动
        - If is possible to move the component around the structure
        - (optional, default true)
    - `droppable` [boolean]
        - 可拖放
        - If is possible to drop inside other components
        - (optional, default true)
    - `badgable` [boolean]
        - 可标记
        - If the badge is visible when the component is selected
        - (optional, default true)
    - `stylable` [boolean]
        - 可添加样式
        - If is possible to style component
        - (optional, default true)
    - `copyable` [boolean]
        - 可复制
        - If is possible to copy&paste the component
        - (optional, default true)
    - `content` [string]
        - 内容
        - String inside component
        - (optional, default '')
    - `style` [Object]
        - 样式
        - Style [object]
        - (optional, default {})
    - `attributes` [Object]
        - 属性
        - Attribute object
        - (optional, default {})


```js
var comp1 = ComponentsService.addComponent({
  tagName: 'div',
  removable: true,
  movable: true,
  copyable: true,
  content: 'Content text',
  style: { color: 'red'},
  attributes: { title: 'here' }
});
```

### Clear

删除所有组件

### getComponents

```js
// 添加组件
var wrapperChildren = ComponentsService.getComponents();
var comp1 = wrapperChildren.add({
  style: { 'background-color': 'red'}
});
var comp2 = wrapperChildren.add({
  tagName: 'span',
  attributes: { title: 'Hello!'}
});

// 获取 comp1 的组件属性
var comp1Children = comp1.get('components');
// 给 comp1 添加子组件
comp1Children.add([
  { style: { 'background-color': 'blue'}},
  { style: { height: '100px', width: '100px'}}
]);
// 移除 comp2
wrapperChildren.remove(comp2);
```

### getWrapper

返回画布中的根组件

```js
var wrapper = ComponentsService.getWrapper();
wrapper.set('style', {'background-color': 'red'});
wrapper.set('attributes', {'title': 'Hello!'});
```

### render

渲染所有组件，并返回根组件。


[GrapesJS API Components]: <https://github.com/artf/grapesjs/wiki/API-Components>

[Object]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object>
[string]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String>
[Array]:   <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array>
[Boolean]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean>
