http://diveintohtml5.info/canvas.html  
https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial

### create a canvas
```html
<canvas id="b" width="300" height="225"></canvas>
```
### get the canvas
```javascript
var b_canvas = document.getElementById("b");
```
### get its drawing context
```javascript
var b_context = b_canvas.getContext("2d");
```
### draw on canvas  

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

### reset canvas
setting the width or height of a <canvas> element will do the job
```javascript
b_canvas.width = b_canvas.width;
```