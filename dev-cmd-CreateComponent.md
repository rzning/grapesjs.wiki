## 新建 DOM 组件命令 CreateComponent

```
commands/view/CreateComponent.js
```

****

在 `ButtonView.updateActive()` 方法中触发了命令的执行。

```js
ButtonView.updateActive() {
    ...
    var commandName = this.model.get('command');    // 1
    ...
    var command	= this.commands.get(commandName);   // 2
    ...
    command.run(editor, this.model, this.model.get('options')); // 3
    ...
}
```
> 1. 获取命令名称。
> 2. 获取命令对象。
> 3. 执行命令。


## :one: 触发命令


> - `this => CreateComponent`
> - `super => SelectPosition`

#### 1 - run()

```js
run(editor, sender, opts) {
    this.editor = editor;
    this.sender = sender;
    this.$wr = this.$wrapper;   // 1
    this.enable();
}
```
>1. **`this.$wr`** 对应页面中 `iframe div#wrapper` 标签元素。

#### 2 - enable()

```js
enable() {
    SelectPosition.enable.apply(this, arguments);   // 1
    this.$wr.css('cursor', 'crosshair');            // 2
    if(this.allowDraw)
        this.$wr.on('mousedown', this.startDraw);   // 3
    this.ghost = this.canvas.getGhostEl();          // 4
}
```
>1. 调用 `SelectPosition.startSelectPosition()` 方法。
>2. 改变光标形状为十字光标。
>3. 若允许绘制则绑定 `mousedown` 事件回调 `startDraw()` 方法。
>4. **`this.ghost`** 对应 `div.gjs-cv-canvas > div#gjs-tools > div.gjs-ghost` 标签元素，其效果是在鼠标按下光标移动时呈现的虚线矩形区域。

#### 3 - startSelectPosition()

开始选择位置，选择的位置就是新建元素需要插入的位置。

```js
startSelectPosition(trg, doc) {
    this.isPointed = false;                     // 1
    var utils = this.editorModel.get('Utils');
    if(utils && !this.sorter)
        this.sorter = new utils.Sorter({        // 2
            container: this.getCanvasBody(),    // 2.1  .el
            placer: this.canvas.getPlacerEl(),  // 2.2  .plh
            containerSel: '*',
            itemSel: '*',
            pfx: this.ppfx,     // gjs-
            direction: 'a',     // auto
            document: doc,      // null
            wmargin: 1,
            nested: 1,
            em: this.editorModel,
        });
    this.sorter.startSort(trg);         // 3
}
```
> 1. 关闭 `isPointed` 标志位。
> 2. 新建 `utils.Sorter` 单例。
>     1. 对应 `iframe.gjs-frame > html > body` 标签元素，赋给了 **`sorter.el`** 属性。
>     2. 对应 `div.gjs-cv-canvas > div#gjs-tools > div.gjs-placeholder` 标签元素，赋给了 **`sorter.plh`** 属性。
> 3. 调用 `sorter.startSort()` 方法。


## :two: 开始绘制

#### 1 - startDraw() :key: `event:mousedown` :arrow_down:

在鼠标按下时，就开始绘制新建 DOM 元素的矩形区域了。

```js
startDraw(e) {
    e.preventDefault();
    this.stopSelectPosition();                  // 1
    this.ghost.style.display = 'block';         // 2
    this.frameOff = this.getOffsetDim();        // 3
    this.startPos = {                           // 4
        top : e.pageY + this.frameOff.top,
        left: e.pageX + this.frameOff.left
    };
    this.isDragged = false;                     // 5
    this.tempComponent = {style: {}};           // 6
    this.beforeDraw(this.tempComponent);        // 7
    this.updateSize(this.startPos.top,          // 8
            this.startPos.left, 0, 0);
    this.toggleEvents(1);                       // 9
}
```
>1. 调用 `SelectPosition.stopSelectPosition()` 方法。
>2. 显示 **`this.ghost`** 矩形轮廓。
>3. 获取 frame 位置坐标 (top, left) 。
>4. 计算绘制起始位置 **`this.startPos`** 坐标 (top, left) 。  :pushpin:
>5. 关闭 `this.isDragged` 标志位。 :bulb:
>6. **`this.tempComponet`** 为临时新建 DOM 元素配置信息。
>7. 调用 **`this.beforeDraw()`** 回调函数，对新建 DOM 元素进行配置。 :bookmark:
>8. 调用 `this.updateSize` 方法，更新 **`this.ghost`** 矩形轮廓和 **`this.tempComponet`** 的 **位置** 信息。
>9. 绑定 `mousemove` 和 `mouseup` 事件响应函数。



#### 2 - stopSelectPosition()

在鼠标按下后，就说明已经确认在当前所选择的位置新建 DOM 元素，此时需要对所选择的位置进行一些相关处理。

```js
stopSelectPosition: function() {
    this.posTargetCollection = null;                // 1
    this.posIndex = this.posMethod=='after' 
            && this.cDim.length!==0 ? 
                this.posIndex + 1 : this.posIndex; //Normalize
    if(this.sorter){
        this.sorter.moved = 0;
        this.sorter.endMove();          // 2
    }
    if(this.cDim){
        this.posIsLastEl = this.cDim.length!==0 && this.posMethod=='after' && this.posIndex==this.cDim.length;
        this.posTargetEl = (this.cDim.length===0 ? $(this.outsideElem) :
        (!this.posIsLastEl && this.cDim[this.posIndex] ? $(this.cDim[this.posIndex][5]).parent() : $(this.outsideElem) ));
        this.posTargetModel = this.posTargetEl.data("model");
        this.posTargetCollection = this.posTargetEl.data("model-comp");
    }
}
```
>1. **`this.posTargetCollection`** 属性用于存放目标元素集合。
>2. 调用 `sorter.endMove` 方法。

#### 3 - updateSize()

```js
updateSize(top, left, width, height) {
    var u = 'px';
    var ghStl = this.ghost.style;
    var compStl = this.tempComponent.style;
    ghStl.top         = compStl.top         = top    + u;
    ghStl.left        = compStl.left        = left   + u;
    ghStl.width       = compStl.width       = width  + u;
    ghStl[this.hType] = compStl[this.hType] = height + u;
}

```

#### 4 - toggleEvents()

在 `startDraw()` 方法中调用实现**事件绑定**，在 `endDraw` 方法中调用实现**事件移除**。

```js
toggleEvents(enable) {
    var method = enable ? 'on' : 'off';
    this.$wr[method]('mousemove', this.draw);
    this.$wr[method]('mouseup', this.endDraw);
    this.$canvas[method]('mousemove', this.draw);
    $(document)[method]('mouseup', this.endDraw);
    $(document)[method]('keypress', this.rollback);
}
```

## :three: 绘制过程

#### 1 - draw() :key: `event:mousemove` :left_right_arrow:

```js
draw(e) {
    this.isDragged = true;          // 1
    this.updateComponentSize(e);    // 2
}
```
>1. 使能 `this.isDragged` 标志位。 :bulb:
>2. 调用 `updateComponentSize()` 方法，更新新建 DOM 元素大小

#### 2 - updateComponentSize()

在绘制时，更新新建 DOM 元素的大小信息。

```js
updateComponentSize(e) {
    var y = e.pageY + this.frameOff.top;    // 1
    var x = e.pageX + this.frameOff.left;   // 1
    var start = this.startPos;  // 2
    var top = start.top;        // 3
    var left = start.left;      // 4
    var height = y - top;       // 5
    var width = x - left;       // 6
    if (x < left) {             // 7
        left = x;
        width = start.left - x;
    }
    if (y < top) {              // 8
        top = y;
        height = start.top - y;
    }
    this.updateSize(top, left, width, height);  // 9
}
```
>1. 当前光标位置 (x, y) 。
>2. **`this.startPos`** 为开始绘制的位置，即鼠标按下时光标所在位置坐标。 :pushpin:
>3. `top` 为所绘制矩形的左上角纵坐标值。
>4. `left` 为所绘制矩形的左上角横坐标值。
>5. `height` 为所绘制矩形的高度。
>6. `width` 为所绘制矩形的宽度。
>7. 当光标在初始位置的左侧时，矩形的 `left` 值为当前光标横坐标 `x` 值，矩形的 `width` 值为起始位置横坐标 `start.left` 值减去当前光标横坐标 `x` 值。
>8. 当光标位于初始位置上部时，矩形的 `top` 值为当前光标纵坐标 `y` 值，矩形的 `height` 值为起始位置纵坐标 `start.top` 值减去当前光标纵坐标 `y` 值。
>9. 调用 `this.updateSize()` 方法更新大小信息。 


## :four: 绘制结束

#### 1 - endDraw() :key: `event:mouseup` :arrow_up:

```js
endDraw(e) {
    this.toggleEvents();                // 1
    var model = {};                     // 2
    // Only if the mouse was moved
    if(this.isDragged){                             // 3
        this.updateComponentSize(e);                // 4
        this.setRequirements(this.tempComponent);   // 5
        var lp = this.sorter.lastPos;               // 6
        model = this.create(this.sorter.target,     // 7
                this.tempComponent,
                lp.index, lp.method);
        this.sorter.prevTarget = null;      // 8
    }
    this.ghost.style.display = 'none';      // 9
    this.startSelectPosition();             // 10
    this.afterDraw(model);                  // 11
}
```
>1. 撤销相关事件绑定。
>2. `model` 变量用于保存新建的 DOM 元素对象。
>3. 判断 `this.isDragged` 标志位的状态，若为 true 说明光标绘制出了一定大小的矩形，可以新建 DOM 元素。 :bulb:
>4. 更新新建 DOM 元素大小信息。
>5. 对新建 DOM 元素的样式进行进一步配置。
>6. 引用最后的位置。
>7. 调用 `this.create()` 方法新建 DOM 元素对象。
>8. `sorter.prevTarget` 先前元素设为空。
>9. 隐藏 **`this.ghost`** 矩形轮廓。
>10. 重新开始选择插入位置，以新建下一个 DOM 元素。
>11.  调用 **`this.afterDraw()`** 回调函数，对新建 DOM 元素进行后续处理。 :bookmark:




#### 2 - setRequirements()

```js
setRequirements(component) {
    var c = this.config;
    var compStl = component.style;
    // Check min width
    if(compStl.width.replace(/\D/g,'') < c.minComponentW)
        compStl.width = c.minComponentW +'px';
    // Check min height
    if(compStl[this.hType].replace(/\D/g,'') < c.minComponentH)
        compStl[this.hType] = c.minComponentH +'px';
    // Set overflow in case of fixed height
    if(c.newFixedH)
        compStl.overflow = 'auto';
    if(!this.absoluteMode){
        delete compStl.left;
        delete compStl.top;
    }else
        compStl.position = 'absolute';
    var lp = this.sorter.lastPos;
    
    if(this.nearFloat(lp.index, lp.method, this.sorter.lastDims))
        compStl.float = 'left';
    
    if(this.config.firstCentered &&
            this.getCanvasWrapper() == this.sorter.target){
        compStl.margin = '0 auto';
    }
    return component;
}
```

#### 3 - create()

- `target` - 标签元素 DOMComponent 对象，即需要将新建 DOM 元素对象插入此 DOM 对象的集合属性中。
- `component` - 需新建的 DOM 元素对象。
- `index` - 需要插入的位置。
- `method` - 决定插入指定位置原元素对象之前（before）还是之后（after）。

```js
create: function(target, component, index, method, opts) {
    index = method === 'after' ? index + 1 : index;
    var opt = opts || {};
    var $trg = $(target);
    var trgModel = $trg.data('model');
    var trgCollection = $trg.data('collection');
    var droppable = trgModel ? trgModel.get('droppable') : 1;
    opt.at = index;
    if(trgCollection && droppable)
    return trgCollection.add(component, opt);
    else
    console.warn("Invalid target position");
}
```
