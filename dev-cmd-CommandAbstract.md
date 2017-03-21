# CommandAbstract

```
commands/view/CommandAbstract.js
```

## 成员属性

属性 | 值 | 描述
-|-|-
config      | `o`                 | 配置项，初始化时传入
em          | `this.config.em`    | Editor 全局对象
editorModel | `this.em`           | 同上
pfx         | `this.config.stylePrefix`  | `com-`
ppfx        | `this.config.pStylePrefix` | `gjs-` @ `editor.config.stylePrefix`
hoverClass  | `this.pfx+'hover'`        | com-hover
badgeClass  | `this.pfx+'badge'`        | com-badge
plhClass    | `this.pfx+'placeholder'`  | com-placeholder
freezClass  | `this.ppfx+'freezed'`     | gjs-freezed
**canvas**  | `this.em.get('Canvas')`   | 设计器画布 Canvas 模块
$canvas     | `this.$el`
$wrapper    | `$(this.canvas.getWrapperEl())`
frameEl     | `this.canvas.getFrameEl()`
canvasTool  | `this.canvas.getToolsEl()`
bodyEl      | `this.canvas.getBody()`




> ### $wrapper

对应所设计页面内容的 html 部分。

`$(CanvasView.freme.el.contentDocument.body.querySelector('#wrapper'));`

> ### $frameEl

```js
CanvasView.frame.el
```

```html
<div id="gjs">
    <div class="gjs-editor">
        <!-- Canvas.el -->
        <div class="gjs-cv-canvas">
            <!-- Canvas.frame @view:FrameView -->
            <iframe class="gjs-frame">
                #document
            </iframe>
            <!-- Canvas.toolsEl -->
            <div id="gjs-tools">
                <!-- Canvas.hlEl -->
                <div class="gjs-highlighter"></div>
                <!-- Canvas.badgeEl -->
                <div class="gjs-badge"><%= 组件名 %></div>
                <!-- Canvas.placerEl -->
                <div class="gjs-placeholder">
                    <!-- Canvas.placerIntEl -->
                    <div class="gjs-placeholder-int"></div>
                </div>
                <!-- Canvas.ghostEl -->
                <div class="gjs-ghost"></div>
                <!-- RichTextEditor -->
                <div id="gjs-rte-toolbar" data-role="editor-toolbar">
                    ...
                </div>
            </div>
        </div>
        <!-- end-Canvas.el -->
        <div class="gjs-pn-panels">
            ...
        </div>
    </div>
    <div class="gjs-mdl-container">
        ...
    </div>
</div>
```
