# [GrapesJS API StorageManager]

## 存储管理器

### 初始化

```js
var editor = grapesjs.init({
  ...
  storage: {
    autosave: false,
    type: 'remote',
  }
  ...
});
```

- `config` [Object] Configurations
    - `id` [string]
        - 字段前缀
        - The prefix for the fields, useful to differentiate storing/loading with multiple editors on the same page.
        - For example, in local storage, the item of HTML will be saved like 'gjs-html'
        - (optional, default 'gjs-')
    - `autosave` [Boolean]
        - 自动保存
        - Indicates if autosave mode is enabled, works in conjunction with stepsBeforeSave
        - (optional, default true)
    - `stepsBeforeSave` [number]
        - 设置在多少步骤/改变时触发自动保存
        - If autosave enabled, indicates how many steps/changes are necessary before autosave is triggered
        - (optional, default 1)
    - `type` [string]
        - 存储类型
        - Default storage type. Available: 'local' | 'remote' | ' '(do not store)
        - (optional, default 'local')

### 获取实例

```js
var storageManager = editor.StorageManager;
```

---

### add
添加一个新的存储对象

```js
storageManager.add('local2', {
  load: function(keys){
    var res = {};
    for (var i = 0, len = keys.length; i < len; i++){
      var v = localStorage.getItem(keys[i]);
      if(v) res[keys[i]] = v;
    }
    return res;
  },
  store: function(data){
    for(var key in data)
      localStorage.setItem(key, data[key]);
  }
});
```

### get
通过 id 获取存储对象

### getStorages
获取所有存储对象

---

### isAutosave
判断是否保存

### setAutosave
设置自动保存

### setStepsBeforeSave
设置自动保存步数

### getStepsBeforeSave
获取自动保存步数

### getCurrent
获取当前存储类型

### setCurrent
设置当前存储类型

---

### load

在当前存储对象中通过 keys 加载资源

```js
var data = storageManager.load(['item1', 'item2']);
// data -> {item1: value1, item2: value2}
var data2 = storageManager.load('item1');
// data2 -> {item1: value1}
```

### store

以 key-value 形式向当前存储对象存储资源

```js
storageManager.store({item1: value1, item2: value2});
```


[GrapesJS API StorageManager]: <https://github.com/artf/grapesjs/wiki/API-Storage-Manager>

[Object]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object>
[string]:  <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String>
[Array]:   <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array>
[Boolean]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean>
[number]: <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number>
