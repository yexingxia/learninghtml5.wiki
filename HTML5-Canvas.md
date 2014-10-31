http://diveintohtml5.info/canvas.html  
https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial 
  
http://blog.csdn.net/blue_lg/article/details/6975107
非零弯曲轨则

### create a canvas
```html
<canvas id="b" width="300" height="225"></canvas>
```
> 兼容性：IE<9不支持  
fallback：
```html
<!--
在canvas标签内放描述文字或图片，
不支持canvas的浏览器会直接显示文字或图片，
支持canvas的浏览器会把它忽略
-->
<canvas id="b" width="300" height="225">
    XXXXX XXXX XXXXX
</canvas>
```
```javascript
//from modernizr
tests['canvas'] = function() {
    var elem = document.createElement('canvas');
    return !!(elem.getContext && elem.getContext('2d'));
};
```

### get the canvas
```javascript
var b_canvas = document.getElementById("b");
```

### reset canvas
setting the width or height of a <canvas> element will do the job
```javascript
b_canvas.width = b_canvas.width;
```

### get its drawing context
```javascript
var b_context = b_canvas.getContext("2d");
```
### draw on canvas 

#### Coordinate System
![](https://mdn.mozillademos.org/files/224/Canvas_default_grid.png) 

#### path
* beginPath()   
start a new path
* closePath()   
close a path, will be closed automatically when calling fill() method
* moveTo(x, y)    
moves the pencil to the specified starting point.
* lineTo(x, y)    
draws a line to the specified ending point.    
The starting point is dependent on previously drawn paths, where the end point of the previous path is the starting point for the following. 
  
#### Styles

##### colors

##### Gradients
* linear gradients
createLinearGradient(x0, y0, x1, y1)   
Creates a linear gradient object with a starting point of (x1, y1) and an end point of (x2, y2)
* radial gradient   
IE<9不支持radial gradients   
createRadialGradient(x0, y0, r0, x1, y1, r1)   
Creates a radial gradient. The parameters represent two circles, one with its center at (x1, y1) and a radius of r1, and the other with its center at (x2, y2) with a radius of r2.   

* color stop
gradient.addColorStop(position, color)
position value - [0.0, 1.0]

##### transparency
* globalAlpha = transparencyValue
value - [0.0, 1.0(default)]

##### Line styles
* lineWidth = value(positive integer)      
Sets the widths of lines drawn in the future.   
start point affects width: even width - integer   odd width - x.5    
[why](http://diveintohtml5.info/canvas.html#pixel-madness)   
```javascript
/* draw a 1px vertical line */
// note: get a line of 2px wide
b_context.moveTo(0, 0);
b_context.lineTo(0, 375);
// note: starting from x.5 results in getting a 1px-wide line
b_context.moveTo(0.5, 0);
b_context.lineTo(0.5, 375);
b_context.stroke();
```

* lineCap = type   
Sets the appearance of the ends of lines.   
value - butt(default)/round/square   
![](https://mdn.mozillademos.org/files/236/Canvas_linecap.png)

* lineJoin = type   
Sets the apperance of the "corners" where lines meet.   
value - round/bevel(斜角)/miter(斜切default)   
![](https://mdn.mozillademos.org/files/237/Canvas_linejoin.png)

* miterLimit = value   
Establishes a limit on the miter when two lines join at a sharp angle, to let you control how thick the junction becomes.   
![](https://mdn.mozillademos.org/files/240/Canvas_miterlimit.png)

#### Lines & Shapes

##### fill
* fillStyle   
CSS color, pattern, or gradient, default is solid black   
* fillRect(x, y, width, height)   
draws a rectangle filled with the current fill style   
```javascript
b_context.fillRect(50, 25, 150, 100);
```
* fill()   
fill the path 

##### stroke
* strokeStyle   
CSS color, pattern, or gradient   
* strokeRect(x, y, width, height)   
draws an rectangle with the current stroke style   
* stroke()   
outline the path   
```javascript
/* draw a vertical line */
// note: get a line of 2px wide
b_context.moveTo(0, 0);
b_context.lineTo(0, 375);
// note: starting from x.5 results in getting a 1px-wide line
b_context.moveTo(0.5, 0);
b_context.lineTo(0.5, 375);
b_context.strokeStyle = "#eee";
b_context.stroke();
```
[why](http://diveintohtml5.info/canvas.html#pixel-madness)

##### clear
* clearRect(x, y, width, height)   
clears the pixels in the specified rectangle

#### arc
* arc(x, y, radius, startAngle, endAngle, anticlockwise)   
startAngle and endAngle are measured in radians, convert expression is radians = (Math.PI/180)*degrees

#### curves
* quadraticCurveTo(cp1x, cp1y, x, y)   
x,y - end point   
cp1x, cp1y - control point   
* bezierCurveTo(cp1x, cp1y, cp2x, cp2y, x, y)   
x,y - end point   
cp1x, cp1y - control point 1   
cp2x, cp2y - control point 2   

### Text

#### method
* fillText(text, x, y, maxWidth)   
(x,y) - start point position   
maxWidth - optional, the maximum width to draw   

* strokeText(text, x, y, maxWidth)   
(x,y) - start point position   
maxWidth - optional, the maximum width to draw   

* measureText(text)   
measure the width of text

#### attribute
* font   
same as css font

* textAlign   
value - left/right/center/start(default)/end   
start/end depends on dir==ltr/rtl

* textBaseline   
indicate text baseline   
value - top/middle/bottom/hanging/alphabetic(default)/ideographic   
either hanging or ideographic(表意的) is unsupported, acts just like alphabetic   
![](http://www.whatwg.org/specs/web-apps/current-work/images/baselines.png)   

### images

#### get images
* canvas image source:   
HTMLImageElement - new Image()/img tag 
HTMLVideoElement - the current frame from the video as a image   
HTMLCanvasElement  


> use image from other domain??   
[taint the canvas](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image)

#### draw images
* drawImage(image, dx, dy)  
draw image to coordinates (dx, dy)    

#### scale images
* drawImage(image, dx, dy, dw, dh)   
scale image to dimensions (dw, dh), and draw it to coordinates (dx, dy)

#### slice images   
* drawImage(image, sx, sy, sw, sh, dx, dy, dw, dh)   
clip image to the rectangle (sx, sy, sw, sh), scale it to dimensions (dw, dh), and draw it to coordinates (dx, dy)
sprite image??