# [GrapesJS API Commands]

## 命令

### 初始化

```js
var editor = grapesjs.init({
  ...
  commands: {
    defaults: [{
      id: 'helloWorld',
      run: function(editor, sender){
        alert('Hello world!');
      },
      stop: function(editor, sender){
        alert('Stop!');
      }
    }]
  }
  ...
});
```

### 获取实例

```js
var commands = editor.Commands;
```

### add

```js
commands.add('myCommand', {
  run:  function(editor, sender){
    alert('Hello world!');
  },
  stop:  function(editor, sender){
  }
});
```

### get

```js
var myCommand = commands.get('myCommand');
myCommand.run();
```

[GrapesJS API Commands]: <https://github.com/artf/grapesjs/wiki/API-Commands>
