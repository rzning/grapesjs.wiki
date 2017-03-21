# GrapesJS 页面结构

## 源码

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>GrapesJS</title>
  <link rel="stylesheet" href="css/grapes.min.css" />
  <script src="js/jquery-2.2.3.min.js"></script>
  <script src="js/grapes.min.js"></script>
  <style>
    body { height:100%; margin:0; }
  </style>
</head>
<body>
  <div id="gjs"></div>
  <script>
    var grapesEditor = grapesjs.init({
      height: '100%',
      container: '#gjs',
      fromElement: false
    });
  </script>
</body>
</html>
```

## 页面结构

```html
<!DOCTYPE html>
<html>
<head>...</head>
<body>
<div id="gjs" style="height:100%;width:100%;overflow:hidden;">
    <div class="gjs-editor">
        <!-- canvas -->   <!-- HTML 编辑内容部分 -->
        <div class="gjs-cv-canvas">
            <iframe src="about:blank" class="gjs-frame">
            ... ...
            </iframe>
            <div id="gjs-tools">...</div>
        </div>
        <!-- panels -->     <!-- 工具面板 -->
        <div class="gjs-pn-panels">
            <!-- commands -->
            <div class="gjs-pn-panel" id="gjs-pn-commands">...</div>
            <!-- options -->
            <div class="gjs-pn-panel" id="gjs-pn-options">...</div>
            <!-- views -->
            <div class="gjs-pn-panel" id="gjs-pn-views">...</div>
            <!-- devices-c -->
            <div class="gjs-pn-panel" id="gjs-pn-devices-c">...</div>
            <!-- views-container -->
            <div class="gjs-pn-panel" id="gjs-pn-views-container">...</div>
        </div>
    </div>
    <div class="gjs-mdl-container">
        ...
    </div>
</div>
<script>
    var grapesEditor = grapesjs.init({
        height: '100%',
        container: '#gjs',
        fromElement: false
    });
</script>
</body>
</html>
```
