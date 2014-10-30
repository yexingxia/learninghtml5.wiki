http://diveintohtml5.info/canvas.html  
https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial

### create a canvas
```html
<canvas id="b" width="300" height="225"></canvas>
```
> 兼容性：IE<=9不支持  
fallback：在canvas标签内放描述文字或图片，不支持canvas的浏览器会直接显示文字或图片，支持canvas的浏览器会把它忽略

### get the canvas
```javascript
var b_canvas = document.getElementById("b");
```
### get its drawing context
```javascript
var b_context = b_canvas.getContext("2d");
```
### draw on canvas 
![](http://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2014/03/1393985491canvas-coordinate-space.png) 
#### rectangle
* fillStyle
CSS color, pattern, or gradient, default is solid black
* fillRect(x, y, width, height)
draws a rectangle filled with the current fill style
```javascript
b_context.fillRect(50, 25, 150, 100);
```
* strokeStyle
CSS color, pattern, or gradient
* strokeRect(x, y, width, height)
draws an rectangle with the current stroke style
* clearRect(x, y, width, height)
clears the pixels in the specified rectangle
#### path
* moveTo(x, y) 
moves the pencil to the specified starting point.
* lineTo(x, y) 
draws a line to the specified ending point.
* stroke()
draw the path
* beginPath()
start a new path

```javascript
/* draw a vertical line */
b_context.moveTo(0, 0);
b_context.lineTo(0, 375);
b_context.strokeStyle = "#eee";
b_context.stroke();
```
### reset canvas
setting the width or height of a <canvas> element will do the job
```javascript
b_canvas.width = b_canvas.width;
```