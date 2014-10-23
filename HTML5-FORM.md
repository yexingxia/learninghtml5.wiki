### progress进度条
 progress:<progress id="W3Cfuns_progress" max="100" value="90" ></progress>
如果设置value长度的话，firefox会有简单的流动动画，IE/chrome无动画。<br>
如果不设置value的话，三个浏览器均会有Loading动画，<br>
### 进图条颜色更改
IE为内联样式<br>
style="color:blue;background-color:red"<br>
chrome/firefox需要伪类<br>
progress::-moz-progress-bar { background: blue; }<br>
progress::-moz-progress-value  { background: red; }<br>
progress::-webkit-progress-bar { background: blue; }<br>
progress::-webkit-progress-value  { background: red; }