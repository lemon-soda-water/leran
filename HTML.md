# HTML

 

### 1. 什么是HTML

​	HTML是超文本标记语言，是网页使用的语言，定义网页的结构与内容。



### 2. 网页基本概念

#### 1. 标签

​	标签用来告诉浏览器，如何处理这段代码，标签的内容就是浏览器所要渲染展示在网页上的内容。

​	标签都是放置在<>尖括号中，如\<html>。

​	HTML大小写不敏感，也就是说\<title>与<TITLE>都是同一个标签。

##### 1.1 单标签

​	一般标签都是成双成对出现，也有如同\<br />、\<img />单标签。

##### 1.2 双标签

​	标签一般是双标签，如\<head>\</head>，\<body>\</body>双标签。

##### 1.3 标签与标签之间的关系

1.并列关系

```html
<head></head>
<body></body>
```

2.嵌套关系

```html
<html>
  <head></head>
  <body>
  	<div>
      <div>
        xxxx
      </div>
    </div>
  </body>
</html>
```

​	标签可以一直嵌套。



#### 2. 元素

​	浏览器渲染网页时，会将HTML源码解析成一个标签树，每一个标签都是一个树的节点(node)，这种节点一般称为元素，所以标签与元素是同一个意思。





#### 3. 块级元素、行内元素

​	块级元素默认占满100%的宽度、独立渲染整个区域，行内元素与其他元素同在一行。



#### 4. 属性

​	元素的属性是标签的额外信息，使用抠门空格与标签名和其他属性分隔。

```html
<div class="moen" title="这是一个div属性">
  hello wrold
</div>
```

​	class与title是HTML属性，“moen”、“这是一个div属性”是属性值。

​	元素的属性大全。



### 3. 网页的基本标签

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  
</body>
</html>
```

#### 3.1 \<!DOCTYPE html>

​	表示文档类型，告诉浏览器如何解析网页，一般使用\<!DOCTYPE html>就可以让浏览器使用H5的规则处理网页。\<!DOCTYPE html>不是一个标签，更像是一个处理指令。

#### 3.2 \<html>

​	\<html>标签是网页顶层容器，即标签树结构的顶层节点，也称为根元素，其他的元素都是它的子元素，一个网页只有一个HTML元素。

#### 3.3 \<head>

​	\<head>标签是一个容器标签，用于放置网页的元信息。它不会渲染到网页，只是为网页渲染时提供额外信息。\<head>标签的子标签一般有7种类型。

 	1. \<meta>：设置网页的元数据。
 	2. \<link>：连接外部样式表。
 	3. \<title>：设置网页标题。
 	4. \<style>：放置内嵌样式表。
 	5. \<script>：引入脚本。
 	6. \<noscript>：浏览器不支持脚本时（不支持\<script>）渲染的信息。
 	7. \<base>：设置网页内部相对URL的计算基准。

#### 34. \<meta>

​	用于设置或说明网页元数据，必须放置在\<head>里面。一个\<meta>标签就是一项元数据，网页可以放置多个\<meta>标签。\<meta>标签约定放置在\<head>标签最前面。

​	不管什么样的网页一般都可以放置以下两个\<meta>标签。

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

​	第一个表示网页采用UTF-8编码格式，

​	第二个表示网页在手机端采用什么样的缩放方式。

​	\<meta>标签的五大属性

###### 3.4.1  charset

​	用来指定网页的编码方式。该属性非常重要，如果设置不正确，网页编码时会产生乱码的情况。

```html
<meta charset="UTF-8">
```

​	上述标签表示使用UTF-8来编码网页。

###### 3.4.2 name、content

​	name属性表示元数据的名字，提供文档型的元数据、content表示元数据的值，name、content一起使用就可以为网页指定一项元数据。

```html	
<meta name="description" content="html 入门">
```

​	上面就是一个元数据。

###### 3.4.3 http-equiv、content

​	http-equiv用来覆盖HTTP响应头信息字段、content是覆盖对应的字段内容。

```html
<meta http-equiv="refresh" content="30">
```

​	上面代码覆盖HTTP响应头refresh字段。



#### 3.5 \<title>

​	用于指定网页的标题。搜索引擎会根据这个标签，显示每个网页的标题。\<title>标签里不能放置其他标签，只能放置纯文本。



#### 3.6 \<body>

​	页面的主体内容放置在该标签里面。一般浏览器显示的内容放置在里面。



#### 3.7 html空格换行

​	HTML中标签的文本两边（头部、尾部）空格忽略不计，文本之间的多余空格会被渲染成一个空格。

```html
<div>   hello world     </div>
<div>   hello world</div>
<div>   hello    world    </div>
// 上面标签最终渲染为下面标签
<div>hello world</div>
```

​	对于换行，和回车符号，HTML解析时会将其转换为空格。

```html
<div>
  hello
  
  
  world
</div>
// 上面会被渲染成
<div>hello world</div>
```

#### 3.8 注释

​	以\<!--开头，以-->结尾。

```html
<!--<div>hello world</div>-->
```



### 4. 常用的\<meta>标签及其属性

#### 1. SEO优化

##### 1.1 keywords(关键词)

​	用来告诉浏览器和描述与页面内容相关的关键词

```html
// 淘宝的
<meta name="keywords" content="淘宝,掏宝,网上购物,C2C,在线交易,交易市场,网上交易,交易市
场,网上买,网上卖,购物网站,团购,网上贸易,安全购物,电子商务,放心买,供应,买卖信息,网店,一口价,拍卖,
网上开店,网络购物,打折,免费开店,网购,频道,店铺">
// 京东的
<meta name="keywords" content="网上购物,网上商城,家电,手机,电脑,
服装,居家,母婴,美妆,个护,食品,生鲜,京东"
```

##### 1.2 description

​	告诉浏览器这个页面所要描述的信息。有些浏览器会将description属性值当做书签的默认描述信息。

```html
// 淘宝的
<meta name="description" content="淘宝网 - 亚洲较大的网上交易平台，提供各类服饰、美容、家居、
数码、话费/点卡充值… 数亿优质商品，同时提供担保交易(先收货后付款)等安全交易保障服务，
并由商家提供退货承诺、破损补寄等消费者保障服务，让你安心享受网上购物乐趣！">
// 京东的
<meta name="description" content="京东JD.COM-专业的综合网上购物商城，为您提供正品低价的购物选择、
优质便捷的服务体验。商品来自全球数十万品牌商家，囊括家电、手机、电脑、服装、居家、母婴、美妆、个护、食品、
生鲜等丰富品类，满足各种购物需求。">
```

##### 1.3 title

​	网页标题，告诉浏览器和浏览网页的人群，网页的标题是什么。

```html
// 淘宝
<title>淘宝网 - 淘！我喜欢</title>
// 京东
<title>京东(JD.COM)-正品低价、品质保障、配送及时、轻松购物！</title>
```

##### 1.4 浏览器搜索引擎优化

​	告诉浏览器搜索引擎对于这个页面的索引方式。

```html	
<meta  name="robots" content="index,follow" >
```

​	一般content的值可以选择多个，有以下属性

	1. all：文件将被索引，且页面上的链接可以被索引
	2. none：文件将不被索引，且页面上的链接不可以被查询
	3. index：文件将被检索
	4. follow：页面上的链接可以被查询
	5. noindex：文件将不被索引
	6. nofollow：页面上的链接将不被索引
	7. noodp、noydir：在为本页产生标题或页面摘要时，不要使用开放式目录项目（又名dmoz.org）中的文本
	8. nosnippet: 在搜索结果中显示当前页时，不要显示页面摘要
	9. noarchive: 索引本页是，不生成快照
	10. unavailable_after:[日期]: 在指定的日期和时间后从搜索结果中删除这个网页



​	name属性也有多个值，一般是浏览器名称

	1. googlebot：针对谷歌浏览器
	2. baiduspider: 针对百度浏览器
	3. sougouspider: 针对搜狗浏览器
	4. robots：所有搜索引擎

##### 1.5 页面刷新和重定向

```html
<meta name="refresh" content="30, url= www.baidu.com ">
```

​	既多少时间后刷新。如果加url,则会重定向到指定网页（搜索引擎能够自动检测，也很容易被引擎视作误导而受到惩罚）

##### 1.6 定义作者

```html
<meta name="author" content="author name" />
```

​	定义网页作者



#### 2. 移动端视口

##### **viewport**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

​	name属性是viewport

​	content属性有多个值：

	1. width：宽度(数值或device-width)，范围200~10000，默认是980。
	2. height：高度(数值或device-height)，范围223~10000。
	3. initial-scale：初始缩放比例（0 到 10之间，取不到0）
	4. minimum-scale：允许用户缩放最小比例。
	5. maximum-scale：允许用户缩放最大比例。
	6. user-scalable：是否允许用户缩放。
	7. minimal-ui：可以在页面加载时最小化上下状态栏。（已弃用）



#### 3. webApp全屏模式

```html
<meta name="apple-mobile-web-app-capable" content="yes" /> 
```

​	启用webApp全屏模式，伪装app，离线应用（删除苹果默认的工具栏和菜单栏）。



#### 4. 隐藏/设置状态栏

```html
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
```

​	只有开启webApp才会生效，且content的值为default | black | black-translucent 



#### 5. 添加到主屏后的标题

```html
<meta name="apple-mobile-web-app-title" content="标题">
```



#### 6. 忽略页面识别数字为电话号码

```html
<meta content="telephone=no" name="format-detection" />
```



#### 7. 忽略识别邮箱

```html
<meta content="email=no" name="format-detection" />
```



#### 8. 添加下载app链接(仅对ios有效)

```html
<meta name="apple-itunes-app" content="app-id=myAppStoreID, affiliate-data=myAffiliateData, app-argument=myURL">
```

​	可以判断用户是否有安装app，

​	app-id：(必填) 唯一标识符，从iTunes Link Maker中找到您的应用程序ID，

​	affiliate-data：（可选）您的iTunes会员字符串（如果您是iTunes会员），

​	app-argument：（可选）一个URL，用于为本机应用程序提供上下文。如果您包括此内容，并且用户安装了您的应用程序，则他们可以从您的网站跳转到iOS应用程序中的相应位置。



#### 9. 针对一些浏览器不识别viewport

```html
<!-- 针对手持设备优化，主要是针对一些老的不识别viewport的浏览器，比如黑莓 -->
<meta name="HandheldFriendly" content="true">
<!-- 微软的老式浏览器 -->
<meta name="MobileOptimized" content="320">
<!-- uc强制竖屏 -->
<meta name="screen-orientation" content="portrait">
<!-- QQ强制竖屏 -->
<meta name="x5-orientation" content="portrait">
<!-- UC强制全屏 -->
<meta name="full-screen" content="yes">
<!-- QQ强制全屏 -->
<meta name="x5-fullscreen" content="true">
<!-- UC应用模式 -->
<meta name="browsermode" content="application">
<!-- QQ应用模式 -->
<meta name="x5-page-mode" content="app">
<!-- windows phone 点击无高光 -->
<meta name="msapplication-tap-highlight" content="no">
```



#### 10. 网页编码

```html
<meta charset='utf-8' />
```

​	告诉浏览器采用utf-8编码



#### 11. 使用浏览器版本

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
<!-- 关于X-UA-Compatible -->
<meta http-equiv="X-UA-Compatible" content="IE=6" ><!-- 使用IE6 -->
<meta http-equiv="X-UA-Compatible" content="IE=7" ><!-- 使用IE7 -->
<meta http-equiv="X-UA-Compatible" content="IE=8" ><!-- 使用IE8 -->
```

​	优先使用IE浏览器最新版本、Chrome浏览器最新版本



#### 12. 浏览器内核控制

​	国内浏览器很多都是双内核（webkit和Trident），webkit内核高速浏览，IE内核兼容网页和旧版网站。而添加meta标签的网站可以控制浏览器选择何种内核渲染。

```html
<meta name="renderer" content="webkit|ie-comp|ie-stand">
```

​	若页面需默认用极速核，增加标签：\<meta name="renderer" content="webkit">

​	若页面需默认用ie兼容内核，增加标签：\<meta name="renderer" content="ie-comp">

​	若页面需默认用ie标准内核，增加标签：\<meta name="renderer" content="ie-stand">



#### 13. 禁止浏览器从本地计算机缓存中访问页面内容

```html
<meta http-equiv="Pragma" content="no-cache">
```

​	这样设定，访问者将无法脱机浏览



#### 14. windows 8

```html
<meta name="msapplication-TileColor" content="#000"/> <!-- Windows 8 磁贴颜色 -->
<meta name="msapplication-TileImage" content="icon.png"/> <!-- Windows 8 磁贴图标 -->
```



#### 15. 站点适配

```html
<meta name="mobile-agent"content="format=[wml|xhtml|html5]; url=url">
<!--
[wml|xhtml|html5]根据手机页的协议语言，选择其中一种；
url="url" 后者代表当前PC页所对应的手机页URL，两者必须是一一对应关系。
 -->
```



#### 16. 转码声明

```html
<meta http-equiv="Cache-Control" content="no-siteapp" />
```

​	用百度打开网页可能会对其进行转码（比如贴广告），避免转码可添加如下meta



#### 17. DNS预解析

```html
<meta http-equiv="x-dns-prefetch-control" content="on">
```

​	no：不使用预解析



### 5. URL简介

#### 1. 概述

​	URl是统一资源定位符的的首字母缩写。中文译为网址，表示各种资源的互联网地址。

```html
https://main.m.taobao.com/?sprefer=sypc00
```

​	如上面代码所示，这是一个URL地址。



#### 2. URL的组成

##### 1. 协议（scheme）

​	协议(scheme)是浏览器请求服务器资源的方法，上面代码的==https: //==部分，表示使用HTTPS协议。

​	互联网协议有多种，如果省略协议，如直接在浏览器地址栏输入 ==main.m.taobao.com==，默认会添加HTTP协议，但有些网站使用的是HTTPS协议，HTTPS协议是对HTTP协议的加密版本。

##### 2. 主机（host）

​	主机(host)是资源所在的网站名或服务器名，又称为域名。上例==main.m.taobao.com==就是主机名(域名)，有些主机没有域名，只有ip地址，这一般出现在局域网中(或者是没有申请域名)。

##### 3. 端口（port）

​	同一个域名下可能包含多个网站，这些网站通过端口进行区分。

​	端口就是一个整数，紧跟在域名后面。可以简单理解为访问者告诉服务器想访问哪一个端口。HTTP协议默认端口80，如果省略端口，默认添加80端口。

```html
www.taobao.com:80 与 www.taobao.com 指的是同一个端口
```

##### 4. 路径（path）

​	路径(path)是资源在网站的位置。如 ==/path/index.html==这个路径，指向网站的==/path==目录下面的网页文件==index.html==。

​	互联网早期，路径是真实存在的物理位置。现在由于服务器可以模拟这些位置，所以路径只是虚拟位置。

​	路径可能只有目录名，没有文件名，如 ==/path==(访问者访问/path路径)，这时服务器默认跳转到该目录下的index.html文件（即等同于请求==/path/index.html==），如果服务器做过设置，有可能访问/path路径，列出==/path==路径下的所有文件，这处决于服务器的设置。

##### 5. 查询参数（parameter）

​	查询参数（parameter）是提供给服务器额外信息的。查询参数的位置在路径的后面，两者通过==?==分隔，如==/path/index.html?key1=value1&key2=value2==，查询参数可以是一组也可以是多组。每组参数使用==key=value==键值对的形式组成，同时具有键名(key)和键值(value)，键名与键值之间使用=进行连接。

​	每个查询参数之间通过&连接，如==/path/index.html?key1=value1&key2=value2&key3=value3==。

##### 6. 锚点（anchor）

​	锚点(anchor)是网页内部的定位点，使用#加上锚点名称，放置在网页的最后面，如 ==#title==。浏览器在加载页面时会自动滚动到锚点所在位置。

​	锚点的名称一般使用元素的id属性命名。



#### 3. URl字符

​	URL的组成部分只能使用以下字符

  		1. 26个英文字母（包括大小写）
  		2. 10个阿拉伯数字
  		3. 连词号（-）
  		4. 句点（.）
  		5. 下划线（_）

   此外还有18个字符属于URL的保留字符，只能出现在指定位置，如，查询参数开头的?字符。

​	也就是说问好只能出现在查询参数的开头，如果出现在其他位置，就是非法的，会导致网页解析出现错误。URL如果需要使用到这些保留字符，则需要通过转义。

​	转义方法是，在这些字符十六进制前加上百分号（%），如

	1. ==!== : %21
 	2. ==#== : %23
 	3. ==$== : %24
 	4. ==&== : %26
 	5. ==‘== : %27
 	6. ==(== : %28
 	7. ==)== : %29
 	8. ==*== : %2A
 	9. ==+== : %2B
 	10. ==,== : %2C
 	11. ==/==: %2F
 	12. ==:== : %3A
 	13. ==;==  : %3B
 	14. ===== : %3D
 	15. ==?== : %3F
 	16. ==@==: %40
 	17. ==[== : %5B
 	18. ==]== : %5D

空格：%20

​	如果一个网页地址是www.tao?bao.com，那么？得需要经过转义成www.tao%3Fbao.com。对于合法字符，a、b、c 。。。z也可以经过转义，但是没必要。

​	如果一个网页的地址含有空格，那么空格也需要经过转义。

​	既不是合法字符、也不是保留字符的，如汉字，理论上可以不用手动转义，直接写在URL地址栏上，浏览器会自动将其转义，转义方法是将中文的ASCll码16进制数用%进行拆分。如中字的ASCll码为e4d8ad，国字的ASCll码是e59bbd，浏览器转义就是%e4%d8%ad、%e5%9b%bd



#### 4.绝对URL和相对URL

​	URL分为两种，一种是绝对URL、另一种是相对URL。

​	绝对URL指的是，只靠URL本身就能确定位置。URL就必须带有完整的资源信息，协议、主机、路径。

​	相对URL指的是，URL不包含资源位置的完整信息，必须结合当前网页位置才能定位资源。

​	==.==代表当前目录，==..==代表上一个目录。



#### 5. \<base>

​	\<base>标签指定网页内部所有相对URL的计算基准。

​	\<base>标签只能放到\<head>中，且只能放入一个，是一个单标签。

​	\<base>标签的href属性给出计算的基准，target属性是如何打开链接的说明。\<base>标签至少具有href或target属性其中一个。

​	一旦设置了\<base>标签，就对整个网页有效，如果要改变某个链接行为，只能用绝对URL代替。尤其是锚点，这时的锚点也是针对base计算的。



### 6. 网页元素属性

#### 1. 简介

​	网页的元素（attribute）可以定制元素的行为，不同的属性会导致元素有不同的行为。元素属性的写法是HTML标签的键值对。

```html
<html lang="en">
</html>
```

​	属性名与标签名一样，不区分大小写，也就是说lang与LANG是同一个属性。

​	属性名与属性值之间通过=连接，一般属性值使用双引号。对于有些属性的属性值是true，可以简写

```html
<input type="checkbox" ckecked>
<input type="checkbox" ckecked=true>
```

​	checked=true可以简写成checked

#### 2. 全局属性

​	全局属性(global attributes)是所有元素都可以使用的属性，也就是说，可以把下面的属性加到任何一个标签中，不过有些属性可能对标签没有意义。

##### 2.1 id

​	id属性是元素在网页内的唯一标识符。如网页有多个p标签，id属性可以指定每个\<p>标签的唯一标识符。

```html
<p id="p1"></p>
<p id="p2"></p>
<p id="p3"></p>
```

​	上面代码中，三个\<p>标签，分别有个id作为标识符，因此可以区分不同的标签。

​	id属性的值必须是全局唯一的，同一个页面不能出现相同id属性，id属性值不能包含空格。

​	id属性值前面还可以加上#，放到URL地址栏中，页面一加载，就会自动滚动到当前位置。

​	如访问www.taobao.com/index.html#bar，页面加载会自动滚动到#bar位置

##### 2.2 class

​	class属性用来对网页元素进行分类，如果不同元素的class属性相同，就表示他们是一类的

```html
<p class="para"></p>
<p></p>
<p class="para"></p>
```

​	上面代码中，第一个\<p>标签和第三个\<p>标签是一类，因为他们的class属性值相同

​	class属性值可以有多个，每个用空格分隔。

```html
<p calss="p1 p2 p3"></p>
```

##### 2.3 title

​	title属性用来为元素添加附加说明的，大多浏览器中，鼠标悬浮在元素上面时，会将title属性值作为浮动提示，显示出来

```html
<div title="悬浮出现提示">
  将鼠标移动到这
</div>
```

​	当鼠标移动到\<div>标签时，浏览器会出现提示信息 “悬浮出现提示”，鼠标离开则会消失。

##### 2.4 tabindex

​	浏览器允许使用tab键，遍历网页元素。

​	也就是说，只要不停按下Tab键，网页的焦点就会从一个元素跳转到另一个元素。对于按下Tab键的元素与使用鼠标选中元素没区别。

​	浏览器是通过HTML的tabindex属性来识别如何跳到选中的元素

 1.  负整数：

     ​	元素可以被获取焦点，如通过使用JavaScript的focus()方法，但不能通过tab键对网页元素进行遍历。这个值一般是-1。

	2. 0：

    ​	元素参与tab键的遍历，顺序由浏览器指定。通常是按照其在网页里面出现的位置。

	3.  正整数：

    ​	网页元素按照tabindex的值参与tab值的遍历，如果多个元素tabindex的值相同，则按照网页源码出现的位置遍历。

```html
<p tabindex="0" >
  文字可以获取焦点
</p>
```

​	上面代码中，\<p>标签的tabindex设置为0，所以\<p>参与tab键的遍历，可以获取到焦点，由于是0，顺序由其在源码的位置决定。

​	一般来说，tabindex属性一般设置为0，按照自然顺序进行遍历，这样比较符合用户的预期，除非网页有特殊的布局。

​	如果所有网页的元素都没有设置tabindex，那么默认只有可以被选中的元素，才可以参与tab键的遍历（如input、a等），顺序由其在源码出现的位置决定的。因此tabindex属性一般使用在一些元素无法获取焦点的时候又需要与tab键进行遍历，才有必要设置tabindex属性。

##### 2.5  accesskey

​	accesskey属性用来指定网页元素获取焦点的快捷键，accesskey属性值必须是单个可打印的字符。只要按下快捷键就会获取焦点。

```html
<p accesskey="s">
  按下快捷键可以选中p标签
</p>
```

​	上面代码的\<p>标签，通过快捷键s可以获取到焦点。但一般通过accesskey属性获取焦点时，不仅需要按下字符键，还需要按下功能键。 不同的浏览器和不同的操作系统，其功能键不一样。如Chrome浏览器，在windows操作系统中和Linux操作系统中的accesskey的快捷键是，alt(功能键) + 字符键。Mac系统中accesskey的快捷键是ctrl(功能键) + Alt(功能键) + 字符键。

​	如果设置的accesskey快捷键与操作系统或者是浏览器的快捷键有冲突，是不会生效的。

##### 2.6 style

​	style属性是用来给元素添加样式

##### 2.7 
