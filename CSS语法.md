# 基本语法 
* selector {declaration1; declaration2; ... declarationN }
* 选择器通常是您需要改变样式的 HTML 元素。
## 选择器分组：
 h1,h2,h3,h4,h5,h6 {
  color: green;
  }
# 派生选择器
通过依据元素在其位置的上下文关系来定义样式，可以使标记更加简洁。

strong {
     color: red;
     }

h2 {
     color: red;
     }

h2 strong {
     color: blue;
     }
# id 选择器
* id 选择器可以为标有特定 id 的 HTML 元素指定特定的样式。
* id 选择器以 "#" 来定义。

#red {color:red;}

#green {color:green;}
## id 选择器和派生选择器
#sidebar h2 {
	font-size: 1em;
	font-weight: normal;
	font-style: italic;
	margin: 0;
	line-height: 1.5;
	text-align: right;
	}
## 单独的选择器
id 选择器即使不被用来创建派生选择器，它也可以独立发挥作用：

#sidebar {
	border: 1px dotted #000;
	padding: 10px;
	}
# 类选择器
.center {text-align: center}

<h5 class="center">
This heading will be center-aligned
</h5>

<p class="center">
This paragraph will also be center-aligned.
</p>
## 和 id 一样，class 也可被用作派生选择器：
.fancy td {
	color: #f60;
	background: #666;
	}
## 元素也可以基于它们的类而被选择：
td.fancy {
	color: #f60;
	background: #666;
	}
# 属性选择器

对带有指定属性的 HTML 元素设置样式。

**注释：只有在规定了 !DOCTYPE 时，IE7 和 IE8 才支持属性选择器。在 IE6 及更低的版本中，不支持属性选择。**

[title]
{
color:red;
}
# 属性和值选择器

下面的例子为 title="W3School" 的所有元素设置样式：

[title=W3School]
{
border:5px solid blue;
}
