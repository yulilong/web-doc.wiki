
***

## 一、HTML5介绍   

[HTML5](http://www.html5tricks.com/what-is-html5.html)是最新一代的HTML标准，它不仅拥有HTML中所有的特性，而且增加了许多实用的特性，如视频、音频、画布（canvas）等。2012年12月17日，万维网联盟（W3C）正式宣布凝结了大量网络工作者心血的HTML5规范已经正式定稿。根据W3C的发言稿称：“HTML5是开放的Web网络平台的奠基石。”     

HTML5 是定义 HTML 标准的最新的版本。 该术语表示两个不同的概念：    

* 它是一个新版本的HTML语言，具有新的元素，属性和行为。      
* 它有更大的技术集，允许更多样化和强大的网站和应用程序。这个集合有时称为HTML5和朋友，通常缩写为HTML5。      

## 二、HTML5的基本特征    

### 1、向前兼容性   

> 核心理念——平滑过渡！        
不支持html5的浏览器可以向前兼容，并不会影响web内容的显示！     
所有现代浏览器都支持 HTML5。      
此外，所有浏览器，不论新旧，都会自动把未识别元素当做行内元素来处理。      

### 2、跨平台运行性    

[HTML5](http://www.w3school.com.cn/html/html5_intro.asp) 是跨平台的，被设计为在不同类型的硬件（PC、平板、手机、电视机等等）之上运行。    
只要用户的设备支持HTML5，基于HTML5的web程序就可以无障碍的运行！      

### 3、简单易用性     

相对HTML4.01，HTML5更加简单实用，没有XHTML2.0那样严格的语法规则。       

#### 3.1、简化的DOCTYPE声明   

HTML4.01标准版本的DOCTYPE的声明     
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://ww.w3.org/TR/html4/strict.dtd"> 
```    

HTML4.01基于框架的HTML文档版本的DOCTYPE的声明     
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://ww.w3.org/TR/html4/frameset.dtd"> 
```

HTML5中的DOCTYPE声明(对字母大小写不敏感)     
```
<!DOCTYPE HTML>
```    

3.2、简化的编码字符集     

对于HTML4.01标准编码字符集声明     
```
<meta http = "Content-Type" content = "text/html;chatset = utf-8">
```    

HTML5的编码字符集声明    
```
<metachatset = "utf-8">
```    

3.3、简化的样式表和脚本引入    

HTML4.01标准的html文档中引入的样式表和脚本文本      
```
<link href = "test.css" type = "text/css" rel = "stylesheet"> 
<script src = "test.js" type = "text/javascript"></script>
```    

HTML5中标准的html文档引入的样式文本和脚本文本     
```
<link href = "test.css" rel = "stylesheet">
<script src = "test.js"></scritpt>
```   

### 4、用户友好性    

强化web页面的变现性能：Audio、video、canvas 等标签元素的引入。   
提高用户体验度：地理位置服务、本地数据存储、文件上传、离线应用等新特性。         

参考资料：https://www.cnblogs.com/zxjwlh/p/4460330.html     

## 三、HTML5新特性   

### 1、新增标签   

* 新增段落和提纲      

> HTML5中新的提纲和节段元素一览:`<section>`,`<article>`,`<nav>`,`<header>`,`<footer>`,`<aside>`和`<hgroup>`. 

* 新的语义标签    

> `<mark>`，`<figure>`，`<figcaption>`，`<data>`，`<time>`，`<output>`，`<progress>`，或者`<meter>`和`<main>`，     
> 这增加了有效的 HTML5 元素的数量。    

* 嵌入视频和音频   

> `<audio> 和 <video>`元素嵌入和允许操作新的多媒体内容。    

* 增强表单控件类型      

> HTML5中对web表单的改进：强制验证 API，一些新的属性，`<input>`属性type的一些新值:     
> `calendar、date、time、email、url、search`    
> 新的 <output> 元素。

* 改进`<iframe>`     

> 使用`sandbox`、`seamless`和`srcdoc`属性，作者们现在可以精确控制`<iframe>`元素的安全级别以及期望的渲染。

* 直接嵌入数学公式     

> `<MathML>`允许直接嵌入数学公式。      

### 2、通信升级： 能够使客户端和服务器之间通过创新的技术方法进行通信      

* Web Sockets（全双工通信协议）   
> 允许在页面和服务器之间建立持久连接并通过这种方法来交换非 HTML 数据。     

* Server-sent events
