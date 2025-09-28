# canvas

### 简介

  **Canvas API** 提供了一个通过[JavaScript](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript) 和 [HTML](https://developer.mozilla.org/zh-CN/docs/Web/HTML)的`<canvas>`元素来绘制图形的方式。它可以用于动画、游戏画面、数据可视化、图片编辑以及实时视频处理等方面。

  Canvas API 主要聚焦于 2D 图形。而同样使用`<canvas>`元素的 [WebGL API](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API) 则用于绘制硬件加速的 2D 和 3D 图形。

  `<canvas>` 标签只有两个属性**——** [`width`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/canvas#attr-width)和[`height`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/canvas#attr-height)。这些都是可选的，并且同样利用 [DOM](https://developer.mozilla.org/zh-CN/docs/Glossary/DOM) [properties](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLCanvasElement) 来设置。当没有设置宽度和高度的时候，canvas 会初始化宽度为 300 像素和高度为 150 像素。`width`和`height`可以使用[CSS](https://developer.mozilla.org/zh-CN/docs/Glossary/CSS)来定义大小，也可以使用JavaScript来定义大小，但在绘制时图像会伸缩以适应它的框架尺寸：如果 CSS 的尺寸与初始画布的比例不一致，它会出现扭曲。

### 替换元素

  当然，现代浏览器中大多数浏览器都支持`<canvas>`元素，但某些浏览器并不支持`<canvas>`元素，为了给不支持`<canvas>`元素的浏览器提醒用户，可以在HTML中设置。

```html
<canvas id="stockGraph" width="150" height="150">
  <p>
    你的浏览器不支持canvas
  </p>
</canvas>

<canvas id="clock" width="150" height="150">
  <img src="images/clock.png" width="150" height="150" alt=""/>
</canvas>
```

  可以使用文本提示或者图片提示用户。

  当然你也可以在JavaScript中检查浏览器对canvas的支持性。

```javascript
const canvas = document.querySelector('canvas');

if (canvas.getContext){
  const ctx = canvas.getContext('2d');
  // drawing code here
} else {
  // canvas-unsupported code here
}
```

### 使用

  首先在HTML文件中声明`<canvas>`元素。

```html
<canvas id="canvas1"></canvas>
```

  在JS文件中获取`<canvas>`元素。

```javascript
const canvas = document.querySelector('canvas');
```

  获取到的canvas元素，可以使用`getContext()`方法获取绘画API。

  如：获取CanvasRenderingContext2D。

```javascript
const canvas = document.querySelector('canvas');
const ctx = canvas.getContext('2d');
```

### CanvasRenderingContext2D

  `<canvas>`元素创造了一个固定大小的画布，它公开了一个或多个**渲染上下文**，其可以用来绘制和处理要展示的内容。

  canvas 起初是空白的。为了展示，首先脚本需要找到渲染上下文，然后在它的上面绘制。[`canvas`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/canvas) 元素有一个叫做 [`getContext()`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLCanvasElement/getContext) 的方法，这个方法是用来获得渲染上下文和它的绘画功能。`getContext()`接受一个参数，即上下文的类型。对于 2D 图像而言，你可以使用 [`CanvasRenderingContext2D`](https://developer.mozilla.org/zh-CN/docs/Web/API/CanvasRenderingContext2D)。

```javascript
const canvas = document.querySelector('canvas');
const ctx = canvas.getContext('2d');
```

  接下来的教程都是基于canvas 2d的教程。

### 属性

#### canvas

  可以通过ctx的canvas属性来获取canvas元素。

```javascript
const ctx = canvas.getContext('2d');
ctx.canvas;
```

  获取的canvas元素是一个反向引用。

```javascript
const canvas = document.querySelector('canvas');

const ctx = canvas.getContext('2d');

// true
console.log(ctx.canvas === canvas);
```

#### direction

  `direction`是Canvas 2D API用来在绘制文本时，描述当前文本方向的属性。

  该属性包括3个值：`ltr`、`rtl`、`inherit`，默认值是 `inherit`。

  `ltr`： 文本方向从左向右。

  `rtl`： 文本方向从右向左。

  `inherit`： 根据情况继承`<canvas>`元素或者 [`Document`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document) 。

```javascript
const canvas = document.querySelector('canvas');

const ctx = canvas.getContext('2d');

ctx.font = '48px serif';
ctx.fillText('Hi!', 150, 50);
ctx.direction = 'rtl';
ctx.fillText('Hi!', 150, 130);
```

  `ctx.fillText()`方法主要是绘制文本。

#### fillStyle

  `fillStyle`是 Canvas 2D API 使用内部方式描述颜色和样式的属性。默认值是 `#000` （黑色）。

  `fillStyle`有三个值：`color`、`gradient`、

* `color`：[`DOMString`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String) 字符串，被转换成 CSS `<color>`颜色值。

  ```javascript
  const ctx = canvas.getContext('2d');
  
  ctx.fillStyle = 'pink';
  ctx.fillStyle = 'rgb(135, 206, 235)';
  ctx.fillStyle = 'rgba(135, 206, 235, .5)';
  ctx.fillStyle = '#87ceeb';
  ctx.fillStyle = '#87ceeb20';
  ctx.fillStyle = 'hsl(197, 71%, 73%)';
  ctx.fillStyle = 'hsla(197, 71%, 73%, .8)';
  ctx.fillStyle = 'hwb(155 54% 8%)';
  ctx.fillStyle = 'hwb(155 54% 8% / 0.8)';
  
  
  ctx.fillText('Hello', 150, 50);
  ```

* `gradient`： [`CanvasGradient`](https://developer.mozilla.org/zh-CN/docs/Web/API/CanvasGradient) 对象（线性渐变或者放射性渐变）。

    创建`CanvasGradient`对象需要用到`createLinearGradient()`方法或`createRadialGradient()`方法。

    `createLinearGradient()`方法创建的是线性渐变。

  ```javascript
  // 创建线性渐变对象
  //contextLinear.createLinearGradient(x0,y0,x1,y1)
  //x0:Number渐变起始点横坐标
  //y0:Number渐变起始点纵坐标
  //x1:Number渐变结束点横坐标
  //y1:Number渐变结束点纵坐标
  const grd = ctx.createLinearGradient(0,0,170,0);
  
  grd.addColorStop(0,"black");
  grd.addColorStop(1,"white");
  
  ctx.fillStyle = grd;
  
  ctx.fillRect(20,20,150,100);
  ```

    `createRadialGradient()`方法创建的是径向渐变。

  ```javascript
  //contextRadial.createRadialGradient(x0, y0, r0, x1, y1, r1);
  //x0:Number起使圆的横坐标
  //y0:Number起使圆的纵坐标
  //r0:Number起使圆的半径
  //x1:Number结束圆的横坐标
  //y1:Number结束圆的纵坐标
  //r1:Number结束圆的半径
  const grd = ctx.createRadialGradient(75,50,5,90,60,100);
  
  grd.addColorStop(0,"red");
  grd.addColorStop(1,"white");
  
  ctx.fillStyle=grd;
  
  ctx.fillRect(10,10,150,100);
  ```

* `pattern`： [`CanvasPattern`](https://developer.mozilla.org/zh-CN/docs/Web/API/CanvasPattern) 对象（可重复图像）。

  ```javascript
  cosnt pattern = contextPattern.createPattern(canvas, 'repeat');
  
  ctx.fillStyle = pattern;
  ctx.fillRect(10, 10, 100, 100);
  ```

#### filter

  `filter`是 Canvas 2D API 提供模糊、灰度等过滤效果的属性。它类似于 CSS [`filter`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/filter) 属性，并且接受与css filter相同的函数。

  除了可以对图片使用filter属性，还可以对文本使用filter属性。

  **多个filter函数用空格隔开**。

  `filter`可接收的值：  `none`, `blur()`, `brightness()`, `contrast()`, `drop-shadow()`, `grayscale()`, `hue-rotate()`, `invert()`, `opacity()`, `saturate()`, `sepia()`, `url()`。

```javascript
const canvas = document.querySelector('canvas');

const ctx = canvas.getContext('2d');

const img = document.querySelector('img');
```

  先获取图片和canvasRenderingContext2D。

* `none`：没有效果

  ```javascript
  ctx.filter = 'none';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `blur(px)`： 给图像设置**高斯模糊**。"radius"一值设定高斯函数的标准差，或者是屏幕上以多少像素融在一起， 所以值越大越模糊；单位是px值；不接收百分比值。

  ```javascript
  ctx.filter = 'blue(10px)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `brightness(%)`：  给图片应用一种**线性乘法**，使其看起来更亮或更暗。如果值是0%，图像会全黑。值是100%，则图像无变化。其他的值对应线性乘数效果。值超过100%也是可以的，图像会比原来更亮。如果没有设定值，默认是1也就是100%。

  ```javascript
  ctx.filter = 'brightness(85%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `contrast(%)`： 调整图像的对比度。值是0%的话，图像会全黑。值是100%，图像不变。值可以超过100%，意味着会运用更低的对比。若没有设置值，默认是1也就是100%。

  ```javascript
  ctx.filter = 'contrast(85%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `drop-shadow(offset-x offset-y blur spread color)`： 给图像设置一个阴影效果。

    阴影设置的值与CSS3中shadow值一致，除了不能设置`inter`。

    `<offset-x>`：必选，设定水平方向距离. 负值会使阴影出现在元素左边。

    `<offset-y>`：必选，设定垂直距离.负值会使阴影出现在元素上方。

    `<blur>`：可选，设置阴影模糊度，不能为负数。

    `<spread>`：可选，设置阴影范围正值会使阴影扩张和变大，负值会是阴影缩小.若未设定，默认是0。

    `<color>`：可选，设置阴影颜色，默认是`transparent`（透明）。

  ```javascript
  ctx.filter = 'drop-shadow(3px 3px 3px hsl(155, 71%, 73%))';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `grayscale(%)`：将图像转换为灰度图像。值定义转换的比例。值为100%则完全转为灰度图像，值为0%图像无变化。值在0%到100%之间，超过100%则为100%，则是效果的线性乘子。若未设置，值默认是0；

  ```javascript
   ctx.filter = 'grayscale(100%)';
  
   ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `hue-rotate(deg)`：给图像应用色相旋转。angle值设定图像会被调整的色环角度值。值为0deg，则图像无变化。若值未设置，默认值是0deg。该值虽然没有最大值，超过360deg的值相当于又绕一圈。

  ```javascript
  ctx.filter = 'hue-rotate(180deg)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `invert(%)`：反转输入图像。值定义转换的比例。100%的价值是完全反转。值为0%则图像无变化。值在0%和100%之间，则是效果的线性乘子。 若值未设置，值默认是0。

  ```javascript
  ctx.filter = 'invert(25%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `opacity(%)`： 设置图像的透明程度。值定义转换的比例。值为0%则是完全透明，值为100%则图像无变化。值在0%和100%之间，则是效果的线性乘子，也相当于图像样本乘以数量。 若值未设置，值默认是1。

  ```javascript
  ctx.filter = 'opacity(25%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `saturate(%)`： 设置图像饱和度。值定义转换的比例。值为0%则是完全不饱和，值为100%则图像无变化。其他值，则是效果的线性乘子。超过100%的值是允许的，则有更高的饱和度。 若值未设置，值默认是1。

  ```javascript
  ctx.filter = 'saturate(125%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `sepia(%)`：将图像转换为深褐色。值定义转换的比例。值为100%则完全是深褐色的，值为0%图像无变化。值在0%到100%之间，则是效果的线性乘子。若未设置，值默认是0；

  ```javascript
  ctx.filter = 'sepia(10%)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `url()`：URL函数接受一个XML文件，该文件设置了 一个SVG滤镜，且可以包含一个锚点来指定一个具体的滤镜元素。

  ```javascript
  ctx.filter = 'url(svg-url#element-id)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `initial`：设置属性为默认值。

  ```javascript
  ctx.filter = 'url(initial)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

* `inherit`：从父元素继承该属性。

  ```javascript
  ctx.filter = 'url(inherit)';
  
  ctx.drawImage(img, 0, 0, img.width / 2, img.height / 2);
  ```

#### font

  `font`是 Canvas 2D API 描述绘制文字时，当前字体样式的属性。使用和 [CSS font](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font) 规范相同的字符串值，默认字体是 10px sans-serif。

```javascript
ctx.font = "bold 48px serif";

ctx.strokeText("Hello world", 50, 100);
```

#### fontKerning

  `fontKerning`：返回或字体间距信息。

  该属性可以设置三个值：`auto`，`normal`，`none`。

```javascript
// Default (auto)
ctx.fillText(`AVA Ta We (default: ${ctx.fontKerning})`, 5, 30);

// Font kerning: normal
ctx.fontKerning = "normal";
ctx.fillText(`AVA Ta We (${ctx.fontKerning})`, 5, 70);

// Font kerning: none
ctx.fontKerning = "none";
ctx.fillText(`AVA Ta We (${ctx.fontKerning})`, 5, 110);
```

#### fontStretch

  `fontStretch`用于横向放宽或收窄字体。

  需要字体是可以变宽的字体。

  `fontStretch`可以设置的值：`ultra-condensed`, `extra-condensed`, `condensed`, `semi-condensed`, `normal` (default), `semi-expanded`, `expanded`, `extra-expanded`, `ultra-expanded`。

  首先加载变宽字体

```javascript
const fontFile = new FontFace(
    "Inconsolata",
    'url(https://fonts.gstatic.com/s/inconsolata/v31/QlddNThLqRwH-OJ1UHjlKENVzlm-WkL3GZQmAwPyya15.woff2) format("woff2")',
      { stretch: "50% 200%" }
    );

document.fonts.add(fontFile);
```

  在字体加载完成时使用

```javascript
document.fonts.load("30px Inconsolata").then(
	() => {
    // do someing
  }
)
```

  使用变宽字体。

```javascript
 document.fonts.load("30px Inconsolata").then(
  () => {
    ctx.font = "30px 'Inconsolata'";
    // Default (normal)
    ctx.fillText(`Hello world (default: ${ctx.fontStretch})`, 5, 20);

    ctx.fontStretch = "ultra-condensed";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 50);

    ctx.fontStretch = "extra-condensed";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 80);

    ctx.fontStretch = "condensed";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 110);

    ctx.fontStretch = "semi-condensed";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 140);

    ctx.fontStretch = "extra-condensed";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 170);

    ctx.fontStretch = "semi-expanded";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 200);

    ctx.fontStretch = "expanded";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 230);

    ctx.fontStretch = "extra-expanded";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 260);

    ctx.fontStretch = "ultra-expanded";
    ctx.fillText(`Hello world (${ctx.fontStretch})`, 5, 290);
  },
  (err) => {
    console.error(err);
  }
); 
```

#### fontVariantCaps

  `fontVariantCaps`按一定规则转变字体大小写。

  `fontVariantCaps`可以设置的值为：`normal` (default)、`small-caps`、`all-small-caps`、`petite-caps`、`all-petite-caps`、`unicase`、`titling-caps`。

* `normal`： 默认值，表示不转变大小写。

* `small-caps`： 用小型大写字母显示小写字母（OpenType 特性`smcp`）。小型大写字母是小写字母大小的大写字母，通常比 x 高度高 30%，或者是大写字母高度的 70%。

  ```javascript
  ctx.fontVariantCaps = 'small-caps';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 50);
  ```

* `all-small-caps`： 大写字母和小写字母都显示为小型大写字母（OpenType 特性`c2sc`、`smcp`）。

  ```javascript
  ctx.fontVariantCaps = 'all-small-caps';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 80);
  ```

* `petite-caps`：用短身（petite）大写字母显示小写字母（OpenType 特性`pcap`）。短身大写字母的高度等于 x 高度。

  ```javascript
  ctx.fontVariantCaps = 'petite-caps';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 110);
  ```

* `all-petite-caps`： 大写字母和小写字母都显示为短身（petite）大写字母（OpenType 特性`c2pc`、`pcap`）。

  ```javascript
  ctx.fontVariantCaps = 'all-petite-caps';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 140);
  ```

* `unicase`： 大写字母转换为**小型大写字母**与小写字母混合显示（OpenType 特性`unic`）。

  ```javascript
  ctx.fontVariantCaps = 'unicase';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 170);
  ```

* `titling-caps`： 用标题大写字母显示小写字母（OpenType 特性`titl`）。

  ```javascript
  ctx.fontVariantCaps = 'titling-caps';
  
  ctx.fillText(`Hello world (${ctx.fontVariantCaps})`, 5, 200);
  ```

  如果字体不支持`small-caps`，UA 需要用大写字母合成。如果字体不支持`petite-caps`，则`petite-caps`和`all-petite-caps`相当于指定`small-caps`和`all-small-caps`。如果字体不支持`unicase`，则该属性就像`small-caps`只应用给大写字母。如果字体本身不支持`titling-caps`，则视觉上无变化。对于不区分大小的文字，`small-caps`、`all-small-caps`、`petite-caps`、`all-petite-caps`和`unicase`视觉上无变化。

  在模拟小型大写字母时，结果必须与`text-transform`属性的结果保持一致。

#### globalAlpha

  `globalAlpha`指定图形、文本等元素到 canvas 上的透明度。

```javascript
ctx.globalAlpha = 0.5;

ctx.fillStyle = 'blue';
ctx.fillRect(10, 10, 100, 100);

ctx.fillStyle = 'red';
ctx.fillRect(50, 50, 100, 100);
```

#### globalCompositeOperation

  `globalCompositeOperation`设置绘制新图形时所用的合成操作类型。

  也就是源图像（新出现在canvas的图像）与目标图像（原来存在的图像）如何绘制。

  `globalCompositeOperation`可以设置的值为`source-over`(default)、`source-in`、`source-out`、`source-atop`、`destination-over`、`destination-in`、`destination-out`、`destination-atop`、`lighter`、`copy`、`xor`、`screen`、`overlay`、`darken`、`lighten`、`color-dodge`、`color-burn`、`hard-light`、`soft-light`、`difference`、`exclusion`、`hue`、`saturation`、`color`、`luminosity`。

![img](D:/typora复制的图片/canvas_porterduff_2.png)

| 值               | 描述                                                         |
| :--------------- | :----------------------------------------------------------- |
| source-over      | 默认。在目标图像上显示源图像。                               |
| source-atop      | 在目标图像顶部显示源图像。源图像位于目标图像之外的部分是不可见的。 |
| source-in        | 在目标图像中显示源图像。只有目标图像内的源图像部分会显示，目标图像是透明的。 |
| source-out       | 在目标图像之外显示源图像。只会显示目标图像之外源图像部分，目标图像是透明的。 |
| destination-over | 在源图像上方显示目标图像。                                   |
| destination-atop | 在源图像顶部显示目标图像。源图像之外的目标图像部分不会被显示。 |
| destination-in   | 在源图像中显示目标图像。只有源图像内的目标图像部分会被显示，源图像是透明的。 |
| destination-out  | 在源图像外显示目标图像。只有源图像外的目标图像部分会被显示，源图像是透明的。 |
| lighter          | 显示源图像 + 目标图像。                                      |
| copy             | 显示源图像。忽略目标图像。                                   |
| xor              | 使用异或操作对源图像与目标图像进行组合。                     |

```javascript
ctx.globalCompositeOperation = "xor";

ctx.fillStyle = "blue";
ctx.fillRect(10, 10, 100, 100);

ctx.fillStyle = "red";
ctx.fillRect(50, 50, 100, 100);
```

#### imageSmoothingEnabled

  `imageSmoothingEnabled`决定了是否对缩放的图像进行平滑处理（真，默认）或不平滑处理（假）。在获取imageSmoothingEnabled属性时，会返回它最后被设置的值。

   默认值为false。

```javascript
const img = new Image();
img.src = 'https://interactive-examples.mdn.mozilla.net/media/examples/star.png';
img.onload = () => {
  const w = img.width,
        h = img.height;

  ctx.fillText('Source', w * .5, 20);
  ctx.drawImage(img, 0, 24, w, h);

  ctx.fillText('Smoothing = TRUE', w * 2.5, 20);
  ctx.imageSmoothingEnabled = true;
  ctx.drawImage(img, w, 24, w * 3, h * 3);

  ctx.fillText('Smoothing = FALSE', w * 5.5, 20);
  ctx.imageSmoothingEnabled = false;
  ctx.drawImage(img, w * 4, 24, w * 3, h * 3);
};
```

#### imageSmoothingQuality

  `imageSmoothingQuality`可以让你设置图像平滑的质量。

  `imageSmoothingQuality`可以设置3个值：`low`、`medium`、`high`。

  最高的质量为`high`。

```javascript
let img = new Image();
img.src = "canvas_createpattern.png";
img.onload = () => {
  ctx.imageSmoothingQuality = "low";
  ctx.drawImage(img, 0, 0, 300, 150);
};
```

#### letterSpacing

  `letterSpacing`指定了绘制文本时字母之间的间距。

  对应于css的 `letter-spacing` 属性。

```javascript
ctx.letterSpacing = "10px";

ctx.fillText(`Hello world (${ctx.letterSpacing})`, 10, 90);


ctx.letterSpacing = "20px";

ctx.fillText(`Hello world (${ctx.letterSpacing})`, 10, 140);
```

#### lineCap

  `lineCap`设置或返回线条的结束端点样式

  可以设置的值有：`butt`、`round`、`square`。

| 值     | 描述                                   |
| ------ | -------------------------------------- |
| butt   | 默认。向线条的每个末端添加平直的边缘。 |
| round  | 向线条的每个末端添加圆形线帽。         |
| square | 向线条的每个末端添加正方形线帽。       |

```javascript
ctx.beginPath();

ctx.lineCap="round";

ctx.moveTo(20,20);
ctx.lineTo(20,200);

ctx.stroke();
```

#### lineDashOffset

  指定虚线偏移量。默认值为0。

```javascript
ctx.lineDashOffset = 4;
ctx.moveTo(0, 100);
ctx.lineTo(300, 100);
```

#### lineJoin

  `lineJoin`设置两条线连接处相交的形状。

| 值    | 描述                                                   |
| :---- | :----------------------------------------------------- |
| bevel | 末端为突出的矩形，矩形宽度不变，高度为线条宽度的一半。 |
| round | 创建圆角。                                             |
| miter | 默认值，末端为矩形                                     |

```javascript
ctx.lineWidth = 20;
ctx.lineJoin = "round";
ctx.beginPath();
ctx.moveTo(20, 20);
ctx.lineTo(190, 100);
ctx.lineTo(280, 20);
ctx.lineTo(280, 150);
ctx.stroke();
```

#### lineWidth

  `lineWidth`设置绘制线条的宽度。以坐标空间单位指定线宽的数字。零、负数、[`Infinity`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Infinity)和[`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)值将被忽略。

```javascript
ctx.lineWidth = 15;

ctx.beginPath();
ctx.moveTo(20, 20);
ctx.lineTo(130, 130);
ctx.stroke();
```

#### miterLimit

  `miterLimit`指定交点菱形的长度，默认为10。该属性只在`lineJoin`属性的值等于`miter`时有效。

```javascript
ctx.miterLimit = 15;

ctx.moveTo(100, 100);
ctx.lineTo(200, 200);
ctx.lineTo(100, 200);
```

#### shadowBlur

  `shadowBlur`用于绘制阴影的模糊度，其中`0`表示没有模糊，较大的数字表示越来越模糊。该值不对应像素数，不受当前变换矩阵的影响。默认值为`0`。负数、[`Infinity`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Infinity)和[`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)值被忽略。

```javascript
// 由于阴影颜色默认是 fully-transparent black ，得先修改阴影颜色才能看到阴影
ctx.shadowColor = "red";
ctx.shadowBlur = 15;

ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 100);
```

#### shadowColor

  `shadowColor`指定阴影的颜色，默认值是fully-transparent black。阴影的渲染不透明度会受到 [`fillStyle`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle)填充时颜色的不透明度和描边时颜色的不透明度的影响[`strokeStyle`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/strokeStyle)。

```javascript
ctx.shadowColor = "black";
ctx.shadowBlur = 15;

ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 100);
```

#### shadowOffsetX

  ·`shadowOffsetX`设置阴影的水平位移，正值在右边，负值在左边。默认值为`0`（无水平偏移）。[`Infinity`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Infinity)和[`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)值被忽略。

```javascript
ctx.shadowColor = "red";
ctx.shadowOffsetX = 25;
ctx.shadowBlur = 10;

ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 100);
```

#### shadowOffsetY

  `shadowOffsetY`设置阴影的垂直位移，正值在下边，负值在上边。默认值为`0`（无垂直偏移）。[`Infinity`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Infinity)和[`NaN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/NaN)值被忽略。

```javascript
ctx.shadowColor = "red";
ctx.shadowOffsetY = 25;
ctx.shadowBlur = 10;

ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 80)
```

#### strokeStyle

  `strokeStyle`设置或返回用于笔触的颜色、渐变或模式。

  `strokeStyle`可以设置的值`color`、`gradient`、`pattern`。

  `color`：与 css 的 color 属性一样。

  `gradient`：一个[`CanvasGradient`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasGradient)对象。

  `pattern`： 一个[`CanvasPattern`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasPattern)对象（一个重复的图像）。

```javascript
ctx.strokeStyle = "blue";

ctx.strokeRect(10, 10, 100, 100);
```

#### textAlign

  `textAlign`指定绘制文本时使用的当前文本对齐方式。

  `left`：文本向左对齐。

  `right`：文本向右对齐。

  `center`：文本居中对齐。

  `start`：文本开始位置。

  `end`：文本结束位置。

```javascript
ctx.textAlign = 'left';
ctx.fillText('left-aligned', 150, 40);

ctx.textAlign = 'center';
ctx.fillText('center-aligned', 150, 85);

ctx.textAlign = 'right';
ctx.fillText('right-aligned', 150, 130);
```

#### textBaseline

  `textBaseline`设置或返回在绘制文本时使用的当前文本基线。

  可以设置的值：

  `top`：文本基线是 em 正方形的顶部。

  `hanging`：文本基线是悬挂基线。（由藏文和其他印度文字使用。）

  `middle`： 文本基线是 em 正方形的中间。

  `alphabetic`： 文本基线是正常的字母基线。默认值。

  `ideographic`： 文本基线是表意基线；这是字符主体的底部，如果字符主体突出到字母基线下方。（用于中文、日文和韩文脚本。）

  `bottom`： 文本基线是 em 方框的底端。

```javascript
ctx.textBaseline="top";
ctx.fillText("Top",5,100);

ctx.textBaseline="bottom";
ctx.fillText("Bottom",50,100);

ctx.textBaseline="middle";
ctx.fillText("Middle",120,100);

ctx.textBaseline="alphabetic";
ctx.fillText("Alphabetic",190,100);

ctx.textBaseline="hanging";
ctx.fillText("Hanging",290,100);
```

#### textRendering

  `textRendering`告诉渲染引擎工作时如何优化显示文本。 浏览器会在渲染速度、易读性（清晰度）和几何精度方面做一个权衡。

  `textRendering`可以设置的值：`auto`、`optimizeSpeed`、`optimizeLegibility`、`geometricPrecision`。

  `auto`：表示浏览器自己判断文字渲染时是速度优先、可读性优先还是几何精度优先。

  `optimizeSpeed`：表示浏览器渲染文本的时候是速度优先，这个属性值会禁用文字的自动字距调整和字符相连特性。

  `optimizeLegibility`：表示浏览器渲染文本的时候是可读性优先，这个属性值会启用文字的自动字距调整和文字相连特性。

  `geometricPrecision`：表示浏览器渲染文本的时候是几何精度优先,可以用于字距的非线性调整和小数像素的精确渲染。

```javascript
// Default (auto)
ctx.fillText(`Hello world (default: ${ctx.textRendering})`, 5, 20);

// Text rendering: optimizeSpeed
ctx.textRendering = 'optimizeSpeed';
ctx.fillText(`Hello world (${ctx.textRendering})`, 5, 50);

// Text rendering: optimizeLegibility
ctx.textRendering = 'optimizeLegibility';
ctx.fillText(`Hello world (${ctx.textRendering})`, 5, 80);

// Text rendering: geometricPrecision
ctx.textRendering = 'geometricPrecision';
ctx.fillText(`Hello world (${ctx.textRendering})`, 5, 110);
```

#### wordSpacing

  `wordSpacing`指定绘制文本时单词之间的间距，默认值为`0px`。

```javascript
// Default word spacing
ctx.fillText(`Hello world (default: ${ctx.wordSpacing})`, 10, 40);

// Custom word spacing: 10px
ctx.wordSpacing = "10px";
ctx.fillText(`Hello world (${ctx.wordSpacing})`, 10, 90);

// Custom word spacing: 30px
ctx.wordSpacing = "30px";
ctx.fillText(`Hello world (${ctx.wordSpacing})`, 10, 140);
```

### 方法

#### arc

  创建弧/曲线（用于创建圆形或部分圆）。

  语法：

```javascript
ctx.arc(x,y,r,sAngle,eAngle,counterclockwise);
```

  参数描述：

| 参数               | 描述                                                         |
| :----------------- | :----------------------------------------------------------- |
| *x*                | 圆的中心的 x 坐标。                                          |
| *y*                | 圆的中心的 y 坐标。                                          |
| *r*                | 圆的半径。                                                   |
| *sAngle*           | 起始角，以弧度计。（弧的圆形的三点钟位置是 0 度）。          |
| *eAngle*           | 结束角，以弧度计。                                           |
| *counterclockwise* | 可选。规定应该逆时针还是顺时针绘图。False = 顺时针，true = 逆时针。 |

  示例：

```javascript
ctx.arc(100,75,50,0,2*Math.PI);

ctx.stroke();
```

**绘制圆时，需要使用stroke()方法或者fill()方法**。

#### arcTo

  `arcTo() `方法需要给出两个点的坐标，当前点与第一个点形成一条直线，第一个点与第二个点形成另一条直线，然后画出与这两根直线相切的弧线。

   语法：

```javascript
ctx.arcTo(x1, y1, x2, y2, radius);
```

   参数描述：

| 参数 | 描述              |
| :--- | :---------------- |
| *x1* | 弧的起点的 x 坐标 |
| *y1* | 弧的起点的 y 坐标 |
| *x2* | 弧的终点的 x 坐标 |
| *y2* | 弧的终点的 y 坐标 |
| *r*  | 弧的半径          |

  示例：

```javascript
ctx.moveTo(0, 0);
ctx.arcTo(50, 50, 100, 0, 25);
ctx.lineTo(100, 0);
```

  `arcTo()`有5个参数，前两个参数是第一个点的坐标，第三个参数和第四个参数是第二个点的坐标，第五个参数是半径。然后，`(0, 0)`与`(50, 50)`形成一条直线，然后`(50, 50)`与`(100, 0)`形成第二条直线。弧线就是与这两根直线相切的部分。

#### beginPath

  `beginPath()`开始绘制一条新的路径。

  语法：

```javascript
ctx.beginPath();
```

  示例：

```javascript
// First path
ctx.beginPath();
ctx.strokeStyle = 'blue';
ctx.moveTo(20, 20);
ctx.lineTo(200, 20);
ctx.stroke();

// Second path
ctx.beginPath();
ctx.strokeStyle = 'green';
ctx.moveTo(20, 20);
ctx.lineTo(120, 120);
ctx.stroke();
```

#### bezierCurveTo

  bezierCurveTo() 方法通过使用表示三次贝塞尔曲线的指定控制点，向当前路径添加一个点。

  三次贝塞尔曲线需要三个点。前两个点是用于三次贝塞尔计算中的控制点，第三个点是曲线的结束点。曲线的开始点是当前路径中最后一个点。如果路径不存在，那么请使用 [beginPath()](https://www.w3school.com.cn/tags/canvas_beginpath.asp) 和 [moveTo()](https://www.w3school.com.cn/tags/canvas_moveto.asp) 方法来定义开始点。

  语法：

```javascript
ctx.bezierCurveTo(cp1x,cp1y,cp2x,cp2y,x,y);
```

- 开始点：moveTo(`20`,`20`)
- 控制点 1：bezierCurveTo(`20`,`100`,200,100,200,20)
- 控制点 2：bezierCurveTo(20,100,`200`,`100`,200,20)
- 结束点：bezierCurveTo(20,100,200,100,`200`,`20`)

  参数描述：

| 参数   | 描述                        |
| :----- | :-------------------------- |
| *cp1x* | 第一个贝塞尔控制点的 x 坐标 |
| *cp1y* | 第一个贝塞尔控制点的 y 坐标 |
| *cp2x* | 第二个贝塞尔控制点的 x 坐标 |
| *cp2y* | 第二个贝塞尔控制点的 y 坐标 |
| *x*    | 结束点的 x 坐标             |
| *y*    | 结束点的 y 坐标             |

  示例：

```javascript
// Define the points as {x, y}
let start = { x: 50,    y: 20  };
let cp1 =   { x: 230,   y: 30  };
let cp2 =   { x: 150,   y: 80  };
let end =   { x: 250,   y: 100 };

// Cubic Bézier curve
ctx.beginPath();
ctx.moveTo(start.x, start.y);
ctx.bezierCurveTo(cp1.x, cp1.y, cp2.x, cp2.y, end.x, end.y);
ctx.stroke();

// Start and end points
ctx.fillStyle = 'blue';
ctx.beginPath();
ctx.arc(start.x, start.y, 5, 0, 2 * Math.PI);  // Start point
ctx.arc(end.x, end.y, 5, 0, 2 * Math.PI);      // End point
ctx.fill();

// Control points
ctx.fillStyle = 'red';
ctx.beginPath();
ctx.arc(cp1.x, cp1.y, 5, 0, 2 * Math.PI);  // Control point one
ctx.arc(cp2.x, cp2.y, 5, 0, 2 * Math.PI);  // Control point two
ctx.fill();
```

  示例2：

```javascript
ctx.moveTo(20,20);

ctx.bezierCurveTo(20,100,200,100,200,20);
```

#### clearRect

  `clearRect()`在给定区域清除像素（将矩形区域中的像素设置为透明黑色 ( `rgba(0,0,0,0)`)）。

  语法：

```javascript
ctx.clearRect(x, y, width, height);
```

  参数描述：

| 参数     | 描述                         |
| :------- | :--------------------------- |
| *x*      | 要清除的矩形左上角的 x 坐标  |
| *y*      | 要清除的矩形左上角的 y 坐标  |
| *width*  | 要清除的矩形的宽度，以像素计 |
| *height* | 要清除的矩形的高度，以像素计 |

#### clip

  clip() 方法从原始画布中剪切任意形状和尺寸。

  注意：一旦剪切了某个区域，则所有之后的绘图都会被限制在被剪切的区域内（不能访问画布上的其他区域）。您也可以在使用 clip() 方法前通过使用 save() 方法对当前画布区域进行保存，并在以后的任意时间对其进行恢复（通过 restore() 方法）。

  语法：

```javascript
clip([[path], fillRule]);
```

  `fillRule`： 确定一个点是否在剪裁区域内或外的算法。

​           `nonzero`：The non-zero winding rule. Default rule.

​           `evenodd`：The even-odd winding rule.

  `path`： 使用`Path2D`生成的对象。

  示例：

```javascript
// Create clipping path
let region = new Path2D();
region.rect(80, 10, 20, 130);
region.rect(40, 50, 100, 50);
ctx.clip(region, "evenodd");

// Draw stuff that gets clipped
ctx.fillStyle = 'blue';
ctx.fillRect(0, 0, canvas.width, canvas.height);
```

#### closePath

  `closePath()`：结束路径，返回到当前路径的起始点，会从当前点到起始点绘制一条直线。如果图形已经封闭，或者只有一个点，那么此方法不会产生任何效果。

  示例：

```javascript
ctx.beginPath();
ctx.moveTo(20,20);
ctx.lineTo(20,100);
ctx.lineTo(70,100);
ctx.closePath();
```

#### createConicGradient

  `createConicGradient()`在给定坐标点周围创建渐变。

  语法：

```javascript
ctx.createRadialGradient(x0, y0, r0, x1, y1, r1)
```

  参数描述：

| 参数       | 描述                                                         |
| :--------- | :----------------------------------------------------------- |
| startAngle | 开始渐变的角度，以弧度为单位。角度测量从中心垂直上方开始，然后顺时针移动。 |
| *x*        | 渐变的开始圆的 x 坐标                                        |
| *y*        | 渐变的开始圆的 y 坐标                                        |

  `createConicGradient()`方法接受3个参数，`x`和`y`是渐变起始的圆的圆心坐标，`startAngle`是开始渐变的角度。

```javascript
const gradient = ctx.createConicGradient(0, 100, 100);

// Add five color stops
gradient.addColorStop(0, "red");
gradient.addColorStop(0.25, "orange");
gradient.addColorStop(0.5, "yellow");
gradient.addColorStop(0.75, "green");
gradient.addColorStop(1, "blue");

// Set the fill style and draw a rectangle
ctx.fillStyle = gradient;
ctx.fillRect(20, 20, 200, 200);
```

  需要使用`addColorStop()`方法添加颜色样式。

#### createImageData

  创建一个空白的`ImageData`对象，新对象的默认像素值 transparent black。创建的数组长度相当于width * height * 4。

  语法：

```javascript
// 指定的尺寸（以像素计）创建新的 ImageData 对象
createImageData(width, height);

// 创建与指定的另一个 ImageData 对象尺寸相同的新 ImageData 对象（不会复制图像数据）：
createImageData(imagedata);
```

  参数描述：

| 参数        | 描述                             |
| :---------- | :------------------------------- |
| *width*     | ImageData 对象的宽度，以像素计。 |
| *height*    | ImageData 对象的高度，以像素计。 |
| *imageData* | 另一个 ImageData 对象。          |

  示例：

```javascript
const imageData = ctx.createImageData(100, 50);
```

#### createLinearGradient

  `createLinearGradient`创建一个线性渐变。

  请使用该对象作为 [strokeStyle](https://www.w3school.com.cn/tags/canvas_strokestyle.asp) 或 [fillStyle](https://www.w3school.com.cn/tags/canvas_fillstyle.asp) 属性的值。

  请使用 [addColorStop()](https://www.w3school.com.cn/tags/canvas_addcolorstop.asp) 方法规定不同的颜色，以及在 gradient 对象中的何处定位颜色。

  `ctx.createLinearGradient(x0, y0, x1, y1)`方法接受四个参数：`x0`和`y0`是起点的横坐标和纵坐标，`x1`和`y1`是终点的横坐标和纵坐标。通过不同的坐标值，可以生成从上至下、从左到右的渐变等等。

  该方法的返回值是一个`CanvasGradient`对象，该对象只有一个`addColorStop()`方向，用来指定渐变点的颜色。`addColorStop()`方法接受两个参数，第一个参数是0到1之间的一个位置量，0表示起点，1表示终点，第二个参数是一个字符串，表示 CSS 颜色。

  语法：

```javascript
createLinearGradient(x0, y0, x1, y1)
```

  参数描述：

| 参数 | 描述                |
| :--- | :------------------ |
| *x0* | 渐变开始点的 x 坐标 |
| *y0* | 渐变开始点的 y 坐标 |
| *x1* | 渐变结束点的 x 坐标 |
| *y1* | 渐变结束点的 y 坐标 |

  示例：

```javascript
gradient.addColorStop(0, "green");
gradient.addColorStop(0.5, "cyan");
gradient.addColorStop(1, "green");

// Set the fill style and draw a rectangle
ctx.fillStyle = gradient;
ctx.fillRect(20, 20, 200, 100);
```

#### createPattern

  `createPattern()`方法定义一个图像填充样式，在指定方向上不断重复该图像，填充指定的区域。

  语法：

```javascript
ctx.createPattern(image, repetition);
```

  该方法接受两个参数，第一个参数是图像数据，它可以是`<img>`元素，也可以是另一个`<canvas>`元素，或者一个表示图像的 Blob 对象。

- `HTMLImageElement`
- `SVGImageElement`
- `HTMLCanvasElement`
- `ImageBitmap`
- `OffscreenCanvas`
- `VideoFrame`

  第二个参数是一个字符串，有四个可能的值，分别是`repeat`（双向重复）、`repeat-x`(水平重复)、`repeat-y`(垂直重复)、`no-repeat`(不重复)。如果第二个参数是空字符串或`null`，则等同于`null`。

  该方法的返回值是一个`CanvasPattern`对象。此方法不会直接在画布上绘制任何内容。它创建的图案必须分配给`fillStyle`或`strokeStyle`。

  示例：

```javascript
const img = new Image();
img.src = "canvas_createpattern.png";
img.onload = () => {
  const pattern = ctx.createPattern(img, "repeat");
  ctx.fillStyle = pattern;
  ctx.fillRect(0, 0, 300, 300);
};
```

#### createRadialGradient

  `createRadialGradient()`创建一个圆形渐变。

  语法：

```javascript
ctx.createRadialGradient(x0, y0, r0, x1, y1, r1)
```

  参数描述：

| 参数 | 描述                  |
| :--- | :-------------------- |
| *x0* | 渐变的开始圆的 x 坐标 |
| *y0* | 渐变的开始圆的 y 坐标 |
| *r0* | 开始圆的半径          |
| *x1* | 渐变的结束圆的 x 坐标 |
| *y1* | 渐变的结束圆的 y 坐标 |
| *r1* | 结束圆的半径          |

  `createRadialGradient()`方法接受六个参数，`x0`和`y0`是渐变起始的圆的圆心坐标，`r0`是起始圆的半径，`x1`和`y1`是渐变终止的圆的圆心坐标，`r1`是终止圆的半径。

```javascript
const gradient = ctx.createRadialGradient(100, 100, 50, 100, 100, 100);

gradient.addColorStop(0, 'white');
gradient.addColorStop(1, 'green');

ctx.fillStyle = gradient;
ctx.fillRect(0, 0, 200, 200);
```

  需要使用`addColorStop()`方法添加颜色样式。

#### drawFocusIfNeeded

  `drawFocusIfNeeded()`会围绕当前或给定路径绘制焦点环。

  需要该元素被canvas元素包裹，且必须有focus事件。

  语法：

```javascript
ctx.drawFocusIfNeeded(element);

ctx.drawFocusIfNeeded(path, element);
```

  参数描述：

  `element`：需要有focus事件的元素。

  `path`： Path2D对象。

  示例：

```html
  <canvas id="canvas1" width="600" height="300">
    <button></button>
  </canvas>
```

```javascript
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
const button1 = document.getElementById('button1');
const button2 = document.getElementById('button2');

document.addEventListener('focus', redraw, true);
document.addEventListener('blur', redraw, true);
canvas.addEventListener('click', handleClick, false);
redraw();

function redraw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  drawButton(button1, 20, 20);
  drawButton(button2, 20, 80);
}

function handleClick(e) {
  // Calculate click coordinates
  const x = e.clientX - canvas.offsetLeft;
  const y = e.clientY - canvas.offsetTop;

  // Focus button1, if appropriate
  drawButton(button1, 20, 20);
  if (ctx.isPointInPath(x, y)) {
    button1.focus();
  }

  // Focus button2, if appropriate
  drawButton(button2, 20, 80);
  if (ctx.isPointInPath(x, y)) {
    button2.focus();
  }
}

function drawButton(el, x, y) {
  const active = document.activeElement === el;
  const width = 150;
  const height = 40;

  // Button background
  ctx.fillStyle = active ? 'pink' : 'lightgray';
  ctx.fillRect(x, y, width, height);

  // Button text
  ctx.font = '15px sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillStyle = active ? 'blue' : 'black';
  ctx.fillText(el.textContent, x + width / 2, y + height / 2);

  // Define clickable area
  ctx.beginPath();
  ctx.rect(x, y, width, height);

  // Draw focus ring, if appropriate
  ctx.drawFocusIfNeeded(el);
}
```

#### drawImage

  `drawImage()`方法允许将图像文件写入画布，做法是读取图片后，使用`drawImage()`方法将这张图片放上画布。

  语法：

```javascript
ctx.drawImage(image, dx, dy);
ctx.drawImage(image, dx, dy, dWidth, dHeight);
ctx.drawImage(image, sx, sy, sWidth, sHeight, dx, dy, dWidth, dHeight);
```

  参数描述：

- image：图像元素
- sx：图像内部的横坐标，用于映射到画布的放置点上。
- sy：图像内部的纵坐标，用于映射到画布的放置点上。
- sWidth：图像在画布上的宽度，会产生缩放效果。如果未指定，则图像不会缩放，按照实际大小占据画布的宽度。
- sHeight：图像在画布上的高度，会产生缩放效果。如果未指定，则图像不会缩放，按照实际大小占据画布的高度。
- dx：在画布上放置图像的 x 坐标位置。
- dy：在画布上放置图像的 y 坐标位置。
- dWidth：图像在画布内部的宽度，会产生缩放效果。
- dHeight：图像在画布内部的高度，会产生缩放效果。

  示例：

```javascript
const image = document.getElementById("source");

image.addEventListener("load", (e) => {
  ctx.drawImage(image, 33, 71, 104, 124, 21, 20, 87, 104);
});
```

#### ellipse

  `ellipse()`方法创建一个椭圆弧 `(x, y)`，其半径为`radiusX`和`radiusY`。路径从 开始`startAngle`并在 结束`endAngle`，并按照 给定的方向行进`counterclockwise`（默认为顺时针）。

  语法：

```javascript
ellipse(x, y, radiusX, radiusY, rotation, startAngle, endAngle);

ellipse(x, y, radiusX, radiusY, rotation, startAngle, endAngle, counterclockwise);
```

  参数描述：

  `x`：椭圆中心的 x 轴（水平）坐标。

  `y`：椭圆中心的 y 轴（垂直）坐标。

  `redisuX`：椭圆的长轴半径。必须是非负数。

  `radiusY`：椭圆的短轴半径。必须是非负数。

  `rotation`：椭圆的旋转，以弧度表示（比如旋转90°，则是`Math.PI / 2`）。

  `startAngle`：椭圆开始的角度，从正 x 轴顺时针测量，以弧度表示。

  `endAngle`：椭圆结束的角度，从正 x 轴顺时针测量，以弧度表示。

  `counterclockwise`：一个可选的布尔值，如果`true`，则逆时针（逆时针）绘制椭圆。默认值为`false` （顺时针）。

  示例：

```javascript
ctx.ellipse(100, 100, 50, 75, Math.PI / 4, 0, 2 * Math.PI);

ctx.stroke();
```

  **该方法需要使用stroke()方法，或者是fill()方法才能在canvas中显示图形**。

#### fill

  `fill()`方法填充当前图形或给定路径。

  语法：

```javascript
fill()
fill(path)
fill(fillRule)
fill(path, fillRule)
```

  参数描述：

  `fillRule`：确定一个点是在填充区域之内还是之外的算法。

​         `nonzero`： [non-zero winding rule](https://en.wikipedia.org/wiki/Nonzero-rule)默认规则。

​         `evenodd`：[even-odd winding rule](https://en.wikipedia.org/wiki/Even–odd_rule)。

  `path`：`Path2D`对象。

  示例：

```javascript
ctx.rect(10, 10, 150, 100);

ctx.fill();
```

  示例2：

```javascript
let region = new Path2D();
region.moveTo(30, 90);
region.lineTo(110, 20);
region.lineTo(240, 130);
region.lineTo(60, 130);
region.lineTo(190, 20);
region.lineTo(270, 90);
region.closePath();

// Fill path
ctx.fillStyle = "green";
ctx.fill(region, "evenodd");
```

#### fillRect()

  `fillReact()`方法绘制一个填充样式的矩形。可以根据[`fillStyle`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillStyle)指定当前填充样式， 默认是黑色。

   语法：

```javascript
ctx.fillRect(x, y, width, height);
```

  参数描述：

| 参数     | 描述                 |
| :------- | :------------------- |
| *x*      | 矩形左上角的 x 坐标  |
| *y*      | 矩形左上角的 y 坐标  |
| *width*  | 矩形的宽度，以像素计 |
| *height* | 矩形的高度，以像素计 |

  示例：

```javascript
ctx.fillStyle = "green";

ctx.fillRect(20, 10, 150, 100);
```

#### fillText

  `fillText()` 方法在画布上绘制填色的文本。文本的默认颜色是黑色。

  请使用 [font](https://www.w3school.com.cn/tags/canvas_font.asp) 属性来定义字体和字号，并使用 [fillStyle](https://www.w3school.com.cn/tags/canvas_fillstyle.asp) 属性以另一种颜色/渐变来渲染文本。

  语法：

```javascript
ctx.fillText(text,x,y,maxWidth);
```

  参数描述：

| 参数       | 描述                                      |
| :--------- | :---------------------------------------- |
| *text*     | 规定在画布上输出的文本。                  |
| *x*        | 开始绘制文本的 x 坐标位置（相对于画布）。 |
| *y*        | 开始绘制文本的 y 坐标位置（相对于画布）。 |
| *maxWidth* | 可选。允许的最大文本宽度，以像素计。      |

  `maxWidth`文本的最大像素宽度。该参数可选，如果省略，则表示宽度没有限制。如果文本实际长度超过这个参数指定的值，那么浏览器将尝试用较小的字体填充。

  示例：

```javascript
ctx.font = "50px serif";

ctx.fillText("Hello world", 50, 90);
```

#### getContextAttributes

  `getContextAttributes()`方法返回一个包含实际上下文参数的对象。上下文属性可以在创建上下文时用`getContext()`请求。

   没有参数。

   返回值：

* `alpha`：布尔值，表示画布是否包含 Alpha 通道。如果`false`，背景总是不透明的，这样可以加快透明内容和图像的绘制。
* `desynchronized`：表示用户代理通过将画布绘制周期与事件循环不同步来减少延迟。

  示例：

```javascript
/*

alpha : true
colorSpace : "srgb"
desynchronized : false
willReadFrequently : false

*/
ctx.getContextAttributes();
```

  在创建时指定属性。

```javascript
const ctx = canvas.getContext("2d", { alpha: false });

/*
  alpha : false
  colorSpace : "srgb"
  desynchronized : false
  willReadFrequently : false
*/
ctx.getContextAttributes();
```

#### getImageData

  `getImageData()` 方法返回 ImageData 对象，该对象拷贝了画布指定矩形的像素数据。

  语法：

```javascript
getImageData(sx, sy, sw, sh);
getImageData(sx, sy, sw, sh, settings);
```

  对于 ImageData 对象中的每个像素，都存在着四方面的信息，即 RGBA 值：

- R - 红色 (0-255)
- G - 绿色 (0-255)
- B - 蓝色 (0-255)
- A - alpha 通道 (0-255; 0 是透明的，255 是完全可见的)

  color/alpha 以数组形式存在，并存储于 ImageData 对象的 [data](https://www.w3school.com.cn/tags/canvas_imagedata_data.asp) 属性中，data数组的长度等于 width * height * 4 。

  在操作完成数组中的 color/alpha 信息之后，可以使用 [putImageData()](https://www.w3school.com.cn/tags/canvas_putimagedata.asp) 方法将图像数据拷贝回画布上，画布之外的像素在返回的`ImageData`对象中是透明的黑色。。

​    参数描述：

| 参数               | 描述                                                         |
| :----------------- | :----------------------------------------------------------- |
| *x*                | 开始复制的左上角位置的 x 坐标。                              |
| *y*                | 开始复制的左上角位置的 y 坐标。                              |
| *width*            | 将要复制的矩形区域的宽度。                                   |
| *height*           | 将要复制的矩形区域的高度。                                   |
| *settings*（可选） | 是个对象，对象有个`colorSpace`属性可以指定图像数据的色彩空间。如：srgb |

  示例：

```javascript
const image = new Image();
image.src = "plumeria.jpg";
image.addEventListener("load", () => {
  ctx.drawImage(image, 0, 0, 233, 320);

  const imageData = ctx.getImageData(10, 20, 80, 230);
  ctx.putImageData(imageData, 260, 0);
  ctx.putImageData(imageData, 380, 50);
  ctx.putImageData(imageData, 500, 100);
});
```

  示例2：

```javascript
const imageData = ctx.getImageData(0, 0, 1, 1, { colorSpace: "srgb" });
```

#### getLineDash

  **`getLineDash()`**方法返回一个数组，表示虚线里面线段和间距的长度。

  返回值为数组，包含虚线模式。

  语法：

```javascript
ctx.getLineDash();
```

  示例：

```javascript
ctx.setLineDash([10, 20]);
console.log(ctx.getLineDash()); // [10, 20]

// Draw a dashed line
ctx.beginPath();
ctx.moveTo(0, 50);
ctx.lineTo(300, 50);
ctx.stroke();
```

#### getTransform

  `getTransform()`方法可以检索当前应用于上下文的变换矩阵。

  语法：

```javascript
ctx.getTransform();
```

  示例：

```javascript
ctx.setTransform(1, 0.2, 0.8, 1, 0, 0);

const storedTransform = ctx.getTransform();
console.log(storedTransform);
```

#### isContextLost

  `isContextLost()` 方法返回一个布尔值，表示WebGL是否已经丢失，如果上下文丢失则为 `true` ，否则为 `false` 。

  语法：

```javascript
ctx.isContextLost();
```

- 两个或更多的页面正在使用GPU,但一起对GPU的需求太高,所以浏览器告诉这两个上下文它们已经失去了连接,然后从这两个页面中选择一个来恢复访问。
- 用户的计算机有多个图形处理器(如笔记本电脑同时具有移动和桌面级的GPU,前者主要在电池供电时使用),而用户或系统决定切换GPU。在这种情况下,所有上下文都会丢失,然后在切换GPU后恢复。
- 在用户浏览器中运行的另一个页面使用GPU进行的操作耗时过长,导致浏览器决定重置GPU,以打破滞后状态。这将导致每个WebGL上下文在整个浏览器中丢失。
- 用户在允许更新图形驱动的操作系统上更新他们的图形驱动,而无需重新启动系统。

  示例：

```javascript
if (ctx.isContextLost()) {
  console.log("Context is lost");
}
```

#### isPointInPath

  `isPointInPath()` 方法返回 true，如果指定的点位于当前路径中（包括路径填充的区域）；否则返回 false。

  参数描述：

| 参数       | 描述                                                         |
| :--------- | :----------------------------------------------------------- |
| *x*        | 测试的 x 坐标，不受当前上下文transform的影响                 |
| *y*        | 测试的 y 坐标，不受当前上下文transform的影响                 |
| *fillRule* | 确定一个点是在路径内部还是外部的算法。可能的值：`nonzero`、`evenodd` |
| *path*     | Path2D对象，如果未指定，则使用当前路径。                     |

  示例：

```javascript
ctx.rect(10, 10, 100, 100);
ctx.fill();
// true
result.innerText = ctx.isPointInPath(30, 70);
```

  示例：

```javascript
const circle = new Path2D();
circle.arc(150, 75, 50, 0, 2 * Math.PI);
ctx.fillStyle = 'red';
ctx.fill(circle);

// Listen for mouse moves
canvas.addEventListener('mousemove', (event) => {
  // Check whether point is inside circle
  const isPointInPath = ctx.isPointInPath(circle, event.offsetX, event.offsetY);
  ctx.fillStyle = isPointInPath ? 'green' : 'red';

  // Draw circle
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.fill(circle);
});
```

#### isPointInStroke

  `isPointInStroke()`方法如果点在指定的路径上（不包含填充区域），则返回true，否则返回false。

  语法：

```javascript
isPointInStroke(x, y);

isPointInStroke(path, x, y);
```

  参数描述：

| 参数   | 描述                                         |
| :----- | :------------------------------------------- |
| *x*    | 测试的 x 坐标，不受当前上下文transform的影响 |
| *y*    | 测试的 y 坐标，不受当前上下文transform的影响 |
| *path* | Path2D对象，如果未指定，则使用当前路径。     |

  示例：

```javascript
ctx.rect(10, 10, 100, 100);
ctx.stroke();
// false , true
console.log(ctx.isPointInStroke(30, 70), ctx.isPointInStroke(110, 10)); 
```

  示例2：

```javascript
const ellipse = new Path2D();
ellipse.ellipse(150, 75, 40, 60, Math.PI * .25, 0, 2 * Math.PI);
ctx.lineWidth = 25;
ctx.strokeStyle = 'red';
ctx.fill(ellipse);
ctx.stroke(ellipse);

// Listen for mouse moves
canvas.addEventListener('mousemove', (event) => {
  // Check whether point is inside ellipse's stroke
  const isPointInStroke = ctx.isPointInStroke(ellipse, event.offsetX, event.offsetY);
  ctx.strokeStyle = isPointInStroke ? 'green' : 'red';

  // Draw ellipse
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.fill(ellipse);
  ctx.stroke(ellipse);
});
```

#### lineTo

  `lineTo() `方法添加一个新点，然后创建从该点到画布中最后指定点的线条（该方法并不会创建线条）。

  语法：

```javascript
ctx.lineTo(x, y);
```

  参数描述：

| 参数 | 描述                    |
| :--- | :---------------------- |
| *x*  | 路径的目标位置的 x 坐标 |
| *y*  | 路径的目标位置的 y 坐标 |

  示例：

```javascript
ctx.moveTo(0,0);
ctx.lineTo(300,150);
ctx.stroke();
```

#### measureText

  `measureText()`方法返回一个`TextMetrics`对象，其中包含有关测量文本的信息（例如，它的宽度）。

  语法：

```javascript
ctx.measureText(text);
```

  参数描述：

  `text`：需要测量的文本。

  示例：

```javascript
const text = ctx.measureText("Hello world");
console.log(text.width); // 56;
```

#### moveTo

  `moveTo`设置路径的起点，即将一个新路径的起始点移动到`(x，y)`坐标。

  语法：

```javascript
ctx.moveTo(x, y);
```

  参数描述：

| 参数 | 描述                    |
| :--- | :---------------------- |
| *x*  | 路径的起点位置的 x 坐标 |
| *y*  | 路径的起点位置的 y 坐标 |

  示例：

```javascript
ctx.moveTo(50, 50); // Begin first sub-path
ctx.lineTo(200, 50);
ctx.moveTo(50, 90); // Begin second sub-path
ctx.lineTo(280, 120);
ctx.stroke();
```

#### putImageData

  `putImageData() `方法将图像数据（从指定的 ImageData 对象）放回画布上。

  语法：

```javascript
ctx.putImageData(imageData, dx, dy);

ctx.putImageData(imageData, dx, dy, dirtyX, dirtyY, dirtyWidth, dirtyHeight);
```

  参数描述：

| 参数          | 描述                                                         |
| :------------ | :----------------------------------------------------------- |
| *imgData*     | 规定要放回画布的 ImageData 对象。                            |
| *dx*          | `<canvas>`元素内部的横坐标，用于放置 ImageData 图像的左上角。 |
| *dy*          | `<canvas>`元素内部的纵坐标，用于放置 ImageData 图像的左上角。 |
| *dirtyX*      | 可选。ImageData 图像内部的横坐标，用于作为放置到`<canvas>`的矩形区域的左上角的横坐标，默认为0。 |
| *dirtyY*      | 可选。ImageData 图像内部的纵坐标，用于作为放置到`<canvas>`的矩形区域的左上角的纵坐标，默认为0。 |
| *dirtyWidth*  | 可选。在画布上绘制图像所使用的宽度。                         |
| *dirtyHeight* | 可选。在画布上绘制图像所使用的高度。                         |

  示例：

```javascript
const imgData=ctx.getImageData(10,10,50,50);
ctx.putImageData(imgData,10,70);
```

#### quadraticCurveTo

  `quadraticCurveTo() `方法通过使用表示二次贝塞尔曲线的指定控制点，向当前路径添加一个点。

  二次贝塞尔曲线需要两个点。第一个点是用于二次贝塞尔计算中的控制点，第二个点是曲线的结束点。曲线的开始点是当前路径中最后一个点。如果路径不存在，那么请使用 [beginPath()](https://www.w3school.com.cn/tags/canvas_beginpath.asp) 和 [moveTo()](https://www.w3school.com.cn/tags/canvas_moveto.asp) 方法来定义开始点。

- 开始点：moveTo(`20`,`20`)
- 控制点：quadraticCurveTo(`20`,`100`,200,20)
- 结束点：quadraticCurveTo(20,100,`200`,`20`)

  语法：

```javascript
ctx.quadraticCurveTo(cpx, cpy, x, y);
```

  参数描述：

| 参数  | 描述                  |
| :---- | :-------------------- |
| *cpx* | 贝塞尔控制点的 x 坐标 |
| *cpy* | 贝塞尔控制点的 y 坐标 |
| *x*   | 结束点的 x 坐标       |
| *y*   | 结束点的 y 坐标       |

  示例：

```javascript
ctx.moveTo(20, 20);

ctx.quadraticCurveTo(20, 100, 200, 20);
```

#### rect

  `rect()`方法创建矩形，但是需要使用`fill()`方法或`stroke()`方法绘制。

  语法：

```javascript
ctx.rect(x, y, width, height);
```

  参数描述：

| 参数     | 描述                 |
| :------- | :------------------- |
| *x*      | 矩形左上角的 x 坐标  |
| *y*      | 矩形左上角的 y 坐标  |
| *width*  | 矩形的宽度，以像素计 |
| *height* | 矩形的高度，以像素计 |

  示例：

```javascript
ctx.rect(10, 20, 150, 100);
ctx.fill();

ctx.rect(170, 20, 150, 100);
ctx.stroke();
```

#### reset

  **`reset()`**方法将渲染上下文重置为其默认状态，允许将其重新用于绘制其他内容，而无需显式重置所有属性。

  重置会清除后备缓冲区、绘图状态堆栈、任何已定义的路径和样式。这包括当前的 [transformation](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#transformations) matrix，[compositing](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#compositing) properties, clipping region, dash list, [line styles](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#line_styles), [text styles](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#text_styles), [shadows](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#shadows), [image smoothing](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#image_smoothing), [filters](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#filters)等。

  语法：

```javascript
ctx.reset()
```

  示例：

```javascript
ctx.fillStyle = 'red';

setTimeout(() => {
  ctx.reset();
  
  // #000000
  console.log(ctx.fillStyle);
}, 2000)
```

#### resetTransform

   **`resetTransform()`**方法会重置当前的`transform`变化。

   语法：

```javascript
ctx.resetTransform();
```

  示例：

```javascript
ctx.rotate(45 * Math.PI / 180);
ctx.fillRect(60, 0, 100, 30);
ctx.fillRect(200, 0, 100, 30);

ctx.resetTransform();
ctx.fillRect(200, 0, 100, 30);
```

#### restore

  **`restore()`**方法返回之前保存过的路径状态和属性，如果没有保存状态，则此方法不执行任何操作。

  语法：

```javascript
ctx.restore();
```

  示例：

  本示例中，如果没有使用`restore()`方法，那么两个矩形的颜色都是`green`，但是使用了`restore()`方法，会使用上一次保存的样式。

```javascript
ctx.save();

ctx.fillStyle = "green";
ctx.fillRect(10, 10, 100, 100);

// Restore the default state
ctx.restore();

ctx.fillRect(150, 40, 100, 100);
```

#### rotate()

  `rotate()`方法用于图像旋转。它接受一个弧度值作为参数，表示顺时针旋转的度数。

  `rotate()`方法必须在`fillRect()`方法之前调用，否则是不起作用的。

  旋转中心点始终是画布左上角的原点。如果要更改中心点，需要使用`translate()`方法移动画布。

  语法：

```javascript
ctx.rotate(angle);
```

  参数描述：

 `angle`：弧度值，`Math.PI * 2` 表示 360°。

  示例：

```javascript
ctx.arc(0, 0, 5, 0, 2 * Math.PI);
ctx.fillStyle = 'blue';
ctx.fill();

// Non-rotated rectangle
ctx.fillStyle = 'gray';
ctx.fillRect(100, 0, 80, 20);

// Rotated rectangle
ctx.rotate(45 * Math.PI / 180);
ctx.fillStyle = 'red';
ctx.fillRect(100, 0, 80, 20);

// Reset transformation matrix to the identity matrix
ctx.setTransform(1, 0, 0, 1, 0, 0);
```

#### roundRect

  **`roundRect()`**方法创建一个圆角矩形，圆角半径与css radius 属性一致。此方法不直接渲染任何内容。要将圆角矩形绘制到画布上，可以使用[`fill()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fill)or[`stroke()`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/stroke)方法。

  语法：

```javascript
ctx.roundRect(x, y, width, height, radii);
```

  参数描述：

* `x`： 矩形起点的 x 轴坐标，以像素为单位。

* `y`： 矩形起点的 y 轴坐标，以像素为单位。

* `width`：矩形的宽度。正值在右边，负值在左边。

* `height`：矩形的高度。正值在下方，负值在上方。

* `radii`：一个数字或数组，指定用于矩形角的圆弧半径。当宽度和高度为正时，半径的数量和顺序与border-radius CSS属性的功能相同。

  * `all-corners`
  * `[all-corners]`
  * `[top-left-and-bottom-right, top-right-and-bottom-left]`
  * `[top-left, top-right-and-bottom-left, bottom-right]`
  * `[top-left, top-right, bottom-right, bottom-left]`

    如果宽度为负数，圆角矩形将被水平翻转，因此通常适用于左角的半径值被用于右角，反之亦然。同样地，当高度为负数时，圆角矩形被垂直翻转。如果任何一条边比两端顶点的综合半径短，指定的半径可以被缩放（缩小）。

  示例：

```javascript
ctx.strokeStyle = 'red';
ctx.beginPath();
ctx.roundRect(10, 20, 150, 100, 0);
ctx.stroke();

// Rounded rectangle with 40px radius (single element list)
ctx.strokeStyle = 'blue';
ctx.beginPath();
ctx.roundRect(10, 20, 150, 100, [40]);
ctx.stroke();

// Rounded rectangle with 2 different radii
ctx.strokeStyle = 'orange';
ctx.beginPath();
ctx.roundRect(10, 150, 150, 100, [10, 40]);
ctx.stroke();

// Rounded rectangle with four different radii
ctx.strokeStyle = 'green';
ctx.beginPath();
ctx.roundRect(400, 20, 200, 100, [0, 30, 50, 60]);
ctx.stroke();

// Same rectangle drawn backwards
ctx.strokeStyle = 'magenta';
ctx.beginPath();
ctx.roundRect(400, 150, -200, 100, [0, 30, 50, 60]);
ctx.stroke();
```

#### save

  `save()`方法将当前canvas的状态压入堆栈来保存canvas的整个状态

   语法：

```javascript
ctx.save();
```

  示例：

```javascript
// Save the default state
ctx.save();

ctx.fillStyle = "green";
ctx.fillRect(10, 10, 100, 100);

// Restore the default state
ctx.restore();

ctx.fillRect(150, 40, 100, 100);
```

#### scale

  `scale()`方法将当前绘图缩放或放大。

  语法：

```javascript
ctx.scale(x, y);
```

  参数描述：

| 参数 | 描述                                                         |
| :--- | :----------------------------------------------------------- |
| *x*  | 缩放当前绘图的宽度 (1=100%, 0.5=50%, 2=200%, 依次类推)，负值在垂直轴上翻转像素。值`1`不会导致水平缩放。 |
| *y*  | 缩放当前绘图的高度 (1=100%, 0.5=50%, 2=200%, etc.)，负值会在水平轴上翻转像素。值`1`不会导致垂直缩放。 |

  示例：

```javascript
// Scaled rectangle
ctx.scale(9, 3);
ctx.fillStyle = 'red';
ctx.fillRect(10, 10, 8, 20);

// Reset current transformation matrix to the identity matrix
ctx.setTransform(1, 0, 0, 1, 0, 0);

// Non-scaled rectangle
ctx.fillStyle = 'gray';
ctx.fillRect(10, 10, 8, 20);
```

  示例：水平反正字体：

```javascript
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');

ctx.scale(-1, 1);
ctx.font = '48px serif';
ctx.fillText('Hello world!', -280, 90);
ctx.setTransform(1, 0, 0, 1, 0, 0);
```

#### scrollPathIntoView

  `scrillPathIntoView()`方法将当前或给定路径滚动到视图中。

  语法：

```javascript
ctx.scrollPathIntoView();

ctx.scrollPathIntoView(path);
```

  参数描述：

  `path`：`Path2D`对象。

  示例：

```javascript
ctx.beginPath();
ctx.fillRect(10, 10, 30, 30);
ctx.scrollPathIntoView();
```

#### setLineDash

  **`setLineDash()`**方法用于设置虚线的模式。

   语法：

```javascript
ctx.setLineDash(segments);
```

  示例：

```javascript
ctx.beginPath();
ctx.setLineDash([5, 15]);
ctx.moveTo(0, 50);
ctx.lineTo(300, 50);
ctx.stroke();
```

#### setTransform

  `setTransform()`方法会重置当前的单位矩阵。

  语法：

```javascript
ctx.setTransfrom(a, b, c, d, e, f);
```

  参数：

| 参数 | 描述                        |
| :--- | :-------------------------- |
| *a*  | 水平缩放绘图，值`1`没有缩放 |
| *b*  | 垂直倾斜绘图                |
| *c*  | 水平倾斜绘图                |
| *d*  | 垂直缩放绘图，值`1`没有缩放 |
| *e*  | 水平移动绘图                |
| *f*  | 垂直移动绘图                |

  示例：

```javascript
ctx.setTransform(1, 0.2, 0.8, 1, 0, 0);

ctx.fillRect(0, 0, 100, 100);
```

#### stroke

  `stroke()`方法使用当前的stroke样式来绘制指定路径，默认是黑色样式。

```javascript
stroke();

stroke(path);
```

  参数描述：

  `path`：`Path2D`对象。

  示例：

```javascript
ctx.rect(10, 10, 150, 100);
ctx.stroke();
```

  **注意：当使用stroke()方法时，如果没有使用beginPath()方法，那么stroke()将会重新绘制之前的path**

  示例2：`stroke()`方法对第一个路径进行了三次，第二个路径两次，第三个路径仅一次。

```javascript
// First sub-path
ctx.lineWidth = 26;
ctx.strokeStyle = 'orange';
ctx.moveTo(20, 20);
ctx.lineTo(160, 20);
ctx.stroke();

// Second sub-path
ctx.lineWidth = 14;
ctx.strokeStyle = 'green';
ctx.moveTo(20, 80);
ctx.lineTo(220, 80);
ctx.stroke();

// Third sub-path
ctx.lineWidth = 4;
ctx.strokeStyle = 'pink';
ctx.moveTo(20, 140);
ctx.lineTo(280, 140);
ctx.stroke();
```

#### strokeRect

  `strokeRect()`方法根据当前的strokeStyle和其他上下文返回描边的矩形。`fill()`方法和`fillStyle`属性并没有用。

  语法：

```javascript
ctx.strokeRect(x, y, width, height);
```

  参数描述：

| 参数     | 描述                 |
| :------- | :------------------- |
| *x*      | 矩形左上角的 x 坐标  |
| *y*      | 矩形左上角的 y 坐标  |
| *width*  | 矩形的宽度，以像素计 |
| *height* | 矩形的高度，以像素计 |

  示例：

```javascript
ctx.shadowColor = "#d53";
ctx.shadowBlur = 20;
ctx.lineJoin = "bevel";
ctx.lineWidth = 15;
ctx.strokeStyle = "#38f";
ctx.strokeRect(30, 30, 160, 90);
```

#### strokeText

  `strokeText()`方法绘制指定轮廓的字符串，`fill()`方法和`fillStyle`属性并没有用，如果需要改变样式，则需要使用`strokeStyle`属性。

```
ctx.strokeText(text, x, y);
ctx.strokeText(text, x, y, maxWidth);
```

  参数描述：

  `text`：需要绘制的文本。

  `x`：开始绘制文本的点的 x 轴坐标。

  `y`：开始绘制文本的点的 y 轴坐标。

  `maxWidth`：文本可以被渲染一次的最大宽度。如果未指定，则文本的宽度没有限制。如果指定maxWidth后，字体超出范围则会缩小字体大小以适应指定宽度的文本。

  示例：

```javascript
ctx.font = "50px serif";
ctx.strokeText("Hello world", 50, 90);
```

#### transform

  `transform()`方法接受一个变换矩阵的六个元素作为参数，完成缩放、旋转、移动和倾斜等变形，多个`transform()`方法具有叠加效果。。

  语法：

```javascript
ctx.transform(a, b, c, d, e, f);
```

  参数描述：

| 参数 | 描述                        |
| :--- | :-------------------------- |
| *a*  | 水平缩放绘图，值`1`没有缩放 |
| *b*  | 垂直倾斜绘图                |
| *c*  | 水平倾斜绘图                |
| *d*  | 垂直缩放绘图，值`1`没有缩放 |
| *e*  | 水平移动绘图                |
| *f*  | 垂直移动绘图                |

  示例：

```javascript
ctx.transform(1, 0.2, 0.8, 1, 0, 0);
ctx.fillRect(0, 0, 100, 100);
```

#### translate

  `translate()`方法用于平移图像。它接受两个参数，分别是 x 轴和 y 轴移动的距离（单位像素）。

  语法：

```javascript
ctx.translate(x, y);
```

  示例：

```javascript
ctx.fillRect(10,10,100,50);
ctx.translate(70,70);
ctx.fillRect(10,10,100,50);
```

### addColorStop()

  addColorStop()方法为给定的画布渐变添加了一个新的色块，由偏移量和颜色定义。

  语法：

```javascript
ctx.addColorStop(offset, color);
```

  参数描述：

  `offset`：一个介于`0`和之间的数字`1`，包括在内，表示色标的位置。`0`代表渐变的开始和 `1`结束。

  `color`：表示点的颜色。

  示例：

```javascript
const gradient = ctx.createLinearGradient(0, 0, 200, 0);

gradient.addColorStop(0, 'green');
gradient.addColorStop(.7, 'white');
gradient.addColorStop(1, 'pink');

ctx.fillStyle = gradient;
ctx.fillRect(10, 10, 200, 100);
```

### toDataURL()

  **`toDataURL()`** 方法返回一个包含图片展示的 [data URI](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Basics_of_HTTP/Data_URLs) 。可以使用 `type` 参数其类型，默认为 [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics) 格式。图片的分辨率为 96dpi。

- 如果画布的高度或宽度是 0，那么会返回字符串“`data:,”`。
- 如果传入的类型非“`image/png`”，但是返回的值以“`data:image/png`”开头，那么该传入的类型是不支持的。
- Chrome 支持“`image/webp`”类型。

  语法：

```javascript
canvas.toDataURL(type, encoderOptions);
```

  `type`：可选，图片的格式，默认是png。

  `encoderOptions`：可选，在指定图片格式为 `image/jpeg` 或 `image/webp` 的情况下，可以从 0 到 1 的区间内选择图片的质量。如果超出取值范围，将会使用默认值 `0.92`。其他参数会被忽略。

  返回值：

  包含 [data URI](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Basics_of_HTTP/Data_URLs) 的[`DOMString`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String)。

### toBlob()

**`toBlob()`** 方法创造 [`Blob`](https://developer.mozilla.org/zh-CN/docs/Web/API/Blob) 对象，用以展示 canvas 上的图片；这个图片文件可以被缓存或保存到本地（由用户代理自行决定）。

  可以在调用时指定所需的文件格式和图像质量，若未指定文件格式（或不支持指定的文件格式），则默认导出 `image/png` 类型。浏览器需要支持 `image/png`，大多数浏览器还支持额外的图片格式，包括 `image/jpeg` 和 `image/webp`。

## canvas一些的案例

