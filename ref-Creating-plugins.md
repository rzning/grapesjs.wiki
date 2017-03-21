# [GrapesJS Creating plugins]


Creating plugins in GrapesJS is pretty straightforward and here you'll get how to achieve it.
- 在GrapesJS创建插件很简单，在这儿你将知道怎样实现它。

Generally, you would make plugins in separated files to keep thing cleaner,
- 通常，你会把插件放到另外的目录以保持结构清晰

so you'll probably get a similar structure:
- 所以你可能会得到一个类似下面的结构

```
/your/path/to/grapesjs.min.js
/your/path/to/grapesjs-plugin.js
```

The order is important as before loading your plugin, GrapesJS have to be loaded first.
- 顺序很重要，在加载你的插件之前，必须先加载 GrapesJS

So, in your grapesjs-plugin.js file:

```js
grapesjs.plugins.add('my-plugin-name', function(editor){
  /*
  * 这里你依赖于 GrapesJS APIs，
  * 你可以查看相关 API 参考 (API Reference) 获取更多信息。
  *
  * 例如，你可以做一些类似与添加新命令 (command) 的操作：
  * 
  * editor.Commands.add(...);
  */
})
```
The name **`my-plugin-name`** is an ID of your plugin and you'll use it to tell your editor to grab it.

> grab - 获取

Here is a complete generic example:
- 这里是一个完整的通用例子

```html
<script src="http://code.jquery.com/jquery-2.2.0.min.js"></script>
<link rel="stylesheet" href="path/to/grapes.min.css">
<script src="path/to/grapes.min.js"></script>
<script src="path/to/grapesjs-plugin.js"></script>

<div id="gjs"></div>

<script type="text/javascript">
  var editor = grapesjs.init({
      container : '#gjs',
      plugins: ['my-plugin-name']
  });
</script>
```

[GrapesJS Creating plugins]: <https://github.com/artf/grapesjs/wiki/Creating-plugins>
