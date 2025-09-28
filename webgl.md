

# WEBGL

### 简介

  WebGL 是一个 JavaScript API，它允许我们直接在浏览器中实现交互式 3D 图形。

  [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)使 Web 内容能够使用基于[OpenGL ES](https://www.khronos.org/opengles/) 2.0 的 API 在支持它的浏览器中以 HTML 格式执行 2D 和 3D 渲染，[`canvas`](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)而无需使用插件。

  WebGL 是做什么用的？

  WebGL 允许开发人员在浏览器中放置实时交互式 3D 图形。WebGL 可应用于交互式音乐视频、游戏、数据可视化、艺术、3D 设计环境、空间 3D 建模、对象 3D 建模、绘制数学函数或创建物理模拟。

### webgl坐标系

  WebGL使用的是**正交右手坐标系**，且每个方向都有可使用的值的区间，超出该矩形区间的图像不会绘制：

![image-20221122180724372](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/image-20221122180724372.png?lastModify=1697390358)

- x轴最左边为-1，最右边为1；

- y轴最下边为-1，最上边为1；

- z轴朝向你的方向最大值为1，远离你的方向最大值为-1；

  注：这些值与Canvas的尺寸无关，无论Canvas的长宽比是多少，WebGL的区间值都是一致的。

  在2D绘图环境中的坐标系统，默认情况下是与窗口坐标系统相同，它以canvas的左上角为坐标原点，沿x轴向右为正值，沿y轴向下为正值。其中canvas坐标的单位都是 "px"。

### webgl渲染管线

![img](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/webgl25a.png?lastModify=1697390358)

  渲染管线就像一条流水线，由一系列具有特定功能的数字电路单元组成，下一个功能单元处理上一个功能单元生成的数据，逐级处理数据。

  顶点着色器和片元着色器是可编程的功能单元，拥有更大的自主性，还有光栅器、深度测试等不可编程的功能单元。CPU会通过WebGL API和GPU通信，传递着色器程序和数据，GPU执行的着色器程序可以通过useProgram方法切换，传递数据就是把CPU主存中的数据传送到GPU的显存中。

### webgl关键名词

#### 顶点着色器

![image-20221122182342217](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/image-20221122182342217.png?lastModify=1697390358)

  顶点着色器是GPU渲染管线上一个可以执行着色器语言的功能单元，具体执行的就是顶点着色器程序，WebGL顶点着色器程序在Javascript中以字符串的形式存在，通过编译处理后传递给顶点着色器执行。 顶点着色器主要作用就是执行顶点着色器程序对顶点进行变换计算，比如顶点位置坐标执行进行旋转、平移等矩阵变换，变换后新的顶点坐标然后赋值给内置变量gl_Position，作为顶点着色器的输出，图元装配和光栅化环节的输入。

#### 图元装配

  顶点变换后的操作是图元装配(primitive assembly)，硬件上具体是怎么回事不用思考，从程序的角度来看，就是绘制函数drawArrays()或drawElements()第一个参数绘制模式mode控制顶点如何装配为图元， gl.LINES的定义的是把两个顶点装配成一个线条图元，gl.TRIANGLES定义的是三个顶点装配为一个三角面图元，gl.POINTS定义的是一个点域图元。

#### 光栅化

![image-20221122183023627](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/image-20221122183023627.png?lastModify=1697390358)

  片元着色器和顶点着色器一样是GPU渲染管线上一个可以执行着色器程序的功能单元，顶点着色器处理的是逐顶点处理顶点数据，片元着色器是逐片元处理片元数据。通过给内置变量gl_FragColor赋值可以给每一个片元进行着色， 值可以是一个确定的RGBA值，可以是一个和片元位置相关的值，也可以是插值后的顶点颜色。除了给片元进行着色之外，通过关键字discard还可以实现哪些片元可以被丢弃，被丢弃的片元不会出现在帧缓冲区，自然不会显示在canvas画布上。

### webgl属性和方法

canvas获取上下文时，可以传入的配置项

1. alpha: 默认为true 为上下文创建一个 Alpha 通道缓冲区
2. depth: 默认为true 表示可以使用16位深缓冲区
3. stencil: 默认为false 表示可以使用8位模板缓冲区
4. antialias: 默认为true 表示使用默认机制执行抗锯齿操作
5. premultipliedAlpha: 默认为true 表示缓冲区预乘Alpha值
6. preserveDrawingBuffer: 默认为false 表示在绘图完成后是否保留绘图缓冲区

#### 实例属性

##### canvas

  **`WebGLRenderingContext.canvas`** 只读属性，对 [`HTMLCanvasElement`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLCanvasElement) 和 [`OffscreenCanvas`](https://developer.mozilla.org/zh-CN/docs/Web/API/OffscreenCanvas) 对象的引用。如果绘图上下文没有相关联的 [`canvas`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/canvas) 元素或 [`OffscreenCanvas`](https://developer.mozilla.org/zh-CN/docs/Web/API/OffscreenCanvas) 对象，值为 [`null`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/null)。

```
const canvas = document.querySelector('canvas');

const webgl = canvas.getContext('webgl');

console.log(webgl.canvas);  // <canvas></canvas>
console.log(canvas === webgl.canvas); // true
```

##### drawingBufferColorSpace

  `drawingBufferColorSpace`属性指定了WebGL绘图缓冲器的颜色空间。除了默认的（srgb）外，还可以使用display-p3颜色空间。

  可以设置的值：

- `"srgb"` ：默认值，选择sRGB颜色空间（[sRGB color space](https://en.wikipedia.org/wiki/SRGB)）。
- `"display-p3 "`：选择display-p3色彩空间（[display-p3 color space](https://en.wikipedia.org/wiki/DCI-P3)）。

```
const canvas = document.getElementById("canvas");
const gl = canvas.getContext("webgl");

// 设置WebGL绘图缓冲器的颜色空间为 display-p3
gl.drawingBufferColorSpace = "display-p3";
```

##### drawingBufferHeight

  只读的`drawingBufferHeight`属性表示当前绘图缓冲区的实际高度。它应该与与此上下文相关的<canvas>元素的高度属性相匹配，但如果实现无法提供所需的高度，则可能有所不同。

```
<canvas width="600" height="600"></canvas>
```

  设置<canvas>的高度为600。

```
const canvas = document.getElementById('canvas');
const gl = canvas.getContext('webgl');

gl.drawingBufferHeight; // 600
```

##### drawingBufferWidth

  只读的`drawingBufferWidth`属性表示当前绘图缓冲区的实际宽度。它应该与与此上下文相关的<canvas>元素的宽度属性相匹配，但如果实现无法提供所需的宽度，则可能会有所不同。

```
<canvas width="600" height="600"></canvas>
```

  设置<canvas>的宽度为600。

```
const canvas = document.getElementById('canvas');
const gl = canvas.getContext('webgl');

gl.drawingBufferWidth; // 600
```

##### unpackColorSpace

  `unpackColorSpace`属性指定了导入纹理时要转换的颜色空间。除了默认的（srgb）之外，还可以使用display-p3颜色空间。

  纹理图像源可以是以下几种。

- ImageBitmap

- ImageData

- HTMLImageElement

- HTMLCanvasElement

- HTMLVideoElement

- OffscreenCanvas

- VideoFrame

  纹理是使用`texImage2D()`和`texSubImage2D()`方法导入的，并且在导入过程中会转换到指定的unpackColorSpace色彩空间。

  当`UNPACK_COLORSPACE_CONVERSION_WEBGL`像素存储参数被设置为NONE时，这不适用于HTMLImageElement。

```
const canvas = document.getElementById("canvas");
const gl = canvas.getContext("webgl");

gl.drawingBufferColorSpace = "display-p3";
gl.unpackColorSpace = "display-p3";
```

#### 实例方法

##### clearColor()

  **`clearColor()`** 方法用于设置清空颜色缓冲时的颜色值（可以定义颜色）。

  语法：

```
gl.clearColor(red, green, blue, alpha);
```

- `red`：一个 [`GLclampf` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型的值，指定清除缓冲时的红色值。默认值：0。

- `green`：一个 [`GLclampf` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型的值，指定清除缓冲时的绿色值。默认值：0。

- `blue`：一个 [`GLclampf` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型的值，指定清除缓冲时的蓝色值。默认值：0。

- `alpha`：一个 [`GLclampf` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型的值，指定清除缓冲时的不透明度。默认值：0。

  参数相当于色彩的`rgba`，对于色彩的`rgba`来说，最高的值是255，而`clearColor()`的参数最大值为1。

  示例：

```
gl.clearColor(1, 0.5, 0.5, 1);
```

##### clear()

  **`clear()`** 方法使用预设值来清空缓冲。

  预设值可以使用 [`clearColor()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/clearColor) 、 [`clearDepth()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/clearDepth) 或 [`clearStencil()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/clearStencil) 设置。

  语法：

```
gl.clear(mask);
```

  `mask`：一个用于指定需要清除的缓冲区的 [`GLbitfield` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 。可能的值有：

- `gl.COLOR_BUFFER_BIT //颜色缓冲区`

- `gl.DEPTH_BUFFER_BIT //深度缓冲区`

- `gl.STENCIL_BUFFER_BIT //模板缓冲区`

  如果 mask 不是以上列出的值，会抛出 `gl.INVALID_ENUM` 错误。

  示例：

```
gl.clear(gl.DEPTH_BUFFER_BIT);
gl.clear(gl.DEPTH_BUFFER_BIT | gl.COLOR_BUFFER_BIT);
```

##### createProgram()

  **`createProgram()`** 方法用于创建和初始化一个 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 对象。

  语法：

```
const program = gl.createProgram();
```

  一个 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 对象由两个编译过后的 [`WebGLShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader) 组成 - 顶点着色器和片段着色器（均由 GLSL 语言所写）。这些组合成一个可用的 WebGL 着色器程序。

##### createShader()

  **createShader()** 用于创建一个 [`WebGLShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader) 着色器对象，该对象可以使用 [`shaderSource()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/shaderSource) 和 [`compileShader()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/compileShader) 方法配置着色器代码。

  语法：

```
gl.createShader(type);
```

  `type`：参数为`gl.VERTEX_SHADER`（顶点着色器） 或 `gl.FRAGMENT_SHADER`（片元着色器）两者中的一个。

  **WebGLShader** 可以是一个顶点着色器（vertex shader）或片元着色器（fragment shader）。每个 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 都需要这两种类型的着色器。

  要创建一个 **WebGLShader** 需要使用 [`createShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/createShader)，通过 [`shaderSource()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/shaderSource) 然后挂接 GLSL 源代码 , 最后调用 [`compileShader()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/compileShader) 完成着色器（shader）的编译。此时 **WebGLShader** 仍不是可用的形式，他需要被添加到一个 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram)里。

```
function createShader (gl, sourceCode, type) {
  // Compiles either a shader of type gl.VERTEX_SHADER or gl.FRAGMENT_SHADER
  var shader = gl.createShader( type );
  gl.shaderSource( shader, sourceCode );
  gl.compileShader( shader );

  if ( !gl.getShaderParameter(shader, gl.COMPILE_STATUS) ) {
    var info = gl.getShaderInfoLog( shader );
    throw "Could not compile WebGL program. \n\n" + info;
  }
  return shader;
}
```

##### shaderSource()

  **`shaderSource()`** 方法用于设置 [`WebGLShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader) 着色器（顶点着色器及片元着色器）的 GLSL 程序代码。

  语法：

```
gl.shaderSource(shader, source);
```

  `shader`：用于设置程序代码的 [`WebGLShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader)（着色器对象，通过`createShader()`方法创建）。

  `source`：包含 GLSL 程序代码的字符串。

  示例：

```
var shader = gl.createShader(gl.VERTEX_SHADER);

gl.shaderSource(shader, originalSource);
```

  顶点着色器的源代码字符串：

```
var vertexShaderSource =
  "attribute vec4 position;\n"+
  "void main() {\n"+
  "  gl_Position = position;\n"+
  "}\n";
```

  片元着色器的源代码字符串：

```
var fragmentShaderSource =
  "void main() {\n"+
  "  gl_FragColor = vec4(1.0, 1.0, 1.0, 1.0);\n"+
  "}\n";
```

##### compileShader()

  **`compileShader()`** 用于编译一个 GLSL 着色器，使其成为为二进制数据，然后就可以被[`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram)对象所使用。

  语法：

```
gl.compileShader(shader);
```

  `shader`：一个片元或顶点着色器（[`WebGLShader`，使用createShader()方法创建，并且已经使用shaderSource()方法得到着色器的字符串源文件](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader)）

##### attachShader()

  `attachShader()`方法负责往 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 添加一个片段或者顶点着色器。

  语法：

```
gl.attachShader(program, shader);
```

- `program`：一个 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 对象

- `shader`：一个类型为片段或者顶点的 [`WebGLShader`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLShader)，被编译过的着色器。

  示例：

```
gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);
```

##### linkProgram()

  `linkProgram()`方法链接了一个给定的`WebGLProgram`，完成了为该程序的片段和顶点着色器准备GPU代码的过程。

  语法：

```
gl.linkProgram(program);
```

  `program`：一个用于链接的 [`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 。

  示例：

```
var program = gl.createProgram();

// Attach pre-existing shaders
gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);

gl.linkProgram(program);
```

##### useProgram()

  **`useProgram()`** 方法将定义好的[`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 对象添加到当前的渲染状态中。

  语法：

```
gl.useProgram(program);
```

  `program`：需要添加的[`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram)对象

  示例：

```
const program = gl.createProgram();

// Attach pre-existing shaders
gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);

gl.linkProgram(program);
gl.useProgram(program);
```

##### getAttribLocation()

  **`getAttribLocation()`** 方法返回了给定[`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram)对象中某属性的下标指向位置（索引值）。

```
gl.getAttribLocation(program, name);
```

- `program`：一个包含了属性参数的[`WebGLProgram`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLProgram) 对象。

- `name`：需要获取下标指向位置的 [`DOMString`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String) 属性参数名

  示例：

```
const a_position = gl.getAttribLocation(program, 'vColor');
```

  如果着色器字符串源文件中的变量名为`a_position`，那么第二个参数为`a_position`

```
const vertexShaderSource = `
  // position 是变量名 
  attribute vec4 a_position
  
  void main() {
    // 位置
    gl_Position = a_position;
  }
  
`

// ... do some

const a_position = gl.getAttribLocation(program, 'a_position');
```

##### drawArrays()

  **`drawArrays()`** 方法用于从向量数组中绘制图元。

  语法：

```
gl.drawArrays(mode, first, count);
```

- `mode`：[`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型，指定绘制图元的方式，可能值如下。

  - `gl.POINTS`: 绘制一系列点。
  - `gl.LINE_STRIP`: 绘制一个线条。即，绘制一系列线段，上一点连接下一点。
  - `gl.LINE_LOOP`: 绘制一个线圈。即，绘制一系列线段，上一点连接下一点，并且最后一点与第一个点相连。
  - `gl.LINES`: 绘制一系列单独线段。每两个点作为端点，线段之间不连接。
  - `gl.TRIANGLE_STRIP`：绘制一个[三角带](https://en.wikipedia.org/wiki/Triangle_strip)。
  - `gl.TRIANGLE_FAN`：绘制一个[三角扇](https://en.wikipedia.org/wiki/Triangle_fan)。
  - `gl.TRIANGLES`: 绘制一系列三角形。每三个点作为顶点。

- `first`：[`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型，指定从哪个点开始绘制。

- `count`：[`GLsizei` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型，指定绘制需要使用到多少个点。

  示例：

```
gl.drawArrays(gl.POINTS, 0, 0);
```

##### vertexAttrib[1234]f[v] ()

  **`vertexAttrib[1234]f[v]()`** 是 [WebGL API](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API) 的方法，可以为顶点着色器 attibute 变量赋值。

  语法：

```
gl.vertexAttrib1f(index, v0);
gl.vertexAttrib2f(index, v0, v1);
gl.vertexAttrib3f(index, v0, v1, v2);
gl.vertexAttrib4f(index, v0, v1, v2, v3);

gl.vertexAttrib1fv(index, value);
gl.vertexAttrib2fv(index, value);
gl.vertexAttrib3fv(index, value);
gl.vertexAttrib4fv(index, value);
```

- `index`:[`GLuint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型，指定了待修改顶点 attribute 变量的存储位置。

- `v0, v1, v2, v3`：浮点数类型[`Number`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number)，用于设置顶点 attibute 变量的各分量值。

- `value`：[`Float32Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) 类型，用于设置顶点 attibute 变量的向量值。

  示例：

```
gl.vertexAttrib2f(a_position, 0.0, 0.5);
```

##### getUniformLocation()

  `getUniformLocation()`返回`Uniform`变量的位置，该变量是给定`WebGLProgram`的一部分。

  语法：

```
gl.getUniformLocation(program, name)
```

- `program`：拥有uniform变量的`WebGLProgram`对象

- `name`：uniform对应的变量名

  示例：

```
const u_FragColor = gl.getUniformLocation(program, 'u_FragColor');
```

##### `uniform[1234][fi][v] ()`

  **`uniform[1234][fi][v]()`**设置 uniform 变量的值。所有在 ShaderProgram 对象中定义的，且激活的 uniform 变量在 ShaderProgram 执行 link 成功后被初始化为 0。它们将保留通过调用此方法分配给它们的值，直到再次将其初始化为 0 时，也就是 ShaderProgram 对象上发生下一次成功的 link 操作为止。

```
void gl.uniform1f(location, v0);
void gl.uniform1fv(location, value);
void gl.uniform1i(location, v0);
void gl.uniform1iv(location, value);

void gl.uniform2f(location, v0, v1);
void gl.uniform2fv(location, value);
void gl.uniform2i(location, v0, v1);
void gl.uniform2iv(location, value);

void gl.uniform3f(location, v0, v1, v2);
void gl.uniform3fv(location, value);
void gl.uniform3i(location, v0, v1, v2);
void gl.uniform3iv(location, value);

void gl.uniform4f(location, v0, v1, v2, v3);
void gl.uniform4fv(location, value);
void gl.uniform4i(location, v0, v1, v2, v3);
void gl.uniform4iv(location, value);
```

- `location`：[`WebGLUniformLocation`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLUniformLocation) 对象包含了将要修改的 uniform 属性位置。
- `value, v0, v1, v2, v3`：新的值将被用于 uniform 变量。可能的类型：
  - 浮点值 [`Number`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number)(方法名跟"f").
  - 浮点数组 (例如 [`Float32Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) 或 [`Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array) 的数组) 用于浮点型向量方法 (方法名跟 "fv").
  - 整型值 [`Number`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number) (方法名跟"i").
  - 整型数组[`Int32Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Int32Array) 用于整型向量方法 (方法名跟 "iv").

##### createBuffer()

  **`createBuffer()`** 方法可创建并初始化一个用于储存顶点数据或着色数据的[`WebGLBuffer`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLBuffer)对象。

  语法：

```
gl.createBuffer();
```

  示例：

```
const buffer = gl.createBuffer();
```

##### bindBuffer()

  `bindBuffer()` 方法将给定的[`WebGLBuffer`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLBuffer)绑定到目标。

  语法： 

```
gl.bindBuffer(target, buffer);
```

- `target`：指定的目标，可能的值：

  - `gl.ARRAY_BUFFER`: 包含顶点属性的 Buffer，如顶点坐标，纹理坐标数据或顶点颜色数据。
  - `gl.ELEMENT_ARRAY_BUFFER`: 用于元素索引的 Buffer。
  - 当使用WebGL 2 context时，可以使用以下值：
    - `gl.COPY_READ_BUFFER`: 从一个 Buffer 对象复制到另一个 Buffer 对象。
    - `gl.COPY_WRITE_BUFFER`: 从一个 Buffer 对象复制到另一个 Buffer 对象。
    - `gl.TRANSFORM_FEEDBACK_BUFFER`: Buffer for transform feedback operations.
    - `gl.UNIFORM_BUFFER`: 用于存储统一块的 Buffer。
    - `gl.PIXEL_PACK_BUFFER`: 用于像素传输操作的 Buffer。
    - `gl.PIXEL_UNPACK_BUFFER`: 用于像素传输操作的 Buffer。

  示例：

```
const buffer = gl.createBuffer();

gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
```

##### bufferData()

  **`bufferData()`** 方法创建并初始化了 Buffer 对象的数据存储区（往缓冲区写入数据）。

  语法：

```
// WebGL1:
void gl.bufferData(target, size, usage);
void gl.bufferData(target, ArrayBuffer? srcData, usage);
void gl.bufferData(target, ArrayBufferView srcData, usage);

// WebGL2:
void gl.bufferData(target, ArrayBufferView srcData, usage, srcOffset, length);
```

- `target`：[`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定 Buffer 绑定点（要把缓冲区放在webgl 系统中的什么位置）。可取以下值：

  - `gl.ARRAY_BUFFER`: 包含顶点属性的 Buffer，如顶点坐标，纹理坐标数据或顶点颜色数据。
  - `gl.ELEMENT_ARRAY_BUFFER`: 用于元素索引的 Buffer。
  - 当使用WebGL 2 context时，可以使用以下值：
    - `gl.COPY_READ_BUFFER`: 从一个 Buffer 对象复制到另一个 Buffer 对象。
    - `gl.COPY_WRITE_BUFFER`: 从一个 Buffer 对象复制到另一个 Buffer 对象。
    - `gl.TRANSFORM_FEEDBACK_BUFFER`: 用于转换反馈操作的 Buffer。
    - `gl.UNIFORM_BUFFER`: 用于存储统一块的 Buffer。
    - `gl.PIXEL_PACK_BUFFER`: 用于像素转换操作的 Buffer。
    - `gl.PIXEL_UNPACK_BUFFER`: 用于像素转换操作的 Buffer。

- `size`：[`GLsizeiptr` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 设定 Buffer 对象的数据存储区大小。

- `srcData`：一个[`ArrayBuffer`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)，[`SharedArrayBuffer`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) 或者 [`ArrayBufferView`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/TypedArray) 类型的数组对象，将被复制到 Buffer 的数据存储区。如果为`null`，数据存储区仍会被创建，但是不会进行初始化和定义。

- `usage`：[`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定数据存储区的使用方法。可取以下值：

  - `gl.STATIC_DRAW`: 缓冲区的内容可能经常使用，而不会经常更改。内容被写入缓冲区，但不被读取。
  - `gl.DYNAMIC_DRAW`: 缓冲区的内容可能经常被使用，并且经常更改。内容被写入缓冲区，但不被读取。
  - `gl.STREAM_DRAW`: 缓冲区的内容可能不会经常使用。内容被写入缓冲区，但不被读取。
  - 当使用WebGL 2 context时，可以使用以下值：
    - `gl.STATIC_READ`: 缓冲区的内容可能经常使用，而不会经常更改。内容从缓冲区读取，但不写入。
    - `gl.DYNAMIC_READ`: 缓冲区的内容可能经常使用，并且经常更改。内容从缓冲区读取，但不写入。
    - `gl.STREAM_READ`: 缓冲区的内容可能不会经常使用。内容从缓冲区读取，但不写入。
    - `gl.STATIC_COPY`: 缓冲区的内容可能经常使用，而不会经常更改。用户不会从缓冲区读取内容，也不写入。
    - `gl.DYNAMIC_COPY`: 缓冲区的内容可能经常使用，并且经常更改。用户不会从缓冲区读取内容，也不写入。
    - `gl.STREAM_COPY`: 缓冲区的内容可能不会经常使用。用户不会从缓冲区读取内容，也不写入。

- srcOffset：[`GLuint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定读取缓冲时的初始元素索引偏移量。

- `length` 可选：[`GLuint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 默认为 0。

  示例：

```
const buffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
gl.bufferData(gl.ARRAY_BUFFER, 1024, gl.STATIC_DRAW);
```

##### enableVertexAttribArray()

  `enableVertexAttribArray()`方法，可以打开属性数组列表中指定索引处的通用顶点属性数组（开启顶点数据的批处理功能）。

  在 WebGL 中，作用于顶点的数据会先储存在[attributes](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API/Data#attributes)。这些数据仅对 JavaScript 代码和顶点着色器可用。属性由索引号引用到 GPU 维护的属性列表中。在不同的平台或 GPU 上，某些顶点属性索引可能具有预定义的值。创建属性时，WebGL 层会分配其他属性。

  无论怎样，都需要你使用`enableVertexAttribArray()`方法，来激活每一个属性以便使用，不被激活的属性是不会被使用的。一旦激活，以下其他方法就可以获取到属性的值了，包括[`vertexAttribPointer()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/vertexAttribPointer)，[`vertexAttrib*()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/vertexAttrib)，和 [`getVertexAttrib()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/getVertexAttrib)。

```
gl.enableVertexAttribArray(index);
```

  `index`：类型为[`GLuint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 的索引，指向要激活的顶点属性。如果您只知道属性的名称，不知道索引，您可以使用以下方法来获取索引[`getAttribLocation()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/getAttribLocation).

  示例：

```
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);

const aVertexPosition =
    gl.getAttribLocation(shaderProgram, "aVertexPosition");

gl.enableVertexAttribArray(aVertexPosition);
gl.vertexAttribPointer(aVertexPosition, vertexNumComponents,
      gl.FLOAT, false, 0, 0);

gl.drawArrays(gl.TRIANGLES, 0, vertexCount);
```

##### vertexAttribPointer()

  `vertexAttribPointer()`方法绑定当前缓冲区范围到`gl.ARRAY_BUFFER`,成为当前顶点缓冲区对象的通用顶点属性并指定它的布局 (缓冲区对象中的偏移量)，告诉显卡从当前绑定的缓冲区（bindBuffer() 指定的缓冲区）中读取顶点数据，将缓冲区对象分配给attribute 变量。

  语法： 

```
gl.vertexAttribPointer(index, size, type, normalized, stride, offset);
```

- `index`：A [`GLuint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) specifying the index of the vertex attribute that is to be modified. （指定要修改的顶点属性的索引）。

- `size`：A [`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) specifying the number of components per vertex attribute. Must be 1, 2, 3, or 4. （指定每个顶点属性的组成数量，必须是 1，2，3 或 4）。

- `type`：A [`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) specifying the data type of each component in the array. Possible values: （指定数组中每个元素的数据类型可能是，**一字节等于8位**）：

  - `gl.BYTE`:`signed 8-bit integer, with values in [-128, 127]`（有符号的 8 位整数，范围 [-128, 127]）
  - `gl.SHORT`: `signed 16-bit integer, with values in [-32768, 32767]`（有符号的 16 位整数，范围 [-32768, 32767]）
  - `gl.UNSIGNED_BYTE`: `unsigned 8-bit integer, with values in [0, 255]` （无符号的 8 位整数，范围 [0, 255]）
  - `gl.UNSIGNED_SHORT`: `unsigned 16-bit integer, with values in [0, 65535]` （无符号的 16 位整数，范围 [0, 65535]）
  - `gl.FLOAT`: `32-bit IEEE floating point number` （32 位 IEEE 标准的浮点数）
  - `When using a WebGL 2 context, the following values are available additionally`: 使用 WebGL2 版本的还可以使用以下值：
    - `gl.HALF_FLOAT`: `16-bit IEEE floating point number` （16 位 IEEE 标准的浮点数）

- `normalized`：A [`GLboolean` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) specifying whether integer data values should be normalized into a certain range when being casted to a float. （当转换为浮点数时是否应该将整数数值归一化到特定的范围）。

  - For types `gl.BYTE` and `gl.SHORT`, normalizes the values to [-1, 1] if true. （对于类型`gl.BYTE`和`gl.SHORT`，如果是 true 则将值归一化为 [-1, 1]）
  - For types `gl.UNSIGNED_BYTE` and `gl.UNSIGNED_SHORT`, normalizes the values to [0, 1] if true. （对于类型`gl.UNSIGNED_BYTE`和`gl.UNSIGNED_SHORT`，如果是 true 则将值归一化为 [0, 1]）
  - For types `gl.FLOAT` and `gl.HALF_FLOAT`, this parameter has no effect. （对于类型`gl.FLOAT`和`gl.HALF_FLOAT`，此参数无效）

- `stride`：一个 [`GLsizei` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types)，以字节为单位指定连续顶点属性开始之间的偏移量 (即数组中一行长度)。不能大于 255。如果 stride 为 0，则假定该属性是紧密打包的，即不交错属性，每个属性在一个单独的块中，下一个顶点的属性紧跟当前顶点之后（相邻两个顶点间的字节数，例子里写的是0，那就是顶点之间是紧挨着的）。

- `offset`：[`GLintptr` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types)指定顶点属性数组中第一部分的字节偏移量。必须是类型的字节长度的倍数（从缓冲区的什么位置开始存储变量，例子里写的是0，那就是从头开始存储变量）。

  示例：

```
gl.vertexAttribPointer(a_Position,2,gl.FLOAT,false,0,0);
```

##### isEnabled()

  **`isEnabled()`** 是 [WebGL API](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API) 方法之一，用来检测给定的 WebGL 功能项在当前上下文是否开启。

  `gl.DITHER`是默认启用，除了`gl.DITHER`所有的功能项都是未启用的。

  语法：

```
void gl.isEnabled(cap);
```

  `cap`：[`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定待检测的 WebGL 功能项。可能的值有：

| 常量                          | 描述                                                         |
| :---------------------------- | :----------------------------------------------------------- |
| `gl.BLEND`                    | 计算出的 fragment 颜色值的混合，详情看[`blendFunc()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/blendFunc). |
| `gl.CULL_FACE`                | 剔除多边形。 详情看[`cullFace()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/cullFace). |
| `gl.DEPTH_TEST`               | 深度比较和对深度缓冲区的更新。详情看 [`depthFunc()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/depthFunc). |
| `gl.DITHER`                   | 在颜色组件被写入颜色缓冲区之前对它们进行处理                 |
| `gl.POLYGON_OFFSET_FILL`      | 为多边形的fragment的深度值增加一个偏移量[`polygonOffset()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/polygonOffset). |
| `gl.SAMPLE_ALPHA_TO_COVERAGE` | Computation of a temporary coverage value determined by the alpha value. |
| `gl.SAMPLE_COVERAGE`          | 将片段的覆盖率与临时覆盖率的值相加。 详情看[`sampleCoverage()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/sampleCoverage). |
| `gl.SCISSOR_TEST`             | 剪切试验，丢弃剪切矩形以外的fragment。详情看 [`scissor()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/scissor). |
| `gl.STENCIL_TEST`             | 模版测试和模版缓冲区的更新。详情看[`stencilFunc()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/stencilFunc). |

  当使用 [WebGL 2 context](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL2RenderingContext) 的时候，下列附加的值也是可选用的。

| 常量                    | 描述                                                         |
| :---------------------- | :----------------------------------------------------------- |
| `gl.RASTERIZER_DISCARD` | Primitives are discarded immediately before the rasterization stage, but after the optional transform feedback stage. `gl.clear()` commands are ignored. |

  示例：

```
gl.isEnabled(gl.STENCIL_TEST);
// false
```

##### enable()

  `enable()` 方法，用于对该`webgl`上下文开启某种特性。

  语法：

```
void gl.enable(cap);
```

  `cap`：让 WebGL 开启某种特性，可能的值：

| Constant                      | Description                                                  |
| :---------------------------- | :----------------------------------------------------------- |
| `gl.BLEND`                    | 激活片元的颜色融合计算。参见 [`WebGLRenderingContext.blendFunc()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/blendFunc). |
| `gl.CULL_FACE`                | 激活多边形正反面剔除。参见[`WebGLRenderingContext.cullFace()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/cullFace). |
| `gl.DEPTH_TEST`               | 激活深度比较，并且更新深度缓冲区。参见[`WebGLRenderingContext.depthFunc()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/depthFunc). |
| `gl.DITHER`                   | 激活在写入颜色缓冲区之前，抖动颜色成分。                     |
| `gl.POLYGON_OFFSET_FILL`      | 激活添加多边形片段的深度值偏移。参见[`WebGLRenderingContext.polygonOffset()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/polygonOffset). |
| `gl.SAMPLE_ALPHA_TO_COVERAGE` | 激活通过 alpha 值决定的临时覆盖值计算。（抗锯齿）            |
| `gl.SAMPLE_COVERAGE`          | 激活使用临时覆盖值，位和运算片段的覆盖值。参见 [`WebGLRenderingContext.sampleCoverage()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/sampleCoverage). |
| `gl.SCISSOR_TEST`             | 激活剪裁测试，即丢弃在剪裁矩形范围外的片段。[`WebGLRenderingContext.scissor()`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLRenderingContext/scissor). |
| `gl.STENCIL_TEST`             | 激活模板测试并且更新模板缓冲区。参见[`WebGLRenderingContext.stencilFunc()` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/stencilFunc). |

  当使用 [WebGL 2 context](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL2RenderingContext)时，可以添加使用下面的值。

| Constant                | Description                                                  |
| :---------------------- | :----------------------------------------------------------- |
| `gl.RASTERIZER_DISCARD` | 图元光栅化阶段之前，但在任意的 transform 反馈之后，就立刻被丢弃。`gl.clear() 命令被忽略。` |

  示例：

```
gl.enable(gl.DITHER);
```

##### pixelStorei()

  是 [WebGL API](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API) 中用于图像预处理的函数

  语法：

```
void gl.pixelStorei(pname, param);
```

  参数：

- pname：`Glenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 类型，表示处理的方式。关于该参数可选值，请见下面表格。

  | 模式名称 (`pname`)                      | 描述                                                         | 类型                                                         | 默认值                     | param 的可选值                        | Specified in  |
  | :-------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :------------------------- | :------------------------------------ | :------------ |
  | `gl.PACK_ALIGNMENT`                     | Packing of pixel data into memory                            | [`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) | 4                          | 1, 2, 4, 8                            | OpenGL ES 2.0 |
  | `gl.UNPACK_ALIGNMENT`                   | Unpacking of pixel data from memory.                         | [`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) | 4                          | 1, 2, 4, 8                            | OpenGL ES 2.0 |
  | `gl.UNPACK_FLIP_Y_WEBGL`                | 如果为 true，则把图片上下对称翻转坐标轴 (图片本身不变)。     | [`GLboolean` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) | false                      | true, false                           | WebGL         |
  | `gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL`     | Multiplies the alpha channel into the other color channels   | [`GLboolean` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) | false                      | true, false                           | WebGL         |
  | `gl.UNPACK_COLORSPACE_CONVERSION_WEBGL` | Default color space conversion or no color space conversion. | [`GLenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) | `gl.BROWSER_DEFAULT_WEBGL` | `gl.BROWSER_DEFAULT_WEBGL`, `gl.NONE` | WebGL         |

示例：

```
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1);
```

  上面代码将图片进行上下翻转。

##### activeTexture()

  **`WebGLRenderingContext.activeTexture()`** 是 [WebGL API](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGL_API) 方法之一，用来激活指定的纹理单元。

  语法：

```
void gl.activeTexture(texture);
```

  参数：

  `texture`：需要激活的纹理单元。其值是 `gl.TEXTUREI` ，其中的 *I* 在 0 到 `gl.MAX_COMBINED_TEXTURE_IMAGE_UNITS - 1` 范围内（如：`gl.TEXTURE0`, `gl.TEXTURE1`)，gl.MAX_COMBINED_TEXTURE_IMAGE_UNITS值为32。

  示例：接下来调用 `gl.TEXTURE1` 作为当前纹理，随后对纹理状态的更改将会影响到这个纹理。

```
gl.activeTexture(gl.TEXTURE1);
```

##### createTexture()

  `WebGLRenderingContext.createTexture()` 方法创建并初始化了一个[`WebGLTexture`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLTexture) 目标。（创建一个纹理对象）

  语法：

```
WebGLTexture gl.createTexture();
```

  示例：

```
var canvas = document.getElementById("canvas");
var gl = canvas.getContext("webgl");
var texture = gl.createTexture();
```

##### bindTexture()

  **`WebGLRenderingContext.bindTexture()`** 方法将给定的 [`WebGLTexture`](https://developer.mozilla.org/zh-CN/docs/Web/API/WebGLTexture) 绑定到目标（绑定点）。（将纹理对象装进纹理单元里）

  语法：

```
void gl.bindTexture(target, texture);
```

  参数：

- `target`：指定绑定点（目标）或者说是纹理单元

  - `gl.TEXTURE_2D`: 二维纹理。
  - `gl.TEXTURE_CUBE_MAP`: 立方体映射纹理。

- `texture`：要绑定的纹理对象

  示例：

```
var canvas = document.getElementById("canvas");
var gl = canvas.getContext("webgl");
var texture = gl.createTexture();

gl.bindTexture(gl.TEXTURE_2D, texture);
```

  要检查当前纹理绑定，请查询 gl.TEXTURE_BINDING_2D 或 gl.TEXTURE_BINDING_CUBE_MAP 常量。

```
gl.getParameter(gl.TEXTURE_BINDING_2D);
```

##### texImage2D()

  **`WebGLRenderingContext.texImage2D()`** 方法指定了二维纹理图像。

  语法：

```
texImage2D(target, level, internalformat, width, height, border, format, type, pixels)
texImage2D(target, level, internalformat, format, type, pixels)
```

  参数：

- `target`：指定纹理的绑定对象。可能的值：

  - `gl.TEXTURE_2D`: 二维纹理贴图。
  - `gl.TEXTURE_CUBE_MAP_POSITIVE_X`:立方体映射纹理的正 X 面。
  - `gl.TEXTURE_CUBE_MAP_NEGATIVE_X`: 立方体映射纹理的负 X 面。
  - `gl.TEXTURE_CUBE_MAP_POSITIVE_Y`: 立方体映射纹理的正 Y 面。
  - `gl.TEXTURE_CUBE_MAP_NEGATIVE_Y`: 立方体映射纹理的负 Y 面。
  - `gl.TEXTURE_CUBE_MAP_POSITIVE_Z`: 立方体映射纹理的正 Z 面。
  - `gl.TEXTURE_CUBE_MAP_NEGATIVE_Z`: 立方体映射纹理的负 Z 面。

- `level`：[`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定详细级别。0 级是基本图像等级，n 级是第 n 个金字塔简化级。

- `internalformat`：指定纹理中的颜色组件。

  | Format          | Type                   | Channels | Bytes per pixel |
  | :-------------- | :--------------------- | :------- | :-------------- |
  | RGBA            | UNSIGNED_BYTE          | 4        | 4               |
  | RGB             | UNSIGNED_BYTE          | 3        | 3               |
  | RGBA            | UNSIGNED_SHORT_4_4_4_4 | 4        | 2               |
  | RGBA            | UNSIGNED_SHORT_5_5_5_1 | 4        | 2               |
  | RGB             | UNSIGNED_SHORT_5_6_5   | 3        | 2               |
  | LUMINANCE_ALPHA | UNSIGNED_BYTE          | 2        | 2               |
  | LUMINANCE       | UNSIGNED_BYTE          | 1        | 1               |
  | ALPHA           | UNSIGNED_BYTE          | 1        | 1               |

- `width`：指定纹理的宽度。

- `height`：指定纹理的高度。

- `border`：指定纹理的边框宽度。必须为 0。

- `format`：指定 texel 数据格式。在 WebGL 1 中，它必须与 `internalformat` 相同。

- `type`：指定 texel 数据的数据类型。可能的值

  - `gl.UNSIGNED_BYTE`: `gl.RGBA`每个通道 8 位
  - `gl.UNSIGNED_SHORT_5_6_5`: 5 bits 红，6 bits 绿，5 bits 蓝
  - `gl.UNSIGNED_SHORT_4_4_4_4`: 4 bits 红，4 bits 绿，4 bits 蓝，4 alpha bits.
  - `gl.UNSIGNED_SHORT_5_5_5_1`: 5 bits 红，5 bits 绿，5 bits 蓝，1 alpha bit.
  - 当使用`WEBGL_depth_texture` (en-US)扩展：
    - `gl.UNSIGNED_SHORT`
    - `gl.UNSIGNED_INT`
    - `ext.UNSIGNED_INT_24_8_WEBGL` (constant provided by the extension)
  - 当使用`OES_texture_float` (en-US)扩展 :
    - `gl.FLOAT`
  - 当使用`OES_texture_half_float` (en-US)扩展：
    - `ext.HALF_FLOAT_OES` (constant provided by the extension)

- `pixels`：下列对象之一可以用作纹理的像素源：

  - `ArrayBufferView`
    - [`Uint8Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) 如果 `type` 是 `gl.UNSIGNED_BYTE`则必须使用
    - [`Uint16Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Uint16Array) 如果 `type` 是 `gl.UNSIGNED_SHORT_5_6_5`, `gl.UNSIGNED_SHORT_4_4_4_4`, `gl.UNSIGNED_SHORT_5_5_5_1`, `gl.UNSIGNED_SHORT` 或`ext.HALF_FLOAT_OES`则必须使用
    - [`Uint32Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Uint32Array) 如果`type` 是 `gl.UNSIGNED_INT` 或`ext.UNSIGNED_INT_24_8_WEBGL`则必须使用
    - [`Float32Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) 如果`type` 是 `gl.FLOAT`则必须使用
  - [`ImageData`](https://developer.mozilla.org/zh-CN/docs/Web/API/ImageData),
  - [`HTMLImageElement`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLImageElement),
  - [`HTMLCanvasElement`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLCanvasElement),
  - [`HTMLVideoElement`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLVideoElement),
  - [`ImageBitmap`](https://developer.mozilla.org/zh-CN/docs/Web/API/ImageBitmap).

  示例：

```
gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, image);
```

##### `texParameter[fi]()`

  **`WebGLRenderingContext.texParameter[fi]()`** 方法用于设置纹理参数。

  语法：

```
void gl.texParameterf(GLenum target, GLenum pname, GLfloat param);
void gl.texParameteri(GLenum target, GLenum pname, GLint param);
```

  参数：

- `target`：指定绑定点 (目标)。可能的值：

  - `gl.TEXTURE_2D`: 二维纹理。
  - `gl.TEXTURE_CUBE_MAP`: 立方体纹理。

- `pname` 参数是 [`Glenum` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 指定要设置的纹理参数。

- `param` 参数是 [`GLfloat` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 或 [`GLint` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 已指定的 `pname`参数的值。

  | `pname`                                                      | 描述                 | `参数`                                                       |
  | :----------------------------------------------------------- | :------------------- | :----------------------------------------------------------- |
  | Available in WebGL 1                                         |                      |                                                              |
  | `gl.TEXTURE_MAG_FILTER`                                      | 纹理放大滤波器       | `gl.LINEAR` (默认值), `gl.NEAREST`.                          |
  | `gl.TEXTURE_MIN_FILTER`                                      | 纹理缩小滤波器       | `gl.LINEAR`, `gl.NEAREST`, `gl.NEAREST_MIPMAP_NEAREST`, `gl.LINEAR_MIPMAP_NEAREST`, `gl.NEAREST_MIPMAP_LINEAR` (默认值), `gl.LINEAR_MIPMAP_LINEAR`. |
  | `gl.TEXTURE_WRAP_S`                                          | 纹理坐标水平填充 `s` | `gl.REPEAT` (默认值),`gl.CLAMP_TO_EDGE`, `gl.MIRRORED_REPEAT`. |
  | `gl.TEXTURE_WRAP_T`                                          | 纹理坐标垂直填充 `t` | `gl.REPEAT` (默认值),`gl.CLAMP_TO_EDGE`, `gl.MIRRORED_REPEAT`. |
  | Additionally available when using the [`EXT_texture_filter_anisotropic` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/EXT_texture_filter_anisotropic) extension |                      |                                                              |
  | `ext.TEXTURE_MAX_ANISOTROPY_EXT`                             | 纹理最大向异性       | [`GLfloat` (en-US)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Types) 值。 |

  示例：

```
gl.texParameterf(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
gl.texParameteri(
  gl.TEXTURE_2D,
  gl.TEXTURE_MIN_FILTER,
  gl.LINEAR_MIPMAP_NEAREST,
);
```

##### generateMipmap()

  `WebGLRenderingContext.generateMipmap()` 方法会为 WebGLTexture 对象生成一组 mipmap。（用于生成分子贴图）。

  mipmap 用于创建物体之间的距离。对于距离较近的对象，会使用分辨率更高的 mipmap，对于距离较远的物体，则使用分辨率较低的 mipmap。它从纹理图像的分辨率开始，将分辨率减半，直到创建出 1x1 尺寸的纹理图像。

  语法：

```
generateMipmap(target)
```

  参数：

- `target`：指定绑定点 (目标)。可能的值：

  - `gl.TEXTURE_2D`: 二维纹理。
  - `gl.TEXTURE_CUBE_MAP`: 立方体纹理。

  示例：

```
gl.generateMipmap(gl.TEXTURE_2D);
```



### webgl与着色器

#### 顶点着色器

##### 简介

  着色器(Shader)是运行在GPU上的小程序。这些小程序为图形渲染管线的某个特定部分而运行。从基本意义上来说，着色器只是一种把输入转化为输出的程序。着色器也是一种非常独立的程序，因为它们之间不能相互通信；它们之间唯一的沟通只有通过输入和输出。

  顶点着色器程序用来描述顶点需要执行的模型变换、视变换、投影变换、光照（Transform and lighting）处理的顶点着色器程序源代码/可执行文件。可以作为顶点着色器的输入有：

- 用 `attribute` 修饰的属性, 可以传递顶点数据、纹理坐标等。
- 用 `uniform` 修饰的属性, 可以传递变换矩阵等。

顶点着色器常见的输出有:

- `gl_Position`, 将变换后的顶点数据进行输出。
- `gl_PointSize`, 设置点的大小。

在顶点着色器进行的业务处理有：

- 矩阵变换的计算
- 计算光照公式生成逐顶点颜色
- 生成/变换纹理坐标

##### 设置着色器

  顶点着色器代码在JavaScript中用字符串来描述，然后交给shader对象处理和编译。

```
 var vertexShaderSource =
  "attribute vec4 position;\n"+
  "void main() {\n"+
  "  gl_Position = position;\n"+
  "}\n";
```

  es6中可以利用模板字符串来设置顶点着色器的代码

```
 const vertexShaderSource = `
  attribute vec4 position
  
  void main() {
    gl_Position = position;
  }
  
`
```

  在HTML中也可以设置顶点着色器代码

```
<script id="vertexShader" type="x-shader/x-vertex">
  attribute vec4 position
  
  void main() {
    gl_Position = position;
  }
</script>

<script>
	const vertexShaderSource = document.querySelect('#vertexShader').textContent;
</script>
```

​    上面代码中，<script>标签中，type属性只要是浏览器不识别的属性就不会运行。

##### attribute变量

  GLSL 中另一种特殊的变量类型是 attribute 变量。attribute 变量只用于顶点着色器中，用来存储顶点着色器中每个顶点的输入（per-vertex inputs）。attribute 通常用来存储位置坐标、法向量、纹理坐标和颜色等。注意 attribute 是用来存储单个顶点的信息。

```
// position 是变量名 
const vertexShaderSource = `
  attribute vec4 position
  
  void main() {
    // 位置
    gl_Position = position;
  }
  
`
```

##### 数据类型

  和其他编程语言一样，GLSL有数据类型可以来指定变量的种类。GLSL中包含C等其它语言大部分的默认基础数据类型：`int`、`float`、`double`、`uint`和`bool`。GLSL也有两种容器类型，它们会在这个教程中使用很多，分别是向量(Vector)和矩阵(Matrix)。

**向量**

  GLSL中的向量是一个可以包含有1、2、3或者4个分量的容器，分量的类型可以是前面默认基础类型的任意一个。它们可以是下面的形式（`n`代表分量的数量）：

| 类型    | 含义                            |
| ------- | ------------------------------- |
| `vecn`  | 包含`n`个float分量的默认向量    |
| `bvecn` | 包含`n`个bool分量的向量         |
| `ivecn` | 包含`n`个int分量的向量          |
| `uvecn` | 包含`n`个unsigned int分量的向量 |
| `dvecn` | 包含`n`个double分量的向量       |

  大多数时候我们使用`vecn`，因为float足够满足大多数要求了。

  一个向量的分量可以通过`vec.x`这种方式获取，这里`x`是指这个向量的第一个分量。你可以分别使用`.x`、`.y`、`.z`和`.w`来获取它们的第1、2、3、4个分量。GLSL也允许你对颜色使用`rgba`，或是对纹理坐标使用`stpq`访问相同的分量。

```
const vertexShaderSource = `
  // position 是变量名 
  attribute vec4 position
  
  void main() {
    // 位置
    gl_Position = vec4(0, 0, 0, 1);
  }
  
`
```

##### js获取attribute变量

  首先编写顶点着色器字符串源文件。

```
const vertexShaderSource = `
  // position 是变量名 
  attribute vec4 a_position
  
  void main() {
    // 位置
    gl_Position = a_position;
  }
  
`
```

  调用`createShader()`方法创建着色器

```
const shader = createShader(gl.VERTEX_SHADER);
```

  将顶点着色器字符串源文件放入着色器中进行处理。

```
gl.shaderSource(shader, vertexShaderSource);
```

  将顶点着色器字符串源文件进行编译。

```
gl.compileShader(shader);
```

  创建`WebGLProgram`对象，并将编译后的顶点着色器添加到`WebGLProgram`对象中。

```
const program = gl.createProgram();

gl.attachShader(program, shader)
```

  启动`WebGLProgram`对象

```
gl.linkProgram(program);
```

   将`WebGLProgram`对象添加到当前的渲染状态中。

```
gl.useProgram(program);
```

  在JavaScript中调用`getAttribLocation()`方法来获取与`WebGLProgram`对象相关顶点着色器中对应变量。

```
const a_position = gl.getAttribLocation(program, 'a_position');
```

##### js设置attribute变量的值

  使用`getAttribLocation()`方法来获取attribute的变量值

```
const a_position = gl.getAttribLocation(program, 'a_position');
```

  使用`vertexAttrib[1234]f[v]()`设置该变量的值

```
gl.vertexAttrib2f(a_position, 0.0, 0.5);
```

##### js设置顶点着色器的位置

  顶点着色器字符串源代码

```
attribute vec4 a_position;
void main(){
   gl_PointSize = 10.0;
   gl_Position = a_position;
}
```

  使用`getAttribLocation()`方法来获取attribute对应顶点的位置变量

```
const a_position = gl.getAttribLocation(program, 'a_position');
```

  使用`vertexAttrib[1234]f[v]()`设置该变量的值

```
// x, y上的位置被修改
gl.vertexAttrib2f(a_position, 0.0, 0.5);
```

##### js设置顶点着色器顶点的大小

  顶点着色器字符串源代码

```
attribute vec4 a_position;
attribute folat a_pointSize;
void main(){
   gl_PointSize = a_pointSize;
   gl_Position = a_position;
}
```

  使用`getAttribLocation()`方法来获取attribute对应顶点的大小变量

```
const a_pointSize = gl.getAttribLocation(program, 'a_pointSize');
```

  使用`vertexAttribf()`设置该变量的值

```
// x, y上的位置被修改
gl.vertexAttrib1f(a_pointSize, 20);
```

##### 绘制多个点

  首先编写顶点着色器字符串源文件和片元着色器字符串源文件。

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`

const fragmentSource = `
  void main(){
    gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
`
```

  创建顶点着色器和片元着色器

```
// 顶点着色器
const vertexShader = gl.createShader(gl.VERTEX_SHADER);

// 片元着色器
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER);
```

  将顶点着色器字符串源文件和片元着色器源文件分别设置到顶点着色器和片元着色器中，并进行编译。

```
// 设置顶点着色器
gl.shaderSource(vertexShader, vertexSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentSource);
// 编译片元着色器
gl.compileShader(fragmentShader);
```

  创建`WebGLProgram`对象，并将着色器对象添加到刚刚创建的`WebGLProgram`对象中。

```
const program = gl.createProgram();

gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);
```

  启动并使用`WebGLProgram`对象。

```
// 启动  WebGLProgram
gl.linkProgram(program);

// 使用 WebGLProgram
gl.useProgram(program);
```

  此时界面还没有任何画面，使用`drawArrays()`方法可以绘制图形，但此时绘制的图形还只是一个顶点，并没有多个顶点。

  如果需要绘制多个顶点，需要设置每个顶点的坐标。

  首先设置每个顶点的坐标，只添加x坐标、y坐标（z坐标不添加默认为0）

```
const vertices = new Float32Array([
  // x坐标 , y坐标
    -0.7, 0.7,
    0.0, -0.7,
    0.7, 0.7,
    -0.7, -0.7,
    0.0, 0.7,
    0.7, -0.7
  ])
```

  现在上面的这些顶点数据是存储在js 缓存里的，着色器拿不到，所以需要建立一个着色器和js 都能进入的公共区，也就是`WebGLBuffer`缓冲区。

  创建缓冲区对象

```
const vertexBuffer = gl.createBuffer();
```

  将缓冲区对象绑定在webgl系统中。

```
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
```

  当缓冲区和着色器建立了绑定关系，我们就可以往这块空间写入数据了， 往缓冲区对象中写入数据

```
gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);
```

  现在着色器虽然绑定了缓冲区，可以访问里面的数据了，但是我们还得让着色器知道这个buffer缓冲区是给哪个变量的，比如上面的代码的buffer缓冲区用于控制点位的 attribute 变量。这样做是为了提高绘图效率。

  将缓冲区对象分配给 attribute 变量

```
// 首先获取需要分配给 attribute 变量的位置（也就是下标值）
const a_position = gl.getAttribLocation(program,'a_position');

// 将缓冲区对象分配给 attribute 变量
gl.vertexAttribPointer(a_Position, 2, gl.FLOAT, false, 0, 0);
```

  到了这里，着色就知道缓冲区的数据是给谁的了。因为咱们缓冲区里的顶点数据是数组，里面有多个顶点。所以我们得开启一个让着色器批量处理顶点数据的属性。默认着色器只会一个一个的接收顶点数据，然后一个一个的绘制顶点。

```
gl.enableVertexAttribArray(a_position);
```

  绘制图形，当然，在绘制图形前，也可以对背景颜色进行刷底色（使用`clearColor()`方法和`clear()方法`）

```
gl.drawArrays(gl.POINTS, 0, 6);
```

##### 绘制线

 `gl.drawArrays(mode,first,count)`方法根据`mode`的类型不同，可以绘制不同的图形。

- POINTS 可视的点
- LINES 单独线段
- LINE_STRIP 线条
- LINE_LOOP 闭合线条
- TRIANGLES 单独三角形
- TRIANGLE_STRIP 三角带
- TRIANGLE_FAN 三角扇

**gl.LINES**

  绘制一系列单独线段。每两个点作为端点，线段之间不连接。

  假设有6个点，那么会每两个点绘制一个线段，线段之间不连接，如图：

![image-20200927112630534](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/7c6d7807f1ae47adabb6ad7f0bbd39b7tplv-k3u1fbpfcp-zoom-in-crop-mark4536000.webp?lastModify=1697390358)

  代码：

  在绘制多个点的代码基础上，修改一些代码

```
// 首先修改顶点数量
const vertices = new Float32Array([
// x坐标 , y坐标
  -0.7, 0.7,
  0.0, 0.7,
  0.7, 0.7,
  -0.7, -0.7,
  0.0, -0.7,
  0.7, -0.7
])
```

  顶点着色器中去掉顶点的大小（不去也不会报错，但是为了严谨性，建议去掉）

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    // 去掉顶点大小
    // gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`
```

  修改`drawArrays()`方法的参数

```
gl.drawArrays(gl.LINES, 0, 6);
```

  线段的两个端点位置是根据顶点数据来连接的，第一个点坐标为（-0.7， 0.7），第二个坐标为（0， 0.7），那么第一个线段就是一个 y = 0.7（ -0.7 ≤ x ≤ 0.7）的线段。

  如果`drawArrays()`方法最后一个是单数，最后一个顶点会被省略。

```
gl.drawArrays(gl.LINES, 0, 5);
```

  在上面代码中，虽然有6个顶点，但是我们只需要绘制5个顶点，但是线段需要两个顶点，所以最后一个顶点被省略，不参与绘制。  

  如果`drawArrays()`方法最后一个是双数，但需要绘制的顶点数量超过给定的顶点数量，那么默认会添加多个坐标为（0， 1， 0，1）的顶点（根据差值计算）

```
gl.drawArrays(gl.LINES, 1, 6);
```

  上面代码中，我们有6个顶点，绘制的顶点是从第二个顶点开始绘制，第一个顶点不参与绘制，但是需要绘制6个顶点（`drawArrays()`方法第3个参数是6），就导致缺少一个顶点，webgl系统会帮你补齐一个顶点，该顶点默认为原点。

**LINE_STRIP**

  绘制一个线条。即，绘制一系列线段，上一点连接下一点。

  假设有6个点，那么会从第一个点依次连接绘制到最后一个点，如图：

![image-20200927113956696](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/df0f2fe0cd5f470e9a9da7d3348ea94ftplv-k3u1fbpfcp-zoom-in-crop-mark4536000.webp?lastModify=1697390358)

   代码：

  在绘制多个点的代码基础上，修改一些代码

```
// 首先修改顶点数量
const vertices = new Float32Array([
// x坐标 , y坐标
  -0.7, 0.7,
  0.0, 0.7,
  0.7, 0.7,
  -0.7, -0.7,
  0.0, -0.7,
  0.7, -0.7
])
```

  顶点着色器中去掉顶点的大小（不去也不会报错，但是为了严谨性，建议去掉）

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    // 去掉顶点大小
    // gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`
```

  修改`drawArrays()`方法的参数

```
gl.drawArrays(gl.LINES_STRIP, 0, 6);
```

  如果`drawArrays()`方法最后一个是双数，但需要绘制的顶点数量超过给定的顶点数量，那么默认会添加多个坐标为（0， 1， 0，1）的顶点（根据差值计算）

```
gl.drawArrays(gl.LINES, 1, 6);
```

  上面代码中，我们有6个顶点，绘制的顶点是从第二个顶点开始绘制，第一个顶点不参与绘制，但是需要绘制6个顶点（`drawArrays()`方法第3个参数是6），就导致缺少一个顶点，webgl系统会帮你补齐一个顶点，该顶点默认为原点。

**gl.LINE_LOOP**

  绘制一个线圈。即，绘制一系列线段，上一点连接下一点，并且最后一点与第一个点相连。

  假设有6个点，那么会从第一个点依次连接绘制到最后一个点，最后一个点会连接第一个点，形成闭环。

  代码：

  在绘制多个点的代码基础上，修改一些代码

```
// 首先修改顶点数量
const vertices = new Float32Array([
// x坐标 , y坐标
  -0.7, 0.7,
  0.0, 0.7,
  0.7, 0.7,
  -0.7, -0.7,
  0.0, -0.7,
  0.7, -0.7
])
```

  顶点着色器中去掉顶点的大小（不去也不会报错，但是为了严谨性，建议去掉）

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    // 去掉顶点大小
    // gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`
```

  修改`drawArrays()`方法的参数

```
gl.drawArrays(gl.LINES_LOOP, 0, 6);
```

  如果`drawArrays()`方法最后一个是双数，但需要绘制的顶点数量超过给定的顶点数量，那么默认会添加多个坐标为（0， 1， 0，1）的顶点（根据差值计算）

```
gl.drawArrays(gl.LINES, 1, 6);
```

  上面代码中，我们有6个顶点，绘制的顶点是从第二个顶点开始绘制，第一个顶点不参与绘制，但是需要绘制6个顶点（`drawArrays()`方法第3个参数是6），就导致缺少一个顶点，webgl系统会帮你补齐一个顶点，该顶点默认为原点。

##### 绘制三角面

**gl.TRIANGLES**

  绘制一个三角形，每3个顶点绘制一个三角形。

  在绘制多个点的代码基础上，修改一些代码，就可以实现绘制三角面。

  首先修改顶点着色器，去掉顶点的大小，因为这个属性是控制顶点大小的，已经不需要显示顶点了。

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    // 去掉顶点的大小
    // gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`
```

  最后是修改`drawArrays()`方法参数

```
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

  对于面的绘制， 们首先要知道一个原理：

- 面有正反两面。
- 面向我们的面，如果是正面，那它必然是逆时针绘制的；
- 面向我们的面，如果是反面，那它必然是顺时针绘制的；

![image-20200927161356266](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/f946fdc600a0480d8bef0fb37160369btplv-k3u1fbpfcp-zoom-in-crop-mark4536000.webp?lastModify=1697390358)

  当需要绘制的顶点不是3的倍数时（`drawArrays()`方法第三个参数不是3的倍数时），则会丢弃多余的顶点。

```
gl.drawArrays(gl.TRIANGLES, 0, 5);
```

  对于上面代码只绘制5个顶点，但每3个顶点才会绘制一个三角形，所以第4、5个点被丢弃（不参与绘制）。

  当需要绘制的顶点是3的倍数时（`drawArrays()`方法第三个参数是3的倍数时），但顶点数据量不满足所需绘制的顶点数量（也就是上面代码中vertices变量的长度不满足`drawArrays()`方法第三个参数），webgl系统会帮你补齐所需顶点，顶点默认为原点。

```
gl.drawArrays(gl.TRIANGLES, 1, 6);
```

  上面代码中，`drawArrays()`方法第三个参数是6，表示我们需要绘制6个点，虽然我们给出6了个点，但我们从第二个点开始绘制，第一个不参与，那么webgl会帮你补齐一个顶点，该顶点坐标为原点。

```
gl.drawArrays(gl.TRIANGLES, 2, 6);
```

  对于上面代码，虽然补齐2个顶点，但是顶点都是原点，所以还是绘制不出两个三角形。

**gl.TRIANGLE_STRIP**

  gl.TRIANGLE_STRIP 绘制三角带，第二个三角形以第一个三角形的最后两个顶点加额外一个三角形绘制。

![image-20200930230050526](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/e97e0b2f7d7f43d88fb6421e827cb65atplv-k3u1fbpfcp-zoom-in-crop-mark4536000.webp?lastModify=1697390358)

  代码：

  只修改`drawArrays()`方法的第一个参数

```
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 6);
```

  假设绘制有6个顶点（a，b，c，d，e，f），每3个顶点绘制一个三角形，如果`drawArrays()`方法第一个参数是`gl.TRIANGLES`，那么会绘制出两个三角形（abc、def）。

  对于三角带来说（`drawArrays()`方法第一个参数是`gl.TRIANGLE_SIRIP`)，第二个三角形以第一个三角形的最后两个顶点加额外一个三角形绘制，也就是绘制出4个三角形(abc,    ，cde，def)。

**gl.TRIANGLE_FAN**

  `gl.TRIANGLE_FAN`绘制三角扇。每个三角形都有一个公共顶点，也就是第一个顶点。第二个三角形以第一个三角形的最后一个顶点，加上一个公共顶点，再加上额外的一个顶点绘制。

![image-20200927160758122](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/5dd9fe9309594ebe89bc650d2d8cfeeftplv-k3u1fbpfcp-zoom-in-crop-mark4536000.webp?lastModify=1697390358)

  代码：

  只修改`drawArrays()`方法的第一个参数

```
gl.drawArrays(gl.TRIANGLE_FAN, 0, 6);
```

  假设绘制6个点（a，b，c，d，e，f），那么第一个顶点为公共顶点，也就是a为公共顶点，那么绘制的4个三角形分别为（abc，acd，ade，aef）

##### 绘制矩形

  由于webgl只能绘制三角形，所以绘制一个矩形，相当于绘制两个三角形。

  修改绘制三角形的代码

  代码：

```
// 修改顶点数据
const vertices = new Float32Array([
  // x坐标 , y坐标
    -0.7, 0.7,
    0.0, 0.7,
    -0.7, 0,
    0, 0
  ])

// 修改drawArrays()方法参数
// 使用三角带完成矩形绘制
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```



#### 片元着色器

##### 简介

  片元着色器程序是用来描述片段上执行操作(如颜色混合)的片元着色器程序源代码/可执行文件。 在片元着色器中的输入有：

- 在光栅化阶段通过插值为每个片段生成的纹理坐标。

- 用 `uniform` 修饰的属性, 可以传递在片元着色器需要使用的数据等。

- 用 `sampler2D` 修饰的属性, 传递纹理对象，实际上传递的是对应的纹理单元(texture unit)索引号。

  片元着色器的常用输出：

- `gl_FragColor` 输出每个片段的颜色。

  在片元着色器的业务处理有：

- 计算颜色

- 获取纹素

- 往像素点中填充颜色值 它可以用于图片/视频中每个像素的颜色填充【比如给视频添加滤镜，实际上就是将视频中每个图片的像素点颜色填充进行修改】

##### 设置着色器

```
片元着色器代码在JavaScript中用字符串来描述，然后交给shader对象处理和编译。
 var fragmentShaderSource = '' +
           'void main(){' +
           //定义片元颜色
           '   gl_FragColor = vec4(1.0,0.0,0.0,1.0);' +
           '}';
```

  es6中可以利用模板字符串来设置片元着色器的代码

```
const fragmentShaderSource = `
  void main() {
  	gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
`
```

  在HTML中也可以设置片元着色器代码

```
<script id="fragmentShader" type="x-shader/x-fragment">
  void main() {
  	gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
</script>

<script>
	const fragmentShaderSource = document.querySelect('#fragmentShader').textContent;
</script>
```

​    上面代码中，<script>标签中，type属性只要是浏览器不识别的属性就不会运行。

##### js获取uniform变量

  首先编写片元着色器字符串源文件。

```
const fragmentShaderSource = `
		// precision 精度的意思
		// 定义精度为 中等 float 类型
    precision mediump float;
    
    // uniform 限定符
    // vec4 变量的类型
    // u_FragColor 变量名
    uniform vec4 u_FragColor;
    void main() {
        gl_FragColor = u_FragColor;
    }
`
```

  调用`createShader()`方法创建着色器

```
const shader = createShader(gl.FRAGMENT_SHADER);
```

  将顶点着色器字符串源文件放入着色器中进行处理。

```
gl.shaderSource(shader, fragmentShaderSource);
```

  将顶点着色器字符串源文件进行编译。

```
gl.compileShader(shader);
```

  创建`WebGLProgram`对象，并将编译后的片元着色器添加到`WebGLProgram`对象中。

```
const program = gl.createProgram();

gl.attachShader(program, shader)
```

  启动`WebGLProgram`对象

```
gl.linkProgram(program);
```

   将`WebGLProgram`对象添加到当前的渲染状态中。

```
gl.useProgram(program);
```

  在JavaScript中调用`getUniformLocation()`方法来获取与`WebGLProgram`对象相关顶点着色器中对应变量。

```
const u_FragColor = gl.getUniformLocation(program, 'u_FragColor');
```

##### js设置uniform变量的值

  调用`uniform[1234][fi][v]()`方法可以设置uniform的变量

```
gl.uniform4f(u_FragColor,1.0,1.0,0.0,1.0);
```

##### 绘制圆形

  使用着色器内置的变量和方法

- distance(p1,p2) 计算两个点位的距离
- gl_PointCoord 片元在一个点中的位置，此位置是被归一化的
- discard 丢弃，即不会一个片元进行渲染

```
const fragmentShaderSource = `
		precision mediump float;
    uniform vec4 u_FragColor;
    void main() {
        float dist = distance(gl_PointCoord, vec2(0.5, 0.5));
        if(dist < 0.5) {
            gl_FragColor = u_FragColor;
        } else {
            discard;
        }
    }
`
```

  上面代码意思是先通过`distance()`方法求出片元着色器中在圆里的点，如果在圆中，那么就附上颜色，如果不在就什么都不做。

  当我们绘制一个点时，假设pointSize大小为20，那么在这个点中，存在400个像素点，每个像素点都算是一个片元着色器的点，都会去执行上面的代码。对于这400个像素点，webgl会当做一个点来绘制，长、宽都为1，所以圆心为（0.5， 0.5）。所以我们只需要计算出这400个像素点到圆心的距离是不是小于0.5（因为半径是0.5），就可以得到一个圆。



#### 简单封装webgl

```
// 调用返回一个对象
const defAttr=()=>({
  gl:null,
  vertices:[],
  geoData:[],
  size:2,
  attrName:'a_Position',
  count:0,
  types:['POINTS'],
})

export default class Poly{
  constructor(attr){
    // 将defAttr()返回的对象和attr对象复制并合并到this上
    Object.assign(this,defAttr(),attr)
    this.init()
  }
  init(){
    const {attrName,size,gl}=this
    // 没有webgl就返回
    if(!gl){return}
    
    // 创建缓冲区
    const vertexBuffer = gl.createBuffer()
    // 将缓冲区绑定到webgl系统中
    gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer)
    this.updateBuffer()
    
    // 获取该变量在attribute变量的位置
    const a_Position=gl.getAttribLocation(gl.program,attrName)
    
    // 将缓冲区对象分配给attribute 变量。
    gl.vertexAttribPointer(a_Position, size, gl.FLOAT, false, 0, 0)
    
    // 开启批量处理
    gl.enableVertexAttribArray(a_Position)
  }
  
  // 添加顶点
  addVertice(...params){
    this.vertices.push(...params)
    this.updateBuffer()
  }
  
  // 删除最后一个顶点
  popVertice(){
    const {vertices,size}=this
    const len=vertices.length
    vertices.splice(len-size,len)
    // 更新顶点数量
    this.updateCount()
  }
  
  // 基于顶点位置，修改顶点数据
  setVertice(ind,...params){
    const {vertices,size}=this
    const i=ind*size
    params.forEach((param,paramInd)=>{
      vertices[i+paramInd]=param
    })
  }
  
  // 更新缓冲区数据
  updateBuffer(){
    const {gl,vertices}=this
    this.updateCount()
    gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(vertices),gl.STATIC_DRAW)
  }
  
  // 更新顶点数量
  updateCount(){
    this.count=this.vertices.length/this.size
  }
  
  // 更新顶点
  updateVertices(params){
    const {geoData}=this
    const vertices=[]
    geoData.forEach(data=>{
      params.forEach(key=>{
        vertices.push(data[key])
      })
    })
    this.vertices=vertices
  }
  
  // 绘制图形
  draw(types=this.types){
    const {gl,count}=this
    for(let type of types){
      gl.drawArrays(gl[type],0,count);
    }
  }
}
```

### 视图矩阵

  视图矩阵是用于确定相机角度和位置的矩阵。

![image-20211109204350902](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/5b80967fffda4458ae4f2ac46d00c04ctplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

- 视点：相机的位置

- 视线方向：相机所看的方向

- 上方向：相机绕视线转动的方向

  我们可以默认相机的视点就在零点，相机看向-z方向，其上方向就是y轴。当我我们改变的相机的视点、视线和上方向的时候，只要相对的去改变场景中的物体即可。而这个相对的去改变场景中的物体的矩阵，就是视图矩阵。

![image-20211125193001560](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/05716b8e5480458d83bbb8b6a0080abftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

通过上面原理，我们可以知道，想要计算视图矩阵，只要让其满足以下条件即可：

1. 把视点e(ex,ey,ez)对齐到 O点上
2. 把视线c(cx,cy,cz) 旋转到-z 轴上
3. 把上方向b(bx,by,bz) 旋转到y 轴上
4. 把c与b的垂线a(ax,ay,az) 旋转到x 轴上

接下来我们便可以考虑如何通过算法实现上面的操作了。

**计算视图矩阵**

  先位移：写出把视点e(ex,ey,ez) 对齐到 O点上的行主序位移矩阵mt

```
mt=[
  1,0,0,-ex,
  0,1,0,-ey,
  0,0,1,-ez,
  0,0,0,1,
]
```

   原来视点e(ex,ey,ez)位移到原点（0,0,0）

写出把{o;x,y,-z} 对齐到{e;a,b,c} 的行主序旋转矩阵mr1

   把视点e的a,b,-c的x 分量写入mr1的第1行；

   把视点e的a,b,-c的y 分量写入mr1的第2行；

   把视点e的a,b,-c的z 分量写入mr1的第3行；

```
mr1=[
     ax, bx, -cx, 0,
     ay, by, -cy, 0,
     az, bz, -cz, 0,
     0,  0,   0,  1
]
```

  因为正交旋转矩阵的逆矩阵就是其转置矩阵，所以mr2就是mr1的转置矩阵。

```
mr2=[
     ax, ay, az, 0,
     bx, by, bz, 0,
    -cx,-cy,-cz, 0,
     0,  0,   0, 1
]
```

  视图矩阵=mr2*mt

代码实现：基于视点、目标点、上方向生成视图矩阵。

```
function getViewMatrix(e, t, u) {
  //基向量c，视线
  const c = new Vector3().subVectors(e, t).normalize()
  //基向量a，视线和上方向的垂线
  const a = new Vector3().crossVectors(u, c).normalize()
  //基向量b，修正上方向
  const b = new Vector3().crossVectors(c, a).normalize()
  //正交旋转矩阵
  const mr = new Matrix4().set(
    ...a, 0,
    ...b, 0,
    -c.x, -c.y, -c.z, 0,
    0, 0, 0, 1
  )
  //位移矩阵
  const mt = new Matrix4().set(
    1, 0, 0, -e.x,
    0, 1, 0, -e.y,
    0, 0, 1, -e.z,
    0, 0, 0, 1
  )
  return mr.multiply(mt).elements
}
```

 在其中我借助了Three.js 的Vector3 对象

- subVectors(e, t) 向量e减向量t
- normalize() 向量的归一化
- crossVectors(u, d) 向量u 和向量d的叉乘

```
// 叉乘
crossVectors( a, b ) {
  const ax = a.x, ay = a.y, az = a.z;
  const bx = b.x, by = b.y, bz = b.z;
  this.x = ay * bz - az * by;
  this.y = az * bx - ax * bz;
  this.z = ax * by - ay * bx;
  return this;
}
```

![image-20211126112152482](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/805bfbc5351d4c0b84dab87e113874fdtplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  视线c 之所以是视点e减目标点t，是为了取一个正向的基向量。

```
c=(e-t)/|e-t|
c=(0,0,2)/2
c=(0,0,1)
```

  基向量a是上方向u和向量c的叉乘

```
a=u^c/|u^c|
a=(cos30°,0,0)/cos30°
a=(1,0,0)
```

  基向量b是向量c和向量a的叉乘，可以理解为把上方向摆正。

```
b=c^a/|c^a|
b=(0,1,0)/1
b=(0,1,0)
```

  **测试**

  修改顶点着色器的源码

```
const vertexSource = `
    attribute vec4 a_Position;
    //视图矩阵
    uniform mat4 u_ViewMatrix;
    void main(){
      gl_Position = u_ViewMatrix*a_Position;
    }`
```

  建立视图矩阵，并传递给顶点着色器

```
const u_ViewMatrix = gl.getUniformLocation(gl.program, 'u_ViewMatrix')
const viewMatrix = getViewMatrix(
  new Vector3(0.3, 0.2, 0.5),
  new Vector3(0.0, 0.1, 0),
  new Vector3(0, 1, 0)
)
gl.uniformMatrix4fv(u_ViewMatrix, false, viewMatrix)
```

  绘图方法

```
gl.clearColor(0.0, 0.0, 0.0, 1.0);
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.LINES, 0, indices.length);
```

### 模型矩阵

  模型矩阵可以对物体进行位移、旋转、缩放变换。

  比如我们想让物体沿y 旋转。

  在顶点着色器中添加一个模型矩阵

```
const vertexSource = `
    attribute vec4 a_Position;
    //模型矩阵
    uniform mat4 u_ModelMatrix;
    //视图矩阵
    uniform mat4 u_ViewMatrix;
    void main(){
      gl_Position = u_ViewMatrix*u_ModelMatrix*a_Position;
    }
`
```

  在js中建立模型矩阵，并传递给顶点着色器

```
const u_ModelMatrix = gl.getUniformLocation(gl.program, 'u_ModelMatrix')
const u_ViewMatrix = gl.getUniformLocation(gl.program, 'u_ViewMatrix')

const modelMatrix = new Matrix4()
const viewMatrix = new Matrix4().lookAt(
    new Vector3(0, 0.25, 1),
    new Vector3(0, 0, 0),
    new Vector3(0, 1, 0),
)

gl.uniformMatrix4fv(u_ModelMatrix, false, modelMatrix.elements)
gl.uniformMatrix4fv(u_ViewMatrix, false, viewMatrix.elements)
```

### webgl纹理

  纹理，通常指的就是二维的栅格图像，我们可以将其作为webgl图形的贴图。

  而在webgl 里，还有一个纹理对象的概念，它是对图像又做了一层封装。

#### 栅格系统

  我们在说图像的时候，往往都是指点阵图、栅格图、位图。

  而与其相对应的是图形，也做矢量图。

  接下来说的纹理，就是属于图像，其图像的建立和显示会遵循栅格系统里的规范。

  比如，所有图像都是由像素组成的，在webgl里我们把像素称为片元，像素是按照相互垂直的行列排列的。

如下图：

![image-20210410110359011](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/b7b8ed96b098427291f37007f0d43ab3tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  将其放大后就可以看见其中的栅格：

![image-20210410103136813](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/f48bc88ed38543349fd29ebb2aad85c5tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  图像中的每个像素都可以通过行数y和列数x来找到，由(x,y) 构成的点位，就是图像的像素坐标。

  因为canvas画布也是一张图像，所以图像的栅格坐标系和我们之前说过的canvas2d的坐标系是一样的，我们可以简单回顾一下：

![image-20200910145149750](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/d847c9862f7d435b919496ce93dd8c0dtplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  栅格坐标系的原点在左上角。

  栅格坐标系的y 轴方向是朝下的。

  栅格坐标系的坐标基底由两个分量组成，分别是一个像素的宽和一个像素的高。

#### 图钉

  webgl中，图钉的位置是通过uv坐标来控制的，图钉的uv坐标和顶点的webgl坐标是两种不同的坐标系统，之后我们会其相互映射，从而将图像特定的一块区域贴到webgl图形中。

比如我将其映射到下面的蓝色三角形中：

![image-20210410105140824](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/cf986a7c384b4ad893c9c9e6387f12d0tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  注：我们在webgl里打图钉的时候不会发生边界线的扭曲，上图重在示意。

#### uv坐标系

  我们在webgl里打图钉的时候，要考虑图钉在图像中的定位。

  说到定位，大家不要先想位置，而是要先想坐标系，咱们接下来说一下图钉使用的uv坐标系。

![image-20210410111947068](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/2c7f94b1fc5f481c8cab3ba67c21a143tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  uv坐标系，也叫st坐标系，大家以后见到了知道是一回事即可。

  uv坐标系的坐标原点在图像的左下角，u轴在右，v轴在上。

  u轴上的1个单位是图像的宽；

  v轴上的一个单位是图像的高。

#### 采样器

  采样器是按照图钉位置从图像中获取片元的方式。

  我们在图像中所打的图钉位置，并不是图像中某一个片元的位置，因为片元位置走的是栅格坐标系。

  所以我们需要一个采样器去对图钉的uv坐标系和像素的栅格坐标系做映射，从而去采集图像中图钉所对应的片元。

  着色器基于一张图像可以建立一个，或多个采样器，不同的采样器可以定义不同的规则去获取图像中的片元。

  采样器在着色器中是一种变量类型，写做sampler2D，它就像我们之前写过的vec4 类型一样，可以在片元着色器中通过uniform变量暴露给js，让js对其进行修改。

  既然js可以对采样器进行修改了，那js必然会以某种方式向着色器传递其建立采样器所需的数据。

#### 纹理对象

  着色器使用一个纹理对象，就可以建立一个采样器。

  纹理对象的建立需要一个图像源，比如Image 对象。

  同时，我们还需要设置纹理对象和图钉进行数据映射的方式。

  纹理对象是通过js 来建立的，js并不能直接将纹理对象传递给着色器。因为纹理对象说的是js 语言，说glsl es语言的着色器是不认识这种语言的。

  所以，webgl 在浏览器底层为纹理对象建立了一块缓冲区，缓存区可以理解为用于存放纹理对象的磁盘空间，这块空间可以将纹理对象翻译成着色器可以读懂的数据。

  之后我们会把这个空间的索引位置传给着色器，让着色器基于这个空间的索引位置，找到这个空间，然后再从空间中找到纹理对象，最后通过纹理对象建立采样器。

#### 纹理单元

  纹理单元是一种专门用来存放纹理对象的缓冲区，就像我们之前用createBuffer()方法建立的用于存储数据源的缓冲区一样。

  纹理单元是由webgl提前建立好的，只有固定的几个，如TEXTURE0|1|2|3|4|5|6|7|8，这就像我们实际中住的楼房单元一样，已经被webgl提前在浏览器中建立起来了，数量有限。

  纹理单元虽然无需我们自己建立，但需要我们自己激活，让其进入使用状态。

#### 整体代码

  修改顶点着色器源码：a_Pin 图钉位置，a_Position顶点的位置

```
const vertexSource = `
    attribute vec4 a_Position;
    attribute vec2 a_Pin;
    varying vec2 v_Pin;
    void main(){
      gl_Position = a_Position;
      v_Pin=a_Pin;
    }`
```

​    修改片元着色器源码

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    varying vec2 v_Pin;
    void main(){
      gl_FragColor=texture2D(u_Sampler,v_Pin);
    }
`
```

- sampler2D 是uniform 变量的类型，叫做二维取样器

- texture2D() 基于图钉从取样器中获取片元颜色

  初始化着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)
```

  建立数据源，并计算相应尺寸

```
//数据源
const source = new Float32Array([
    -0.5, 0.5, 0.0, 1.0,
    -0.5, -0.5, 0.0, 0.0,
    0.5, 0.5, 1.0, 1.0,
    0.5, -0.5, 1.0, 0.0,
]);
const FSIZE = source.BYTES_PER_ELEMENT;
//元素字节数
const elementBytes = source.BYTES_PER_ELEMENT
//系列尺寸
const posSize = 2
const PinSize = 2
//类目尺寸
const categorySize = posSize + PinSize
//类目字节数
const categoryBytes = categorySize * elementBytes
//系列字节索引位置
const posByteIndex = 0
const pinByteIndex = posSize * elementBytes
//顶点总数
const sourceSize = source.length / categorySize
```

  数据源中有两个系列，分别是顶点位置系列和图钉位置系列。

  将数据源写入到缓冲区，让attribute变量从其中寻找数据。

```
const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program,'a_Position');
gl.vertexAttribPointer(a_Position, posSize, gl.FLOAT, false, categoryBytes, posByteIndex);
gl.enableVertexAttribArray(a_Position);

const a_Pin = gl.getAttribLocation(gl.program, 'a_Pin');
gl.vertexAttribPointer(a_Pin, PinSize, gl.FLOAT, false, categoryBytes, pinByteIndex)
gl.enableVertexAttribArray(a_Pin);
```

  建立Image 图像作为图像源，当图像源加载成功后再贴图。

```
//对纹理图像垂直翻转
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1);

//激活纹理单元
gl.activeTexture(gl.TEXTURE0);

//纹理对象
const texture = gl.createTexture();
//把纹理对象装进纹理单元里
gl.bindTexture(gl.TEXTURE_2D, texture);
```

  创建图像元素

```
//image 对象
const image = new Image();
image.src = './images/erha2.jpg';
```

  当图像加载成功时再进行操作，不然会报错

```
image.onload = function () {
     //配置纹理图像
      gl.texImage2D(
        gl.TEXTURE_2D,
        0,
        gl.RGB,
        gl.RGB,
        gl.UNSIGNED_BYTE,
        image
    );

    //配置纹理参数
    gl.texParameteri(
        gl.TEXTURE_2D,
        gl.TEXTURE_MIN_FILTER,
        gl.LINEAR
    );

    //获取u_Sampler 
    const u_Sampler = gl.getUniformLocation(program, 'u_Sampler');
    //将0号纹理分配给着色器，0 是纹理单元编号
    gl.uniform1i(u_Sampler, 0);
    // 绘制
}
```

  绘制（要放置在图像加载成功的函数后面）

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
```

  如果图像的尺寸（宽和高）不是二的次幂，就不会显示图像。

### 纹理配置参数

   我们之前在贴图的时候，默认图像源的尺寸只能是2的n次方，比如2、4、8、16、……、256、512等。

如果我们把图像的尺寸改成非2次幂尺寸，如300*300，那贴图就无法显示。

我们要想解决这种问题，就得设置一下纹理的容器。

我们在图像上打图钉的时候，形成一块uv区域，这块区域可以理解为纹理容器。

纹理容器可以定义图钉区域的纹理如何显示在webgl图形中。

**非二次幂图像源的显示**

```
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_S,
    gl.CLAMP_TO_EDGE
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_T,
    gl.CLAMP_TO_EDGE
)
```

  TEXTURE_WRAP_S和TEXTURE_WRAP_T 就是纹理容器在s方向和t方向的尺寸，这里的s、t就是st坐标系里的s、t，st坐标系和uv坐标系是一回事。

  CLAMP_TO_EDGE 翻译过来就是边缘夹紧的意思，可以理解为任意尺寸的图像源都可以被宽高为1的uv尺寸夹紧。

  注：只有CLAMP_TO_EDGE 才能实现非二次幂图像源的显示，其它的参数都不可以

**纹理的复制**

  我们之前说过，uv坐标系的坐标基底分别是1个图片的宽和1个图片的高，可是如果我们将2个图片的宽高映射到了图形上会是什么结果呢？

默认是这样的：

![image-20210414102214146](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/7eeaf7fc34624513847845fcfaa06d6ctplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  这是由纹理容器的默认值决定的：

```
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_S,
    gl.REPEAT
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_T,
    gl.REPEAT
) 
```

  当设置上面的值后，纹理图片只能使用宽和高是二的次幂的图片。REPEAT 就是纹理重复的意思。

  除了改变纹理参数的配置，还要改变uv坐标系。

```
const [maxU, maxV] = [3, 2]
//数据源
const source = new Float32Array([
  -0.5, 0.5, 0.0, maxV,
  -0.5, -0.5, 0.0, 0.0,
  0.5, 0.5, maxU, maxV,
  0.5, -0.5, maxU, 0.0,
]);
```

  上面的数据源中，纹理绘制时一行有3个，一共有2行。

  更改maxU和maxV的值，可以改变纹理图形的排列方式。

**纹理的镜像复制**

```
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_S,
    gl.MIRRORED_REPEAT
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_T,
    gl.MIRRORED_REPEAT
)
```

  MIRRORED_REPEAT 就是镜像复制的意思。

  我们也可以通过使用CLAMP_TO_EDGE 只对某一个方向纹理镜像复制。

```
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_S,
    gl.MIRRORED_REPEAT
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_T,
    gl.CLAMP_TO_EDGE
)
```

  效果如下：

![image-20210414110040362](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/d798d529c71a442db3ccd67c0434c50ftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  当然也可以这样

```
gl.texParameteri(
  gl.TEXTURE_2D,
  gl.TEXTURE_WRAP_S,
  gl.REPEAT
)
gl.texParameteri(
  gl.TEXTURE_2D,
  gl.TEXTURE_WRAP_T,
  gl.MIRRORED_REPEAT
)
```

**分子贴图**

  分子贴图mipmap 是一种纹理映射技术。

  webgl中有一个正方形，它在canvas画布中显示的时候，占据了2*2个像素，我们要将一个8*8的图像源贴上去。

  正方形中肯定不能显示图像源中的所有像素，因为它只有2*2=4个像素。

  在Photoshop 中，会将图像源切割成2行、2列的色块，然后将每个色块的计算出颜色的均值交个正方形。

  在webgl 中也有类似的方法，并且它还有一层渲染性能的优化（Photoshop底层是否有这层优化我尚且不知）。

  接下来咱们就说一下这层优化优化的是什么。

  先想象一个场景，我要把1024*1024的图像源映射到canvas画布上2*2的正方形中，若把图像源分割求均值会产生庞大的数据运算，我们需要想办法把和正方形相映射的图像源的尺寸降到最小，比如就是2*2的。

  因此，我们就需要[分子贴图](https://link.juejin.cn?target=https%3A%2F%2Fbaike.baidu.com%2Fitem%2FMipmap%2F3722136%3Ffr%3Daladdin)了。

  分子贴图是一个基于分辨率等比排列的图像集合，集合中每一项的宽高与其前一项宽高的比值都是1/2

![img](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/bdddf390726146a2bb592db0c116fcactplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  在webgl 中，我们可以使用gl.generateMipmap() 方法为图像源创建分子贴图，

有了分子贴图后，之前2*2的正方形便会从分子集合中寻找与其分辨率最接近的分子图像。

  在找到分子图像后，就需要基于webgl图形的片元尺寸对其分割取色了。

对于取色的方法，咱们之前说一个均值算法，其实还有其它算法。

我们看一下webgl 给提供的方法。

```
//创建分子贴图
gl.generateMipmap(gl.TEXTURE_2D);
//定义从分子图像中取色的方法
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_MAG_FILTER,
    gl.LINEAR
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_MIN_FILTER,
    gl.LINEAR
)
```

  gl.texParameteri()方法中的第2个参数和第3个参数是键值对的关系。

  TEXTURE_MAG_FILTER和TEXTURE_MIN_FILTER，对应的是纹理在webgl图形中的缩放情况。

- TEXTURE_MAG_FILTER 纹理放大滤波器，是纹理在webgl图形中被放大的情况。

- TEXTURE_MIN_FILTER 纹理缩小滤波器，是纹理在webgl图形中被缩小的情况。

  TEXTURE_MAG_FILTER 具备以下参数：

- LINEAR (默认值) ，线性滤镜， 获取纹理坐标点附近4个像素的加权平均值，效果平滑

- NEAREST 最近滤镜， 获得最靠近纹理坐标点的像素 ，效果锐利

  XTURE_MIN_FILTER 具备以下参数：

- LINEAR 线性滤镜，获取纹理坐标点附近4个像素的加权平均值，效果平滑

- NEAREST 最近滤镜， 获得最靠近纹理坐标点的像素，效果锐利

- NEAREST_MIPMAP_NEAREST Select the nearest mip level and perform nearest neighbor filtering .（选择最近的 mip 层并执行近邻过滤 .）

- NEAREST_MIPMAP_LINEAR (默认值) Perform a linear interpolation between mip levels and perform nearest neighbor filtering within each .（在 mip 级别之间执行线性插值，并在每个级别内执行近邻滤波）

- LINEAR_MIPMAP_NEAREST Select the nearest mip level and perform linear filtering within it .（选择最近的 mip 级，并在其中执行线性滤波）

- LINEAR_MIPMAP_LINEAR Perform a linear interpolation between mip levels and perform linear filtering : also called trilinear filtering .（在 mip 级之间执行线性插值并进行线性滤波：也称为三线性滤波。）

  注：后面这4个与分子贴图相关的参数适合比较大的贴图，若是比较小的贴图，使用LINEAR 或NEAREST 就好

  注：缩小滤波器的默认值取色方法是NEAREST_MIPMAP_LINEAR ，这个方法会从分子贴图里找分子图像，然后从其中取色，然而当我们没有使用`gl.generateMipmap()`方法建立分子贴图的时候，就得给它一个不需要从分子贴图中去色的方法，如LINEAR或NEAREST。

**多纹理模型**

  在我们实际开发中，经常会遇到一个模型，多个纹理的的情况。

比如这个魔方：

![1](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/72451cb2753c4104be25e225b8579a07tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  有时候我们会很自然的想到一个面给它一个贴图，而实际上，最高效的方式是一个物体给它一个贴图，如下图：

![魔方](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/e3d782567a7a47739e595218c4f54ad5tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  这样我们只需要加载一次图片，建立一个纹理对象，做一次纹理和顶点数据的映射就可以了。

**案例**

  修改顶点着色器源码

```
const vertexSource = `
    attribute vec4 a_Position;
    attribute vec2 a_Pin;
    uniform mat4 u_ModelMatrix;
    varying vec2 v_Pin;
    void main(){
      gl_Position = u_ModelMatrix*a_Position;
      v_Pin=a_Pin;
    }
`
```

  修改片元着色器源码

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    varying vec2 v_Pin;
    void main(){
      gl_FragColor=texture2D(u_Sampler,v_Pin);
    }
`
```

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  数据源，一行有5个数据，其中，前3个是顶点所在位置的（x、y、z），后2个是uv坐标的（x、y），每一面是一个矩形，所以需要3个顶点绘制一个3角面，所以这里每一个面需要6个顶点。

```
//数据源
const source = new Float32Array([
  -0.5, -0.5, -0.5, 0, 0,
  -0.5, 0.5, -0.5, 0, 0.5,
  0.5, -0.5, -0.5, 0.25, 0,
  -0.5, 0.5, -0.5, 0, 0.5,
  0.5, 0.5, -0.5, 0.25, 0.5,
  0.5, -0.5, -0.5, 0.25, 0,

  -0.5, -0.5, 0.5, 0.25, 0,
  0.5, -0.5, 0.5, 0.5, 0,
  -0.5, 0.5, 0.5, 0.25, 0.5,
  -0.5, 0.5, 0.5, 0.25, 0.5,
  0.5, -0.5, 0.5, 0.5, 0,
  0.5, 0.5, 0.5, 0.5, 0.5,

  -0.5, 0.5, -0.5, 0.5, 0,
  -0.5, 0.5, 0.5, 0.5, 0.5,
  0.5, 0.5, -0.5, 0.75, 0,
  -0.5, 0.5, 0.5, 0.5, 0.5,
  0.5, 0.5, 0.5, 0.75, 0.5,
  0.5, 0.5, -0.5, 0.75, 0,

  -0.5, -0.5, -0.5, 0, 0.5,
  0.5, -0.5, -0.5, 0.25, 0.5,
  -0.5, -0.5, 0.5, 0, 1,
  -0.5, -0.5, 0.5, 0, 1,
  0.5, -0.5, -0.5, 0.25, 0.5,
  0.5, -0.5, 0.5, 0.25, 1,

  -0.5, -0.5, -0.5, 0.25, 0.5,
  -0.5, -0.5, 0.5, 0.25, 1,
  -0.5, 0.5, -0.5, 0.5, 0.5,
  -0.5, -0.5, 0.5, 0.25, 1,
  -0.5, 0.5, 0.5, 0.5, 1,
  -0.5, 0.5, -0.5, 0.5, 0.5,

  0.5, -0.5, -0.5, 0.5, 0.5,
  0.5, 0.5, -0.5, 0.75, 0.5,
  0.5, -0.5, 0.5, 0.5, 1,
  0.5, -0.5, 0.5, 0.5, 1,
  0.5, 0.5, -0.5, 0.75, 0.5,
  0.5, 0.5, 0.5, 0.75, 1,
]);
```

  设置顶点着色器如何去数据源拿数据

```
const FSIZE = source.BYTES_PER_ELEMENT;
//元素字节数
const elementBytes = source.BYTES_PER_ELEMENT
//系列尺寸
const posSize = 3
const pinSize = 2
//类目尺寸
const categorySize = posSize + pinSize
//类目字节数
const categoryBytes = categorySize * elementBytes
//系列字节索引位置
const posByteIndex = 0
const pinByteIndex = posSize * elementBytes
//顶点总数
const sourceSize = source.length / categorySize


const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(gl.program, 'a_Position');
gl.vertexAttribPointer(
    a_Position,
    posSize,
    gl.FLOAT,
    false,
    categoryBytes,
    posByteIndex
);
gl.enableVertexAttribArray(a_Position);
```

  设置uv坐标系如何去数据源获取数据

```
const a_Pin = gl.getAttribLocation(program, 'a_Pin');
gl.vertexAttribPointer(a_Pin, PinSize, gl.FLOAT, false, categoryBytes, pinByteIndex)
gl.enableVertexAttribArray(a_Pin);
```

  创建模型矩阵

```
const modelMatrix = new Matrix4()
const mx = new Matrix4().makeRotationX(0.02)
const my = new Matrix4().makeRotationY(0.02)
modelMatrix.multiply(mx)
const u_ModelMatrix = gl.getUniformLocation(program, 'u_ModelMatrix')
gl.uniformMatrix4fv(u_ModelMatrix, false, modelMatrix.elements)
```

  上面代码使用的方法来自于three.js的方法。

  创建纹理对象

```
//对纹理图像垂直翻转
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1);

//激活纹理单元
gl.activeTexture(gl.TEXTURE0);

//纹理对象
const texture = gl.createTexture();
//把纹理对象装进纹理单元里
gl.bindTexture(gl.TEXTURE_2D, texture);
```

  创建图像元素，并在图像加载成功时绘制魔方

```
//image 对象
const image = new Image();
image.src = './images/mf.jpg';
image.onload = function () {
    showMap()
}

function showMap() {
      //配置纹理图像
      gl.texImage2D(
        gl.TEXTURE_2D,
        0,
        gl.RGB,
        gl.RGB,
        gl.UNSIGNED_BYTE,
        image
    );

    //配置纹理参数
    gl.texParameteri(
        gl.TEXTURE_2D,
        gl.TEXTURE_MIN_FILTER,
        gl.LINEAR
    );

    gl.texParameteri(
      gl.TEXTURE_2D,
      gl.TEXTURE_WRAP_S,
      gl.CLAMP_TO_EDGE
  	);
    gl.texParameteri(
      gl.TEXTURE_2D,
      gl.TEXTURE_WRAP_T,
      gl.CLAMP_TO_EDGE
  	);
  

    //获取u_Sampler 
    const u_Sampler = gl.getUniformLocation(program, 'u_Sampler');
    //将0号纹理分配给着色器，0 是纹理单元编号
    gl.uniform1i(u_Sampler, 0);

    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
}
```

  绘制的魔方会有些奇怪，这里我们需要开启webgl的某个功能，下面的功能是webgl渲染时会让前面渲染的物体遮挡后面渲染的物体。

```
gl.enable(gl.DEPTH_TEST)
```

### 纹理合成

  纹理合成就是按照某种规则将多张图片合在一起。

**多图加载**

  纹理合成是需要多张图像源的，因此我们需要多张图像源都加载成功后，再去合成纹理。

  将图像的加载方法封装进一个Promise 中，等图像加载成功后，再resolve。

```
function imgPromise(img){
  return new Promise((resolve)=>{
    img.onload=function(){
        resolve(img);
    }
  });
}
```

  建立多个Image 对象

```
const originImg = new Image()
originImg.src = './https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b9460d7219f44f01adc7a21872af1cbb~tplv-k3u1fbpfcp-zoom-1.image'

const pattern = new Image()
pattern.src = './https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0bc02f918adf499592dc55d748e56ab8~tplv-k3u1fbpfcp-zoom-1.image'
```

  利用Promise.all 监听所有图片的记载成功

```
Promise.all([
    imgPromise(originImg),
    imgPromise(pattern),
]).then(() => {
    rect.maps = {
        u_Sampler: { image: originImg },
        u_Pattern: { image: pattern },
    }
    rect.updateMaps()
    render()
})
```

  等所有的图片都加载成功后，我们会往rect的maps 集合里写入贴图，然后对其更新和渲染。

#### 在片元着色器中合成纹理

  修改片元着色器的源码

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    uniform sampler2D u_Pattern;
    varying vec2 v_Pin;
    void main(){
      vec4 o=texture2D(u_Sampler,v_Pin);
      vec4 p=texture2D(u_Pattern,v_Pin);
      gl_FragColor=p*o;
    }`
```

  u_Sampler 是原始图片采样器，如下图

![dress](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/89aef4b7a96040c8a29ba9cf1d4ff477tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  u_Pattern 是纹理图案采样器

![pattern1](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/9c2e738c986a4198831f2ba05544023ftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  之后，我通过采样器找到原始图片和纹理图案的片元后，便可以对其进行运算；

```
vec4 o=texture2D(u_Sampler,v_Pin);
vec4 p=texture2D(u_Pattern,v_Pin);
gl_FragColor=p*o;
```

  上面的p*o便是在对片元做分量相乘的运算，这种算法会让原始图片的亮度变暗，有点类似于ps里的正片叠底。

![image-20210422100158033](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/8a79ad9f1fb442439fa32503c6c3e7bbtplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

举个例子说一下片元相乘的逻辑。

已知：

- 原始图像片元 o(ox,oy,oz,ow)
- 纹理图案片元 p(px,py,pz,pw)

求：p*o

解：

```
p*o=(px*ox,py*oy,pz*oz,pw*ow)
```

通过此例可知：因为片元分量的值域为[0,1]，所以p*o 的亮度小于等于p和o

- 当p=(1,1,1,1) 时，p*o=o

```
p*o=(1*ox,1*oy,1*oz,1*ow)
p*o=(ox,oy,oz,ow)
```

- 当p=(0,0,0,0) 时，p*o=(0,0,0,0)

**代码**

  修改顶点着色器源码

```
const vertexShaderSource = `
  attribute vec4 a_Position;
  attribute vec2 a_Pin;
  varying vec2 v_Pin;
  void main(){
    gl_Position = a_Position;
    v_Pin=a_Pin;
  }
`
```

  修改片元着色器源码

```
const fragmentShaderSource = `
  precision mediump float;
  uniform sampler2D u_Sampler;
  uniform sampler2D u_Pattern;
  varying vec2 v_Pin;
  void main(){
    vec4 o=texture2D(u_Sampler,v_Pin);
    vec4 p=texture2D(u_Pattern,v_Pin);
    gl_FragColor=p*o;
  }
`
```

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  数据源：一行4个数据，前两个代表顶点位置，后两个代表uv坐标系

```
//数据源
const source = new Float32Array([
  -0.4, 0.8, 0, 1,
  -0.4, -0.8, 0, 0.0,
  0.4, 0.8, 1.0, 1,
  0.4, -0.8, 1.0, 0.0,
]);
```

  告诉顶点着色器如何去数据源找数据

```
const FSIZE = source.BYTES_PER_ELEMENT;
//元素字节数
const elementBytes = source.BYTES_PER_ELEMENT
//系列尺寸
const posSize = 3
const pinSize = 2
//类目尺寸
const categorySize = posSize + pinSize
//类目字节数
const categoryBytes = categorySize * elementBytes
//系列字节索引位置
const posByteIndex = 0
const pinByteIndex = posSize * elementBytes
//顶点总数
const sourceSize = source.length / categorySize


const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');
gl.vertexAttribPointer(
    a_Position,
    posSize,
    gl.FLOAT,
    false,
    categoryBytes,
    posByteIndex
);
gl.enableVertexAttribArray(a_Position);

const a_Pin = gl.getAttribLocation(program, 'a_Pin');
gl.vertexAttribPointer(
    a_Pin,
    pinSize,
    gl.FLOAT,
    false,
    categoryBytes,
    pinByteIndex
);
gl.enableVertexAttribArray(a_Pin);
```

  添加多个图片

```
const originImg = new Image()
originImg.src = './images/dress.jpg'

const pattern = new Image()
pattern.src = './images/pattern1.jpg'
```

  对纹理对象进行图片的预处理

```
// 图片水平翻转
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1)
```

使用`Promise.all()`方法，等所有图片加载成功时再进行纹理对象的创建和使用

```
Promise.all([
  imgPromise(originImg),
  imgPromise(pattern),
]).then(() => {
  // ...
})
```

  `imgPromise()`函数源码

```
function imgPromise(img){
  return new Promise((resolve)=>{
    img.onload=function(){
        resolve(img);
    }
  });
}
```

  在then()方法中进行纹理对象的创建和使用

```
gl.activeTexture(gl.TEXTURE0)
const texture = gl.createTexture()
gl.bindTexture(gl.TEXTURE_2D, texture)

gl.activeTexture(gl.TEXTURE1)
const texture2 = gl.createTexture()
gl.bindTexture(gl.TEXTURE_2D, texture2)

// 设置二维纹理图像
gl.texImage2D(
    gl.TEXTURE_2D,
    0,
    gl.RGBA,
    gl.RGBA,
    gl.UNSIGNED_BYTE,
    originImg
)
// 生成分子贴图（如果没有设置gl.TEXTURE_MIN_FILTER为gl.LINEAR时需要设置）
gl.generateMipmap(gl.TEXTURE_2D)


gl.texImage2D(
  gl.TEXTURE_2D,
  0,
  gl.RGBA,
  gl.RGBA,
  gl.UNSIGNED_BYTE,
  pattern
)
// 生成分子贴图（如果没有设置gl.TEXTURE_MIN_FILTER为gl.LINEAR时需要设置）
gl.generateMipmap(gl.TEXTURE_2D)

// 将数据传给片元着色器
const u_Sampler = gl.getUniformLocation(program, 'u_Sampler')
gl.uniform1i(u_Sampler, 0)

const u_Pattern = gl.getUniformLocation(program, 'u_Pattern')
gl.uniform1i(u_Pattern, 1)
```

  绘制纹理

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
```

#### 纹理混合

  纹理混合就是按照一定比例，将第一张图像合到另一张图像上，这类似于ps 里的透明度合成。

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    uniform sampler2D u_Pattern;
    varying vec2 v_Pin;
    void main(){
      vec4 o=texture2D(u_Sampler,v_Pin);
      vec4 p=texture2D(u_Pattern,v_Pin);
      gl_FragColor=mix(o,p,1.0);
    }`
```

  上面的mix() 方法便是按照比例对两个纹理的合成方法。

  mix() 方法的返回数据类型会因其合成对象的不同而不同。

  其规则如下：

```
mix(m,n,a)=m+(n-m)*a
```

  举个例子：

  已知：

- m=3

- n=5

- a=0.5

  求：mix(m,n,a)

  解：

```
mix(m,n,a)=3+(5-3)*0.5
mix(m,n,a)=3+2*0.5
mix(m,n,a)=4
```

  再举个例子：

  已知：

- m=(1,2,3)

- n=(3,4,5)

- a=0.5

  求：mix(m,n,a)

  解：

```
mix(m,n,a)=(1+(3-1)*0.5,2+(4-2)*0.5,3+(5-3)*0.5)
mix(m,n,a)=(2,3,4)
```

简单总结一下mix(m,n,a) 方法的特性：

- 当a=0时，mix(m,n,a)=m
- 当a=1时，mix(m,n,a)=n

参考地址：[www.khronos.org/registry/Op…](https://link.juejin.cn?target=https%3A%2F%2Fwww.khronos.org%2Fregistry%2FOpenGL-Refpages%2Fgl4%2F)

利用纹理混合，我们可以实现转场动画。

#### 转场动画

  转场动画就是场景的淡入、淡出。

  我们可以将一个纹理理解为一个场景，利用转场动画实现淡入、淡出效果。

 .在片元着色器中，将mix()方法中的比值设置为uniform 变量。

**代码实现**

  修改顶点着色器源码

```
const vertexShaderSource = `
  attribute vec4 a_Position;
  attribute vec2 a_Pin;
  varying vec2 v_Pin;
  void main(){
    gl_Position = a_Position;
    v_Pin=a_Pin;
  }
`
```

  修改片元着色器源码

```
const fragmentShaderSource = `
  precision mediump float;
  uniform sampler2D u_Sampler;
  uniform sampler2D u_Pattern;
  uniform float u_Ratio;
  varying vec2 v_Pin;
  void main(){
    vec4 o=texture2D(u_Sampler,v_Pin);
    vec4 p=texture2D(u_Pattern,v_Pin);
    gl_FragColor=mix(o,p,u_Ratio);
  }
`
```

初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  数据源：一行4个数据，前两个代表顶点位置，后两个代表uv坐标系

```
//数据源
const source = new Float32Array([
  -0.4, 0.8, 0, 1,
  -0.4, -0.8, 0, 0.0,
  0.4, 0.8, 1.0, 1,
  0.4, -0.8, 1.0, 0.0,
]);
```

  告诉顶点着色器如何去数据源找数据

```
const FSIZE = source.BYTES_PER_ELEMENT;
//元素字节数
const elementBytes = source.BYTES_PER_ELEMENT
//系列尺寸
const posSize = 3
const pinSize = 2
//类目尺寸
const categorySize = posSize + pinSize
//类目字节数
const categoryBytes = categorySize * elementBytes
//系列字节索引位置
const posByteIndex = 0
const pinByteIndex = posSize * elementBytes
//顶点总数
const sourceSize = source.length / categorySize


const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');
gl.vertexAttribPointer(
    a_Position,
    posSize,
    gl.FLOAT,
    false,
    categoryBytes,
    posByteIndex
);
gl.enableVertexAttribArray(a_Position);

const a_Pin = gl.getAttribLocation(program, 'a_Pin');
gl.vertexAttribPointer(
    a_Pin,
    pinSize,
    gl.FLOAT,
    false,
    categoryBytes,
    pinByteIndex
);
gl.enableVertexAttribArray(a_Pin);
```

  添加多个图片

```
const originImg = new Image()
originImg.src = './images/dress.jpg'

const pattern = new Image()
pattern.src = './images/pattern1.jpg'
```

  对纹理对象进行图片的预处理

```
// 图片水平翻转
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1)
```

使用`Promise.all()`方法，等所有图片加载成功时再进行纹理对象的创建和使用

```
Promise.all([
  imgPromise(originImg),
  imgPromise(pattern),
]).then(() => {
  // ...
})
```

  `imgPromise()`函数源码

```
function imgPromise(img){
  return new Promise((resolve)=>{
    img.onload=function(){
        resolve(img);
    }
  });
}
```

  在then()方法中进行纹理对象的创建和使用

```
gl.activeTexture(gl.TEXTURE0)
const texture = gl.createTexture()
gl.bindTexture(gl.TEXTURE_2D, texture)

gl.activeTexture(gl.TEXTURE1)
const texture2 = gl.createTexture()
gl.bindTexture(gl.TEXTURE_2D, texture2)

// 设置二维纹理图像
gl.texImage2D(
    gl.TEXTURE_2D,
    0,
    gl.RGBA,
    gl.RGBA,
    gl.UNSIGNED_BYTE,
    originImg
)
// 生成分子贴图（如果没有设置gl.TEXTURE_MIN_FILTER为gl.LINEAR时需要设置）
gl.generateMipmap(gl.TEXTURE_2D)


gl.texImage2D(
  gl.TEXTURE_2D,
  0,
  gl.RGBA,
  gl.RGBA,
  gl.UNSIGNED_BYTE,
  pattern
)
// 生成分子贴图（如果没有设置gl.TEXTURE_MIN_FILTER为gl.LINEAR时需要设置）
gl.generateMipmap(gl.TEXTURE_2D)

// 将数据传给片元着色器
const u_Sampler = gl.getUniformLocation(program, 'u_Sampler')
gl.uniform1i(u_Sampler, 0)

const u_Pattern = gl.getUniformLocation(program, 'u_Pattern')
gl.uniform1i(u_Pattern, 1)
```

  绘制纹理

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
```

  添加动画

```
!(function ani() {
  count -= 0.008
  if(count <= 0) {
    count = 0
    return
  }

  gl.uniform1f(u_Ratio, count)
  gl.clear(gl.COLOR_BUFFER_BIT);
	gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
  requestAnimationFrame(ani)
})()
```

#### 使用蒙版实现花样转场

  蒙版是一种为图像的提供合成数据辅助图像。

  蒙版通常是黑白的，若是彩色，还需要将其转灰。

  蒙版中的片元数据是一种插值，并不是一种具备特定功能的数据。

  比如，我们可以将蒙版中的片元数据做为两张图像的亮度合成插值、饱和度合成插值、透明度合成插值等等。

  图像在显示的时候，白色区域会先显示，黑色区域会根据合成比值渐渐显示。

**代码实现**

  修稿片元着色器代码

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    uniform sampler2D u_Pattern;
    uniform sampler2D u_Gradient;
    uniform float u_Ratio;
    varying vec2 v_Pin;
    void main(){
      vec4 o=texture2D(u_Sampler,v_Pin);
      vec4 p=texture2D(u_Pattern,v_Pin);
      vec4 g=texture2D(u_Gradient,v_Pin);
      float f=clamp((g.r + u_Ratio), 0.0, 1.0);
      gl_FragColor=mix(o,p,f);
    }
`
```

  `u_Gradient`就是蒙版的图片

  `g.r + u_Ratio` 是让蒙版的亮度加上混合比值。

  在灰度图像里，片元的r,g,b 数据都可以表示亮度。

  clamp(n,min,max) 方法是用于限定数据极值的：

- 当n 小于min的时候返回min

- 当n 大于max的时候返回max

- 否则，返回n

  clamp(-1,0,1) =0

  clamp(2,0,1) =1

  clamp(0.5,0,1) =0.5

  刚开始`u_Ratio`的值为0，所以蒙版图像的片元数据中白色区域会先显示，黑色区域会根据合成比值渐渐显示。当`u_Ratio`的值慢慢增加到1时，黑色的区域会慢慢的显示。

  `clamp`函数保证了`g.r + u_Ratio`的值只会是`[0,1]`之间的数据。

#### 换装达人

  用一张黑白遮罩图对两个纹理图案进行裁剪，裁出裙子的区域。

![image-20210425165414583](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/5f0ab14096f847998d74e074496b25ectplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

![image-20210425165356288](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/4a7c80ab3417467abfb4c83a5fa17cbbtplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  对裙子区域的图案进行纹理混合

![image-20210425165047690](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/c90e7ce131494508b24765b3b0c18751tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  将纹理混合后的图案与原始图像进行正片叠底

![image-20210425165613574](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/904430a61d3e404d82cf9d62bb0075cftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

**代码实现**

  修改片元着色器源码

```
const fragmentSource = `
    precision mediump float;
    uniform sampler2D u_Sampler;
    uniform sampler2D u_Pattern1;
    uniform sampler2D u_Pattern2;
    uniform sampler2D u_Mask;
    uniform float u_Ratio;
    varying vec2 v_Pin;
    void main(){
      vec4 o=texture2D(u_Sampler,v_Pin);
      vec4 p1=texture2D(u_Pattern1,v_Pin);
      vec4 p2=texture2D(u_Pattern2,v_Pin);
      vec4 m=texture2D(u_Mask,v_Pin);
      vec4 p3=vec4(1,1,1,1);
      if(m.x>0.5){
        p3=mix(p1,p2,u_Ratio);
      } 
      gl_FragColor=p3*o;
    }
`
```

- o 原始图像

- p1 第1张纹理图案

- p2 第二张纹理图案

- m 蒙版图像

  通过m.x 来判断蒙版的黑白区域，m.y、m.z，或者m.r、m.g、m.b也可以。

  p3片元默认为白色vec4(1,1,1,1)。

  当m.x>0.5 时，p3为p1,p2的混合片元；

  最终的gl_FragColor颜色便是p3和原始片元o的正片叠底。

#### 跨域图像

  默认情况下请求跨域的图片是不能获取图片的信息

CORS 是Cross Origin Resource Sharing的简写，译作跨域资源共享。

CORS 是一种网页向图像服务器请求使用图像许可的方式。

CORS 的实现过程如下：

1.先让服务器向其它域名放权，比如 Apache 服务器需要这样设置：

```
Header set Access-Control-Allow-Origin "*"
```

上面代码的意思就是允许其它域名的网页跨域获取自己服务端的资源。

上面的* 是允许所有域名获取其服务端资源。

我们也可以写具体的域名，从而允许特定域名获取其服务端资源。

2.在网页里，通过特定的方法告诉服务端，我需要跨域获取你的资源。

其代码如下：

```
const image = new Image()
image.src = 'http://img.yxyy.name/erha.jpg'
image.setAttribute("crossOrigin", 'Anonymous')
```

 有了上面crossOrigin 属性的设置，无论是在canvas 2d里使用此图像源，还是在webgl里使用此图像源，都不会报错。

   crossOrigin 接收的值有三种：

- undefined 是默认值，表示不需要向其它域名的服务器请求资源共享
- anonymous 向其它域名的服务器请求资源共享，但不需要向其发送任何信息
- use-credentials 向其它域名的服务器请求资源共享，并发送 cookies 等信息，服务器会通过这些信息决定是否授权

#### 视频贴图

  之前使用texImage2D 方法将Image 图像源装进了纹理对象里

```
gl.texImage2D(
    gl.TEXTURE_2D,
    0,
    gl.RGB,
    gl.RGB,
    gl.UNSIGNED_BYTE,
    image
)
```

  我们也可以把上面的image 换成video 对象。

```
gl.activeTexture(gl.TEXTURE0)
const texture = gl.createTexture()
gl.bindTexture(gl.TEXTURE_2D, texture)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_MIN_FILTER,
    gl.LINEAR
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_S,
    gl.CLAMP_TO_EDGE
)
gl.texParameteri(
    gl.TEXTURE_2D,
    gl.TEXTURE_WRAP_T,
    gl.CLAMP_TO_EDGE
)
```

  获取采样器对应的uniform 变量，并将纹理单元号赋给它。

```
const u_Sampler = gl.getUniformLocation(gl.program, 'u_Sampler')
gl.uniform1i(u_Sampler, 0)
```

  建立video 对象，并播放

```
const video = document.createElement('video');
video.src = 'http://img.yxyy.name/ripples.mp4';
video.autoplay = true;
video.muted = true;
video.loop = true;
video.setAttribute("crossOrigin", 'Anonymous');
video.play()
video.addEventListener('playing', () => {
    ani()
})
```

  在video 对象播放时，向纹理对象连续写入video

```
function render() {
    gl.texImage2D(
        gl.TEXTURE_2D,
        0,
        gl.RGB,
        gl.RGB,
        gl.UNSIGNED_BYTE,
        video
    )
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, sourceSize);
    requestAnimationFrame(render)
}
```

### glsl 基础

#### 概述

  GLSL ES是在GLSL（OpenGL着色器语言）的基础上，删除和简化了一部分功能后形成的，ES版本主要降低了硬件功耗，减少了性能开销。

  实际上WebGL并不支持GLSL ES的所有特性，所以大家以后在WebGL API里可能会遇到部分参数无效的情况。

  GLSL ES 是写在着色器中的，其具备以下基本规范：

1.大小写敏感

2.语句末尾必须要有分号

3.以main函数为主函数

4.注释语法和js 一样

- 单行: //
- 多行: /**/

5.基本数据类型：

- 数字型
  - 浮点型 float，如1.0
  - 整型 int，如1
- 布尔型 bool
  - true
  - false

#### 变量

##### 声明变量的方法

  GLSL ES是强类型语言，在声明变量的时候应该指明变量类型，如：

```
float f=1.0;
int i=1;
bool b=true;
```

##### 变量命名规范

- 只能包括a-z,A-Z,0-9,_
- 变量名首字母不能是数字
- 不能是GLSL 关键字，如attribute,vec4,bool
- 不能是GLSL 保留字，如cast,class,long
- 不能以下单词开头：gl_, webgl_, *webgl*

##### 变量的赋值

  变量使用等号=赋值，=两侧的数据类型需要一致。

```
int i=8; // ✔
int i=8.0; // ✖
float f=8; // ✖
float f=8.0; // ✔
```

##### 变量的类型转换

  有时候，我们需要将类型a 的数据转成类型b 的数据，交给类型为b 的变量。

  比如，我要把整形数字转成浮点型交给浮点型变量：

```
float f=float(8)
```

  上面的float() 方法便是类型转换方法。

  基础数据的转换有以下几种：

- 浮点转整数：int(float)
- 布尔转整数：int(bool)
- 整数转浮点：float(int)
- 布尔转浮点：float(bool)
- 整数转布尔：bool(int)
- 浮点转布尔：bool(float)

#### 向量

##### 向量类型

  GLSL ES 支持2、3、4维向量，根据分量的数据类型，向量可以分为3类：

- vec2、vec3、vec4：分量是浮点数
- ivec2、ivec3、ivec4：分量是整数
- bvec2、bvec3、bvec4：分量是布尔值

##### 向量的创建

  在GLSL ES 中，向量占有很重要的地位，所以GLSL ES为其提供了非常灵活的创建方式。

```
vec3 v3 = vec3(1.0, 0.0, 0.5);   // (1.0, 0.0, 0.5)
vec2 v2 = vec2(v3);              // (1.0, 0.0) 
vec4 v4 = vec4(1.0);             // (1.0,1.0,1.0,1.0)
```

  我们还可以将多个向量合在一起：

```
vec4 v4b=vec4(v2,v4);             // (1.0,0.0,1.0,1.0)
```

  `=` 两侧的数据类型必须一致，比如下面的写法会报错：

```
vec4 v4 = vec2(1.0);   //错的    
```

##### 向量分量的访问

  向量分量的访问方式：

- 通过分量属性访问

```
v4.x, v4.y, v4.z, v4.w  // 齐次坐标
v4.r, v4.g, v4.b, v4.a  // 色值
v4.s, v4.t, v4.p, v4.q  // 纹理坐标
```

- 将分量的多个属性连在一起，可以获取多个向量

```
vec4 v4 = vec4(1.0,2.0,3.0,4.0); 
v4.xy //(1.0,2.0)
v4.yx //(2.0,1.0)
v4.xw //(1.0,4.0)
```

- 通过分量索引访问

```
v4[0], v4[1], v4[2], v4[3]
```

  用上面的方法访问到向量后，也可以用=号为向量赋值。

如：

```
v4.x=1.0
v4[0]=1.0
v4.xy=vec2(1.0,2.0)
```

#### 矩阵

##### 矩阵的类型

  GLSL ES 支持2、3、4维矩阵：

- mat2

- mat3

- mat4

  矩阵中的元素都是浮点型。

##### 矩阵的建立

  GLSL ES 中的矩阵是**列主序**的，在建立矩阵的时候，其参数结构有很多种。

- 浮点数，其参数是按照列主序排列的。

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
/*
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
*/
```

- 向量

```
vec4 v4_1=vec4(1,2,3,4);
vec4 v4_2=vec4(5,6,7,8);
vec4 v4_3=vec4(9,10,11,12);
vec4 v4_4=vec4(13,14,15,16);
mat4 m=mat4(v4_1,v4_2,v4_3,v4_4);
/*
[
    1,2,3,4,
    5,6,7,8,
    9,10,11,12,
    13,14,15,16
]    
*/
```

- 浮点+向量

```
vec4 v4_1=vec4(1,5,9,13);
vec4 v4_2=vec4(2,6,10,14);
mat4 m=mat4(
    v4_1,
    v4_2,
    3,7,11,15,
    4,8,12,16
);
/*
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16   
*/
```

- 单个浮点数

```
mat4 m=mat4(1);
/*
[
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0, 0, 0, 1,
]    
*/
```

注：如矩阵中的参数数量大于1，小于矩阵元素数量，会报错

```
mat4 m4 = mat4(1.0,2.0);
/*报错*/
```

##### 矩阵的访问

  使用[] 可以访问矩阵的某一行。

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
m[0]
/*
    1,5,9,13,
*/
```

  使用`m[y][x]` 方法，可以访问矩阵第y行，第x列的元素。

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
m[0][0]
/* 1 */
```

  m[y] 可以理解为一个向量，其内部的元素，可以像访问向量元素一样去访问。

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
m[0].[0] //1
m[0].x //1
m[0].r //1
m[0].s //1
```

  我们在此要注意一下[] 中索引值的限制。

  [] 中的索引值只能通过以下方式定义：

- 整形字面量，如0，1，2，3

```
m[0]
m[1]
```

- 用const 修饰的变量

```
const int y=0;
m[y];
```

  注：以下写法是错误的

```
int y=0;
m[y];
```

- 循环索引

```
mat4 n=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
mat4 m=mat4(1);
void main(){
    for(int i=0;i<4;i++){
        m[i]=n[i];
    }
    ……
}
```

- 前面三项组成的表达式

```
const int y=0;
m[y+1];
```

#### 运算符

##### 算术运算符

  GLSL ES 的运算符合js 类似。

  运算符描述例子+加法x = y + 2-减法x = y - 2*乘法x = y * 2/除法x = y / 2++自增x = ++yx = y++--自减x = --yx = y--

##### 赋值运算符

  运算符描述例子=赋值等于x = y+=加等于x += y-=减等于x -= y*=乘等于x *= y/=除等于x /= y

##### 比较运算符

  运算符描述比较==等于x == 8!=不等于x != 8大于x > 8<小于x < 8>=大于或等于x >= 8<=小于或等于x <= 8

##### 条件运算符

  语法例子布尔 ?值1:值2float f=2>3?1.0:2.0;

##### 逻辑运算符

运算符描述例子&&和true&&true=true;或falsetrue=true; truetrue=true;!非!false=true;^^异或false^^true=true; true^^true=false;

#### 向量运算

  向量可以与以下数据进行各种运算：

- 单独数字
- 向量
- 矩阵

##### 向量和单独数字的运算

向量可以与单独数字进行加减乘除。

```
vec4 v=vec4(1,2,3,4);
v+=1.0;
v-=1.0;
v*=2.0;
v/=2.0;
```

  vec4 是浮点型向量。

  我们上例中，写在vec4() 中的整数可以被vec4() 方法转换成浮点数。

  vec4 向量在做四则运算时，其用于运算的数字类型应该是浮点型。

  比如，下面的写法会报错：

```
v+=1;
```

  整型向量ivec2、ivec3、ivec4 的运算原理同上。

##### 向量和向量的运算

1.加减乘除

```
vec4 p=vec4(1,2,3,4);
vec4 v=vec4(2,4,6,8);
v+=p;
v-=p;
v*=p;
v/=p;
```

2.其它方法

- distance(p0,p1) 向量距离
- dot(p0,p1) 点积
- cross(p0,p1) 叉乘
- ……

##### 向量和矩阵的运算

   矩阵只能与向量进行乘法运算。

  向量乘以矩阵和矩阵乘以向量的结果是不一样的，但数据类型都是向量。

- 矩阵乘以向量

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
vec4 p=vec4(1,2,3,4);
vec4 v=m*p;

/*
    [30, 70, 110, 150]
*/
```

以v.x为例说一下其算法：

```
v.x=m[0][0]*v.x+m[1][0]*v.y+m[2][0]*v.z+m[3][0]*v.w
v.x=1*1+2*2+3*3+4*4
v.x=1+4+9+16
v.x=30
```

- 向量乘以矩阵

  将上面的代码改一下：

```
vec4 v=p*m;

/*
    [90, 100, 110, 120]
*/
```

以v.x为例说一下其算法：

```
v.x=m[0][0]*v.x+m[1][0]*v.y+m[2][0]*v.z+m[3][0]*v.w
v.x=1*1+2*5+3*9+4*13
v.x=90
```

#### 矩阵运算

  矩阵可以与以下数据进行各种运算：

- 单独数字
- 向量
- 矩阵

##### 矩阵和单独数字的运算

```
mat4 m=mat4(
    1,5,9,13,
    2,6,10,14,
    3,7,11,15,
    4,8,12,16
);
m+=1.0;
m-=1.0;
m*=2.0;
m/=2.0;
```

##### 矩阵和矩阵的运算

  矩阵和矩阵之间可以进行加减乘除。

  以下面的两个矩阵为例：

```
mat4 m=mat4(
    2,16,8,8,
    4,8,8,8,
    8,4,8,8,
    16,8,8,8
);
mat4 n=mat4(
    1,4,1,2,
    2,4,2,1,
    4,4,1,2,
    8,4,2,1
);
```

矩阵加法：相同索引位置的元素相加

```
m+=n;

/*
    3, 20, 9, 10,
    6, 12, 10, 9,
    12, 8, 9, 10,
    24, 12, 10, 9,
*/
```

2.矩阵减法：相同索引位置的元素相减

```
m-=n;
/*
    1, 12, 7, 6,
    2, 4, 6, 7,
    4, 0, 7, 6,
    8, 4, 6, 7,
*/
```

3.矩阵除法：相同索引位置的元素相除

```
m/=n;
/*
    2, 4, 8, 4,
    2, 2, 4, 8,
    2, 1, 8, 4,
    2, 2, 4, 8,
*/
```

3.矩阵乘法

```
m*=n;
/*
    58, 68, 64, 64,
    52, 80, 72, 72,
    64, 116, 88, 88,
    64, 176, 120, 120,
*/
```

  矩阵乘法规则，我们之前在说复合矩阵的时候说过。

  拿m的第一列乘以n的第一行，再相加

  以其结果的的第一列为例，再回顾一下其计算规则：

```
m[0][0]=m[0][0]*n[0][0]+m[1][0]*n[0][1]+m[2][0]*n[0][2]+m[3][0]*n[0][3]
m[0][0]=2*1+4*4+8*1+16*2
m[0][0]=58

m[1][0]=m[0][0]*n[1][0]+m[1][0]*n[1][1]+m[2][0]*n[1][2]+m[3][0]*n[1][3]
m[1][0]=2*2+4*4+8*2+16*1
m[1][0]=52

m[2][0]=m[0][0]*n[2][0]+m[1][0]*n[2][1]+m[2][0]*n[2][2]+m[3][0]*n[2][3]
m[2][0]=2*4+4*4+8*1+16*2
m[2][0]=64

m[3][0]=m[0][0]*n[3][0]+m[1][0]*n[3][1]+m[2][0]*n[3][2]+m[3][0]*n[3][3]
m[3][0]=2*8+4*4+8*2+16*1
m[3][0]=64
```

#### struct

  struct 翻译过来叫结构体，它类似于js 里的构造函数，只是语法规则不一样。

##### struct 的建立

```
struct Light{
    vec4 color;
    vec3 pos;
};
```

  上面的struct 类似于js 的function，color和pos 既是结构体的属性，也使其形参。

##### struct 的实例化

```
Light l1=Light(
    vec4(255,255,0,255),
    vec3(1,2,3)
);
```

  上面的vec4()和vec3()数据是结构体的实参，分别对应color属性和pos属性。

##### 访问struct 实例对象中的属性

```
gl_FragColor=l1.color/255.0;
```

#### 数组

  glsl 中的数组具有以下特性：

- 属于类型数组
- 只支持一维数组
- 不支持pop()、push() 等操作

1.在建立某个类型的数组时，在数据类型后面加[]即可，[]中要写数组的长度：

```
vec4 vs[2];
vs[0]=vec4(1,2,3,4);
vs[1]=vec4(5,6,7,8);
```

数组的长度需要按照以下方式定义：

- 整形字面量

```
vec4 vs[2];
```

- const 限定字修饰的整形变量

```
const int size=2;
vec4 vs[size];
```

- 不能是函数的参数

3.数组需要显示的通过索引位置一个元素、一个元素的赋值。

```
vs[0]=vec4(1,2,3,4);
vs[1]=vec4(5,6,7,8);
```

4.数组中的元素需要用整形的索引值访问

```
gl_FragColor=vs[1]/255.0;
```

#### 程序流程控制

##### if 判断

  glsl 中的if 判断和js 里的if 写法是一样的。都有一套if、else if、else 判断。

```
float dist=distance(gl_PointCoord,vec2(0.5,0.5));

if(dist>=0.0&&dist<0.125){
    gl_FragColor=m[0]/255.0;
}else if(dist>=0.125&&dist<0.25){
    gl_FragColor=m[1]/255.0;
}else if(dist>=0.25&&dist<0.375){
    gl_FragColor=m[2]/255.0;
}else if(dist>=0.375&&dist<0.5){
    gl_FragColor=m[3]/255.0;
}else{
    discard;
}
```

  f 语句写太多会降低着色器执行速度，然而glsl 还没有switch 语句，大家需要注意一下。

##### for 循环

  glsl 中的for循环和js类似；

for(初始化表达式; 条件表达式; 循环表达式){

 循环体;

}

for循环的基本规则如下：

- 循环变量只能有一个，只能是int或float 类型。
- 在循环体中也可以使用break或continue，其功能和js一样。

```
float dist=distance(gl_PointCoord,vec2(0.5,0.5));
for(int i=0;i<4;i++){
    float r1=0.125*float(i);
    float r2=r1+0.125;
    if(dist>=r1&&dist<r2){
        gl_FragColor=m[i]/255.0;
        break;
    }else if(i==3){
        discard;
    }
}
```

  上面的循环变量是整形，我们也可以将其变成浮点型：

```
for(float f=0.0;f<=4.0;f++){
    float r1=0.125*f;
    float r2=r1+0.125;
    if(dist>=r1&&dist<r2){
        gl_FragColor=m[int(f)]/255.0;
        break;
    }else if(f==3.0){
        discard;
    }
}
```

#### 函数

##### 函数的建立

```
函数类型 函数名(形参){

 函数内容;

 return 返回值;

}
```

##### 示例

以颜色置灰的方法为例，演示一下函数的用法。

```
precision mediump float;
float getLum(vec3 color){
  return dot(color,vec3(0.2126,0.7162,0.0722));
}
void main(){
  vec3 color=vec3(255,255,0);
  float lum=getLum(color);
  vec4 v=vec4(vec3(lum),255);
  gl_FragColor=v/255.0;
}
```

上面getLum() 便是获取颜色亮度值的方法。

让一个以rgb为分量的向量color与一套置灰的系数vec3(0.2126,0.7162,0.0722) 进行点积运算，便可得到一个亮度值。

```
dot(color,vec3(0.2126,0.7162,0.0722));
```

以此亮度值为rgb分量值的颜色便是对初始color 的置灰。

```
vec3 color=vec3(255,255,0);
float lum=getLum(color);
vec4 v=vec4(vec3(lum),255);
```

##### 函数的声明

我们也可以将函数体放到其调用方法的后面，不过在调用之前得提前声明函数。

其声明方式如下：

```
函数类型 函数名(形参类型);
函数名(实参);
函数类型 函数名(形参){
    函数内容;
    return 返回值;
}
```

我们可以基于之前获取亮度的方法写一下：

```
precision mediump float;
float getLum(vec3);
void main(){
    vec3 color=vec3(255,255,0);
    float lum=getLum(color);
    vec4 v=vec4(vec3(lum),255);
    gl_FragColor=v/255.0;
}
float getLum(vec3 color){
    return dot(color,vec3(0.2126,0.7162,0.0722));
}
```

##### 参数限定词

我们通过参数限定词，可以更好的控制参数的行为。

参数的行为是围绕参数读写和拷贝考虑的。

我们通过参数的限定词来说一下参数行为：

- in 参数深拷贝，可读写，不影响原始数据，默认限定词

```
precision mediump float;
void setColor(in vec3 color){
    color.x=0.0;
}
void main(){
    vec3 color=vec3(255);
    setColor(color);
    vec4 v=vec4(color,255);
    gl_FragColor=v/255.0;
}
```

在上面的主函数体中，我先声明了一个颜色color，我要通过setColor() 方法修改颜色。

当setColor() 方法中的形参color 被in 限定时，就相当于对实参进行了深拷贝，无论我在setColor() 方法里对color 做了什么，都不会影响原始的color 数据。

那么如果我想在setColor() 方法里修改原始的color数据，那就得使用out 限定。

- out 参数浅拷贝，可读写，影响原始数据。

```
void setColor(out vec3 color){
    color.x=0.0;
}
```

- const in 常量限定词，只读。

比如，下面的写法就是错的：

```
void setColor(in vec3 color){
    color.x=0.0;
}
```

我们只能读取color 数据：

```
void setColor(in vec3 color){
    float r=color.r;
}
```

- inout 功能类似于out，用得不多，知道即可。

#### 变量的作用域

GLSL ES变量的作用域和es6 类似。

可以通过函数或{} 建立块级作用域，块级作用域内建立的变量就是局部变量。

局部变量只在块级作用域有效。

在函数之外建立的变量就是全局变量。

在代码块内可以直接获取其父级定义域的变量。

变量不存在“变量提升”现象，变量在使用时，需提前声明。

变量不能重复声明。

通过attribute、uniform、varying 限定字声明的变量都是全局变量。

const 可以声明常量，常量是只读的。

#### 精度限定词

  精度限定词可以提高着色程序的运行效率，削减内存开支。

##### 精度的分类

  webgl 提供了三种精度：

- highp 高精度

- mediump 中精度

- lowp 低精度

  一般中精度用得会比较多，因为高精度太耗性能，而且有时候片元着色器会不支持，而低精度又太low。

##### 精度的定义方法

我可以为某个变量设置精度，也可以为某种数据类型设置精度。

比如:

设置某个变量的精度：

```
mediump float size;
highp vec4 position;
lowp vec4 color;
```

设置某种数据类型的精度：

```
precision mediump float;
precision highp int;
```

注：

  着色器中，除了片元着色器的float 数据没默认精度，其余的数据都是有默认精度的。

  因此，我们在片元着色器里要提前声明好浮点型数据的精度。

#### 线性渐变

  使webgl画布的背景是线性渐变的颜色

  修改顶点着色器源码

```
const vertexSource = `
    attribute vec4 a_Position;
    void main(){
        gl_Position=a_Position;
    }`
```

  片元着色器源码

```
const fragment = `
    precision mediump float;
    uniform vec2 u_CanvasSize;
    void main(){
      gl_FragColor=vec4(
        gl_FragCoord.x/u_CanvasSize.x,
        gl_FragCoord.y/u_CanvasSize.y,
        0.8,
        1
      );
    }`
```

  上面的gl_FragCoord是当前片元在canvas 画布中的像素位，其坐标系和canvas画布的坐标系类似，其坐标基底的两个分量都是一个像素的宽和高。

  只不过FragCoord 坐标原点在左下角，y轴朝上，效果如下：

![坐标系](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/3a987a03a1a643fbb81527f8803e42aatplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  `gl_FragCoord`的x和y元素是当前片段的窗口空间坐标（window-space coordinate）。它们的起始处是窗口的左下角。如果我们的窗口是800×600的，那么一个片段的窗口空间坐标x的范围就在0到800之间，y在0到600之间。

  我们可以使用片段着色器基于片段的窗口坐标计算出一个不同的颜色。`gl_FragCoord`变量的一个常用的方式是与一个不同的片段计算出来的视频输出进行对比，通常在技术演示中常见。比如我们可以把屏幕分为两个部分，窗口的左侧渲染一个输出，窗口的右边渲染另一个输出。下面是一个基于片段的窗口坐标的位置的不同输出不同的颜色的片段着色器：

```
void main(){
    if(gl_FragCoord.x < 400)
        color = vec4(1.0f, 0.0f, 0.0f, 1.0f);
    else
        color = vec4(0.0f, 1.0f, 0.0f, 1.0f);
}
```

  因为窗口的宽是800，当一个像素的x坐标小于400，那么它一定在窗口的左边，这样我们就让物体有个不同的颜色。

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  设置数据源

```
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);
```

  创建缓冲区

```
const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);
```

  告诉顶点着色器在数据源如何取数据

```
const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

// 开启批处理
gl.enableVertexAttribArray(a_Position);
```

  设置片元着色器数据

```
const u_CanvasSize = gl.getUniformLocation(program, 'u_CanvasSize');

gl.uniform2f(u_CanvasSize, canvas.width, canvas.height)
```

  绘制图形

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

  在片元着色器中，会出现渐变这是因为`gl_FragCoord.x/u_CanvasSize.x,`和`gl_FragCoord.y/u_CanvasSize.y`的原因。

  假设canvas的宽600px，高400px，我们将canvas画布的宽和高传入，对于glsl的`gl_FragCoord`来说，左上角的点是（0,400），那么左上角的颜色就是（0, 1, 0.8, 1），左下角的颜色是（0， 0， 0.8， 1），所以会出现渐变。

#### 线性渐变对象

  我们在绘制线性渐变图形的时候，需要先建立一个线性渐变对象。

   线性渐变对象具备一个起点、一个终点，用于限定渐变范围。

  线性渐变对象中具备多个渐变节点，每个渐变节点都有以下属性：

- 节点颜色

- 节点位置 ，[0,1] 之间

  我们这里简化一下，就给起点和终点位置设置两个颜色节点。

  修改片元着色器

```
const fragSource = `
  precision mediump float;

  uniform vec4 u_Color0;
  uniform vec4 u_Color1;
  vec4 c01=u_Color1-u_Color0;

  uniform vec2 u_Start;
  uniform vec2 u_End;
  vec2 se=u_End-u_Start;
  float seLen=length(se);
  vec2 normal=normalize(se);

  void main(){
      vec2 sf=vec2(gl_FragCoord)-u_Start;
      float fsLen=clamp(dot(sf,normal),0.0,seLen);
      float ratio=fsLen/seLen;
      gl_FragColor=u_Color0+c01*ratio;
  }
`
```

  uniforms中变量的意思：

- u_Start 起始点

- u_End 终点

- u_Color0 对应起点的颜色

- u_Color1 对应终点的颜色

  glsl方法解析

- `clamp()`：将一个值限制在另外两个值之间

- `length()`：计算向量的长度，这里是指向量的模长

- `normalize()`：计算与原始向量相同方向的单位向量

- `dot()`：计算两个向量的点乘，x1x2+y1y2+z1z2

  c01是两个点之间的色差，se是两个点的差，seLen是两个点之间的距离，sf是当前片元到初始点的距离（这里初始点是根据canvas画布的宽和高计算的），fsLen根据向量的点积得到sf在se方向上的投影（由于normal是单位向量且方向和se相同，`dot(sf,normal)`的结果就是sf在se方向上的投影），`clamp()`方法将投影的长度限制在`[0,seLen]`之间，ratio就是投影和seLen的比值，用来计算色差的比值。

上面变量的示意如下：

![image-20210516212044130](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/f6836886b82e48f6ba13f03d83ea49b5tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  其原理就是获取当前片元在起点u_Start和终点u_End间的距离比ratio，然后将此距离比作为颜色比，获取其在起始颜色u_Color0和结束颜色u_Color1间的颜色值。

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  数据源和顶点着色器如何去数据源拿数据

```
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  设置两个点和颜色

```
const u_Start = gl.getUniformLocation(program, 'u_Start');
const u_End = gl.getUniformLocation(program, 'u_End');
const u_Color0 = gl.getUniformLocation(program, 'u_Color0');
const u_Color1 = gl.getUniformLocation(program, 'u_Color1');


gl.uniform2fv(u_Start, [canvas.width * 0.25, canvas.height * 0.75])
gl.uniform2fv(u_End, [canvas.width * 0.75, canvas.height * 0.25])
gl.uniform4fv(u_Color0, [1, 0, 0, 1])
gl.uniform4fv(u_Color1, [1, 1, 0, 1])
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

#### 多节点线性渐变

  线性渐变对象中具备多个渐变节点，每个渐变节点都有以下属性：

- 节点颜色

- 节点位置 ，[0,1] 之间

  接下来咱们就来架构一下这个逻辑。

  我们先把节点数据在片元着色器里写死，后面再考虑用js 传递数据。

  声明渐变基础数据

```
//起始位
vec2 u_Start=vec2(100,100);
//结束位
vec2 u_End=vec2(700,700);
//节点颜色集合
vec4 colors[3];
//节点位置集合
float ratios[3];
```

  基于渐变起点和结束点计算向量、向量长度和单位向量。

```
//终点减起点向量
vec2 se=u_End-u_Start;
//长度（模长）
float seLen=length(se);
//单位向量
vec2 se1=normalize(se);
```

  在main函数体中填充颜色集合和节点位置集合，然后获取片元颜色。

```
void main(){
    colors[0]=vec4(1,0,0,1);
    colors[1]=vec4(1,1,0,1);
    colors[2]=vec4(0,1,0,1);
    ratios[0]=0.0;
    ratios[1]=0.5;
    ratios[2]=1.0;
    gl_FragColor=getColor(colors,ratios);
}
```

  建立基于节点颜色集合和节点位置集合获取颜色的方法。

```
vec4 getColor(vec4 colors[3],float ratios[3]){
    //片元颜色
    vec4 color=vec4(1);
    //当前片元减起始片元的向量
    vec2 sf=vec2(gl_FragCoord)-u_Start;
    //当前片元在se上的投影长度
    float fsLen=clamp(dot(sf,se1),0.0,seLen);
    //长度比
    float ratio=clamp(fsLen/seLen,ratios[0],ratios[3-1]);
    //第一个比值
    float ratio1=ratios[0];
    //第一个颜色
    vec4 color1=colors[0];
    //遍历节点，按比值取色
    for(int i=1;i<3;i++){
        //第二个比值
        float ratio2=ratios[i];
        //第二个颜色
        vec4 color2=colors[i];
        if(ratio>=ratio1&&ratio<=ratio2){
            //一段颜色的差值
            vec4 color2_1=color2-color1;
            //当前比值在一段比值中的比值
            float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
            //当前比值在当前颜色段中所对应的颜色
            color=color1+color2_1*ratioInRatio;
            break;
        }
        ratio1=ratio2;
        color1=color2;
    }
    return color;
}
```

  片元着色器整体源码

```
precision mediump float;
uniform vec2 u_CanvasSize;
//起始位
vec2 u_Start=vec2(100,100);
//结束位
vec2 u_End=vec2(700,700);
//节点颜色集合
vec4 colors[3];
//节点位置集合
float ratios[3];

//终点减起点向量
vec2 se=u_End-u_Start;
//长度
float seLen=length(se);
//单位向量
vec2 se1=normalize(se);

//获取片元颜色
vec4 getColor(vec4 colors[3],float ratios[3]){
    //片元颜色 (1.0, 1.0, 1.0, 1.0)
    vec4 color=vec4(1);
    //当前片元减起始片元的向量
    vec2 sf=vec2(gl_FragCoord)-u_Start;
    //当前片元在se上的投影长度
    float fsLen=clamp(dot(sf,se1),0.0,seLen);
    //长度比 投影长度在seLen的比值
    float ratio=clamp(fsLen/seLen,ratios[0],ratios[3-1]);
    //第一个比值
    float ratio1=ratios[0];
    //第一个颜色
    vec4 color1=colors[0];
    //遍历节点，按比值取色
    for(int i=1;i<3;i++){
        //第二个比值
        float ratio2=ratios[i];
        //第二个颜色
        vec4 color2=colors[i];
      
        // 判断 长度比 是否在两个点之间 
        if(ratio>=ratio1&&ratio<=ratio2){
            //一段颜色的差值（两个点之间的色差）
            vec4 color2_1=color2-color1;
            //当前比值在一段比值中的比值 （新的长度比）
            float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
            //当前比值在当前颜色段中所对应的颜色 
            color=color1+color2_1*ratioInRatio;
            break;
        }
        ratio1=ratio2;
        color1=color2;
    }
    return color;
}

void main(){
  colors[0]=vec4(1,0,0,1);
  colors[1]=vec4(1,1,0,1);
  colors[2]=vec4(0,1,0,1);
  ratios[0]=0.0;
  ratios[1]=0.5;
  ratios[2]=1.0;
  gl_FragColor=getColor(colors,ratios);
}
```

  剩下的就是初始化webgl和着色器，再添加数据源。与上面线性渐变过程一致

#### 用js向片元着色器传递渐变数据

  js只能向着色器传递有限类型的数据，它无法传递任意长度的数组、字符串、json对象等。

  比如无法传递任意长度的数组、字符串、json对象等。

  把渐变节点装进了一个四维矩阵中，从而拼8个渐变节点出来，这对于一般的渐变操作是够的。

  渐变结构如下：

```
[ 123000120, 255000,    
  255000000, 255077,    
  255255000, 255128,    
  255000, 255178,    
  200, 255255,    
  -1, -1,    
  -1, -1,    
  -1, -1]
```

  每两个数字构成一个渐变节点

  如：123000120, 255000

  第一列对应颜色节点的rgb数据

  如：123000120 对应的rgb数据分别是123,0,120

  第二列对应颜色节点的a数据和位置数据

  如：255000 对应的a值是255（也就是透明度），节点位置为0（相对于整个seLen所在的位置）

  在片元着色器中写入相应的uniform变量

```
//起始位
uniform vec2 u_Start;
//结束位
uniform vec2 u_End;
//四阶矩阵
uniform mat4 u_ColorStops;
//终点减起点向量
vec2 se=u_End-u_Start;
//长度
float seLen=length(se);
//单位向量
vec2 se1=normalize(se);
```

  在main函数内，声明节点的颜色集合和位置集合。

  通过setColorStops()方法将u_ColorStops 中的数据解析入节点颜色集合和位置集合。

  通过getColor()方法获取片元颜色。

```
void main(){
    //节点颜色集合
    vec4 colors[8];
    //节点位置集合
    float ratios[8];
    //基于四维矩阵解析节点集合
    setColorStops(colors,ratios);
    //片元颜色
    gl_FragColor=getColor(colors,ratios);
}
```

  setColorStops() 将u_ColorStops 中的数据解析入节点颜色集合和位置集合。

```
void setColorStops(out vec4 colors[8],out float ratios[8]){
    //节点颜色数据
    vec4 colorSource=vec4(1);
    //节点位置数据
    float ratioSource=1.0;
    //遍历四维矩阵的
    for (int y=0;y<4;y++){
        for (int x=0;x<2;x++){
            int rgb=int(u_ColorStops[y][x*2]);
            int ar=int(u_ColorStops[y][x*2+1]);
            if(rgb>0){
                setColorStop(rgb,ar,colorSource,ratioSource);
            }
            colors[y*2+x]=colorSource;
            ratios[y*2+x]=ratioSource;
        }
    }	
}
```

  setColorStop() 解析节点数据

```
void setColorStop(int rgb,int ar,out vec4 color,out float ratio){
    // 获取 rgb 的 r 值
    int rc=rgb/1000000;
    // 获取 rgb 的 g 值
    int gc=(rgb-rc*1000000)/1000;
    // 获取 rgb 的 b 值
    int bc=rgb-int(rgb/1000)*1000;
  	// 透明度 rgba 的 a 值
    int ac=ar/1000;
    int ratioI=ar-ac*1000;
  	// rgba
    color=vec4(float(rc),float(gc),float(bc),float(ac))/255.0;
    ratio=float(ratioI)/255.0;
}
```

  getColor() 方法和之前一样。

```
//获取片元颜色
vec4 getColor(vec4 colors[3],float ratios[3]){
    //片元颜色 (1.0, 1.0, 1.0, 1.0)
    vec4 color=vec4(1);
    //当前片元减起始片元的向量
    vec2 sf=vec2(gl_FragCoord)-u_Start;
    //当前片元在se上的投影长度
    float fsLen=clamp(dot(sf,se1),0.0,seLen);
    //长度比 投影长度在seLen的比值
    float ratio=clamp(fsLen/seLen,ratios[0],ratios[3-1]);
    //第一个比值
    float ratio1=ratios[0];
    //第一个颜色
    vec4 color1=colors[0];
    //遍历节点，按比值取色
    for(int i=1;i<3;i++){
        //第二个比值
        float ratio2=ratios[i];
        //第二个颜色
        vec4 color2=colors[i];
      
        // 判断 长度比 是否在两个点之间 
        if(ratio>=ratio1&&ratio<=ratio2){
            //一段颜色的差值（两个点之间的色差）
            vec4 color2_1=color2-color1;
            //当前比值在一段比值中的比值 （新的长度比）
            float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
            //当前比值在当前颜色段中所对应的颜色 
            color=color1+color2_1*ratioInRatio;
            break;
        }
        ratio1=ratio2;
        color1=color2;
    }
    return color;
}
```

  片元着色器整体源码

```
precision mediump float;
uniform vec2 u_CanvasSize;
//起始位
uniform vec2 u_Start;
//结束位
uniform vec2 u_End;
//四阶矩阵
uniform mat4 u_ColorStops;

//终点减起点向量
vec2 se=u_End-u_Start;
//长度
float seLen=length(se);
//单位向量
vec2 se1=normalize(se);

//获取片元颜色
vec4 getColor(vec4 colors[8],float ratios[8]){
  //片元颜色
  vec4 color=vec4(1);
  //当前片元减起始片元的向量
  vec2 sf=vec2(gl_FragCoord)-u_Start;
  //当前片元在se上的投影长度
  float fsLen=clamp(dot(sf,se1),0.0,seLen);
  //长度比
  float ratio=clamp(fsLen/seLen,ratios[0],ratios[8-1]);
  //第一个比值
  float ratio1=ratios[0];
  //第一个颜色
  vec4 color1=colors[0];
  //遍历节点，按比值取色
  for(int i=1;i<8;i++){
    //第二个比值
    float ratio2=ratios[i];
    //第二个颜色
    vec4 color2=colors[i];
    if(ratio>=ratio1&&ratio<=ratio2){
      //一段颜色的差值
      vec4 color2_1=color2-color1;
      //当前比值在一段比值中的比值
      float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
      //当前比值在当前颜色段中所对应的颜色
      color=color1+color2_1*ratioInRatio;
      break;
    }
    ratio1=ratio2;
    color1=color2;
  }
  return color;
}

void setColorStop(int rgb,int ar,out vec4 color,out float ratio){
  //rgb=123000120  
  int rc=rgb/1000000; //123
  //(123000120-123000000)/1000=120/1000=0.12=0
  int gc=(rgb-rc*1000000)/1000;
  //123000120-123000000=120
  int bc=rgb-int(rgb/1000)*1000;
  int ac=ar/1000;
  // ac已经是取整的值，再乘以1000相当于将ac的值后3位变成0
  int ratioI=ar-ac*1000;
  color=vec4(float(rc),float(gc),float(bc),float(ac))/255.0;
  ratio=float(ratioI)/255.0;
}

void setColorStops(out vec4 colors[8],out float ratios[8]){
  //节点颜色数据
  vec4 colorSource=vec4(1);
  //节点位置数据
  float ratioSource=1.0;
  //遍历四维矩阵的 y是行，x是列
  for (int y=0;y<4;y++){
      for (int x=0;x<2;x++){
          int rgb=int(u_ColorStops[y][x*2]);
          int ar=int(u_ColorStops[y][x*2+1]);
          if(rgb>0){
              setColorStop(rgb,ar,colorSource,ratioSource);
          }
          colors[y*2+x]=colorSource;
          ratios[y*2+x]=ratioSource;
      }
  }
}

void main(){
  //节点颜色集合
  vec4 colors[8];
  //节点位置集合
  float ratios[8];
  //基于四维矩阵解析节点集合
  setColorStops(colors,ratios);  
  //片元颜色
  gl_FragColor=getColor(colors,ratios);
}
```

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  设置数据源和告诉顶点着色器如何去找数据

```
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  设置开始顶点和结束顶点的数据

```
const u_Start = gl.getUniformLocation(program, 'u_Start');
const u_End = gl.getUniformLocation(program, 'u_End');

gl.uniform2fv(u_Start, [0,0])
gl.uniform2fv(u_End, [canvas.width, canvas.height])
```

  设置中间顶点的数据

```
const u_ColorStops = gl.getUniformLocation(program, 'u_ColorStops');
gl.uniformMatrix4fv(u_ColorStops, false, [
    123000120, 255000,
    255000000, 255077,
    255255000, 255128,
    255000, 255178,
    200, 255255,
    -1, -1,
    -1, -1,
    -1, -1
  ]
)
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

#### 优化js 中的节点数据

  若我们觉得之前节点数据的书写方式不方便，也可以换成键值对的书写方式，然后对其进行解析。

  渐变节点

```
const colorStops = [
  { color: [123, 0, 123, 255], stop: 0 },
  {
    color: [255, 0, 0, 255],
    stop: 0.3,
  },
  {
    color: [255, 255, 0, 255],
    stop: 0.5,
  },
  {
    color: [0, 255, 0, 255],
    stop: 0.7,
  },
  {
    color: [0, 0, 200, 255],
    stop: 1,
  },
]
```

  解析方法

```
function parseColorStops(source) {
    const stops = new Array(16).fill(-1);
    source.forEach(({ color, stop }, stopInd) => {
        let rgb = '';
        let ar = '';
        color.forEach((ele, ind) => {
            const str = (ele + 1000).toString().slice(1);
            if (ind < 3) {
                rgb += str;
            } else {
                ar += str;
            }
        })
        ar += (Math.round(stop * 255) + 1000).toString().slice(1);
        stops[stopInd * 2] = rgb;
        stops[stopInd * 2 + 1] = ar;
    })
    return stops;
}
```

  设置中间顶点数据

```
onst u_ColorStops = gl.getUniformLocation(program, 'u_ColorStops');
gl.uniformMatrix4fv(u_ColorStops, false, parseColorStops(colorStops))
```

#### 径向渐变

  修改片元着色器源码

```
precision mediump float;
uniform vec2 u_CanvasSize;
//起始位
uniform vec2 u_Start;
//半径
uniform float u_Radius;
//四阶矩阵
uniform mat4 u_ColorStops;

//获取片元颜色
vec4 getColor(vec4 colors[8],float ratios[8]){
  //片元颜色
  vec4 color=vec4(1);
  //当前片元减起始片元的向量
  vec2 sf=vec2(gl_FragCoord)-u_Start;
  //当前片元到起始点的距离
  float fsLen=distance(gl_FragCoord.xy,u_Start);
  //极径比
  float ratio=clamp(fsLen/u_Radius,ratios[0],ratios[8-1]);
  //第一个比值
  float ratio1=ratios[0];
  //第一个颜色
  vec4 color1=colors[0];
  //遍历节点，按比值取色
  for(int i=1;i<8;i++){
    //第二个比值
    float ratio2=ratios[i];
    //第二个颜色
    vec4 color2=colors[i];
    if(ratio>=ratio1&&ratio<=ratio2){
      //一段颜色的差值
      vec4 color2_1=color2-color1;
      //当前比值在一段比值中的比值
      float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
      //当前比值在当前颜色段中所对应的颜色
      color=color1+color2_1*ratioInRatio;
      break;
    }
    ratio1=ratio2;
    color1=color2;
  }
  return color;
}

void setColorStop(int rgb,int ar,out vec4 color,out float ratio){
  //rgb=123000120  
  int rc=rgb/1000000; //123
  //(123000120-123000000)/1000=120/1000=0.12=0
  int gc=(rgb-rc*1000000)/1000;
  //123000120-123000000=120
  int bc=rgb-int(rgb/1000)*1000;
  int ac=ar/1000;
  int ratioI=ar-ac*1000;
  color=vec4(float(rc),float(gc),float(bc),float(ac))/255.0;
  ratio=float(ratioI)/255.0;
}

void setColorStops(out vec4 colors[8],out float ratios[8]){
  //节点颜色数据
  vec4 colorSource=vec4(1);
  //节点位置数据
  float ratioSource=1.0;
  //遍历四维矩阵的
  for (int y=0;y<4;y++){
      for (int x=0;x<2;x++){
          int rgb=int(u_ColorStops[y][x*2]);
          int ar=int(u_ColorStops[y][x*2+1]);
          if(rgb>0){
              setColorStop(rgb,ar,colorSource,ratioSource);
          }
          colors[y*2+x]=colorSource;
          ratios[y*2+x]=ratioSource;
      }
  }
}

void main(){
  //节点颜色集合
  vec4 colors[8];
  //节点位置集合
  float ratios[8];
  //基于四维矩阵解析节点集合
  setColorStops(colors,ratios);  
  //片元颜色
  gl_FragColor=getColor(colors,ratios);
}
```

  首先不需要结束点，需要半径，根据顶点在u_Radius的比值实现渐变效果

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  设置数据源和顶点着色器如何获取数据

```
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  设置半径和起始点

```
const u_Start = gl.getUniformLocation(program, 'u_Start');
const u_Radius = gl.getUniformLocation(program, 'u_Radius');

gl.uniform2fv(u_Start, [canvas.width / 2, canvas.height / 2])
gl.uniform1f(u_Radius, 400)
```

  解析数据函数

```
function parseColorStops(source) {
    const stops = new Array(16).fill(-1);
    source.forEach(({ color, stop }, stopInd) => {
        let rgb = '';
        let ar = '';
        color.forEach((ele, ind) => {
            const str = (ele + 1000).toString().slice(1);
            if (ind < 3) {
                rgb += str;
            } else {
                ar += str;
            }
        })
        ar += (Math.round(stop * 255) + 1000).toString().slice(1);
        stops[stopInd * 2] = rgb;
        stops[stopInd * 2 + 1] = ar;
    })
    return stops;
}
```

  设置中间顶点位置和颜色

```
const u_ColorStops = gl.getUniformLocation(program, 'u_ColorStops');

const colorStops = [
  {
    color: [123, 0, 123, 255],
    stop: 0
  },
  {
    color: [255, 0, 0, 255],
    stop: 0.2
  },
  {
    color: [255, 255, 0, 255],
    stop: 0.4
  },
  {
    color: [0, 255, 0, 255],
    stop: 0.7
  },
  {
    color: [0, 0, 200, 255],
    stop: 1
  },
]


gl.uniformMatrix4fv(u_ColorStops, false, parseColorStops(colorStops))
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

  由于超过半径的片元，经过片元着色器上的源码时，会使用最后一个顶点的颜色。

#### 极坐标渐变

 修改片元着色器源码

```
precision mediump float;
uniform vec2 u_CanvasSize;
//起始位
uniform vec2 u_Start;
//四阶矩阵
uniform mat4 u_ColorStops;
//一圈的弧度 360°=π*2 单位圆的周长 
//2πr- 2π*1=2π
float pi2=radians(360.0);

//获取片元颜色
vec4 getColor(vec4 colors[8],float ratios[8]){
  //片元颜色
  vec4 color=vec4(1);
  //当前片元减起始片元的向量
  vec2 sf=vec2(gl_FragCoord)-u_Start;
  //当前片元相对于渐变起点的方向 [-π,π]-[0,2π]
  float dir=atan(sf.y,sf.x);
  if(dir<0.0){
    dir+=pi2;
  }
  //极角比
  float ratio=dir/pi2;

  //第一个比值
  float ratio1=ratios[0];
  //第一个颜色
  vec4 color1=colors[0];
  //遍历节点，按比值取色
  for(int i=1;i<8;i++){
    //第二个比值
    float ratio2=ratios[i];
    //第二个颜色
    vec4 color2=colors[i];
    if(ratio>=ratio1&&ratio<=ratio2){
      //一段颜色的差值
      vec4 color2_1=color2-color1;
      //当前比值在一段比值中的比值
      float ratioInRatio=(ratio-ratio1)/(ratio2-ratio1);
      //当前比值在当前颜色段中所对应的颜色
      color=color1+color2_1*ratioInRatio;
      break;
    }
    ratio1=ratio2;
    color1=color2;
  }
  return color;
}

void setColorStop(int rgb,int ar,out vec4 color,out float ratio){
  //rgb=123000120  
  int rc=rgb/1000000; //123
  //(123000120-123000000)/1000=120/1000=0.12=0
  int gc=(rgb-rc*1000000)/1000;
  //123000120-123000000=120
  int bc=rgb-int(rgb/1000)*1000;
  int ac=ar/1000;
  int ratioI=ar-ac*1000;
  color=vec4(float(rc),float(gc),float(bc),float(ac))/255.0;
  ratio=float(ratioI)/255.0;
}

void setColorStops(out vec4 colors[8],out float ratios[8]){
  //节点颜色数据
  vec4 colorSource=vec4(1);
  //节点位置数据
  float ratioSource=1.0;
  //遍历四维矩阵的
  for (int y=0;y<4;y++){
      for (int x=0;x<2;x++){
          int rgb=int(u_ColorStops[y][x*2]);
          int ar=int(u_ColorStops[y][x*2+1]);
          if(rgb>0){
              setColorStop(rgb,ar,colorSource,ratioSource);
          }
          colors[y*2+x]=colorSource;
          ratios[y*2+x]=ratioSource;
      }
  }
}

void main(){
  //节点颜色集合
  vec4 colors[8];
  //节点位置集合
  float ratios[8];
  //基于四维矩阵解析节点集合
  setColorStops(colors,ratios);  
  //片元颜色
  gl_FragColor=getColor(colors,ratios);
}
```

- `radians()`：将度数转换为弧度

- `atan()`：返回反正切值（计算y/x的值，然后返回对应的角度）

  - 该函数接收两个数值作为参数，此时返回的值在`[-π, π]`之间，为了使atan函数返回值在`[0,2π]`之间，当atan返回值小于0时，加2π。

  - 为什么要让atan函数的返回值大于0？因为我们使用角度比值的时候，负数的比值是不会进入判断的，也就不会进行绘制

  - | `genType **atan**(` | genType y,    |
    | ------------------- | ------------- |
    |                     | genType x`)`; |

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  设置数据源和顶点着色器如何获取数据

```
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  设置半径和起始点

```
const u_Start = gl.getUniformLocation(program, 'u_Start');

gl.uniform2fv(u_Start, [canvas.width / 2, canvas.height / 2])
```

  解析数据函数

```
function parseColorStops(source) {
    const stops = new Array(16).fill(-1);
    source.forEach(({ color, stop }, stopInd) => {
        let rgb = '';
        let ar = '';
        color.forEach((ele, ind) => {
            const str = (ele + 1000).toString().slice(1);
            if (ind < 3) {
                rgb += str;
            } else {
                ar += str;
            }
        })
        ar += (Math.round(stop * 255) + 1000).toString().slice(1);
        stops[stopInd * 2] = rgb;
        stops[stopInd * 2 + 1] = ar;
    })
    return stops;
}
```

  设置中间顶点位置和颜色

```
const u_ColorStops = gl.getUniformLocation(program, 'u_ColorStops');

const colorStops = [
  {
    color: [123, 0, 123, 255],
    stop: 0
  },
  {
    color: [255, 0, 0, 255],
    stop: 0.2
  },
  {
    color: [255, 255, 0, 255],
    stop: 0.4
  },
  {
    color: [0, 255, 0, 255],
    stop: 0.6
  },
  {
    color: [0, 0, 200, 255],
    stop: 0.8
  },
  {
    color: [123, 0, 123, 255],
    stop: 1
  },
]


gl.uniformMatrix4fv(u_ColorStops, false, parseColorStops(colorStops))
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

  还可以将最后一个顶点的颜色设置与第一个顶点颜色一致，那么渐变颜色就不会出现很明显的分隔。

#### 三点渐变

  三角形重心坐标是最经典的实现三点渐变的算法。

  除此之外，我们通过径向渐变和极坐标渐变的原理，也可以推导出三点渐变的实现原理。

![2](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/6306347d86874c17a3d92c7c737b7dd8tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  建立三个点

```
//点1
vec2 p1=vec2(200,200);
vec4 c1=vec4(1,0,0,1);
//点2
vec2 p2=vec2(800,400);
vec4 c2=vec4(0,1,0,1);
//点3
vec2 p3=vec2(400,800);
vec4 c3=vec4(0,0,1,1);
```

  p是顶点坐标、c是顶点颜色

  基于三个位置点计算相应向量

```
vec2 v31=p1-p3;
vec2 v32=p2-p3;
vec2 v12=p2-p1;
```

  提前算出p2和p1点位的色差

```
vec4 c12=c2-c1;
```

  提前算出一圈的弧度，以备后用，radians() 是将角度转弧度的方法，360°=π*2

```
// 2π
float pi2=radians(360.0);
```

  建立基于向量获取弧度的方法

```
float getAngle(vec2 v){
    float ang=atan(v.y,v.x);
    if(ang<0.0){
        ang+=pi2;
    }
    return ang;
}
```

  atan() 方法可以计算一个点基于x轴正方向的弧度，此弧度的取值范围是[-π,π]，为了方便计算，将其范围设置为`[0,2π]`。

  获取点p1、p2和当前片元位相对于p3点的弧度。

```
float ang31=getAngle(v31);
float ang32=getAngle(v32);
vec2 v3f=gl_FragCoord.xy-p3;
float ang3f=getAngle(v3f);
```

  用叉乘计算当前片元在向量v12的哪一侧

```
vec2 v1f=gl_FragCoord.xy-p1;
float z=v1f.x*v12.y-v1f.y*v12.x;
```

  或者这么写

```
vec2 v1f=gl_FragCoord.xy-p1;
float z =cross(vec3(v1f,0),vec3(v12,0)).z;
```

  当片元在向量v31和v32之间，并且当前片元在向量v12的左侧时，当前片元在△p1p2p3中，我们便可以计算片元颜色。（判断当前片元是否在三角形里面）

```
vec4 color=vec4(0);
if(ang3f>=ang31&&ang3f<=ang32&&z<0.0){
    //计算∠<v3f,p3p1>在∠<p3p2,p3p1>中的比值
    ang3f=clamp(ang3f,ang31,ang32);
    //角度比值
    float angRatio=(ang3f-ang31)/(ang32-ang31);

    //向量v12和向量v3f的交点位置和颜色
    vec2 p4=p1+v12*angRatio;
    vec4 c4=c1+c12*angRatio;

    //向量p3-gl_FragCoord在向量p3p4中的长度比
    float lenE=distance(p4,p3);
    float lenF=length(v3f);
    float lenRatio=lenF/lenE;

    //基于长度比获取当前片元在c3、c4间的颜色
    color=c3+(c4-c3)*lenRatio;
}
//片元颜色
gl_FragColor=color;
```

  计算∠<v32,v3f>在∠<v32,v31>中的比值angRatio

```
ang3f=clamp(ang3f,ang31,ang32);
float angRatio=(ang3f-ang31)/(ang32-ang31);
```

  基于angRatio计算向量v12和向量v1f的交点位置p4和颜色c4

```
vec2 p4=p1+v12*angRatio;
vec4 c4=c1+c12*angRatio;
```

 计算向量p3-gl_FragCoord在向量p3p4中的长度比，然后基于此比值获取当前片元在c3、c4间的颜色 

```
float lenE=distance(p4,p3);
float lenF=length(v3f);
float lenRatio=lenF/lenE;
color=c3+(c4-c3)*lenRatio;
```

  分享一个用三角形重心坐标在canvas 2d 里实现的三点渐变。

```
const canvas = document.querySelector("#canvas")
const [w, h] = [500, 500]
const [hw, hh] = [w / 2, h / 2]
canvas.width = w;
canvas.height = h;
const ctx = canvas.getContext('2d');

const [p0, p1, p2] = [
  { x: 0, y: 0.5 },
  { x: -0.5, y: -0.5 },
  { x: 0.5, y: -0.5 }
]
const [c0, c1, c2] = [
  { r: 255, g: 0, b: 0 },
  { r: 0, g: 255, b: 0 },
  { r: 0, g: 0, b: 255 },
]
const s012 = getArea(p0, p1, p2)
const imgDt = new ImageData(w, h)
const { data } = imgDt
for (let y = 0; y < h; y++) {
  const y2 = y * w
  for (let x = 0; x < w; x++) {
    const p = pixelToWebgl(x, y)
    const [a, b, c] = [
      getArea(p, p1, p2) / s012,
      getArea(p, p2, p0) / s012,
      getArea(p, p0, p1) / s012,
    ]
    if (a > 0 && b > 0 && c > 0) {
      const cr = c0.r * a + c1.r * b + c2.r * c
      const cg = c0.g * a + c1.g * b + c2.g * c
      const cb = c0.b * a + c1.b * b + c2.b * c
      const i = (y2 + x) * 4
      data[i] = cr
      data[i + 1] = cg
      data[i + 2] = cb
      data[i + 3] = 255
    }
  }
}
ctx.putImageData(imgDt, 0, 0)


function bary() {
  c0 * a + c1 * b + c2 * c
}

function pixelToWebgl(x, y) {
  return { x: 2 * (x - hw) / w, y: -2 * (y - hh) / h }
}

function getArea(p0, p1, p2) {
  return (p2.x - p1.x) * (p0.y - p1.y) - (p2.y - p1.y) * (p0.x - p1.x)
}
```

  整个片元着色器源码

```
precision mediump float;
//点1
vec2 p1=vec2(200,200);
vec4 c1=vec4(1,1,0,1);
//点2
vec2 p2=vec2(800,600);
vec4 c2=vec4(0,1,1,1);
//点3
vec2 p3=vec2(400,900);
vec4 c3=vec4(1,0,1,1);

vec2 v31=p1-p3;
vec2 v32=p2-p3;
vec2 v12=p2-p1;

// 点1到点2之间的颜色差
vec4 c12=c2-c1;

//一圈的弧度 2π
float pi2=radians(360.0);

// 通过atan获取向量的角度
float getAngle(vec2 v){
  float ang=atan(v.y,v.x);
  if(ang<0.0){
      ang+=pi2;
  }
  return ang;
}


void main(){
  float ang31=getAngle(v31);
  float ang32=getAngle(v32);
  // 当前片元到点3之间的向量
  vec2 v3f=gl_FragCoord.xy-p3;
  float ang3f=getAngle(v3f);

  // 当前片元到点1之间的向量
  vec2 v1f=gl_FragCoord.xy-p1;
  //float z=v1f.x*v12.y-v1f.y*v12.x;
  // 计算两个向量的叉乘
  float z =cross(vec3(v1f,0),vec3(v12,0)).z;

  vec4 color=vec4(0);
  if(ang3f>=ang31&&ang3f<=ang32&&z<0.0){
      //计算∠<v3f,p3p1>在∠<p3p2,p3p1>中的比值
      ang3f=clamp(ang3f,ang31,ang32);
      float angRatio=(ang3f-ang31)/(ang32-ang31);

      //向量v12和向量v3f的交点位置和颜色
      vec2 p4=p1+v12*angRatio;
      vec4 c4=c1+c12*angRatio;

      //向量p3-gl_FragCoord在向量p3p4中的长度比
      float lenE=distance(p4,p3);
      float lenF=length(v3f);
      float lenRatio=lenF/lenE;

      //基于长度比获取当前片元在c3、c4间的颜色
      color=c3+(c4-c3)*lenRatio;
  }
  //片元颜色
  gl_FragColor=color;
}
```

  初始化webgl、着色器和顶点位置

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);

const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position); 
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

#### 杂色和肌理

##### 杂色

  杂色的真谛就是通过有规律数据得到无规律的结果。

  有规律的条件，是片元在canvas画布中的像素位。

  无规律的结果，是片元的随机色值。

  在片元着色器里建立一个基于gl_FragCoord 获取随机颜色的方法。

```
float rand(vec2 fragCoord){
    vec2 a= vec2(0.1234,0.5678);
    float n= dot(fragCoord,a);
    return fract(sin(n)*10000.0);
}
```

- `dot()`：获取两个向量的点积

- `fract()`：获取一个浮点数的小数部分

  向量a 是随便写的一个向量，小数点后的位数要多一点。

  n是片元位置与向量a的点积，这么做是为了将两个已知条件，即fragCoord 的两个分量，合成一个已知条件。

  tan(n) 是基于n值获取[-∞,∞] 之间一个随机数，是为了把片元位的行列规律破一下。

  sin(n)获取的值在`[-1,1]`之间的一个值。

  sin(n)*10000.0 是为了把小数点左移，之后通过fract() 只获取小数点后面数字，这样的结果便会更为随机。

  在主函数体中调用rand()方法

```
void main(){
    float f = rand(gl_FragCoord.xy);
    gl_FragColor = vec4(f, f, f, 1);
}
```

  我们接下来对上面的向量a 进行旋转，可以实现噪波动画

  在片元着色器中添加u_Ang 变量：

```
precision mediump float;
uniform float u_Ang;
float s=sin(u_Ang);
float c=cos(u_Ang);
mat2 m=mat2(
  c,s,
  -s,c
);
float rand(vec2 fragCoord){
  vec2 a= m*vec2(0.1234,0.5678);
  float n= dot(fragCoord,a);
  return fract(tan(n)*10000.0);
}
void main(){
  float f = rand(gl_FragCoord.xy);
  gl_FragColor = vec4(f, f, f, 1);
}
```

  初始化webgl、着色器和顶点

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);

// gl.enable(gl.DEPTH_TEST)
// gl.enable(gl.CULL_FACE);
const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  添加动画

```
const u_Ang = gl.getUniformLocation(program, 'u_Ang');

gl.uniform1f(u_Ang, 0)

let ang = 1;
!(function ani() {
    gl.uniform1f(u_Ang, ang++)
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
    requestAnimationFrame(ani)
})()
```

##### 肌理

  肌理是美学中必不可少的一部分，不同的肌理有着不同的视觉体验。

  以把上面片元着色器的源码做一下修改。

- 把10000.0变成10.0，调出一个有韵律的杂色。

```
vec2 a= vec2(0.1234,0.5678);
float n= dot(fragCoord,a);
return fract(tan(n)*10.0);
```

  ![image-20210517101842454](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/642b19a473f940f8838104c2edbd7b63tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

- 或者直接把10.0 也去掉

```
vec2 a= vec2(0.1234,0.5678);
float n= dot(fragCoord,a);
return fract(tan(n));
```

![image-20210517102651076](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/35cc5647bc5d47bebe473efa9447e168tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

- 把a改一下

```
vec2 a= vec2(0.111,0.11);
float n= dot(fragCoord,a);
return fract(tan(n));
```

![image-20210517103044449](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/32435ee11cbd4386b1d920487ccdb135tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

- 再把a改一下

```
vec2 a= vec2(0.111,0.111);
float n= dot(fragCoord,a);
return fract(tan(n));
```

![image-20210517103218558](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/04f7046b71974d46be1b7203065b0649tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

- 或者还可以这样

```
float rand(vec2 fragCoord){
    vec2 v=fragCoord-u_CanvasSize/2.0;
    return fract(
        atan(v.x,v.y)*500.0
    );
}
```

![image-20210517155336738](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/1972e6fc6e3a45bfb440edf9af153fbetplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

#### 放射

##### 极坐标的基本概念

![image-20210518105313492](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/fadd2d888f9b42af8191d38eb0fa2f6ftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

极点：极坐标的坐标原点，即点O

极轴：极坐标的起始轴，其对应的弧度为0，即Ox

正方向：极坐标中，点位按此方向的旋转量越大，其相对于极轴的弧度越大，此方向通常为逆时针方向

极径：极坐标系中一点到极点的距离，如|OM|

极角：极坐标系中一点相对于极轴的角度，如 θ

极坐标：由极坐标系中一点的极径和极角构成的有序数对，如(|OM|,θ)

极坐标系：按照以上原理确定某点的坐标位的坐标系

##### 直角坐标系

  gl_FragCoord所对应的二维直角坐标系中，y轴是朝上的，以像素为单位。

![坐标系](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/0518bdef1f384acda71533796e34321ctplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  一个点的位置既可以用直角坐标来表示，也可以用极坐标来表示。

  接下来我们说一下二维直角坐标系与极坐标系的转换方法

##### 极角与x轴的映射

  我们可以通过极角与x轴的映射实现放射效果

###### 放射

![image-20210603233709838](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/070102ec088c4c88a2269b6cdd7e3f28tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  在片元着色器里基于画布尺寸计算画布中心位，声明360°所对应的弧度，以备后用。

```
// canvas 的大小
uniform vec2 u_CanvasSize;
// canvas 中心点
vec2 center=u_CanvasSize/2.0;
// 2 π
float pi2=radians(360.0);
```

  以画布中心点为极点，计算当前片元的极角ang。

```
void main(){
    // 获取当前片元到 canvas 中心点的向量
    vec2 p=gl_FragCoord.xy-center;
    // 通过向量计算 角度
    float ang=atan(p.y,p.x);
    ……
}
```

  以极角为变量，计算与计算一个x值

```
float x=ang*16.0;
```

  将x值拼上一个随意的y值，构成向量v

```
vec2 v=vec2(int(x),0);
```

  基于向量v，通过rand() 方法生成一个颜色  

```
vec2 v=vec2(int(x),0);
// 获取一个随机值
float f = rand(v); 
gl_FragColor = vec4(f, f, f, 1);
```

  有了渐变的效果后，我们还可以让其旋转起来。

  首先初始化webgl、着色器和顶点数据

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);

const source = new Float32Array([
  -1, 1,
  -1, -1,
  1, 1,
  1, -1
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  0,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  添加`uniform`数据

```
const u_CanvasSize = gl.getUniformLocation(program, 'u_CanvasSize');
gl.uniform2fv(u_CanvasSize, [canvas.width , canvas.height])
const u_Stamp = gl.getUniformLocation(program, 'u_Stamp');
gl.uniform1f(u_Stamp, 0)
```

  绘制

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

  添加动画

```
!(function ani(stamp) {
  gl.uniform1f(u_Stamp, stamp)
  gl.clear(gl.COLOR_BUFFER_BIT);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  requestAnimationFrame(ani)
})()
```

  此时画面还没有旋转，需要在片元着色器中添加对应的变量

```
uniform float u_Stamp;
float angOffset=u_Stamp*0.001;
float cosAng=cos(angOffset);
float sinAng=sin(angOffset);
mat2 modelMatrix=mat2(
    cosAng,sinAng,
    -sinAng,cosAng
);
```

  修改片元着色器源码中`main()`方法

```
void main(){
  vec2 p=gl_FragCoord.xy-center;
  p=modelMatrix*p;
  float ang=atan(p.y,p.x);
  float x=ang*16.0;

  vec2 v=vec2(int(x),0);
  float f = rand(v); 
  gl_FragColor = vec4(f, f, f, 1);
}
```

  整个片元着色器源码

```
precision mediump float;
uniform vec2 u_CanvasSize;
vec2 center=u_CanvasSize/2.0;
float pi2=radians(360.0);

uniform float u_Stamp;
float angOffset=u_Stamp*0.001;
float cosAng=cos(angOffset);
float sinAng=sin(angOffset);
mat2 modelMatrix=mat2(
    cosAng,sinAng,
    -sinAng,cosAng
);

float rand(vec2 fragCoord){
  vec2 a= vec2(0.1234,0.5678);
  float n= dot(fragCoord,a);
  return fract(sin(n)*10000.0);
}


void main(){
  // 获取片元到中心点的向量
  vec2 p=gl_FragCoord.xy-center;
  // 旋转
  p=modelMatrix*p;
  // 计算当前片元与水平x轴的角度
  float ang=atan(p.y,p.x);
  // 扩大角度到一定倍数
  float x=ang*16.0;

  // int(x) 只取整数部分
  vec2 v=vec2(int(x),0);
  float f = rand(v); 
  gl_FragColor = vec4(f, f, f, 1);
}
```

##### 渐变闪烁

  修改片元着色器源码的`main()`方法

```
void main(){
    vec2 p=gl_FragCoord.xy-center;
    //p=modelMatrix*p;
    float ang=atan(p.y,p.x);
    float x=ang*16.0;

    vec2 v=vec2(int(x),int(u_Stamp));
    float f = rand(v); 
    gl_FragColor = vec4(f, f, f, 1);
}
```

  控制一下闪烁速度

```
let lastTime = 0
const timeLen = 100
!(function ani(stamp) {
    // 每 100ms 进入一次判断
    if (stamp % timeLen < lastTime % timeLen) {
        rect.uniforms.u_Stamp.value = stamp
        rect.updateUniform()
        gl.clear(gl.COLOR_BUFFER_BIT)
        rect.draw()
    }
    lastTime = stamp
    requestAnimationFrame(ani)
})()
```

##### 来自深渊的凝视

  下图两个极点之间的图形像一只眼睛，所以我就叫它“来自深渊的凝视”啦。

![1.gif](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/ef4fab5dbf924c9187d10bf5b896a935tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

 这个动画我是在放射旋转的基础上实现的，接下来我对其做一下修改。

  建立两个模型矩阵

```
float angOffset1=u_Stamp*0.0002;
float cosAng1=cos(angOffset1);
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
    cosAng1,sinAng1,
    -sinAng1,cosAng1
);

float angOffset2=u_Stamp*0.0008;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
    cosAng2,sinAng1,
    -sinAng2,cosAng2
);
```

- modelMatrix1 是用于旋转片元位的
- modelMatrix2 是用于旋转极点的

  注：modelMatrix2 中的第二个元素是sinAng1，不是sinAng2，我这么做是为打破一下其中规中矩的旋转方式。

  将通过极坐标获取亮度的方法封装一下。

```
float getBright(vec2 pole){
    pole=center+modelMatrix2*(pole-center);
    vec2 p=gl_FragCoord.xy-pole;
    p=modelMatrix1*p;
    float ang=atan(p.y,p.x);
    float x=ang*16.0;
    vec2 v=vec2(int(x),0);
    return rand(v);
}
```

  在mian 中基于两个极点，获取两个亮度值。

```
void main(){
    vec2 min=u_CanvasSize*0.35;
    vec2 max=u_CanvasSize*0.65;
    float bright1 = getBright(min);
    float bright2 = getBright(max);
    ……
}
```

 对两个亮度值进行合成。

  其合成思路是若两个亮度值都比较暗，那我就让当前片元变亮；若都比较亮，那我就让其变暗。

```
void main(){
    vec2 min=u_CanvasSize*0.35;
    vec2 max=u_CanvasSize*0.65;
    float bright1 = getBright(min);
    float bright2 = getBright(max);
    
    float f=0.0;
    float sum=bright1+bright2;
    if(sum>1.0){
        f=bright1*bright2;
    }else{
        f=sum;
    }
    gl_FragColor = vec4(f, f, f, 1);
}
```

  以此原理，我们还可以再玩点别的，比如来上四个极点。

  **整体片元着色器源码**

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 每次运行动画的时间
uniform float u_Stamp;

// canvas中心点
vec2 center=u_CanvasSize/2.0;
// 2π
float pi2=radians(360.0);

// 旋转弧度（由于u_Stamp每次都是16、17左右，而一圈弧度大小为2π，大概是6.28,16和17对于6.28来说动画每次旋转的速度太快，所以乘以 0.0002
float angOffset1=u_Stamp*0.0002;
// 获取余弦值
float cosAng1=cos(angOffset1);
// 获取正弦值
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
    cosAng1,sinAng1,
    -sinAng1,cosAng1
);  

float angOffset2=u_Stamp*0.0008;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
    // 这里是 sinAng1 ，当然也可以是sinAng2，会出现不同效果
    cosAng2,sinAng1,
    -sinAng2,cosAng2
);

// 获取随机值函数
float rand(vec2 fragCoord){
  vec2 a= vec2(0.1234,0.5678);
  float n= dot(fragCoord,a);
  return fract(sin(n)*10000.0);
}

float getBright(vec2 pole){
  pole=center+modelMatrix2*(pole-center);
  vec2 p=gl_FragCoord.xy-pole;
  p=modelMatrix1*p;
  float ang=atan(p.y,p.x);
  float x=ang*16.0;
  vec2 v=vec2(int(x),0);
  return rand(v);
}

void main(){
  // 设置真正需要放射的中心点
  vec2 min=u_CanvasSize*0.35;
  vec2 max=u_CanvasSize*0.65;
  float bright1 = getBright(min);
  float bright2 = getBright(max);

  float f=0.0;
  // 色差和
  float sum=bright1+bright2;
  // 如果色差大于1.0，那么将两个色差相乘
  if(sum>1.0){
    f=bright1*bright2;
  }else{
    f=sum;
  }

  gl_FragColor = vec4(f, f, f, 1);
}
```

##### 数字山谷

  下面这张图我就叫它“数字山谷”了。

  我要用它来体现数字山谷的现代、科技、格子玻璃、明快、琐碎、进取，以及看似杂乱莫测的变化中又蕴含着的规律。

![1.gif](D:/typora复制的图片/cae00c4c9e42482a8e2a05d4d02dd0cetplv-k3u1fbpfcp-zoom-in-crop-mark1512000.gif)

  在“来自深渊的凝视”的基础上做一下修改。

  修改一下矩阵变换的参数

```
float angOffset1=u_Stamp*0.00015;
float cosAng1=cos(angOffset1);
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
    cosAng1,sinAng1,
    -sinAng1,cosAng1
);

float angOffset2=u_Stamp*0.0004;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
    cosAng2,sinAng1,
    -sinAng2,cosAng2
);
```

  通过4个极点获取亮度值，然后对其合成

```
void main(){
    vec2 min=u_CanvasSize*0.25;
    vec2 max=u_CanvasSize*0.75;
    float bright1 = getBright(min);
    float bright2 = getBright(max);
    float bright3 = getBright(vec2(min.x,max.y));
    float bright4 = getBright(vec2(max.x,min.y));
    float f=0.0;
    float sum=bright1+bright2+bright3+bright4;
    if(sum>2.0){
        f=bright1*bright2*bright3*bright4*4.0;
    }else{
        f=sum/2.0;
    }
    gl_FragColor = vec4(f, f, f, 1);
}
```

  **整个片元着色器源码**

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 每次运行动画的时间
uniform float u_Stamp;

// canvas中心点
vec2 center=u_CanvasSize/2.0;
// 2π
float pi2=radians(360.0);

// 旋转弧度（由于u_Stamp每次都是16、17左右，而一圈弧度大小为2π，大概是6.28,16和17对于6.28来说动画每次旋转的速度太快，所以乘以 0.00015
float angOffset1=u_Stamp*0.00015;
// 根据弧长获取余弦值
float cosAng1=cos(angOffset1);
// 根据弧长获取正弦值
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
    cosAng1,sinAng1,
    -sinAng1,cosAng1
);  

float angOffset2=u_Stamp*0.0004;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
    cosAng2,sinAng1,
    -sinAng2,cosAng2
);

// 获取随机值函数
float rand(vec2 fragCoord){
  vec2 a= vec2(0.1234,0.5678);
  float n= dot(fragCoord,a);
  return fract(sin(n)*10000.0);
}

float getBright(vec2 pole){
  pole=center+modelMatrix2*(pole-center);
  vec2 p=gl_FragCoord.xy-pole;
  p=modelMatrix1*p;
  float ang=atan(p.y,p.x);
  float x=ang*16.0;
  vec2 v=vec2(int(x),0);
  return rand(v);
}

void main(){
  // 两个canvas中心坐标
  vec2 min=u_CanvasSize*0.25;
  vec2 max=u_CanvasSize*0.75;
  float bright1 = getBright(min);
  float bright2 = getBright(max);
  float bright3 = getBright(vec2(min.x,max.y));
  float bright4 = getBright(vec2(max.x,min.y));

  float f=0.0;
  // 色差相加
  float sum=bright1+bright2+bright3+bright4;
  if(sum>2.0){
    f=bright1*bright2*bright3*bright4*4.0;
  }else{
    f=sum/2.0;
  }

  gl_FragColor = vec4(f, f, f, 1);
}
```

#### 正弦型放射之光影沉浮

  在这里也可以用正弦型函数做正弦型放射

  先回顾一下正弦型函数：

y=Asin(ωx+φ)

- A 影响的是正弦曲线的波动幅度

- φ 影响的是正弦曲线的平移

- ω 影响的是正弦曲线的周期，ω 越大，周期越小

- 正弦型函数y=Asin(ωx+φ)是周期函数，其周期为2π/ω。

- 例如：

  ![img](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/resize,m_lfit,w_664,limit_1.png?lastModify=1697390358)

  接下来咱们说一下代码实现。

  声明omega和a变量

```
float omega=7.0;
float a=0.5;
```

- omega 对应的是正弦函数式里的ω，在放射效果中此值会影响射线的数量
- a 对应的是正弦函数式里的A，在放射效果中此值会影响亮度

  在main方法中，以画布中心为极点，计算当前片元的极角

```
void main(){
    vec2 p=gl_FragCoord.xy-center;
    float ang=atan(p.y,p.x);
    ……
}
```

  以极角为变量计算正弦函数值

```
float f = a*sin(omega*ang)+0.5; 
gl_FragColor = vec4(f, f, f, 1);
```

上面求f时加的0.5 是为了在[0,1]之间去亮度值：

- a*sin(omega*x)∈[-0.5,0.5]
- a*sin(omega*x)+0.5∈[0,1]

效果如下：

![image-20210518131404168](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/feb14e55e91b48beaa4b906150288d02tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  **片元着色器整体源码**

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 每次运行动画的时间
uniform float u_Stamp;

// canvas中心点
vec2 center=u_CanvasSize/2.0;
// 2π
float pi2=radians(360.0);

float omega=7.0;
float a=0.5;

void main(){
  // 当前片元到中心点的向量
  vec2 p=gl_FragCoord.xy-center;
  // 当前片元到中心点的向量与水平x轴的角度
  float ang=atan(p.y,p.x);
  // 正弦型函数 a是振幅大小，omega是ω（角频率），ang是角度，0.5增加振幅大小
  float f = a*sin(omega*ang)+0.5; 
  gl_FragColor = vec4(f, f, f, 1);
}
```

  添加动画

```
!(function ani(stamp) {
  // console.log(stamp);
  gl.uniform1f(u_Stamp, stamp)
  gl.clear(gl.COLOR_BUFFER_BIT);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  requestAnimationFrame(ani)
})()
```

  此时画面还没有结果，在片元着色器添加对应变量

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 每次运行动画的时间
uniform float u_Stamp;

float angOffset1=u_Stamp*0.0001;

float cosAng1=cos(angOffset1);
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
  cosAng1,sinAng1,
  -sinAng1,cosAng1
);


// canvas中心点
vec2 center=u_CanvasSize/2.0;
// 2π
float pi2=radians(360.0);

float omega=7.0;
float a=0.5;

void main(){
  // 当前片元到中心点的向量
  vec2 p=gl_FragCoord.xy-center;

  p=modelMatrix1*p;

  // 当前片元到中心点的向量与水平x轴的角度
  float ang=atan(p.y,p.x);
  // 正弦型函数 a是振幅大小，omega是ω（角频率），ang是角度，0.5是位移大小
  float f = a*sin(omega*ang)+0.5;
  gl_FragColor = vec4(f, f, f, 1);
}
```

##### 光影沉浮

  **修改片元着色器源码**

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 每次运行动画的时间
uniform float u_Stamp;

// canvas中心点
vec2 center=u_CanvasSize/2.0;
// 2π
float pi2=radians(360.0);

float omega=24.0;
float a=0.5;

float angOffset1=u_Stamp*0.001;
float cosAng1=cos(angOffset1);
float sinAng1=sin(angOffset1);
mat2 modelMatrix1=mat2(
  cosAng1,sinAng1,
  -sinAng1,cosAng1
);

float angOffset2=u_Stamp*0.001;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
  cosAng2,sinAng2,
  -sinAng2,cosAng2
);

float getBright(vec2 pole){
  pole=center+modelMatrix2*(pole-center);
  vec2 p=gl_FragCoord.xy-pole;
  p=modelMatrix1*p;
  float ang=atan(p.y,p.x);
  return a*sin(omega*ang)+0.5;
}

void main(){
  vec2 min=u_CanvasSize*0.35;
  vec2 max=u_CanvasSize*0.65;
  float bright1 = getBright(min);
  float bright2 = getBright(max);
  float f=(bright1+bright2)*0.55;
  gl_FragColor = vec4(f, f, f, 1);
}
```

##### 湍流

 下图具有流体效果，我就叫它“湍流”啦。

![1.gif](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/54975bd1676948ec8522b1edd5e657bftplv-k3u1fbpfcp-zoom-in-crop-mark1512000.gif?lastModify=1697390358)

  **修改片元着色器源码**

```
precision mediump float;
uniform vec2 u_CanvasSize;
uniform float u_Stamp;

vec2 center=u_CanvasSize/2.0;
float pi2=radians(360.0);

float omega=64.0;
float a=0.5;

float angOffset1=u_Stamp*0.0004;
float sinAng1=sin(angOffset1);

float angOffset2=u_Stamp*0.0002;
float cosAng2=cos(angOffset2);
float sinAng2=sin(angOffset2);
mat2 modelMatrix2=mat2(
  cosAng2,sinAng1,
  -sinAng2,cosAng2
);

float getBright(vec2 pole){
  pole=center+modelMatrix2*(pole-center);
  vec2 p=gl_FragCoord.xy-pole;
  float ang=atan(p.y,p.x);
  return a*sin(omega*ang)+0.5;
}

void main(){
  vec2 min=u_CanvasSize*0.25;
  vec2 max=u_CanvasSize*0.75;
  float bright1 = getBright(min);
  float bright2 = getBright(max);
  float bright3 = getBright(vec2(min.x,max.y));
  float bright4 = getBright(vec2(max.x,min.y));
  float f=0.0;
  float sum=bright1+bright2+bright3+bright4;
  if(sum<2.0){
    f=1.0;
  }
  gl_FragColor = vec4(f, f, f, 1);
}
```

#### 极坐标扭曲全景图

![room](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/room.jpg?lastModify=1697390358)

  极坐标扭曲效果如下：

![image-20210608134704092](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/ecc9264fa9e54fa3b6803d2398121f95tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  这就像广角镜头一样，接下来咱们说一下代码实现。

  编写顶点着色器源码

```
attribute vec4 a_Position;
attribute vec2 a_Pin;
varying vec2 v_Pin;
void main(){
    gl_Position=a_Position;
    v_Pin=a_Pin;
}
```

  编写片元着色器源码

```
precision mediump float;
// canvas 宽高大小
uniform vec2 u_CanvasSize;
// 采样器
uniform sampler2D u_Sampler;
// uv 坐标
varying vec2 v_Pin;
// 中心点
vec2 center=u_CanvasSize/2.0;
// 计算对角线一半的长度
float diagLen=length(center);
// 2π
float pi2=radians(360.0);

float getAngle(vec2 v){
  float ang=atan(v.y,v.x);
  if(ang<0.0){
      ang+=pi2;
  }
  return ang;
}

void main(){
  // 当前片元到中心点的向量
  vec2 p=gl_FragCoord.xy-center;
  // 获取角度
  float ang=getAngle(p);
  // 获取弧长所占圆的比例, 
  float x=ang/pi2;
  // 求向量p的模长（canvas对角线一半的长度）
  float len=length(p);
  // 向量p模长所占的比例
  float y=len/diagLen;
  vec4 color=texture2D(u_Sampler,vec2(x,y));
  if(p.x>0.0&&abs(p.y)<1.0){
    color=texture2D(u_Sampler,vec2(0,y));
  }
  gl_FragColor=color;
}
```

  为什么x和y是`ang/pi2`和`len/diagLen`？

  这是因为原来的图片是长方形，我们需要将其收卷变成一张扭曲的图片，那么扭曲的图片的中心点应该是图片的左下角的原点。半径就是图片的宽。

 假设扭曲后图片某个点的坐标为（0，0.5），那么之前的原图片坐标是（0，0.5 * canvas宽一半）

  初始化webgl、着色器和顶点数据

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);

const source = new Float32Array([
  -1, 1, 0, 1,
  -1, -1, 0, 0,
  1, 1, 1, 1,
  1, -1, 1, 0
]);

const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');

gl.vertexAttribPointer(
  a_Position,
  2,
  gl.FLOAT,
  false,
  4 * 4,
  0
)

gl.enableVertexAttribArray(a_Position);
```

  初始化uv坐标系

```
const a_Pin = gl.getAttribLocation(program, 'a_Pin');
gl.vertexAttribPointer(
    a_Pin,
    pinSize,
    gl.FLOAT,
    false,
    4 * 4,
    2 * 4
);
gl.enableVertexAttribArray(a_Pin);
```

  添加canvas宽高大小

```
const u_CanvasSize = gl.getUniformLocation(program, 'u_CanvasSize');
gl.uniform2fv(u_CanvasSize, [canvas.width , canvas.height])
```

  添加纹理图片

```
const image = new Image()
image.src = './images/room.jpg'
image.onload = function () {
  // ...
}
```

  在`onload()`函数进行操作

```
//对纹理图像垂直翻转
gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, 1);

//激活纹理单元
gl.activeTexture(gl.TEXTURE0);

//纹理对象
const texture = gl.createTexture();
//把纹理对象装进纹理单元里
gl.bindTexture(gl.TEXTURE_2D, texture);
```

  配置纹理参数

```
//配置纹理图像
gl.texImage2D(
  gl.TEXTURE_2D,
  0,
  gl.RGB,
  gl.RGB,
  gl.UNSIGNED_BYTE,
  image
);

//配置纹理参数
gl.texParameteri(
  gl.TEXTURE_2D,
  gl.TEXTURE_MIN_FILTER,
  gl.LINEAR
);

//获取u_Sampler 
const u_Sampler = gl.getUniformLocation(program, 'u_Sampler');
//将0号纹理分配给着色器，0 是纹理单元编号
gl.uniform1i(u_Sampler, 0);
```

  如果不设置`gl.TEXTURE_MIN_FILTER`，就需要设置分子贴图，不然图片不会显示出来

```
gl.generateMipmap(gl.TEXTURE_2D)
```

  绘制

```
gl.uniform1f(u_Sampler, 0)
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
```

#### 磨砂金属按钮

  在片元着色器制作按钮所需的磨砂材质

```
precision mediump float;
uniform vec2 u_CanvasSize;
vec2 center=u_CanvasSize/2.0;
float diagLen=length(center);
float pi2=radians(360.0);
float omega=4.0;
float a=0.5;

//渐变
float gradient(float ang){
  return a*sin(omega*ang)+0.5; ;
}

//水平拉丝
float wire(vec2 v){
  vec2 a= vec2(0.0,1.0);
  float n= dot(v,a);
  return fract(tan(n)*10000.0);
}

//杂色
float noise(vec2 v){
  vec2 a= vec2(0.1234,0.5678);
  float n= dot(v,a);
  return fract(tan(n)*10000.0);
}

//获取弧度
float getAngle(vec2 v){
  float ang=atan(v.y,v.x);
  if(ang<0.0){
      ang+=pi2;
  }
  return ang;
}

void main(){
  vec2 p=gl_FragCoord.xy-center;
  //极径
  float len=length(p);
  //极角
  float ang=getAngle(p);

  float x=u_CanvasSize.x*ang/pi2;
  float y=(len/diagLen)*u_CanvasSize.y;

  //渐变
  float f1 = gradient(ang);
  f1=0.65*f1+0.5;

  //拉丝
  float f2 = wire(vec2(int(x),int(y)));
  f2=clamp(f2,0.75,0.8);

  //杂色
  float f3 = noise(gl_FragCoord.xy);
  f3*=0.07;

  //复合亮度
  float f=f1*f2+f3;

  gl_FragColor = vec4(vec3(f), 1);

}
```

  效果如下：

![image-20210611104043183](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/23117e332c5745b99420af92830c9069tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)  

  绘制凸出效果，对复合亮度做一下加工。

![image-20210611105849334](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/9eab18ba02654206919a87c6686cd784tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

```
float ratio1=smoothstep(-1.0,1.0,sin(ang));
float r=150.0;
float expand1=r+4.0;
if(len>r&&len<expand1){
    f*=ratio1+0.3;
}
```

 smoothstep(edge0,edge1,x) 求x在edge0和edge1间的插值[0,1]

- 若x<edge0 返回0
- 若x>edge1 返回1
- 否则返回x 在edge0和edge1间的插值

例子：

smoothstep(3,7,1)=0

smoothstep(3,7,8)=1

smoothstep(3,7,5)=(5-3)/(7-3)=2/4=0.5

sin(ang)的单调性：

- ang∈[-π/2,π/2] 时，ang越大，sin(ang)越大
- ang∈[π/2,π/2+π] 时，ang越大，sin(ang)越小

  以此原理，我们还可以再做一圈凹陷效果。

```
float ratio1=smoothstep(-1.0,1.0,sin(ang));
float ratio2=1.0-ratio1;
float r=150.0;
float expand1=r+4.0;
float expand2=expand1+12.0;
if(len>r&&len<expand1){
    f*=ratio1+0.3;
}else if(len>expand1&&len<expand2){
    f*=ratio2+0.1;
}
```

  效果如下：

![image-20210611142911462](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/9dfc497a08d3451bb066e01e0caa0ee3tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  也可以对代码做一点优化，把亮度和半径各自装进一个集合里。

```
//片元亮度集合
float ratio1=(sin(ang)+1.0)/2.0;
float ratio2=1.0-ratio1;
float ls[3];
ls[0]=f*(ratio1+0.3);
ls[1]=f*(ratio2+0.1);
ls[2]=f*(ratio2+0.3);

//初始半径
float r=150.0;
//半径集合
float rs[3];
rs[0]=r+4.0;
rs[1]=rs[0]+12.0;
rs[2]=rs[1]+2.0;

//基于len值，计算片元亮度
for(int i=0;i<3;i++){
    if(len>=r&&len<rs[i]){
        f=ls[i];
        break;
    }
    r=rs[i];
}
```

  **片元着色器整体源码**

```
precision mediump float;
// canvas宽高大小
uniform vec2 u_CanvasSize;
// 中心点
vec2 center=u_CanvasSize/2.0;
// 对角线一半的长度
// 这里为什么需要对角线一半的长度，这是因为片元到中心点的距离最远就是对角线一半的长度
float diagLen=length(center);
// 2π
float pi2=radians(360.0);
// 正弦型函数的周期
float omega=4.0;
// 正弦型函数的a值
float a=0.5;

//渐变
float gradient(float ang){
  // 正弦型函数 因为sin的值在[-1,1],乘0.5变成[-0.5,0.5]，再加上0.5就是[0,1]，为什么需要[0,1]之间的值，这是因为颜色是所需要的值在[0,1]
  return a*sin(omega*ang)+0.5; ;
}

//水平拉丝
float wire(vec2 v){
  vec2 a= vec2(0.0,1.0);
  // 向量点积运算，由于a向量是一个（0,1）的单位向量，所以点积之后的向量可以看做是在y轴上的投影，也就是返回这个向量的y值
  float n= dot(v,a);
  // tan(n)通过弧度返回正切值
  return fract(tan(n)*10000.0);
}

//杂色
float noise(vec2 v){
  vec2 a= vec2(0.1234,0.5678);
  float n= dot(v,a);
  return fract(tan(n)*10000.0);
}

//获取弧度
float getAngle(vec2 v){
  // 获取向量于x轴的角度
  float ang=atan(v.y,v.x);
  if(ang<0.0){
      ang+=pi2;
  }
  return ang;
}

void main(){
  // 当前片元与中心点的向量
  vec2 p=gl_FragCoord.xy-center;
  //极径（获取向量p模长）
  float len=length(p);
  //极角（获取当前向量与x轴的夹角）
  float ang=getAngle(p);

  // 拉丝所需的x坐标和y坐标
  float x=u_CanvasSize.x*ang/pi2;
  // 因为一个半径为r的圆上，到圆心的距离是一样的，所以可以理解为y值一样的，而y值一样的片元的颜色是一致的，这样就会产生拉丝的效果
  float y=(len/diagLen)*u_CanvasSize.y;

  //渐变
  float f1 = gradient(ang);
  f1=0.65*f1+0.5;

  //拉丝
  float f2 = wire(vec2(int(x),int(y)));
  f2=clamp(f2,0.75,0.8);

  //杂色
  float f3 = noise(gl_FragCoord.xy);
  f3*=0.07;

  //复合亮度
  float f=f1*f2+f3;

  //凹凸效果
  // 返回[0,1]之间的值 (sin(ang) + 1.0) / (1.0 + 1.0)
  // 当sin(a)的值是-1时，ratio1为0，此时片元渲染的颜色是黑色
  float ratio1=smoothstep(-1.0,1.0,sin(ang));
  // (1-sin(ang))/2
  float ratio2=1.0-ratio1;
  /*
  //按钮的半径
  float r=150.0;
  // 边框的半径
  float expand1=r+4.0;
  float expand2=expand1+12.0;
  float expand3=expand2+2.0;
  
  // 判断当前片元是否在边框之内
  if(len>r&&len<expand1){
      f*=ratio1+0.3;
  }else if(len>expand1&&len<expand2){
      f*=ratio2+0.1;
  }else if(len>expand2&&len<expand3){
      f*=ratio2+0.3;
  }
  */
  float ls[3];
  ls[0]=f*(ratio1+0.3);
  ls[1]=f*(ratio2+0.1);
  ls[2]=f*(ratio2+0.3);

  //初始半径
  float r=150.0;
  //半径集合
  float rs[3];
  rs[0]=r+4.0;
  rs[1]=rs[0]+12.0;
  rs[2]=rs[1]+2.0;

  //基于len值，计算片元亮度
  for(int i=0;i<3;i++){
      if(len>=r&&len<rs[i]){
          f=ls[i];
          break;
      }
      r=rs[i];
  }

  gl_FragColor=vec4(
    vec3(f),
    1
  );
}
```

### 世界坐标系和本地坐标系

#### 概念

 坐标系按照层级分为：

- 世界坐标系
- 本地坐标系

  简单理解为太阳在银河系的某一点，这个点相对于银河系（银河系看成一个坐标系）来说是一个坐标。银河系又在宇宙中，把银河系看成一个点，这个点在宇宙（宇宙看成一个坐标系）也是一个坐标，那么我们可以根据已知的信息可以得到太阳在宇宙中的位置。

 这里就可以理解为相对于太阳，宇宙是世界坐标系，银河系是本地坐标系

#### 认识世界坐标系、本地坐标系中的点位关系

已知：

- 世界坐标系[O1;i1,j1,k1]
- 点P
- 点P所处的本地坐标系是[O2;i2,j2,k2]
- 世界坐标系[O1;i1,j1,k1]∋本地坐标系[O2;i2,j2,k2]

解释一下：

[O;i,j,k]中：

- O 是坐标原点
- i,j,k 是坐标向量

提问1：

我说点P 的坐标位是(x,y,z)，可否找到点P？

答：不可。

因为我没说(x,y,z) 是在世界坐标系[O1;i1,j1,k1]里的位置，还是在本地坐标系是[O2;i2,j2,k2]里的位置。

提问2：

点P 的世界坐标位是(x,y,z)，可否找到点P？

答：可

接下来我们说重点啦。

提问3：

点P 的本地坐标位是(x,y,z)，可否找到点P？若可以，求点P的世界位。

答：可

解点P的世界位：

根据空间向量分解定理。

由世界坐标系[O1;i1,j1,k1]可解析出四维矩阵m1：

```
[ 
  i1.x,j1.x,k1.x,0,    
  i1.y,j1.y,k1.y,0,    
  i1.z,j1.z,k1.z,0,   
  O1.x,O1.y,O1.z,1
]
```

同理，由本地坐标系[O2;i2,j2,k2]可解析出四维矩阵m2：

```
[
 i2.x,j2.x,k2.x,0, 
 i2.y,j2.y,k2.y,0,
 i2.z,j2.z,k2.z,0, 
 O2.x,O2.y,O2.z,1
]
```

点P的世界位是：

```
m1*m2*(x,y,z)
```

#### 深入认知三维世界

- 宇宙universe
- 宇宙的本地坐标系是[O1;i1,j1,k1]
  - O1(0,0,0)
  - i1(1,0,0)
  - j1(0,1,0)
  - k1(0,0,1)
- 宇宙包含万物，其本地坐标系就是万物的世界坐标系
- 银河系galaxy
- 银河系的本地坐标系是[O2;i2,j2,k2]
  - O2(1,2,3)
  - i2(1,0,0)
  - j2(0,1,0)
  - k2(0,0,1)
- 太阳sun
- 太阳在银河系内的本地坐标位是P2(4,5,6)
- 太阳∈银河系∈宇宙

求：太阳的世界位P1

解：

由宇宙坐标系[O1;i1,j1,k1]解矩阵m1：

```
[
 1,0,0,0,
 0,1,0,0,
 0,0,1,0,
 0,0,0,1
]
```

由银河系[O2;i2,j2,k2]解矩阵m2:

```
[
 1,0,0,0, 
 0,1,0,0,
 0,0,1,0,
 1,2,3,1
]
```

点P的世界坐标位是：

```
P1=m1*m2*(4,5,6)
P1=(1+4,2+5,3+6)
P1=(5,7,9)
```

##### 验证

  从three.js 中引入我们要用到的方法

```
<script type="module"> 
import { Group, Matrix4, Object3D,Scene, Vector3, } from 'https://unpkg.com/three/build/three.module.js';
</script>
```

  基于世界坐标系和本地坐标系构建矩阵

```
//世界坐标系-宇宙
const m1 = new Matrix4()
m1.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0, 0, 0, 1
]

//本地坐标系-银河系
const m2 = new Matrix4()
m2.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    1, 2, 3, 1
] 
```

  声明太阳在银河系内本地坐标P2

```
//本地坐标位-太阳
const P2 = new Vector3(4, 5, 6)
```

  创造一个宇宙

```
const universe = new Scene()
universe.applyMatrix4(m1)
```

  applyMatrix4() 通过四维矩阵赋予对象坐标系

  同理，创造银河系

```
//银河系
const galaxy = new Group()
galaxy.applyMatrix4(m2)
```

  创造太阳

```
const sun = new Object3D()
sun.position.copy(P2)
```

  太阳的position属性便是其在银河系中的相对位

  宇宙、银河系和太阳的包含关系：太阳∈银河系∈宇宙

```
galaxy.add(sun)
universe.add(galaxy)
```

  计算太阳的在宇宙中的世界位

```
const P1 = new Vector3()
sun.getWorldPosition(P1)
console.log(P1);
//{x:5,y:7,z:9}
```

##### 位移法则

  如果我们不想求太阳的位置，而是想求太阳系内的地球的位置，那是否还可以按照我们之前的思路来求解？

答案是肯定的。

###### 示例

调整一下之前的已知条件。

- 把太阳改成太阳系solar
- 太阳系的本地坐标系是[O3;i3,j3,k3]
  - O3(4,5,6)
  - i3(1,0,0)
  - j3(0,1,0)
  - k3(0,0,1)
- 地球earth
- 地球在太阳系内的本地坐标位是P3(7,8,9)
- 地球∈太阳系∈银河系∈宇宙

由太阳系的本地坐标系可得矩阵m3：

```
[    
  1, 0, 0, 0,    
  0, 1, 0, 0,    
  0, 0, 1, 0,    
  4, 5, 6, 1
]
```

  求地球的世界坐标位P1：

```
P1=m1*m2*m3*(7,8,9)
P1=(1+4+7,2+5+8,3+6+9)
P1=(12,15,18)
```

###### 验证

  使用three.js验证

```
//世界坐标系-宇宙
const m1 = new Matrix4()
m1.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0, 0, 0, 1
]

//本地坐标系-银河系
const m2 = new Matrix4()
m2.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    1, 2, 3, 1
]

//本地坐标系-太阳系
const m3 = new Matrix4()
m3.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    4, 5, 6, 1
]

//本地坐标位-地球
const P3 = new Vector3(7, 8, 9)


//宇宙(世界坐标系是宇宙的本地坐标系)
const universe = new Scene()
universe.applyMatrix4(m1)
console.log(universe.position)
console.log(universe.matrix)

//银河系
const galaxy = new Group()
galaxy.applyMatrix4(m2)

//太阳系
const solar = new Group()
solar.applyMatrix4(m3)

//地球
const earth = new Object3D()
earth.position.copy(P3)

//包含关系
solar.add(earth)
galaxy.add(solar)
universe.add(galaxy)

//点P的世界位
const P1 = new Vector3()
earth.getWorldPosition(P1)
console.log(P1);
//{x: 12, y: 15, z: 18}
```

###### 推理

我们可以从上面的结论中得到一个规律：

当一点P和宇宙之间存在n层嵌套

点P的本地坐标位是Pn

第n层世界的本地坐标系所对应的矩阵是mn

则点P的世界位P1是：

```
P1=m1*m2*……*mn*pn
```

  上面的公式，我们就暂且叫它“**本地坐标转世界坐标公式**”了，我不知其有没有学名，就先这么叫着了。

  接下来，我们再思考一个问题。

  之前我们对所有坐标系只是进行了位移操作，那如果我们对其做了缩放和旋转操作，上式是否成立呢？

##### 缩放法则

###### 示例

修改之前已知条件：

- 在银河系的本地坐标系[O2;i2,j2,k2]中，让j2是单位向量的2倍：
  - O2(1,2,3)
  - i2(1,0,0)
  - j2(0,2,0)
  - k2(0,0,1)
- 在太阳系的本地坐标系[O3;i3,j3,k3]，让k3是单位向量的3倍：
  - O3(4,5,6)
  - i3(1,0,0)
  - j3(0,1,0)
  - k3(0,0,3)

求：地球的世界坐标位P1

解：

由银河系的本地坐标系可得矩阵m2：

```
[    
  1, 0, 0, 0,    
  0, 2, 0, 0,    
  0, 0, 1, 0,    
  1, 2, 3, 1
]
```

由太阳系的本地坐标系可得矩阵m3：

```
[    
  1, 0, 0, 0,    
  0, 1, 0, 0,    
  0, 0, 3, 0,    
  4, 5, 6, 1
]
```

求地球的世界坐标位P1：

```
P1=m1*m2*m3*(7,8,9)
m1*m2*m3=[
    1,  0,    0,  0,
    0,  2,    0,  0
    0,  0,    3,  0
    4+1,2*5+2,6+3,1
]
m1*m2*m3=[
    1,0, 0,0,
    0,2, 0,0,
    0,0, 3,0,
    5,12,9,1
]
P1=(7+5,16+12,27+9)
P1=(12,28,36)
```

###### 验证

  基于“位移法则”的three.js代码改改：

```
//本地坐标系-银河系
const m2 = new Matrix4()
m2.elements = [
    1, 0, 0, 0,
    0, 2, 0, 0,
    0, 0, 1, 0,
    1, 2, 3, 1
]

//本地坐标系-太阳系
const m3 = new Matrix4()
m3.elements = [
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 3, 0,
    4, 5, 6, 1
]
```

 运行代码，可得到和我们刚才计算的一样的结果。

  由此可见，当坐标系发生缩放时，本地坐标转世界坐标公式依旧成立

##### 旋转法则

###### 示例

修改之前已知条件：

- 让银河系的本地坐标系[O2;i2,j2,k2]绕j2轴逆时针旋转20°。

  设：c2=cos(-20°)，s2=sin(-20°)

  则：

  - O2(1,2,3)
  - i2(c2,0,-s2)
  - j2(0,1,0)
  - k2(s2,0,c2)

- 让太阳系的本地坐标系[O3;i3,j3,k3]绕k3轴逆时针旋转30°

  设：c3=cos(30°)，s3=sin(30°)

  则：

  - O3(4,5,6)
  - i3(c3,-s3,0)
  - j3(s3,c3,0)
  - k3(0,0,1)

求：地球的世界坐标位P1

解：

由银河系的本地坐标系可得矩阵m2：

```
[   
  c2, 0, s2, 0,    
  0,  1, 0,  0,    
  -s2,0, c2, 0,    
  1,  2, 3,  1
]
```

由太阳系的本地坐标系可得矩阵m3：

```
[    
  c3,  s3, 0, 0,
  -s3, c3, 0, 0,    
  0,   0,  1, 0,    
  4,   5,  6, 1
]
```

求地球的世界坐标位P1：

```
P1=m1*m2*m3*(7,8,9)
m1*m2*m3=[
    c2*c3,      s3,   s2*c3,      0,
    -c2*s3,     c3,   -s2*s3,     0,
    -s2,        0,    c2,         0,
    c2*4-s2*6+1,5+2,s2*4+c2*6+3,1
]
P1=(11.826885919330648,17.428203230275507,15.02200238270646)
```

注，上式很难像之前那样心算，可以直接用计算机算：

```
//让银河系的本地坐标系[O2;i2,j2,k2]绕j2轴逆时针旋转20°
const ang2 = -20 * Math.PI / 180
const c2 = Math.cos(ang2)
const s2 = Math.sin(ang2)

//让太阳系的本地坐标系[O3;i3,j3,k3]绕k3轴逆时针旋转30°
const ang3 = 30 * Math.PI / 180
const c3 = Math.cos(ang3)
const s3 = Math.sin(ang3)


const m=new Matrix4()
m.elements = [
    c2 * c3, s3, s2 * c3, 0,
    -c2 * s3, c3, -s2 * s3, 0,
    -s2, 0, c2, 0,
    c2 * 4 - s2 * 6 + 1, 5 + 2, s2 * 4 + c2 * 6 + 3, 1
]
const P1 = P3.applyMatrix4(m)
console.log(P1);
```

###### 验证

  基于“位移法则”的three.js代码改改：

```
//本地坐标系-银河系
const ang2 = 20 * Math.PI / 180
const m2 = new Matrix4()
m2.makeRotationY(ang2)
m2.setPosition(1, 2, 3)

//本地坐标系-太阳系
const ang3 = 30 * Math.PI / 180
const m3 = new Matrix4()
m3.makeRotationZ(ang3)
m3.setPosition(4, 5, 6)
```

 运行代码，可得到和我们刚才计算的一样的结果。

  由此可见，当坐标系发生旋转时，本地坐标转世界坐标公式依旧成立

### 欧拉与四元数

 首先我们要知道，物体旋转的复杂程度是位移和缩放的n多倍。

  我们以前在旋转物体时，只是让其绕坐标轴x|y|z 旋转。

  然而，在实际项目开发中，我们会有其它的旋转需求。

比如：

- 欧拉Euler：让物体基于世界坐标系绕x轴旋转a°，然后绕本地坐标系y轴旋转b°，最后绕本地坐标系z轴旋转c°。
- 四元数Quaternion：让物体绕任意一轴旋转a°。

#### 顶点绕单轴逆时针旋转

 在右手坐标系的逆时针旋转里，绕y轴的逆时针旋转有点特别。

  绕y轴旋转时，x轴正半轴是起始轴，即x轴正半轴的弧度为0。

  一顶点绕y轴逆时针旋转时，旋转量越大，弧度值越小。

  而绕其它两个轴旋转时，则与其相反：

  一顶点绕x轴或z轴逆时针旋转时，旋转量越大，弧度值越大。

   这就是为什么我让银河系的本地坐标系[O2;i2,j2,k2]绕j2轴逆时针旋转20°时，是通过-20°取的sin值和cos值。

  这个推理，我们可以通过three.js的Matrix4对象的makeRotationX()、makeRotationY()、makeRotationZ() 来核对一下。

```
//30°
const ang = 30 * Math.PI / 180
//three.js四维矩阵对象
const m = new Matrix4()

//绕x轴逆时针旋转30°
{
    //three.js 旋转
    m.makeRotationX(ang)
    console.log(...m.elements);

    //手动旋转
    const c = Math.cos(ang)
    const s = Math.sin(ang)
    console.log(
        1, 0, 0, 0,
        0, c, s, 0,
        0, -s, c, 0,
        0, 0, 0, 1,
    );
}

//绕y轴逆时针旋转30°
{
    //three.js 旋转
    m.makeRotationY(ang)
    console.log(...m.elements);

    //手动旋转
    const c = Math.cos(-ang)
    const s = Math.sin(-ang)
    console.log(
        c, 0, s, 0,
        0, 1, 0, 0,
        -s, 0, c, 0,
        0, 0, 0, 1,
    );
}

//绕z轴逆时针旋转30°
{
    //three.js 旋转
    m.makeRotationZ(ang)
    console.log(...m.elements);

    //手动旋转
    const c = Math.cos(ang)
    const s = Math.sin(ang)
    console.log(
        c, s, 0, 0,
        -s, c, 0, 0,
        0, 0, 1, 0,
        0, 0, 0, 1,
    );
}
```

#### 欧拉旋转

  欧拉旋转就是绕单轴多次逆时针旋转，第一次是绕世界坐标系的单轴逆时针旋转，之后则是绕本地坐标系的单轴逆时针旋转。

##### 示例

已知：

世界坐标系m1

点P 在世界坐标系内

点P 的世界坐标位P1(x,y,z)

求：

点P绕世界坐标系的x轴逆时针旋转angX度，

绕本地坐标系的y轴逆时针旋转angY度，

绕本地坐标系的z轴逆时针旋转angZ度后的世界位P2。

解：

分别基于angX,angY,angZ 建立三个矩阵mx,my,mz

点P的世界位是：

```
P2=mx*my*mz*P1
```

##### 验证

  使用`three.js`进行验证

```
import { Group, Matrix4, Object3D, Scene, Vector3, Euler } from 'https://unpkg.com/three/build/three.module.js';

const [angX, angY, angZ] = [1, 2, 3]
const P1 = new Vector3(1, 1, 1)

//用矩阵乘法实现顶点绕单轴多次逆时针旋转
{
    const mx = new Matrix4().makeRotationX(angX)
    const my = new Matrix4().makeRotationY(angY)
    const mz = new Matrix4().makeRotationZ(angZ)
    //P2=mx*my*mz*P1
    const P2 = P1.clone()
    P2.applyMatrix4(mx.multiply(my).multiply(mz))
    console.log(P2);
}

//用欧拉实现顶点绕单轴多次逆时针旋转
{
    const euler = new Euler(angX, angY, angZ)
    const m = new Matrix4()
    m.makeRotationFromEuler(euler)
    const P2 = P1.clone().applyMatrix4(m)
    console.log(P2);
}
```

#### 四元数

四元数Quaternion：让物体绕任意轴旋转a°。

我们对四元数的深度理解，也可以让我们脑海中的三维空间意识更加牢固。

我们通过一个例子来说明四元数旋转的实现过程。

![image-20210622153313549](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/f5bd147385bc4b6882aa762d05177941tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

已知：

- 轴OC2
- 弧度ang
- 点P1(x,y,z)

```
const OC2 = new Vector3(3, 2, 1).normalize()
const ang = 2
const P1 = new Vector3(1, 2, 3)
```

求：点P1绕OC2逆时针旋转ang度后的位置P2

解：

我接下来要把OC2转得与z轴同向。

1. 计算绕x轴把OC2旋转到平面Ozx上的旋转矩阵mx1。

旋转的度数是OC2在平面Oyz上的正射影OB2与z轴的夹角，即∠B2OB1。

![image-20210622165722730](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/5fe535e9d17f43dbb8a6972f710e05aetplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

```
const B2OB1 = Math.atan2(OC2.y, OC2.z)
const mx1 = new Matrix4().makeRotationX(B2OB1)
```

  顺便再求出绕x轴反向旋转∠B2OB1的矩阵mx2，以备后用。

```
const mx2 = new Matrix4().makeRotationX(-B2OB1)
```

  基于矩阵mx1旋转OC2，旋转到OC3的位置。

```
//OC3 = m1*OC2
const OC3 = OC2.clone()
OC3.applyMatrix4(mx1)
```

 计算绕y轴把OC3旋转到z轴上的旋转矩阵my1。

  旋转的度数是OC3与z轴的夹角，即∠C3OB1。

```
const C3OB1 = Math.atan2(OC3.x, OC3.z)
const my1 = new Matrix4().makeRotationY(-C3OB1)
```

 至于旋转后OC3在哪里，就不重要了，我们只要知道了其旋转了多少度，以及其最后会和z轴同向就够了。

  顺便再求出绕y轴反向旋转∠C3OB1的矩阵my2，以备后用。

```
const my2 = new Matrix4().makeRotationY(C3OB1)
```

  在OC2转到z轴上的时候，也让点P1做等量的旋转，得P2点

```
//P2 =my1*mx1*P1
const P2 = P1.clone()
P2.applyMatrix4(mx1)
P2.applyMatrix4(my1)
```

  计算绕z轴旋转ang度的矩阵mz

```
const mz = new Matrix4().makeRotationZ(ang)
```

  让点P2按照之前OC2的旋转量再逆向转回去。

```
P2.applyMatrix4(my2)
P2.applyMatrix4(mx2)
```

  我们也可以把所有的矩阵合一下，再乘以P2

```
const P2 = P1.clone()
const m = mx2.multiply(my2)
.multiply(mz)
.multiply(my1)
.multiply(mx1)
P2.applyMatrix4(m)
```

  使用`thress.js`验证

```
const quaternion = new Quaternion();
quaternion.setFromAxisAngle(OC2, ang);
const m = new Matrix4()
m.makeRotationFromQuaternion(quaternion)
console.log(
    P1.clone().applyMatrix4(m)
);
```

总结一下四元数旋转的实现原理：

1. 将旋转轴带着顶点一起旋转，让旋转轴与xyz中的某一个轴同向，比如z轴。
2. 让顶点绕z轴旋转相应的度数。
3. 让顶点按照之前旋转轴的旋转量逆向转回去。

### 正交投影矩阵

  WebGL 是一个光栅引擎，其本身并不会实现三维效果，那我们要在其中实现三维效果的关键就在于算法：

**顶点在裁剪空间中的位置=投影矩阵×视图矩阵×模型矩阵×顶点的初始点位**

#### 裁剪空间

  裁剪空间是用于显示webgl图形的空间，此空间是一个宽、高、深皆为2 的盒子。其坐标系的原点在canvas画布的中心，如下图：

![image-20211125103531764](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/5b1917c07f67463da922954a7f90bfd3tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

裁剪空间中：

- x轴上-1的位置对应canvas画布的左边界，1的位置对应canvas 画布的右边界
- y轴上-1的位置对应canvas画布的下边界，1的位置对应canvas 画布的上边界
- z轴上-1的位置朝向屏幕外部，1的位置朝向屏幕内部，如下图：

![image-20211126171042475](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/62cadab9fec246e39669b78f3aed26a7tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

#### 正交投影矩阵的实现原理

![image-20210708084917049](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/59ec8be28acb4f3eadb4a9df7f1cd2c2tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  正交投影矩阵 orthographic projection：将世界坐标系中的一块矩形区域(正交相机的可视区域)投射到裁剪空间中，不同深度的物体不具备近大远小的透视规则（正交投影矩阵不具备近大远小的规则）。

![image-20211111223950715](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/f557e25427f54da68f8e1ab9b67ed4a8tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

 请问：要将一个任意尺寸的长方体塞进裁剪空间里，分几步？

  答：先位移，再缩放

![image-20211111223844328](file://D:/typora%E5%A4%8D%E5%88%B6%E7%9A%84%E5%9B%BE%E7%89%87/c0464e259da14a5c820288d57632ac69tplv-k3u1fbpfcp-zoom-in-crop-mark1512000.webp?lastModify=1697390358)

  设：正交相机可视区域的上、下、左、右、前、后的边界分别是t、b、l、r、n、f

**位移矩阵**

```
[    
  1,0,0,-(r+l)/2,    
  0,1,0,-(t+b)/2,    
  0,0,1,-(f+n)/2,    
  0,0,0,1,
]
```

  通过找到任意长a方体的中心，对齐裁剪坐标系的中心，两个中心的距离就是需要位移的距离

**缩放矩阵**

```
[    
  2/(r-l), 0, 0, 0,    
  0, 2/(t-b), 0, 0,    
  0, 0, 2/(f-n), 0,
  0, 0,  0,      1
]
```

  假设长方体的长为x，裁剪空间的长为2，那么将长方体的长缩放到2，那么就是将长方体的长乘以2x（裁剪空间的长/长方体的长）。

**正交投影矩阵=缩放矩阵\*位移矩阵**

```
[    
  2/(r-l),  0,        0,        -(r+l)/(r-l),
  0,        2/(t-b),  0,        -(t+b)/(t-b),    
  0,        0,        2/(f-n),  -(f+n)/(f-n),    
  0,        0,        0,        1
]
```

  若n、f是一个距离量，而不是在z轴上的刻度值，正交投影矩阵在z轴上的缩放因子需要取反：

```
[    
  2/(r-l),  0,        0,        -(r+l)/(r-l),
  0,        2/(t-b),  0,        -(t+b)/(t-b),    
  0,        0,        -2/(f-n),  -(f+n)/(f-n),    
  0,        0,        0,        1
]
```

#### 正交投影矩阵的代码实现

  正交投影矩阵的代码实现很简单，我们可以直接从three.js 的Matrix4对象的makeOrthographic() 方法中找到：

```
makeOrthographic( left, right, top, bottom, near, far ) {

    const te = this.elements;
    const w = 1.0 / ( right - left );
    const h = 1.0 / ( top - bottom );
    const p = 1.0 / ( far - near );

    const x = ( right + left ) * w;
    const y = ( top + bottom ) * h;
    const z = ( far + near ) * p;

    te[ 0 ] = 2 * w;    te[ 4 ] = 0;    te[ 8 ] = 0;    te[ 12 ] = - x;
    te[ 1 ] = 0;    te[ 5 ] = 2 * h;    te[ 9 ] = 0;    te[ 13 ] = - y;
    te[ 2 ] = 0;    te[ 6 ] = 0;    te[ 10 ] = - 2 * p;    te[ 14 ] = - z;
    te[ 3 ] = 0;    te[ 7 ] = 0;    te[ 11 ] = 0;    te[ 15 ] = 1;

    return this;
}
```

#### 使用正交投影矩阵解决webgl图形拉伸问题

  准备一个三角形。

  首先修改顶点着色器源码

```
attribute vec4 a_Position;
uniform mat4 u_ProjectionMatrix;
void main(){
  gl_Position = u_ProjectionMatrix*a_Position;
}
```

  u_ProjectionMatrix 正交投影矩阵

  修改片元着色器源码

```
precision mediump float;
uniform vec4 u_Color;
void main(){
  gl_FragColor=u_Color;
}
```

  初始化webgl和着色器

```
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)

// 设置顶点着色器
gl.shaderSource(vertexShader, vertexShaderSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentShaderSource);
// 编译片元着色器
gl.compileShader(fragmentShader);

const program = gl.createProgram();

gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)

gl.linkProgram(program);

gl.useProgram(program);
```

  数据源

```
const source = new Float32Array([
  0, 0.3, -0.2,
  - 0.3, -0.3, -0.2,
  0.3, -0.3, -0.2
]);
```

  告诉顶点着色器如何去数据源获取数据

```
const sourceBuffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW);

const a_Position = gl.getAttribLocation(program, 'a_Position');
gl.vertexAttribPointer(
    a_Position,
    posSize,
    gl.FLOAT,
    false,
    0,
    0
);
gl.enableVertexAttribArray(a_Position);
```

  正交投影矩阵，默认先给单位矩阵

 **Matrix4()方法是three.js方法，需要引入three.js**

```
const projectionMatrix = new Matrix4()
const u_ProjectionMatrix = gl.getUniformLocation(program, 'u_ProjectionMatrix');
gl.uniformMatrix4fv(u_ProjectionMatrix, false, projectionMatrix.elements)
```

  三角形颜色

```
const u_Color = gl.getUniformLocation(program, 'u_Color');
gl.uniform4fv(u_Color, [1, 1, 0, 1])
```

  绘制

```
gl.clearColor(0,0,0,1)
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

 默认情况下，webgl 图形会被canvas 画布所拉伸。

  我们可以通过对相机上下左右边界的设置，使其不被canvas 画布所拉伸。

  定义相机世界高度尺寸的一半

```
const halfH = 2
```

  计算画布的宽高比

```
const ratio = canvas.width / canvas.height
```

  基于halfH和画布宽高比计算相机世界宽度尺寸的一半

```
const halfW = halfH * ratio
```

  定义相机世界的6个边界

```
const [left, right, top, bottom, near, far] = [    -halfW, halfW, halfH, -halfH, 0, 4]
```

  获取正交投影矩阵

```
projectionMatrix.makeOrthographic(
    left, right, top, bottom, near, far
)
```

  完整代码

```javascript
const halfH = 2
const ratio = canvas.width / canvas.height
const halfW = halfH * ratio
const [left, right, top, bottom, near, far] = [    -halfW, halfW, halfH, -halfH, 0, 4]

const projectionMatrix = new Matrix4()
projectionMatrix.makeOrthographic(
	left, right, top, bottom, near, far
)

const u_ProjectionMatrix = gl.getUniformLocation(program,'u_ProjectionMatrix');
gl.uniformMatrix4fv(u_ProjectionMatrix,false, projectionMatrix.elements)
```

### 通过three.js 认识视图矩阵

#### 视图位移

  基于正交投影的代码，再绘制一个三角形

### 案例

#### 初始化界面，并绘制一个点

  在html界面中创建<canvas>标签，可以指定宽高

```
<canvas width="600" height="600" id="canvas"></canvas>
```

  这里可以不指定宽高，使用js设置canvas宽高

  使用js获取canvas元素(这里为了更好的提示，没有使用id获取，而使用标签名获取)

```
const canvas = document.querySelector("canvas")
```

  设置宽高

```
canvas.width = window.innerWidth
canvas.height = window.innerHeight
```

  获取webgl上下文

```
const gl = canvas.getContext('webgl')
```

  设置canvas背景（可以用css设置，也可以用js设置）

**如果需要让canvas占满屏幕，需要将canvas转为block块级元素或者inline-block，只要不让canvas是行级元素就可以，给body添加display：flex也可以**

  css设置：

```
canvas {
  display: block;
  background-color: palevioletred;
}
```

  js设置：

```
// 设置canvas宽高
// 设置canvas宽高
canvas.width =  window.innerWidth
canvas.height = window.innerHeight

// 获取webgl上下文
const gl = canvas.getContext('webgl')

// 清除并设置画布的颜色
gl.clearColor(216/255, 112/255, 147/255, 1)

// 使用预设值来清空缓冲
gl.clear(gl.COLOR_BUFFER_BIT)
```

  看到粉色的全屏界面后，编写顶点着色器字符串源文件

```
const vertexShaderSource = ` 
  void main() {
    gl_PointSize = 100.0;
    gl_Position = vec4(0.0, 0.0, 0.0, 1.0);
  }
`
```

  `gl_PointSize`：设置点的大小

  `gl_Position`：设置点的位置

  编写片元着色器字符串源文件

```
const fragmentShaderSource = `
  void main() {
    gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
`
```

  `gl_FragColor`：设置顶点颜色

  创建着色器对象

```
// 顶点着色器
const vertexShader = gl.createShader(gl.VERTEX_SHADER)
// 片元着色器
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER)
```

  将着色器字符串源文件与着色器进行绑定（或者说是设置着色器源码）

```
// 设置顶点着色器源码
gl.shaderSource(vertexShader, vertexShaderSource);
// 设置片元着色器源码
gl.shaderSource(fragmentShader, fragmentShaderSource);
```

  将着色器进行编译

```
//编译顶点、片元着色器
gl.compileShader(vertexShader);
gl.compileShader(fragmentShader);
```

  创建一个着色程序

```
const program = gl.createProgram();
```

  将顶点着色器和片元着色器附着在着色程序（program）上

```
gl.attachShader(program, vertexShader)
gl.attachShader(program, fragmentShader)
```

  将这两个着色器 *link*（链接）到一个 *program*（着色程序）

```
gl.linkProgram(program);
```

  告诉WebGL运行哪个着色程序

```
gl.useProgram(program);
```

  开始绘制，使用`gl.drawArrays()`告诉webgl如何绘制

  绘制一个点

```
gl.drawArrays(gl.POINTS, 0, 2);
```

  你可以看到屏幕中心有一个红色方块。

#### 动态改变点的位置

  由于我们在顶点着色器将点的位置固定了，所以需要动态的改变点的坐标

  在顶点着色器的源码中，我们需要使用变量

  之前写法：

```
const vertexShaderSource = `
	void main(){
    gl_PointSize = 100.0;
    gl_Position = vec4(0.0, 0.0, 0.0, 1.0);
  }
`
```

  现在的写法：

```
const vertexShaderSource = `
	attribute vec4 a_position;
  void main(){
    gl_PointSize = 100.0;
    gl_Position = a_position;
  }
`
```

  `attribute`：告诉webgl需要去buffer中获取数据

  `vec4`：获取的数据类型

  `a_position`：变量名（我们自定义的变量名）

  首先得获取着色器中我们给顶点坐标定义的变量

```
const a_Position = gl.getAttribLocation(program,'a_position');
```

  使用`gl.vertexAttrib[1234]f[v]`设置变量

```
const arr = [0.0, 0.5, 0.0]

new Float32Array(arr)

gl.vertexAttrib3fv(a_Position, new Float32Array(arr));
```

  或

```
gl.vertexAttrib3f(a_Position, 0.0, 0.5, 0.0);
```

  监听document或window的点击事件

```
let y = 0.5
document.addEventListener('click', () => {

  gl.vertexAttrib3f(a_Position,0.0, y, 0.0);

  y = y == 0.5 ? -0.5 : 0.5

  gl.drawArrays(gl.POINTS, 0, 1);
})
```

  修改顶点的y值坐标，但是修改之后得需要重新绘制，使用`gl.drawArrays(gl.POINTS, 0, 1)`方法重新绘制一个顶点。

  如果之前canvas是有背景颜色等，重新绘制时，需要带上`gl.clearColor()`和`gl.clear()`

```
let y = 0.5
document.addEventListener('click', () => {

  gl.vertexAttrib3f(a_Position,0.0, y, 0.0);

  y = y == 0.5 ? -0.5 : 0.5
  
  gl.clearColor(216/255, 112/255, 147/255, 1)
  gl.clear(gl.COLOR_BUFFER_BIT)
  gl.drawArrays(gl.POINTS, 0, 1);
})
```

#### 动态改变点的颜色

  在片元着色器源码中，我们固定顶点的颜色是红色，可以使用JavaScript动态动态改变顶点颜色。

  片元着色器源码之前：

```
const fragmentShaderSource = `
  void main() {
    gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
`
```

  之后：

```
const fragmentShaderSource = `
		// precision 精度的意思
		// 定义精度为 中等 float 类型
    precision mediump float;
    uniform vec4 u_FragColor;
    void main() {
        gl_FragColor = u_FragColor;
    }
`
uniform 限定符
vec4 变量的类型
u_FragColor 变量名
```

  首先获取片元着色器我们自定义的变量

```
const u_FragColor = gl.getUniformLocation(program, 'u_FragColor')
```

  设置顶点颜色

```
gl.uniform4f(u_FragColor, 112/255, 216/255, 147/255, 1)
```

  **注意**：由于片元着色器源码里是vec4类型，所以设置顶点的颜色得使用`gl.uniform4f()`或`gl.uniform4fv()`

```
gl.uniform4f(u_FragColor, 112/255, 216/255, 147/255, 1)
```

  在点击鼠标的时候，可以去改变顶点颜色

```
document.addEventListener('click', () => {
  const r = Math.random()
  const g = Math.random()
  const b = Math.random()
  const a = Math.random()
 
  gl.uniform4f(u_FragColor, r, g, b, a)


  gl.clearColor(216/255, 112/255, 147/255, 1)
  gl.clear(gl.COLOR_BUFFER_BIT)
  gl.drawArrays(gl.POINTS, 0, 1);
})
```

  **注意**：如果之前canvas是有背景颜色等，重新绘制时，需要带上`gl.clearColor()`和`gl.clear()`

#### 绘制多个点

  当想绘制多个点时，可以多次设置顶点坐标位置

```
gl.vertexAttrib3f(a_Position, 0.0, 0.5, 0.0);
gl.drawArrays(gl.POINTS, 0, 1);

gl.vertexAttrib3f(a_Position, 0.5, 0.5, 0.0);
gl.drawArrays(gl.POINTS, 0, 1);
```

  上面代码中。每次设置一个顶点坐标时，就绘制一个点。

  但是，webgl的绘图是同步绘图，如果有异步绘制顶点（setTimeOut）或者是点击事件等等之类的事，会将之前的点全部清除掉，再去绘制新的顶点，那么之前的顶点就没有了

  解决方法就是用一个数组保存顶点的位置，每次新增顶点时，就需要循环变量之前的值。

```
const g_points=[];

canvas.addEventListener('click',function(event){
  const {clientX,clientY}=event;
  const {left,top,width,height}=canvas.getBoundingClientRect();
  const [cssX,cssY]=[
    clientX-left,
    clientY-top
  ];
  const [halfWidth,halfHeight]=[width/2,height/2];
  const [xBaseCenter,yBaseCenter]=[cssX-halfWidth,cssY-halfHeight];
  const yBaseCenterTop=-yBaseCenter;
  const [x,y]=[xBaseCenter/halfWidth,yBaseCenterTop/halfHeight];
  g_points.push({x,y});
  gl.clear(gl.COLOR_BUFFER_BIT);
  g_points.forEach(({x,y})=>{
    gl.vertexAttrib2f(a_Position,x,y);
    gl.drawArrays(gl.POINTS, 0, 1);
  })

})
```

#### 根据鼠标点击位置设置坐标

  在webgl的坐标系中，x、y、z的长度都是`[-1.0, 1.0]`，假设canvas占满整个屏幕时的宽度是1000px，一个点的横坐标为0.5，那么这个点距离屏幕左边大概750px的长度。

  webgl坐标系中，原点在canvas宽和高的中心点。假设canvas占满屏幕时，宽是1000px，高是500px，那么原点在（500px， 250px）的位置。

  鼠标点击时，获取鼠标所在的位置，在得到canvas所在的位置和浏览器之间的距离。用鼠标的位置减去canvas和浏览器之间的距离，就可以得到鼠标在canvas的位置，在根据canvas自身的宽和高进行等比的计算。

  **注意**：假设有一个点在canvas的左上角区域，那么这个点的坐标应该是负数，但是在canvas的内部是一个大于0的值，所以需要转换一下值。

```
// 获取canvas在浏览器的位置
const position = canvas.getBoundingClientRect();
```

- `bottom`：canvas底部距离浏览器的顶部的长度

- `top`：canvas顶部距离浏览器的顶部的长度

- `left`：canvas左侧距离浏览器左侧的长度

- `right`：canvas右侧距离浏览器右侧的长度

- `width`：canvas的宽度

- `height`：canvas的高度

- `x`：canvas左上角的顶点距离浏览器左上角的顶点的横坐标长度

- `y`：canvas左上角的顶点距离浏览器左上角的顶点的纵坐标长度

  获取鼠标在canvas的位置

```
canvas.addEventListener('click', (e) => {
  const cssX = e.clientX - position.left;
  const cssY = e.clientY - position.top
})
```

  还可以直接使用offsetX和offsetY，这样可以不用知道canvas在浏览器的位置，也可以获取鼠标在canvas内部的值。

  得到canvas的中点。

```
const [halfWidth,halfHeight]=[width/2,height/2];
```

  如果你没有使用`canvas.getBoundingClientRect()`方法获取canvas的宽高，还可以使用canvas的属性来获取canvas的宽高

```
const [halfWidth,halfHeight]=[canvas.width/2,canvas.height/2];
```

  用鼠标在canvas的值减去canvas原点，获取的值，相当于在webgl坐标中的值

```
const [xBaseCenter,yBaseCenter]=[cssX-halfWidth,cssY-halfHeight];
```

  假设点在左上角，坐标为[200px, 100px]，而原点的坐标是[250px, 250px]。那么点的坐标减去原点的坐标为[-50px, -150px]，在webgl坐标系中和我们的平面直角坐标系差不多，都是Y轴向上，所以一个点的坐标在webgl的原点的左上角，那么Y值应该大于0，所以这里我们得给Y值取反也就是这个点的坐标应该是[-50px, 150px]。

**注意：**这里说的坐标值应该是以canvas的左上角为[0, 0]，但是最左上角这个点并不是原点。原点是canvas的中心，也就是canvas的宽高各一半，也是webgl坐标系的原点。

  在webgl坐标系中，x、y、z都是[-1,1]的值，超过不显示，所以需要将获取的坐标值，在除以canvas长和宽的一半之后获取的值就是点的坐标

  刚刚算出的坐标值为[-50px, 150px]，canvas的长和宽的一半分别是250px, 250px，这个点相对于webgl的坐标的点是`[-50/250, 150/250] = [-0.2, 0.6]`

```
const [x,y]=[xBaseCenter/halfWidth,yBaseCenterTop/halfHeight]
```

  完整代码：

```
canvas.addEventListener('click', (e) => {
  const {clientX,clientY}=e;
  const {left,top,width,height}=canvas.getBoundingClientRect();
  const [cssX,cssY]=[
    clientX-left,
    clientY-top
  ];
  const [halfWidth,halfHeight]=[width/2,height/2];
  const [xBaseCenter,yBaseCenter]=[cssX-halfWidth,cssY-halfHeight];
  const yBaseCenterTop=-yBaseCenter;
  const [x,y]=[xBaseCenter/halfWidth,yBaseCenterTop/halfHeight];
  gl.vertexAttrib2f(a_Position,x,y);
  gl.clear(gl.COLOR_BUFFER_BIT);
  gl.drawArrays(gl.POINTS, 0, 1);
})
```

#### 改变点的大小

  对于点的大小我们是通过顶点着色器来实现，之前我们是固定10像素

```
const vertexShaderSource = `
  attribute vec4 a_position;
  void main(){
    gl_PointSize = 10.0;
    gl_Position = a_position;
  }
```

  现在

```
const vertexShaderSource = `
	attribute float a_PointSize;
  attribute vec4 a_position;
  void main(){
    gl_PointSize = a_PointSize;
    gl_Position = a_position;
  }
```

  通过`gl.getAttribLocation()`方法获取着色器暴露的变量

```
const a_PointSize=gl.getAttribLocation(gl.program,'a_PointSize');
```

  设置顶点的大小

```
gl.vertexAttrib1f(a_PointSize,100.0);
```

  设置完之后，还需要重新绘制顶点

```
canvas.addEventListener('click', (e) => {
  const {clientX,clientY}=e;
  const {left,top,width,height}=canvas.getBoundingClientRect();
  const [cssX,cssY]=[
    clientX-left,
    clientY-top
  ];
  const [halfWidth,halfHeight]=[width/2,height/2];
  const [xBaseCenter,yBaseCenter]=[cssX-halfWidth,cssY-halfHeight];
  const yBaseCenterTop=-yBaseCenter;
  const [x,y]=[xBaseCenter/halfWidth,yBaseCenterTop/halfHeight];
  gl.vertexAttrib2f(a_Position,x,y);
  gl.vertexAttrib1f(a_pointSize, Math.random() * 30 + 1)
  gl.clear(gl.COLOR_BUFFER_BIT);
  gl.drawArrays(gl.POINTS, 0, 1);
})
```

#### 绘制圆形顶点

  使用着色器内置的变量和方法

- distance(p1,p2) 计算两个点位的距离
- gl_PointCoord 片元在一个点中的位置，此位置是被归一化的
- discard 丢弃，即不会一个片元进行渲染

```
const fragmentShaderSource = `
		precision mediump float;
    uniform vec4 u_FragColor;
    void main() {
        float dist = distance(gl_PointCoord, vec2(0.5, 0.5));
        if(dist < 0.5) {
            gl_FragColor = u_FragColor;
        } else {
            discard;
        }
    }
`
```

  上面代码意思是先通过`distance()`方法求出片元着色器中在圆里的点，如果在圆中，那么就附上颜色，如果不在就什么都不做。

  当我们绘制一个点时，假设pointSize大小为20，那么在这个点中，存在400个像素点，每个像素点都算是一个片元着色器的点，都会去执行上面的代码。对于这400个像素点，webgl会当做一个点来绘制，长、宽都为1，所以圆心为（0.5， 0.5）。所以我们只需要计算出这400个像素点到圆心的距离是不是小于0.5（因为半径是0.5），就可以得到一个圆。

#### 绘制多个可以连接的点

  之前的绘制多个点是一个一个的绘制，但是不能连接成线。

 首先编写顶点着色器字符串源文件和片元着色器字符串源文件。

```
const vertexSource = `
  attribute vec4 a_position;
  void main(){
    gl_PointSize = 50.0;
    gl_Position = a_position;
  }
`

const fragmentSource = `
  void main(){
    gl_FragColor = vec4(1.0,0.0,0.0,1.0);
  }
`
```

  创建顶点着色器和片元着色器

```
// 顶点着色器
const vertexShader = gl.createShader(gl.VERTEX_SHADER);

// 片元着色器
const fragmentShader = gl.createShader(gl.FRAGMENT_SHADER);
```

  将顶点着色器字符串源文件和片元着色器源文件分别设置到顶点着色器和片元着色器中，并进行编译。

```
// 设置顶点着色器
gl.shaderSource(vertexShader, vertexSource);
// 编译顶点着色器
gl.compileShader(vertexShader);

// 设置片元着色器
gl.shaderSource(fragmentShader, fragmentSource);
// 编译片元着色器
gl.compileShader(fragmentShader);
```

  创建`WebGLProgram`对象，并将着色器对象添加到刚刚创建的`WebGLProgram`对象中。

```
const program = gl.createProgram();

gl.attachShader(program, vertexShader);
gl.attachShader(program, fragmentShader);
```

  链接并使用`WebGLProgram`对象。

```
// 链接  WebGLProgram
gl.linkProgram(program);

// 使用 WebGLProgram
gl.useProgram(program);
```

  此时界面还没有任何画面，使用`drawArrays()`方法可以绘制图形，但此时绘制的图形还只是一个顶点，并没有多个顶点。

  如果需要绘制多个顶点，需要设置每个顶点的坐标。

  首先设置每个顶点的坐标，只添加x坐标、y坐标（z坐标不添加默认为0）

```
const vertices = new Float32Array([
  // x坐标 , y坐标
    -0.7, 0.7,
    0.0, -0.7,
    0.7, 0.7,
    -0.7, -0.7,
    0.0, 0.7,
    0.7, -0.7
  ])
```

  现在上面的这些顶点数据是存储在js 缓存里的，着色器拿不到，所以需要建立一个着色器和js 都能进入的公共区，也就是`WebGLBuffer`缓冲区。

  创建缓冲区对象

```
const vertexBuffer = gl.createBuffer();
```

  将缓冲区对象绑定在webgl系统中。

```
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
```

  当缓冲区和着色器建立了绑定关系，我们就可以往这块空间写入数据了， 往缓冲区对象中写入数据

```
gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);
```

  现在着色器虽然绑定了缓冲区，可以访问里面的数据了，但是我们还得让着色器知道这个buffer缓冲区是给哪个变量的，比如上面的代码的buffer缓冲区用于控制点位的 attribute 变量。这样做是为了提高绘图效率。

  将缓冲区对象分配给 attribute 变量

```
// 首先获取需要分配给 attribute 变量的位置（也就是下标值）
const a_position = gl.getAttribLocation(program,'a_position');

// 将缓冲区对象分配给 attribute 变量
gl.vertexAttribPointer(a_Position, 2, gl.FLOAT, false, 0, 0);
```

  到了这里，着色就知道缓冲区的数据是给谁的了。因为咱们缓冲区里的顶点数据是数组，里面有多个顶点。所以我们得开启一个让着色器批量处理顶点数据的属性。默认着色器只会一个一个的接收顶点数据，然后一个一个的绘制顶点。

```
gl.enableVertexAttribArray(a_position);
```

  绘制图形，当然，在绘制图形前，也可以对背景颜色进行刷底色（使用`clearColor()`方法和`clear()方法`）

```
gl.drawArrays(gl.POINTS, 0, 6);
```

#### 平移

  对于空间向量的平移，只需要加法就可以了

- 顶点p(x,y,z)
- 在x、y、z 三个方向上，分别将点p 移动tx、ty、tz

求：点p 移动后的位置p'(x',y',z')

```
x*'=x+tx* y*'=y+ty* z*'=z+tz*
```

  修改顶点着色器源码

```
const vertexSource = `
  attribute vec4 a_Position;
  vec4 translation=vec4(0,0.2,0,0);
  void main(){
      gl_Position = a_Position+translation;
  }
`
```

- a_Position 是原始点位，属于attribute 变量

- translation 是顶点着色器里的私有变量，没有向外部暴露，属于4维向量

- a_Position+translation 便是着色器内的向量加法，这里是对原始点位进行位移

  上面代码中a_Position是一个向量，translation也是一个向量，所以相加就相当于平移。

  修改完之后只需要绘制图形即可，但是这不是动态的位移，我们可以将需要位移的长度变量暴露出去，实现动态的位移

```
const vertexSource = `
    attribute vec4 a_Position;
    uniform vec4 u_Translation;
    void main(){
        gl_Position = a_Position+u_Translation;
    }
`
```

  通过JavaScript获取暴露出来的变量

```
const u_Translation=gl.getUniformLocation(program,'u_Translation');
gl.uniform4f(u_Translation,0,0.5,0,0);
```

  可以使用`requestAnimationFrame()`进行动画。

```
let y=0;
!(function ani(){
    y+=0.02
    if(y>1){
        y=-1
    }
    gl.uniform4f(u_Translation,0,y,0,0);
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    requestAnimationFrame(ani)
})()
```

#### 旋转

- 当物体绕z 轴，从x轴正半轴向y轴正半轴逆时针旋转时，是正向旋转，反之为负。

- 当物体绕x 轴，从y轴正半轴向z轴正半轴逆时针旋转时，是正向旋转，反之为负。

- 当物体绕y 轴，从z轴正半轴向x轴正半轴逆时针旋转时，是正向旋转，反之为负。

  逆时针旋转时就是正方向

  修改顶点着色器源码

```
const vertexSource = `
    attribute vec4 a_Position;
    uniform float u_SinB;
    uniform float u_CosB;
    void main(){
        gl_Position.x=a_Position.x*u_CosB-a_Position.y*u_SinB;
        gl_Position.y=a_Position.y*u_CosB+a_Position.x*u_SinB;
        gl_Position.z=a_Position.z;
        gl_Position.w=1.0;
    }
`
```

  使用js获取变量

```
const u_SinB = gl.getUniformLocation(program, 'u_SinB')
const u_CosB = gl.getUniformLocation(program, 'u_CosB')
let angle = 0.3
gl.uniform1f(u_SinB, Math.sin(angle))
gl.uniform1f(u_CosB, Math.cos(angle))
```

  添加动画，让图形旋转

```
!(function ani() {
    angle += 0.01
    gl.uniform1f(u_SinB, Math.sin(angle))
    gl.uniform1f(u_CosB, Math.cos(angle))
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    requestAnimationFrame(ani)
})()
```

#### 矩阵平移

  对于webgl的向量平移，我们还可以使用矩阵进行平移。

  在顶点着色器中，向量的平移是向量加向量的方式进行平移，如：

a→+b→=c→

  向量a是原来顶点的位置，加上一个向量后，其位置更改为向量c，这就是webgl的平移。只要更改原来向量的值，就可以更改向量的位置，那么我们可以通过矩阵更改其位置。

原来的位置：加上向量现在的位置我们也可以通过矩阵来实现如下面这个矩阵使用上面矩阵和向量相乘，那么得到的结果是这和之前的向量相加平移后的顶点向量一致，这就通过矩阵来实现平移原来的位置：(x1,y1,z1)加上向量(a,b,c)现在的位置(x1+a,y1+b,z1+c)我们也可以通过矩阵来实现如下面这个矩阵:[100a010b001c0001]使用上面矩阵和向量(x1,y1,z1)相乘，那么得到的结果是[x1+0+0+a0+y1+0+b0+0+z1+c0+0+0+1]=[x1+ay1+bz1+c1]这和之前的向量相加平移后的顶点向量一致，这就通过矩阵来实现平移

  对于webgl， 竖着的两组遵循的规则是列主序，即将矩阵中的一列数据视之为一个向量。所以当我们写代码时需要将行矩阵改为列矩阵。

如下面这个矩阵如下面这个矩阵:[100001000010abc1]

  **代码实现：**

  首先修改顶点着色器代码

```
const vertexSource = `
    attribute vec4 a_Position;
    uniform mat4 m4;
    void main(){
      gl_Position = m4*a_Position;
    }
`
```

 用js获取m4变量

```
const m4 = gl.getUniformLocation(program, 'm4')
```

  设置矩阵，**注意：**在webgl中矩阵以列为一个向量

```
const martixValue =  new Float32Array([
  1.0, 0.0, 0.0, 0.0,
  0.0, 1.0, 0.0, 0.0,
  0.0, 0.0, 1.0, 0.0,
  0.1, 0.2, 0.3, 1.0
])
```

  上面矩阵意思是，x位移0.1，y位移0.2，z位移0.3

  将矩阵的值写入webgl中。

```
gl.uniformMatrix4fv(m4, false, martixValue)
```

  绘制图形

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

  添加动画

```
(function ani() {
    martixValue[13] += 0.02
    if(martixValue[13] >= 1) {
      martixValue[13] = -1
    }
    gl.uniformMatrix4fv(m4, false, martixValue)
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    requestAnimationFrame(ani)
})()
```

#### 矩阵旋转

  对于一个单位圆来说，选择一个点，其与原点的夹角为α，坐标为（cosα，sinα），让其绕原点旋转β角度，新的坐标为（cos(α+β)，sin(α+β)）。

  对于三角函数有这样的公式：

sin(α+β)=sinα∗cosβ+cosα∗sinβcos(α+β)=cosα∗cosβ−sinα∗sinβ

  sinα就是第一点的y值，cosα就是x值，将x，y代入进去就得到

新点的坐标：（新点的坐标：（x∗cosβ−y∗sinβ,x∗sinβ+y∗cosβ)

  我们可以通过矩阵进行旋转。

  如下面的矩阵

当使用上面这个矩阵和向量相乘得到已下结果：[cosβ−sinβ00sinβcosβ0000100001]当使用上面这个矩阵和向量(x,y,z,w)相乘得到已下结果：[cosβ∗x+(−sinβ∗y)+0+0sinβ∗x+cosβ∗y+0+00+0+z+00+0+0+w]=[cosβ∗x−sinβ∗ysinβ∗x+cosβ∗yzw]

  这和旋转之后得到的顶点向量一致，所以我们可以通过矩阵得到旋转后的向量。 

  代码实现：修改顶点着色器

```
const vertexShaderSource = `
  attribute vec4 a_Position;
  uniform mat4 m4;
  void main(){
    gl_Position = m4*a_Position;
  }
`
```

   用js获取m4变量

```
const m4 = gl.getUniformLocation(program, 'm4')
```

  设置矩阵，**注意：**在webgl中矩阵以列为一个向量

```
let angle = 30;
const sinB = Math.sin(angle);
const cosB = Math.cos(angle);

const martixValue =  new Float32Array([
  cosB, sinB, 0.0, 0.0,
  -sinB, cosB, 0.0, 0.0,
  0.0, 0.0, 1.0, 0.0,
  0.0, 0.0, 0.0, 1.0
])
```

  上面矩阵意思是，绕z轴旋转β度

  将矩阵的值写入webgl中。

```
gl.uniformMatrix4fv(m4, false, martixValue)
```

  绘制图形

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

  添加动画

```
function ani() {
    angle += 0.01
    martixValue[0] = martixValue[5]= Math.cos(angle)
    martixValue[1] = Math.sin(angle)
    martixValue[4] = -martixValue[1]
    
    gl.uniformMatrix4fv(m4, false, martixValue)
    gl.clear(gl.COLOR_BUFFER_BIT);
    gl.drawArrays(gl.TRIANGLES, 0, 3);
    if(flag) requestAnimationFrame(ani)
}
```

#### 矩阵缩放

  我们除了可以使用向量乘向量的方式进行图形的缩放，还可以使用矩阵进行缩放。

  在之前我们使用向量进行缩放，如：

(x1,y1,z1)∗(a,b,c)=(ax1,by1,z1)

  相当于x缩放a倍、y缩放b倍、z缩放c倍

  对于矩阵我们可以使用下面的矩阵进行向量的缩放。

当我们使用这个矩阵和向量相乘时[a0000b0000c00001]当我们使用这个矩阵和向量相乘时[a0000b0000c00001]∗(x1,y1,z1)=(ax1,by1,cz1)

  代码实现：首先修改着色器代码

```
const vertexShaderSource = `
  attribute vec4 a_Position;
  uniform mat4 m4;
  void main(){
    gl_Position = m4*a_Position;
  }
`
```

  用js获取m4变量

```
const m4 = gl.getUniformLocation(program, 'm4')
```

  设置矩阵，**注意：**在webgl中矩阵以列为一个向量

```
const martixValue =  new Float32Array([
  0.1, 0.0, 0.0, 0.0,
  0.0, 0.1, 0.0, 0.0,
  0.0, 0.0, 0.1, 0.0,
  0.0, 0.0, 0.0, 1.0
])
```

  上面矩阵意思是，x缩放0.1倍、y缩放0.1倍、z缩放0.1倍

  将矩阵的值写入webgl中。

```
gl.uniformMatrix4fv(m4, false, martixValue)
```

  绘制图形

```
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

  添加动画

#### 多点异色

  在之前绘制多个顶点时，顶点的颜色是一致的，那么我们想绘制多个异色的顶点怎么绘制？

  这时候需要顶点着色器和片元着色器一起绘制。

  修改顶点着色器源码，在顶点着色器中，建立一个名为a_Color 的attribute 变量，并通过varying 变量将其全局化，之后可以在片着色器中拿到。

```
const vertexSource = `
    attribute vec4 a_Position;
    attribute vec4 a_Color;
    varying vec4 v_Color;
    void main(){
        gl_Position=a_Position;
        gl_PointSize=50.0;
        v_Color=a_Color;
    }`
```

  修改片元着色器源码：在片元着色器中获取顶点着色器中全局化的varying 变量，然后将其作为片元颜色。

```
const fragmentSource = `
   precision mediump float;
    varying vec4 v_Color;
    void main(){
        gl_FragColor=v_Color;
    }`
```

  在js中将顶点数据给顶点着色器

```
//顶点数据
const vertices = new Float32Array([
    0, 0.2, 0,
    -0.2, -0.1, 0,
    0.2, -0.1, 0,
]);
//缓冲对象
const vertexBuffer = gl.createBuffer();
//绑定缓冲对象
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
//写入数据
gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW)
//获取attribute 变量
const a_Position = gl.getAttribLocation(program, 'a_Position')
//修改attribute 变量
gl.vertexAttribPointer(a_Position, 3, gl.FLOAT, false, 0, 0)
//赋能-批处理
gl.enableVertexAttribArray(a_Position)
```

  用同样原理将颜色数据批量传递给顶点着色器。

```
//颜色数据
const colors = new Float32Array([
    1, 0, 0,
    0, 1, 0,
    0, 0, 1,
]);
//缓冲对象
const colorBuffer = gl.createBuffer();
//绑定缓冲对象
gl.bindBuffer(gl.ARRAY_BUFFER, colorBuffer);
//写入数据
gl.bufferData(gl.ARRAY_BUFFER, colors, gl.STATIC_DRAW)
//获取attribute 变量
const a_Color = gl.getAttribLocation(gl.program, 'a_Color')
//修改attribute 变量
gl.vertexAttribPointer(a_Color, 3, gl.FLOAT, false, 0, 0)
//赋能-批处理
gl.enableVertexAttribArray(a_Color)
```

  绘制顶点

```
//刷底色
gl.clear(gl.COLOR_BUFFER_BIT);
//绘制顶点
gl.drawArrays(gl.POINTS, 0, 3);
```

  我们用js建立了两份attribute 数据，一份是顶点位置数据，一份是顶点颜色数据。

  然后我们将两份attribute数据放进了了两个缓冲区对象里，后面绘图的时候，顶点着色器就会从这里面找数据。

  其实，我们也可以把数据合一下，把点位数据和颜色数据放进一个集合里，然后让attribute 变量按照某种规律从其中寻找数据。

#### 多attribute数据合一

  之前的数据

```
//顶点数据
const vertices = new Float32Array([
    0, 0.2, 0,
    -0.2, -0.1, 0,
    0.2, -0.1, 0,
]);

//颜色数据
const colors = new Float32Array([
    1, 0, 0, 1,
    0, 1, 0, 1,
    0, 0, 1, 1,
]);
```

  将其合而为一：

```
const source = new Float32Array([
    0, 0.2, 0,       1, 0, 0, 1,
    -0.2, -0.1, 0,   0, 1, 0, 1,
    0.2, -0.1, 0,    0, 0, 1, 1,
]);
```

  对应上面的数据，我们要先有以下概念：

- 数据源：整个合而为一的数据source
- 元素字节数：32位浮点集合中每个元素的字节数，为4字节
- 类目：一个顶点对应一个类目，也就是上面source中的每一行（上面就是没7个浮点数为一个顶点的数据）
- 系列：一个类目中所包含的每一种数据，比如顶点位置数据、顶点颜色数据
- 系列尺寸：一个系列所对应的向量的分量数目
- 类目尺寸：一个类目中所有系列尺寸的总和
- 类目字节数：一个类目的所有字节数量
- 系列元素索引位置：一个系列在一个类目中，以集合元素为单位的索引位置
- 系列字节索引位置：一个系列在一个类目中，以字节为单位的索引位置
- 顶点总数：数据源中的顶点总数

```
//元素字节数  4
const elementBytes = source.BYTES_PER_ELEMENT
//系列尺寸
const verticeSize = 3
const colorSize = 4
//类目尺寸  7
const categorySize = verticeSize + colorSize
//类目字节数 28
const categoryBytes = categorySize * elementBytes
//系列字节索引位置
const verticeByteIndex = 0
// 12
const colorByteIndex = verticeSize * elementBytes
//顶点总数 3
const sourseSize = source.length / categorySize
```

  **用vertexAttribPointer() 方法**

  首先将数据源放入webgl缓冲区

```
//缓冲对象
const sourceBuffer = gl.createBuffer();
//绑定缓冲对象
gl.bindBuffer(gl.ARRAY_BUFFER, sourceBuffer);
//写入数据
gl.bufferData(gl.ARRAY_BUFFER, source, gl.STATIC_DRAW)
```

  告诉顶点着色器中，名叫a_Position 的attribute 的变量，如何从数据源中，寻找它所需要的数据

```
//获取attribute 变量
const a_Position = gl.getAttribLocation(gl.program, 'a_Position')
//修改attribute 变量
gl.vertexAttribPointer(
    a_Position,
    verticeSize, // 3
    gl.FLOAT, // 浮点数
    false,
    categoryBytes, // 28
    verticeByteIndex // 0
)

gl.enableVertexAttribArray(a_Position)
```

 `vertexAttribPointer()`方法参数

- a_Position：表示将数据源放入哪个变量
- verticeSize：该变量的所需要数据源的大小（如：上面案例中三个数据源绘制一个顶点，那么这个值是3）
- type：数据源类型
- `normalized`：是否使用数值归一化
- categoryBytes：数据源偏移量（如果是0，表示假定该属性是紧密打包的，即不交错属性，每个属性在一个单独的块中，下一个顶点的属性紧跟当前顶点之后（相邻两个顶点间的字节数，例子里写的是0，那就是顶点之间是紧挨着的），上面代码中是28，因为一行代表一个顶点，一行有7个数据源，每个数据源都是float类型，也就是4字节，一共28字节。
- verticeByteIndex：指定第一个顶点被写入时，所在数据源偏移量位置（从缓冲区的什么位置开始存储变量，例子里写的是0，那就是从头开始存储变量）

同理，可以再修改名叫a_Color 的attribute 的变量

```
//获取attribute 变量
const a_Color = gl.getAttribLocation(gl.program, 'a_Color')
//修改attribute 变量
gl.vertexAttribPointer(
    a_Color,
    colorSize, // 4
    gl.FLOAT,
    false,
    categoryBytes, // 28
    colorByteIndex // 12
)
//赋能-批处理
gl.enableVertexAttribArray(a_Color)
```

  绘制图形

```
//刷底色
gl.clear(gl.COLOR_BUFFER_BIT);
//绘制顶点
gl.drawArrays(gl.POINTS, 0, 3);
```



### 数学知识

#### 向量

##### 定义

  在数学中，向量（也称为欧几里得向量、几何向量、矢量），指具有大小（magnitude）和方向的量。它可以形象化地表示为带箭头的线段。箭头所指：代表向量的方向；线段长度：代表向量的大小。与向量对应的量叫做数量（物理学中称[标量](https://baike.baidu.com/item/标量/1530843?fromModule=lemma_inlink)），数量（或标量）只有大小，没有方向。

**代数表示**

  一般印刷用黑体的小写英文字母（**a**、**b**、**c**等）来表示，手写用在a、b、c等字母上加一箭头（→）表示，如![](D:/typora复制的图片/48c685fb1eaff44335e005d73ce6b5f3.svg+xml)，也可以用大写字母AB、CD上加一箭头（→)等表示。

**几何表示**

  向量可以用[有向线段](https://baike.baidu.com/item/有向线段?fromModule=lemma_inlink)来表示。有向[线段](https://baike.baidu.com/item/线段?fromModule=lemma_inlink)的长度表示向量的大小，向量的大小，也就是向量的长度。长度为0的向量叫做[零向量](https://baike.baidu.com/item/零向量?fromModule=lemma_inlink)，记作长度等于1个单位的向量，叫做[单位向量](https://baike.baidu.com/item/单位向量?fromModule=lemma_inlink)。箭头所指的方向表示向量的方向。

**坐标表示**

  在[平面直角坐标系](https://baike.baidu.com/item/平面直角坐标系?fromModule=lemma_inlink)中，分别取与x轴、y轴方向相同的两个单位向量*i*，*j*作为一组[基底](https://baike.baidu.com/item/基底?fromModule=lemma_inlink)。a为平面直角坐标系内的任意向量，以坐标原点O为起点P为终点作向量a。由[平面向量基本定理](https://baike.baidu.com/item/平面向量基本定理?fromModule=lemma_inlink)可知，有且只有一对实数（x,y），使得a=xi+yj，因此把实数对(x,y)叫做向量a的坐标，记作a=(x,y)。这就是向量a的坐标表示。其中(x,y)就是点P的坐标。向量a称为点P的位置向量。

  在[空间直角坐标系](https://baike.baidu.com/item/空间直角坐标系?fromModule=lemma_inlink)中，分别取与x轴、y轴，z轴方向相同的3个单位向量*i*，*j*，*k*作为一组[基底](https://baike.baidu.com/item/基底?fromModule=lemma_inlink)。若为该[坐标系](https://baike.baidu.com/item/坐标系?fromModule=lemma_inlink)内的任意向量，以坐标原点O为起点作向量a。由空间基本定理知，有且只有一组实数(x,y,z)，使得a=ix+jy+kz，因此把实数对(x,y,z)叫做向量a的坐标，记作a=(x,y,z)。这就是向量a的坐标表示。其中(x,y,z)，就是点P的坐标。向量a称为点P的位置向量。

#### 向量的方向

  在几何中，我们使用箭头来表示向量的方向。

  在二维平面内，向量的方向分为平行和相交；0向量与任何向量都平行。

  对于平行的向量分为平行、共线、相反3种情况。

  在几何中，如果两个向量平行，那么就有

（）λa→=b→（λ≠0）

  当 λ > 0 时，向量a与向量b方向一致；当 λ < 0 时，向量a与向量b方向相反。共线相当于特殊的平行。

  例如，向量a的长度与向量b的长度一样，但是反向方法，那么我们可以记作：

a→=−b→

#### 向量的大小（模）

  向量的长度也就是我们所表达的向量的大小，也可以成为向量的模，在数学中，使用类似于绝对值符号来包裹向量来表示向量的大小

|a→|

  **向量的模是数字。**

#### 单位向量与0向量

  向量是由**方向**和**长度**组成的量。单位向量与0向量是特殊的向量。

  单位向量：表示向量长度为单位1的向量。

  0向量：表示向量长度为0的向量。

#### 向量的加减乘运算

  首先向量是没有除法运算。乘法分为数量与向量的乘法和向量与向量之间的乘法。

##### 加法与减法

a→+b→+c→=a→+c→+b→a→−b→+c→=a→+c→−b→

##### 乘法

(a→+b→)⋅c→=a→⋅c→+b→⋅c→(a→−b→)⋅c→=a→⋅c→−b→⋅c→k⋅a→⋅b→=(a→⋅b→)⋅k(k∈R)

  向量的运算只要记住一点，没有超过2个向量与向量之间的乘法交换律。

(a→⋅b→)⋅c→≠(b→⋅c→)⋅a→

  在上面例子中，向量与向量相乘会先得到一个数字，而不是向量，所以上面代码相当于 x 倍的向量 c 和 y 倍的向量 a 之间作比较，所以不一定相等（除了某些特殊情况）。

#### 点乘

  向量与向量之间进行点乘

a→⋅b→=|a→|⋅|b→|⋅cos<a→,b→>

  cos<a→,b→>表示两个向量的夹角的cos值。

  对于坐标来说

a→(x1,y1,z1)∗b→(x2,y2,z1)=x1x2+y1y2+z1z2

  向量的几何意义，就是a→∗b→，得到a→在b→上的投影OA→与|b→|的积。

#### 叉乘

  在空间中有两个向量：a→=(x1,y1,z1)， b→=(x2,y2,z2)， a→ 与 b→之间夹角为 β。

  从代数角度计算：

a→×b→=(y1z2−z1y2,z1x2−x1z2,x1y2−y1x2)

从几何角度计算：(n→ 为 a→与 b→所构成平面的单位向量)

a→×b→=|a→||b→|sinβn→

  其运算结果是一个向量，并且与这两个向量都**垂直**，是这两个向量所在平面的**法线向量**。使用右手定则确定其方向。

  由于叉积存在负值，所以垂直的方向可能向上或向下，具体方向根据右手法则判断。右手法则很有意思，首先要保持拇指朝上，然后其他四指指向叉积的第一个向量，向内弯曲四指指向另一个向量。如果两个向量的方向能符合这个手势，此时拇指的方向就是叉积的方向；如果必须向外弯曲四指，拇指的反方向是叉积的方向。

a→×b→=c→

  如果c→大于0，则证明b→在a→左边。反之，则在右边。

#### 平行

  如果两条向量平行，那么一定存在一个λ，使得a→ = b→

λa→=b→

  如果用坐标表示a→=(1,2)，b→=(2,4)

  那么就有

b→=2a→=(2,4)=2(1,2)

  如果a→=(x,y)，b→=(x1,y1)那么就有

x1=λxy1=λyx1∗y2=x2∗y1

#### 垂直

  如果两条向量垂直，那么他们的点乘等于0，因为cos90°=0。

  对于坐标表示，假设，a→=(x1,y1)，b→=(x2,y2)，并且a→⊥b→，那么：

x1∗y1+x2∗y2=0

#### 平面向量定理

  若e1→与e2→不共线，则对于任 一 a→，有且只有一组λ~1~、λ~2~，使得a→=λ1e1→+λ2e2→

#### 三角形中线向量AD

AD→=12(AB→+AC→)

#### 正交分解

  当一个向量分解成两个向量相加时，这两个向量互相垂直，那么就说这个分解为正交分解。

  在直角坐标系中，假设在x轴上存在 i→ ， i→ 与x轴共线，并且起点为原点， i→ 的模为单位1；在x轴上存在 j→ ，j→与y轴共线，并且起点为原点， j→的模为单位1。对于任一向量都可以使用 i→ 和 j→来表示。

  对于一个起点为原点的向量，顶点为（x, y），那么我们可以将该向量分解为以下式子：

a→=xi→+yj→a→=(x,y)

  由于 i→ 和 j→ 长度都是单位1，所以就可以使用向量的顶点来表示该向量。对于起点不是原点的向量，那么可以将向量进行平移处理。

  如果知道一个向量的起点坐标（x~1~, y~1~）和终点坐标（x~2~, y~2~），那么该向量可以用坐标表示为

a→=(x2−x1,y2−y1)

  在平面中，两个向量相加，相当于将向量的坐标相加。

  例如，一个向量 a→=(x1,y1)， 另一个向量b→=(x2,y2) ，那么a→+b→

a→+b→=(x1+x2,y1+y2)

  则a→−b→：

a→−b→=(x1−x2,y1−y2)

  则λa→：

λa→=(λx1,λy1)

#### 空间向量

  空间向量与平面向量运算规则一致

##### 空间向量平行

x1=λx2y1=λy2z1=λz2

##### 空间向量垂直

x1∗x2+y1∗y2+z1∗z2=0

#### 三角函数公式

sin2θ+cos2θ=1

##### 诱导公式

sin(θ+π)=−sinθcos(θ+π)=−cosθtan(θ+π)=tanθ

##### 负角

sin(−θ)=−sinθcos(−θ)=cos(θ)tan(−θ)=−tan(θ)



##### 补角

sin(π−θ)=sinθcos(π−θ)=−cosθtan(π−θ)=−tanθ

##### 余角

sin(π2−θ)=cosθcos(π2−θ)=sinθ

##### 增加π/2

sin(θ+π2)=cosθcos(θ+π2)=−sinθ

##### 角度相加减

sin(α+β)=sinα∗cosβ+cosα∗sinβsin(α−β)=sinα∗cosβ−cosα∗sinβcos(α+β)=cosα∗cosβ−sinα∗sinβcos(α−β)=cosα∗cosβ+sinα∗sinβtan(α+β)=tanα+tanβ1−tanα∗tanβtan(α−β)=tanα−tanβ1+tanα∗tanβ

##### 二倍角

sin2α=2sinα∗cosαcos2α=cos2α−sin2α=2cos2α−1=1−2sin2αtan2α=2tanα1−tan2α



### 矩阵

#### 旋转矩阵

  **[旋转](https://zh.wikipedia.org/wiki/旋转)矩阵**（英语：Rotation matrix）是在[乘以](https://zh.wikipedia.org/wiki/矩阵乘法)一个[向量](https://zh.wikipedia.org/wiki/向量)的时候有改变向量的方向但不改变大小的效果并保持了手性的[矩阵](https://zh.wikipedia.org/wiki/矩阵)。

- 绕 *x*-轴的主动旋转定义为:

  



- 绕 *y*-轴的主动旋转定义为:



- 绕 *z*-轴的主动旋转定义为:
