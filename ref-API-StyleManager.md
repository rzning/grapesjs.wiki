# [GrapesJS API StyleManager]

## 样式管理器

### 初始化

```js
var editor = grapesjs.init({
  ...
  styleManager: {
    sectors: [{
      id: 'dim',
      name: 'Dimension',
      properties: [{
        name: 'Width',
        property: 'width',
        type: 'integer',
        units: ['px', '%'],
        defaults: 'auto',
        min: 0
      }]
    }]
  }
  ...
});
```

### 获取实例

```js
var styleManager = editor.StyleManager;
```
### addSector

```js
var sector = styleManager.addSector('mySector',{
  name: 'My sector',
  open: true,
  properties: [{ name: 'My property'}]
});
```

### addProperty

- `sectorId` [string] Sector id
- `property` [Object] Property object
    - `name` [string]
        - 属性名称
        - Name of the property
        - (optional, default '')
    - `property` [string]
        - CSS 属性
        - CSS property, eg. min-height
        - (optional, default '')
    - `type` [string]
        - 属性类型
        - Type of the property: integer | radio | select | color | file | composite | stack
        - (optional, default '')
    - `units` [Array].<[string]>
        - 计量单位
        - Unit of measure available, eg. ['px','%','em']. Only for integer type
        - (optional, default [])
    - `unit` [string]
        - 默认计量单位
        - Default selected unit from units. Only for integer type
        - (optional, default '')
    - `min` [number]
        - 最小值
        - Min possible value. Only for integer type
        - (optional, default null)
    - `max` [number]
        - 最大值
        - Max possible value. Only for integer type
        - (optional, default null)
    - `defaults` [string]
        - 默认值
        - Default value
        - (optional, default '')
    - `info` [string]
        - 描述
        - Some description
        - (optional, default '')
    - `icon` [string]
        - 图标类名
        - Class name. If exists no text will be displayed
        - (optional, default '')
    - `preview` [Boolean]
        - 预览
        - Show layers preview. Only for stack type
        - (optional, default false)
    - `functionName` [string]
        - CSS 函数
        - Indicates if value need to be wrapped in some function, for istance transform: rotate(90deg)
        - (optional, default '')
    - `properties` [Array].<[Object]>
        - 嵌套属性
        - Nested properties for composite and stack type
        - (optional, default [])
    - `layers` [Array].<[Object]>
        - 图层
        - Layers for stack properties
        - (optional, default [])
    - `list` [Array].<[Object]>
        - 选项列表
        - List of possible options for radio and select types
        - (optional, default [])


```js
var property = styleManager.addProperty('mySector',{
  name: 'Minimum height',
  property: 'min-height',
  type: 'select',
  defaults: '100px',
  list: [{
    value: '100px',
    name: '100',
   },{
    value: '200px',
    name: '200',
   }]
});
```

### getSector

通过 id 获取分区

```js
var sector = styleManager.getSector('mySector');
```


### getSectors

获取所有分区

### getProperty

通过它的 CSS 名称和分区 id 获取属性对象

```js
var property = styleManager.getProperty('mySector','min-height');
```

### getProperties

获取某分区中的所有属性对象

```js
var properties = styleManager.getProperties('mySector');
```

### render

渲染所有分区和属性对象




[GrapesJS API StyleManager]: <https://github.com/artf/grapesjs/wiki/API-Style-Manager>

[Object]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object>
[string]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String>
[Array]:   <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array>
[Boolean]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean>
[number]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number>
