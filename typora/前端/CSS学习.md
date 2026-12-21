# CSS学习

## 选择器

1. ~~~html	
   ## 定义在style上 
   ## class选择器
   .rich{
   	color:red
   }
   ## 元素选择器
   h1{
   	color:red
   }
   
   ## id选择器
   ##dog{
   	color:red
   }
   
   <!DOCTYPE html>
   <html lang="en">
   <head>
       <meta charset="UTF-8">
       <title>Title</title>
      <style>
          
       </style>
   </head>
   <body>
   <h1>hello h1</h1>
   <p class=rich>hello h2</p>
    <p id=dog>hello h3</p>
   </body>
   </html>
   ~~~


## CSS基本语法

### 基本规则

整个结构称为**规则集**（*规则集*通常简称为*规则*），注意各个部分的名称：

- [选择器（Selector）](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#选择器（selector）)

  HTML 元素名位于规则集的开头。它定义了需要添加样式的元素（本例中就是 [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/p) 元素）。要给不同的元素添加样式，只需要更改选择器。

- [声明（Declaration）](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#声明（declaration）)

  它是一条单独的规则（如 `color: red;`）。用来指定为元素的哪个**属性**添加样式。

- [属性（Properties）](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#属性（properties）)

  它是为 HTML 元素添加样式的方式（本例中 `color` 就是 [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/p) 元素的属性）。在 CSS 中，你可以选择要在规则中影响的属性。

- [属性值（Property value）](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#属性值（property_value）)

  位于属性的右边，冒号后面即**属性值**。它从指定属性的可选值中选择一个值（例如，我们除了 `red` 之外还有很多属性值可以用于 `color`）。

注意其他重要的语法：

- 除了选择器部分，每个规则集都应该包含在成对的大括号里（`{}`）。
- 在每个声明里要用冒号（`:`）将属性与属性值分隔开。
- 在每个规则集里要用分号（`;`）将各个声明分隔开。

如果要在规则集中同时修改多个属性，只需要将它们用分号隔开，就像这样：

css复制

```css
p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
```

### [选择多个元素](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#选择多个元素)

也可以选择多个元素并为它们添加单个规则集，多个选择器之间用逗号分隔。例如：

css复制

```css
p,
li,
h1 {
  color: red;
}
```

### [不同类型的选择器](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#不同类型的选择器)

选择器有许多不同的类型。上面只介绍了**元素选择器**，用来选择所有指定类型的元素。但是选择操作可以更加具体。下面是一些更常用的选择器类型：

| 选择器名称                           | 选择的内容                                                   | 示例                                                         |
| :----------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| 元素选择器（也称作标签或类型选择器） | 所有指定类型的 HTML 元素                                     | `p` 选择 `<p>`                                               |
| ID 选择器                            | 具有特定 ID 的元素。单一 HTML 页面中，每个 ID 只对应一个元素，一个元素只对应一个 ID | `#my-id` 选择 `<p id="my-id">` 或 `<a id="my-id">`           |
| 类选择器                             | 具有特定类的元素。单一页面中，一个类可以有多个实例           | `.my-class` 选择 `<p class="my-class">` 和 `<a class="my-class">` |
| 属性选择器                           | 拥有特定属性的元素                                           | `img[src]` 选择 `<img src="myimage.png">` 但不是 `<img>`     |
| 伪类选择器                           | 特定状态下的特定元素（比如鼠标指针悬停在链接上时）           | `a:hover` 选择仅在鼠标指针悬停在链接上时的 `<a>` 元素        |

选择器的种类远不止这些，更多信息请参阅 MDN 的[选择器指南](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)。

## [CSS：一切皆盒子](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#css：一切皆盒子)

编写 CSS 时你会发现，所有的一切都与盒子相关——设置尺寸、颜色、位置，等等。页面上大部分 HTML 元素都可以被看作若干堆叠的盒子。

CSS 布局主要是基于*盒子模型*。每个在页面上占用空间的盒子都有类似的属性：

- `padding`（内边距）：是指内容周围的空间。在下面的例子中，它是段落文本周围的空间。
- `border`（边框）：是紧接着内边距的实线。
- `margin`（外边距）：是围绕元素边框外侧的空间。

![有三个彼此包含的盒子。从外到内，它们被标记为 margin、border 和 padding](picture/CSS学习/box-model.png)

这里还使用了：

- `width`：元素的宽度。
- `background-color`：元素内容和内边距底下的颜色。
- `color`：元素内容（通常是文本）的颜色。
- `text-shadow`：为元素内的文本设置阴影。
- `display`：设置元素的显示模式（继续阅读文章以了解更多细节）。

### [文档体样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#文档体样式)

css复制

```css
body {
  width: 600px;
  margin: 0 auto;
  background-color: #ff9500;
  padding: 0 20px 20px 20px;
  border: 5px solid black;
}
```

这里有几条 [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/body) 元素的声明，我们来逐条查看：

- `width: 600px;` 强制文档体永远保持 600 像素宽。
- `margin: 0 auto;` 当你在 `margin` 或 `padding` 这样的属性上设置两个值时，第一个值影响元素的*上下*方向（在这个例子中设置为 `0`）；第二个值影响*左右*方向。（这里，`auto` 是一个特殊的值，它将可用的水平空间平均分配给左边和右边）。如 [margin 语法](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/margin#语法)中所记载的那样，你也可以使用一个、两个、三个或四个值。
- `background-color: #FF9500;` 如前文所述，指定元素的背景颜色。我们给 body 用了一种略微偏红的橘色以与深蓝色的 [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/html) 元素形成反差，你也可以尝试其他颜色。
- `padding: 0 20px 20px 20px;` 我们给内边距设置了四个值，目的是给内容四周留出一点空间。这一次我们不设置 body 上方的内边距，设置右边、下方、左边的内边距为 20 像素。值以上、右、下、左的顺序排列。与 `margin` 一样，你也可以像 [padding 语法](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/padding#语法)中所记载的那样，使用一个、两个、三个或四个值。
- `border: 5px solid black;` 这是为边框的宽度、样式和颜色设置的值。在本例中，是 body 四周的一个 5 像素宽的纯黑色边框。

### [定位页面主标题并添加样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#定位页面主标题并添加样式)

css复制

```
h1 {
  margin: 0;
  padding: 20px 0;
  color: #00539f;
  text-shadow: 3px 3px 1px black;
}
```

你可能已经注意到，在正文的顶部有一个难看的间隙。这是因为浏览器对 [h1](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/Heading_Elements) 元素（以及其他元素）应用了默认样式。这可能看起来是个坏主意，但其目的是为没有样式的页面提供基本的可读性。为了消除这种间隙，我们设置 `margin: 0;` 覆盖浏览器的默认样式。

接下来，我们将标题的上下内边距设置为 20 像素。

之后，我们将标题文本的背景颜色设置为和 HTML 的背景颜色一样的颜色。

最后，`text-shadow` 对元素的文本内容施加阴影。它的四个值是：

- 第一个像素值设置阴影与文本的**水平偏移量**：阴影水平方向移动的距离（译者注：向右为正值）。
- 第二个像素值设置阴影与文本的**垂直偏移量**：阴影垂直方向移动的距离（译者注：向下为正值）。
- 第三个像素值设置阴影的**模糊半径**。值越大产生的阴影越模糊。
- 第四个值设置阴影的基色。

试着用不同的值进行试验，看看它是如何改变外观的。

## 外边距margin[语法](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/margin#语法)

css复制

```
/* 应用于所有边 */
margin: 1em;
margin: -3px;

/* 上边下边 | 左边右边 */
margin: 5% auto;

/* 上边 | 左边右边 | 下边 */
margin: 1em auto 2em;

/* 上边 | 右边 | 下边 | 左边 */
margin: 2px 1em 0 auto;

/* 全局值 */
margin: inherit;
margin: initial;
margin: unset;
```

`margin` 属性接受 1~4 个值。每个值可以是 [``](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Values/length)，[``](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Values/percentage)，或 [`auto`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/margin#auto)。取值为负时元素会比原来更接近临近元素。

- 当只指定**一个**值时，该值会统一应用到**全部四个边**的外边距上。
- 指定**两个**值时，第一个值会应用于**上边和下边**的外边距，第二个值应用于**左边和右边**。
- 指定**三个**值时，第一个值应用于**上边**，第二个值应用于**右边和左边**，第三个则应用于**下边**的外边距。
- 指定**四个**值时，依次（顺时针方向）作为**上边**，**右边**，**下边**，和**左边**的外边距。

### [图像居中](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content#图像居中)

css复制

```css
img {
  display: block;
  margin: 0 auto;
}
```

最后，我们把图像居中让页面更美观一些。可以复用 body 的 `margin: 0 auto`，但有一些差异，需要额外的设置来使 CSS 发挥作用。

## [根据状态确定样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Getting_started#根据状态确定样式)

在这篇教程中我们最后要看的一种修改样式的方法就是根据标签的状态确定样式。一个直观的例子就是当我们修改链接的样式时。当我们修改一个链接的样式时我们需要定位（针对） [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a) （锚）标签。取决于是否是未访问的、访问过的、被鼠标悬停的、被键盘定位的，亦或是正在被点击当中的状态，这个标签有着不同的状态。你可以使用 CSS 去定位或者说针对这些不同的状态进行修饰——下面的 CSS 代码使得没有被访问的链接颜色变为粉色、访问过的链接变为绿色。

css复制

```
a:link {
  color: pink;
}

a:visited {
  color: green;
}
```

你可以改变链接被鼠标悬停的时候的样式，例如移除下划线，下面的代码就实现了这个功能。

css复制

```
a:hover {
  text-decoration: none;
}
```

在下面的例子中，你可以对超链接的不同状态尝试各种各样的值。我已经编写了一些规则，然而你肯定已经发现粉色看上去太浅以至于不好辨认。——换一个更好的颜色吧。你能将链接变为黑体吗？

## [什么是伪类？](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Pseudo_classes_and_elements#什么是伪类？)

伪类是选择器的一种，它用于选择处于特定状态的元素，比如当它们是这一类型的第一个元素时，或者是当鼠标指针悬浮在元素上面的时候。它们表现得会像是你向你的文档的某个部分应用了一个类一样，帮你在你的标记文本中减少多余的类，让你的代码更灵活、更易于维护。

## 伪类和伪元素

只在选中或者悬浮的时候来改变显示的样子

~~~css
a:link,
a:visited {
  color: rebeccapurple;
  font-weight: bold;
}

a:hover {
  color: hotpink;
}
~~~

## [后代选择器](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Combinators#后代选择器)

**后代选择器**通常用单个空格（` `）字符来组合两个选择器。当第二个选择器匹配的元素存在一个祖先元素（父元素、祖父元素等）与第一个选择器匹配时，该元素就会被选中。通过这种方式组合出的选择器被称作*后代选择器*。

~~~html
<div class="box"><p>Text in .box</p></div>
<p>Text not in .box</p>
~~~

~~~css
.box p {
  color: red;
}
~~~

# 盒模型

## [什么是 CSS 盒模型？](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#什么是_css_盒模型？)

CSS 盒模型整体上适用于区块盒子，它定义了盒子的不同部分（外边距、边框、内边距和内容）如何协同工作，以创建一个在页面上可以看到的盒子。行内盒子使用的只是盒模型中定义的*部分*行为。

为了增加复杂性，有一种标准盒模型和一种替代盒模型。默认情况下，浏览器使用标准盒模型。

### [盒模型的各个部分](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#盒模型的各个部分)

CSS 中组成一个区块盒子需要：

- **内容盒子**：显示内容的区域；使用 [`inline-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/inline-size) 和 [`block-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/block-size) 或 [`width`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/width) 和 [`height`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/height) 等属性确定其大小。
- **内边距盒子**：填充位于内容周围的空白处；使用 [`padding`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/padding) 和相关属性确定其大小。
- **边框盒子**：边框盒子包住内容和任何填充；使用 [`border`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/border) 和相关属性确定其大小。
- **外边距盒子**：外边距是最外层，其包裹内容、内边距和边框，作为该盒子与其他元素之间的空白；使用 [`margin`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/margin) 和相关属性确定其大小。

下图显示了这些层次：

![盒模型示意图](picture/CSS学习/box-model-17975610763211.png)

### [CSS 标准盒模型](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#css_标准盒模型)

在标准盒模型中，如果在盒子上设置了 `inline-size` 和 `block-size`（或 `width` 和 `height`）属性值，这些值就定义了*内容盒子*的 `inline-size` 和 `block-size`（水平语言中为 `width` 和 `height`）。然后将任何内边距和边框添加到这些尺寸中，以获得盒子所占的总大小（见下图）。

假设一个盒子的 CSS 如下：

​          css                                                                  

```css
.box {
  width: 350px;
  height: 150px;
  margin: 10px;
  padding: 25px;
  border: 5px solid black;
}
```

方框*实际*占用的空间宽为 410px（350 + 25 + 25 + 5 + 5），高为 210px（150 + 25 + 25 + 5 + 5）。

![显示使用标准盒模型时的盒子尺寸](picture/CSS学习/standard-box-model.png)

**备注：**外边距不计入盒子的实际大小——当然，它影响盒子在页面上所占的总空间，但只影响盒子外的空间。盒子的面积止于边框，不会延伸到外边距中。

~~~css
.box {
  border: 5px solid rebeccapurple;
  background-color: lightgray;
  padding: 40px;
  margin: 40px;
  width: 300px;
  height: 150px;
}

.alternate {
  box-sizing: borer-box;
}
~~~

 ![使用 Firefox 开发者工具检查元素的盒模型](picture/CSS学习/box-model-devtools.png) 

## [理解层叠](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts#理解层叠)

有三个因素需要考虑，根据重要性排序如下，后面的更重要：

1. **资源顺序** 相同的设置 后面的属性会覆盖前面的属性
2. **优先级** ID选择器>类选择器>属性选择器 ID在百分位上 最后以数字例如101进行比较.
3. **重要程度** !impotent 最高优先

>>>>>>> 043b5687af5b6f35d619ac7c71479b338c8f4370

## 定位

### [相对定位](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#相对定位)

相对定位是我们将要看的第一个位置类型。它与静态定位非常相似，占据在正常的文档流中，除了你仍然可以修改它的最终位置，包括让它与页面上的其他元素重叠。让我们继续并更新代码中的 `position` 属性：

css复制

```css
position: relative;
```

如果你在此阶段保存并刷新，则结果根本不会发生变化。那么如何修改元素的位置呢？你需要使用[`top`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/top)，[`bottom`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/bottom)，[`left`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/left)和[`right`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/right)属性，我们将在下一节中解释。

### [介绍 top、bottom、left 和 right](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#介绍_top、bottom、left_和_right)

[`top`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/top), [`bottom`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/bottom), [`left`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/left), 和 [`right`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/right) 来精确指定要将定位元素移动到的位置。要尝试这样做，请在 CSS 中的 `.positioned` 规则中添加以下声明：

~~~css
top: 30px;
left: 30px;
~~~

![image-20261218163221700](picture/CSS学习/image-20261218163221700.png)

为什么它移动到底部和右边，但我们指定顶部和左边？听起来不合逻辑，但这只是相对定位工作的方式——你需要考虑一个看不见的力，推动定位的盒子的一侧，移动它的相反方向。所以例如，如果你指定 `top: 30px;`一个力推动框的顶部，使它向下移动 30px。

### 绝对定位

### 固定定位

# 字符串

## 各种方法

~~~js
// includes 
const browserType = "mozilla";

if (browserType.includes("zilla")) {
  console.log("发现 zilla！");
} else {
  console.log("没有 zilla！");
}

// startsWith endsWith
const browserType = "mozilla";

if (browserType.startsWith("zilla")) {
  console.log("以 zilla 开头！");
} else {
  console.log("**不**以 zilla 开头！");
}
// indexof
const tagline = "MDN - Resources for developers, by developers";
console.log(tagline.indexOf("developers")); // 20
// 截取 slice
const browserType = "mozilla";
console.log(browserType.slice(1, 4)); // "ozi"
// 转换大小写
const radData = "My NaMe Is MuD";
console.log(radData.toLowerCase());
console.log(radData.toUpperCase());
// 替换 replace
const browserType = "mozilla";
const updated = browserType.replace("moz", "van");

console.log(updated); // "vanilla"
console.log(browserType); // "mozilla"
~~~

# 数组

## 有用的方法

~~~js
let myData = "Manchester,London,Liverpool,Birmingham,Leeds,Carlisle";
let myArray = myData.split(",");
let myNewString = myArray.join(",");

let dogNames = ["Rocket", "Flash", "Bella", "Slugger"];
dogNames.toString(); //Rocket,Flash,Bella,Slugger

// 添加元素 
var newLength = myArray.push("Bristol");
// 从数组中删除最后一个元素的话直接使用 pop() 就可以。例如：
myArray.pop();
// unshift() 和 shift() 从功能上与 push() 和 pop() 完全相同，只是它们分别作用于数组的开始，而不是结尾。
~~~

# 函数

## 基本语法

~~~javascript
// 给函数一个默认值
function hello(name = "克里斯") {
  console.log(`你好，${name}！`);
}

hello("阿里"); // 你好，阿里！
hello(); // 你好，克里斯！
~~~

## [匿名函数和箭头函数](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Functions#匿名函数和箭头函数)

### 匿名函数

~~~js
function myFunction() {
  alert("你好");
}

(function () {
  alert("你好");
});

~~~

~~~js
function logKey(event) {
  console.log(`You pressed "${event.key}".`);
}

textBox.addEventListener("keydown", logKey);

// 你可以将一个匿名函数传入 addEventListener()，而不是定义一个单独的 logKey() 函数：

textBox.addEventListener("keydown", function (event) {
  console.log(`You pressed "${event.key}".`);
});
~~~

### 箭头函数

~~~js
// 如果你传递这样一个匿名函数，你可以使用另一种形式，即箭头函数。你可以用 (event) => 来代替 function(event)：
extBox.addEventListener("keydown", (event) => {
  console.log(`You pressed "${event.key}".`);
});
// 如果函数只接受一个参数，可以省略参数周围的括号：
textBox.addEventListener("keydown", event => {
  console.log(`You pressed "${event.key}".`);
});
~~~

最后，如果函数只包含一行 `return` 语句，也可以省略圆括号和 `return` 关键字，隐式地返回表达式。在下面的示例中，我们使用 `Array` 的 [`map()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/map) 方法将原始数组中的每个值加倍：

~~~js
const originals = [1, 2, 3];

const doubled = originals.map(item => item * 2);

console.log(doubled); // [2, 4, 6]
~~~

# 事件

## 使用 addEventListener() 绑定事件

~~~html
<button>改变颜色</button>
~~~

~~~js

const btn = document.querySelector("button");

function random(number) {
  return Math.floor(Math.random() * (number + 1));
}

btn.addEventListener("click", () => {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  document.body.style.backgroundColor = rndCol;
});
// 移除
// tn.removeEventListener("click", changeBackground);
~~~

### [事件处理器属性](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#事件处理器属性)

可以触发事件的对象（如按钮）通常也有属性，其名称是 `on`，后面是事件的名称。例如，元素有一个属性 `onclick`。这被称为*事件处理器属性*。为了监听事件，你可以将处理函数分配给该属性。

~~~js
const btn = document.querySelector("button");

function random(number) {
  return Math.floor(Math.random() * (number + 1));
}

btn.onclick = () => {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  document.body.style.backgroundColor = rndCol;
};
~~~

你也可以将处理器属性分配给具名函数：

~~~js
const btn = document.querySelector("button");

function random(number) {
  return Math.floor(Math.random() * (number + 1));
}

function bgChange() {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  document.body.style.backgroundColor = rndCol;
}

btn.onclick = bgChange;
~~~

### 内联事件处理器——不要使用

~~~html
<button onclick="bgChange()">按下我</button>

<button onclick="alert('你好，这是来自旧式事件处理器的一条消息');">
  按下我
</button>
~~~

~~~js
function bgChange() {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  document.body.style.backgroundColor = rndCol;
}
~~~

你不应该使用这些属性——它们被认为是不好的做法。如果你正在做一些非常快速的事情，使用事件处理器属性可能看起来很容易，但它们很快就会变得无法管理和低效。

首先，把你的 HTML 和你的 JavaScript 混在一起不是一个好主意，因为它变得难以阅读。把你的 JavaScript 分开是一个好的做法，如果它在一个单独的文件中，你可以把它应用到多个 HTML 文档中

# 事件冒泡

## 冒泡顺序

- 最先触发按钮上的单击事件
- 然后是按钮的父元素（`<div>` 元素）
- 然后是 `<div>` 的父元素（`<body>` 元素）

我们可以这样描述：事件从被点击的最里面的元素**冒泡**而出。

### [使用 stopPropagation() 修复问题](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Event_bubbling#使用_stoppropagation_修复问题)

[`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 对象有一个可用的函数，叫做 [`stopPropagation()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event/stopPropagation)，当在一个事件处理器中调用时，可以防止事件向任何其他元素传递。

~~~js
const btn = document.querySelector("button");
const box = document.querySelector("div");
const video = document.querySelector("video");

btn.addEventListener("click", () => box.classList.remove("hidden"));

video.addEventListener("click", (event) => {
  event.stopPropagation();
  video.play();
});

box.addEventListener("click", () => box.classList.add("hidden"));
~~~

### [事件捕获](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Event_bubbling#事件捕获)

事件传播的另一种形式是*事件捕获*。这就像事件冒泡，但顺序是相反的：事件不是先在最内层的目标元素上发生，然后在连续较少的嵌套元素上发生，而是先在*最小嵌套*元素上发生，然后在连续更多的嵌套元素上发生，直到达到目标。	

事件捕获默认是禁用的，你需要在 `addEventListener()` 的 `capture` 选项中启用它。

~~~js
const output = document.querySelector("#output");
function handleClick(e) {
  output.textContent += `你在 ${e.currentTarget.tagName} 元素上进行了点击\n`;
}

const container = document.querySelector("#container");
const button = document.querySelector("button");

document.body.addEventListener("click", handleClick, { capture: true });
container.addEventListener("click", handleClick, { capture: true });
button.addEventListener("click", handleClick);
~~~

### 事件委托

在这种做法中，当我们想在用户与大量的子元素中的任何一个互动时运行一些代码时，我们在它们的父元素上设置事件监听器，让发生在它们身上的事件冒泡到它们的父元素上，而不必在每个子元素上单独设置事件监听器。

# 对象基础

## [括号表示法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#括号表示法)

另外一种访问对象属性的方式是使用括号表示法（bracket notation），下方所示的[点表示法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#点表示法)：

~~~js
person.age;
person.name.first;
~~~

可以使用如下所示的括号表示法替代：

~~~js
person["age"];
person["name"]["first"];
~~~

**点表示法通常优于括号表示法，因为它更简洁且更易于阅读**,然而，在某些情况下你必须使用括号。例如，如果对象属性名称保存在变量中，则不能使用点表示法访问该值，但可以使用括号表示法访问该值。

~~~js
const person = {
  name: ["Bob", "Smith"],
  age: 32,
};

function logProperty(propertyName) {
  console.log(person[propertyName]);
}

logProperty("name");
// ["Bob", "Smith"]
logProperty("age");
// 32
~~~

# DOM脚本简介

## 获取元素

[`Document.querySelector()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/querySelector) 是推荐的现代方法,

对于获取元素引用，还有一些更旧的方法，如：

- [`Document.getElementById()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/getElementById)，选择一个 `id` 属性值已知的元素，例如 `<p id="myId">My paragraph</p>`。ID 作为参数传递给函数，即 `const elementRef = document.getElementById('myId')`。
- [`Document.getElementsByTagName()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/getElementsByTagName)，返回页面中包含的所有已知类型元素的数组。如 `<p>`、`<a>` 等。元素类型作为参数传递给函数，即 `const elementRefArray = document.getElementsByTagName('p')`。

这两种方法在旧的浏览器中比现代方法如 `querySelector()` 更好用，但没有那么方便。看一看，看看你还能找到什么其他的方法！

### [创建并放置新的节点](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/DOM_scripting#创建并放置新的节点)

以上只是让你稍微尝试一下你可以做的事情，让我们进一步看看我们可以怎样来创建新的元素。

1. 回到当前的例子，我们先获取到 [``](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/section) 元素的引用。在已有 script 中添加下列代码（其他代码也同样处理）：

   ```js
   const sect = document.querySelector("section");
   ```

2. 现在用 [`Document.createElement()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/createElement) 创建一个新的段落，用与之前相同的方法赋予相同的文本：

   ```js
   const para = document.createElement("p");
   para.textContent = "We hope you enjoyed the ride.";
   ```

3. 现在可以用 [`Node.appendChild()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Node/appendChild) 方法在后面追加新的段落：

   ```js
   sect.appendChild(para);
   ```

4. 最后，在内部链接的段落中添加文本节点，完美的结束句子。首先我们要使用 [`Document.createTextNode()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/createTextNode) 创建一个文本节点：

   ```js
   const text = document.createTextNode(
     " — the premier source for web development knowledge.",
   );
   ```

5. 现在获取内部连接的段落的引用，并把文本节点附加到这个节点上：

   ```js
   const linkPara = document.querySelector("p");
   linkPara.appendChild(text);
   ```

这是给 DOM 添加节点要做的大部分工作——在构建动态界面时，你将做大量使用这些方法（我们在后面可以看到一些例子）。

### [移动和删除元素](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/DOM_scripting#移动和删除元素)

也许有时候你想移动或从 DOM 中删除节点，这是完全可能的。

如果你想把具有内部链接的段落移到 section 的底部，简单的做法是：

```js
sect.appendChild(linkPara);
```

这样可以把段落下移到 section 的底部。你可能认为它会产生第二个副本，但事实并非如此——`linkPara` 是对该段落唯一副本的引用。如果你想复制并添加它，你需要使用 [`Node.cloneNode()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Node/cloneNode) 来代替。

删除节点也非常的简单，至少，你拥有要删除的节点和其父节点的引用。在当前情况下，我们只要使用 [`Node.removeChild()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Node/removeChild) 即可，如下：

```js
sect.removeChild(linkPara);
```

当你想仅通过节点自身的引用来删除它时，这也是很常见的。你可以使用 [`Element.remove()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/remove)：

```js
linkPara.remove();
```

此方法在较旧的浏览器中不受支持，它们没有方法告诉一个节点删除自己，所以你必须这样做：

```js
linkPara.parentNode.removeChild(linkPara);
```

###  	[操作样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/DOM_scripting#操作样式)

通过 JavaScript 以不同的方式来操作 CSS 样式是可能的。

首先，你可以使用 [`Document.styleSheets`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/styleSheets) 来获得一个附加在文档上的所有样式表的列表，它返回一个包含 [`CSSStyleSheet`](https://developer.mozilla.org/zh-CN/docs/Web/API/CSSStyleSheet) 对象的类数组。然后你就可以根据需要添加/删除样式了。然而，我们不打算对这些功能进行扩展，因为它们是一种有点过时的、难以操作样式的方式。还有更多更简单的方法。

第一种方法是直接将内联样式添加到你想动态样式的元素上。这是通过 [`HTMLElement.style`](https://developer.mozilla.org/zh-CN/docs/Web/API/HTMLElement/style) 属性实现的，它包含了文档中每个元素的内联样式信息。你可以设置这个对象的属性来直接更新元素样式。

1. 作为示例，把下面的代码行加到我们的例子中：

   ```
   para.style.color = "white";
   para.style.backgroundColor = "black";
   para.style.padding = "10px";
   para.style.width = "250px";
   para.style.textAlign = "center";
   ```

# 请求获取数据

## [Fetch API](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Network_requests#fetch_api)

~~~js
// 调用 `fetch()`，传入 URL。
fetch(url)
  // fetch() 返回一个 promise。当我们从服务器收到响应时，
  // 会使用该响应调用 promise 的 `then()` 处理器。
  .then((response) => {
    // 如果请求没有成功，我们的处理器会抛出错误。
    if (!response.ok) {
      throw new Error(`HTTP 错误：${response.status}`);
    }
    // 否则（如果请求成功），我们的处理器通过调用
    // response.text() 以获取文本形式的响应，
    // 并立即返回 `response.text()` 返回的 promise。
    return response.text();
  })
  // 若成功调用 response.text()，会使用返回的文本来调用 `then()` 处理器，
  // 然后我们将其拷贝到 `poemDisplay` 框中。
  .then((text) => (poemDisplay.textContent = text))
  // 捕获可能出现的任何错误，
  // 并在 `poemDisplay` 框中显示一条消息。
  .catch((error) => (poemDisplay.textContent = `获取诗歌失败：${error}`));
~~~



##  [XMLHttpRequest API](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Network_requests#xmlhttprequest_api)

有时，尤其是在旧的代码中，你会看到另一个名为 [`XMLHttpRequest`](https://developer.mozilla.org/zh-CN/docs/Web/API/XMLHttpRequest)（经常会被简写为“XHR”）的 API，它也用于发送 HTTP 请求。其早于 Fetch API，而且是第一个广泛用于实现 AJAX 的 API。如果可以，我们**建议你使用 Fetch**：它是一个更简单的 API，而且比 `XMLHttpRequest` 的特性更多。我们不再详细介绍使用 `XMLHttpRequest` 的示例，但我们将向你展示罐头商店示例的第一个请求的 `XMLHttpRequest` 版本：

~~~js
const request = new XMLHttpRequest();

try {
  request.open("GET", "products.json");

  request.responseType = "json";

  request.addEventListener("load", () => initialize(request.response));
  request.addEventListener("error", () => console.error("XHR error"));

  request.send();
} catch (error) {
  console.error(`XHR error ${request.status}`);
}
~~~

# JSON

## [对象和文本间的转换](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/JSON#对象和文本间的转换)

- [`parse()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)：以文本字符串形式接受 JSON 对象作为参数，并返回相应的对象。
- [`stringify()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)：接收一个对象作为参数，返回一个对应的 JSON 字符串。

~~~js
async function populate() {
  const requestURL =
    "https://mdn.github.io/learning-area/javascript/oojs/json/superheroes.json";
  const request = new Request(requestURL);

  const response = await fetch(request);
  const superHeroesText = await response.text();

  const superHeroes = JSON.parse(superHeroesText);
  populateHeader(superHeroes);
  populateHeroes(superHeroes);
}
~~~

~~~js
let myObj = { name: "Chris", age: 38 };
myObj;
let myString = JSON.stringify(myObj);
myString;
~~~

# 框架

| 框架    | 浏览器支持                                 | DSL 偏好   | 支持的 DSL             |
| :------ | :----------------------------------------- | :--------- | :--------------------- |
| Angular | IE9+                                       | TypeScript | 基于 HTML、TypeScript  |
| React   | 现代的浏览器（IE9+ with Polyfills）        | JSX        | JSX、TypeScript        |
| Vue     | IE9+                                       | 基于 HTML  | 基于 HTML、JSX、Pug    |
| Ember   | 现代的浏览器（IE9+ in Ember version 2.18） | Handlebars | Handlebars、TypeScript |

  DSL 领域特定语言

TypeScript是javaScript的超级.

JSX是javaScript和XML
