[阮一峰flex教程](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)

flex学习游戏：

http://flexboxfroggy.com/#zh-cn         

<http://www.flexboxdefense.com/>          



## Flex之前布局使用的技术

- normal flow (正常流，也叫文档流)：内联元素从左到右，块元素从上到下
- float + clear ： 左右、两列、三列布局
- position(relative + absolute): 
- display inline-block ： 一些横向布局：导航
- 负 margin： 扩大宽度或产生位移

## Flex 特点

一种新的布局方式

- 块级布局侧重垂直方向、行内布局侧重水平方向，Flex布局是**与方向无关**的
- Flex布局可以实现**空间自动分配、自动对齐**(flexble:弹性、灵活)
- Flex 适用于**简单的线性布局**，更复杂的布局交给grid布局(还没发布)



## 基本概念

采用 Flex 布局的元素，称为 Flex 容器（flex container），简称"容器"。它的所有子元素自动成为容器成员，称为 Flex 项目（flex item），简称"项目"。

容器默认存在两根轴：水平的主轴（main axis）和垂直的交叉轴（cross axis）。主轴的开始位置（与边框的交叉点）叫做`main start`，结束位置叫做`main end`；交叉轴的开始位置叫做`cross start`，结束位置叫做`cross end`。

项目默认沿主轴排列。单个项目占据的主轴空间叫做`main size`，占据的交叉轴空间叫做`cross size`。

```
+-----------------------------------+------------------------+ <-- cross start
|                                   ^                        |
|   flex container                  |                        |
|                                 cross axis                 |
| <------ main axis ----------------+--------------------->  |
|                                   |                        |
|           +---------------------+ | +--------------+----+  |
|           | flex item           | | |flex item     ^    |  |
|           |                     | | |              |    |  |
|           |                     | | |        cross size |  |
|           | <--+ main size ---> | | |              |    |  |
|           |                     | | |              v    |  |
|           +---------------------+ | +--------------+----+  |
|                                   |                        |
| <-- mian start                    |       main end +-----> |
|                                   |                        |
|                                   v                        |
+------------------------------------------------------------+ <-- cross end

```



## flex container 的属性

| 属性            | 说明                        |
| --------------- | --------------------------- |
| flex-direction  | 设置主轴的方向              |
| flex-wrap       | 换行                        |
| flex-flow       | 上面两个的简写              |
| justify-content | 主轴方向对齐方式            |
| align-items     | 侧轴对齐方式                |
| align-content   | 多行/列内容对齐方式(用得少) |

### flex-direction 属性介绍

flex-direction有四个值：

- row(默认值)：水平排列(行)，起点在左边
- row-reverse: 水平排列，起点在右边
- column: 垂直排列，起点在上面
- column-reverse: 垂直排列，起点在下面



```html
<style>
    .parent {
      border: 1px solid red; display: flex;
      flex-direction: column;
    }
    .child {
      border: 1px solid green; width: 100px; height: 50px;
    }
</style>
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
</div>
```

### flex-wrap属性介绍

flex-wrap属性定义，如果一条轴线排不下，如何换行。 默认不换行。

flex-wrap的取值：

- nowrap(默认): 不换行， 此时 设置子元素宽度无效
- wrap:  换行，第一行在上面 
- wrap-reverse: 换行，第一行在下面



### flex-flow

`flex-flow`属性是`flex-direction`属性和`flex-wrap`属性的简写形式，默认值为`row nowrap`.

也可以只写一个属性

```css
.box {
  flex-flow: <flex-direction> || <flex-wrap>;
}
```



### justify-content

定义项目在主轴上的对齐方式。

justify-content的取值：

- `flex-start`（默认值）：左对齐
- `flex-end`：右对齐
- `center`： 居中
- `space-between`：两端对齐，项目之间的间隔都相等。
- `space-around`：每个项目两侧的间隔相等。所以，项目之间的间隔比项目与边框的间隔大一倍。

下面的代码实现的右侧对齐

```html
<style>
    .parent {
      border: 1px solid red; display: flex;
      flex-flow: wrap-reverse;
      justify-content: flex-end;
    }
    .child {
      border: 1px solid green; width: 150px; height: 50px;
    }
  </style>
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
  <div class="child">4</div>
  <div class="child">5</div>
</div>
```



### align-items属性

定义项目在交叉轴上如何对齐。

align-items的取值：

- `flex-start`：交叉轴的起点对齐。
- `flex-end`：交叉轴的终点对齐。
- `center`：交叉轴的中点对齐。
- `baseline`: 项目的第一行文字的基线对齐。
- `stretch`（默认值）：如果项目未设置高度或设为auto，将占满整个容器的高度。

下面的例子实现了垂直居中

```html
<style>
    .parent {
        border: 1px solid red; display: flex;
        align-items: center;
    }
    .child { border: 1px solid green; width: 150px; }
</style>
<div class="parent">
  <div class="child">1 <br> 1 <br> 1 <br></div>
  <div class="child">2 <br> 2</div>
  <div class="child">3</div>
</div>
```



### align-content属性

定义了多根轴线的对齐方式。如果项目只有一根轴线，该属性不起作用。

align-content的取值：

- `flex-start`：与交叉轴的起点对齐。
- `flex-end`：与交叉轴的终点对齐。
- `center`：与交叉轴的中点对齐。
- `space-between`：与交叉轴两端对齐，轴线之间的间隔平均分布。
- `space-around`：每根轴线两侧的间隔都相等。所以，轴线之间的间隔比轴线与边框的间隔大一倍。
- `stretch`（默认值）：轴线占满整个交叉轴。



## item子元素的属性



| 名称        | 说明                                                         |
| ----------- | ------------------------------------------------------------ |
| flex-grow   | 放大比例(空间过多时)。默认为`0`，即如果存在剩余空间，也不放大 |
| flex-shrink | 缩小比例(空间不够时)。默认为1，即如果空间不足，该项目将缩小  |
| flex-basis  | 默认大小(一般不用)                                           |
| flex        | 上面三个的缩写                                               |
| order       | 项目的排列顺序。数值越小，排列越靠前，默认为0                |
| align-self  | 允许单个项目有与其他项目不一样的对齐方式，可覆盖`align-items`属性 |

### lex-grow属性

```html
<style>
    .parent { border: 1px solid red; display: flex; align-items: center; }
    .child { border: 1px solid green; }
    .child:nth-child(1) { flex-grow: 1; }
  </style>
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

