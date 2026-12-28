---
summary: CSS 是用来给 HTML 内容添加样式的样式表语言，涵盖引入方式、选择器、层叠规则和盒模型等基础
tags:
  - 前端
  - CSS
created: 2026-12-27
updated: 2026-12-27
掌握:
复习时间:
---
相关网址：
[CSS 基础 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content)
[什么是 CSS？ - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/What_is_CSS)

相关笔记：
[[html是什么]]
[[浏览器的运行原理]]


---
# CSS 是什么？
CSS 的全称是 **Cascading Style Sheets（层叠样式表）**。

- 它既不是编程语言，也不是标记语言，而是一门**样式表语言**，专门给 HTML 元素"化妆"
- HTML 负责结构和内容，CSS 负责外观：颜色、字体、大小、位置、布局
- 浏览器自带一套**默认样式表**（比如列表有小圆点、标题字号更大），所以不写 CSS 页面也能看，写 CSS 就是覆盖或补充这些默认样式
- 一句最简单的 CSS：
```css
p {
  color: red;
}
```
意思是"选中所有段落，把文字变成红色"

# 把 CSS 应用到 HTML 的三种方式
## 外部样式表（最推荐）
单独建一个 `.css` 文件，在 HTML 的 `<head>` 里用 `<link>` 引入：
```html
<link href="styles/style.css" rel="stylesheet" />
```
虽然很大程度上都是AI写前端，或者说AI把所有的开发功能全部揽下，我们只负责感觉对不对，但是我觉得还是需要对知识充满敬畏之心，其实也并非敬畏......
- `rel="stylesheet"` 告诉浏览器"这是一个样式表"
- `href` 指定 CSS 文件的位置
- 好处：一个 CSS 文件可以被多个页面共用，结构和样式分离，好维护

## 内部样式表
直接在 HTML 里写 `<style>` 标签：
```html
<style>
  p {
    color: red;
  }
</style>
```
适合外部 CSS 改不了的时候（比如某些内容管理系统），但样式变化时要改多个页面，不推荐大量使用

## 内联样式
直接写在元素的 `style` 属性里：
```html
<p style="color: red;">这段文字是红色的</p>
```
把样式和内容混在一起，难读难维护，只在不得已时用

# CSS 规则集的结构
一条完整的规则长这样：
```css
p {
  color: red;
  width: 500px;
  border: 1px solid black;
}
```
- **选择器（Selector）**：开头部分（如 `p`），决定"选哪个元素"
- **声明（Declaration）**：`color: red;` 这样的独立一条
- **属性（Property）**：要改的样式（如 `color`、`width`）
- **属性值（Property value）**：冒号后面的值（如 `red`、`500px`）
- 规则集包在大括号 `{}` 里，属性和值之间用 `:`，多条声明之间用 `;`
- 属性和值不区分大小写，但写法不规范或值无效的声明会被浏览器直接忽略（不会报错中断）

# 常用选择器
| 选择器类型 | 选中的内容 | 示例 |
| --- | --- | --- |
| 元素（类型）选择器 | 所有指定标签的元素 | `p` |
| 类选择器 | 有指定 `class` 的元素，可复用 | `.my-class` |
| ID 选择器 | 有指定 `id` 的元素，整页唯一 | `#my-id` |
| 属性选择器 | 拥有指定属性的元素 | `img[src]` |

组合用法：
- **多个选择器**：逗号分隔，同时选中，如 `p, li, h1 { color: red; }`
- **后代选择器**：空格分隔，选某元素内部的后代，如 `li em` 只选 `<li>` 里的 `<em>`
- **相邻兄弟选择器**：`+` 分隔，选紧跟其后的同级元素，如 `h1 + p { font-size: 200%; }`
- **元素+类**：`span.special` 选"`<span>` 且 class 为 special"的元素
- **伪类**：根据状态选元素，如链接的 `a:link`（未访问）、`a:visited`（已访问）、`:hover`（鼠标悬停）

# 层叠与优先级
当同一个元素有多条冲突的样式时，谁生效？
- **层叠**：同一个优先级下，**写在后面的覆盖前面的**
- **优先级（特异性）**：ID 选择器 > 类/属性/伪类选择器 > 元素选择器；内联样式优先级最高；`!important` 强行最高（慎用）
- 样式"不生效"时，先怀疑是不是被更高优先级的规则盖掉了

# 其他语法特性
- **@ 规则**：如 `@media (max-width: 600px) { ... }` 媒体查询，宽屏和手机上用不同样式
- **函数**：有些值写成函数形式，如 `rgb(255, 0, 0)`、`calc(100% - 20px)`
- **简写属性**：一个属性同时设多个值，如 `padding: 10px 15px 15px 5px;`；注意省略的值会**恢复为初始值**，可能意外覆盖之前的设置
- **注释**：`/* 注释内容 */`，可以临时"注释掉"一段代码来测试
- **文档流**：正常元素默认从上到下、从左到右排列，配合 `display`（`block`、`inline`、`inline-block`、`flex`、`grid`、`none`）可以改变排布方式

# 文本与字体样式
文本相关的属性分两类：**字体样式**（用哪种字体、多大、粗细）和**文本布局样式**（行距、对齐）。

| 属性                     | 作用                  | 示例                                           |
| ---------------------- | ------------------- | -------------------------------------------- |
| `color`                | 文字颜色                | `color: #333;`                               |
| `font-family`          | 字体                  | `font-family: Helvetica, Arial, sans-serif;` |
| `font-size`            | 字号，单位常用 px、em、rem、% | `font-size: 16px;`                           |
| `font-weight`          | 粗细                  | `font-weight: bold;`                         |
| `line-height`          | 行高，正文 1.5~2 比较易读    | `line-height: 1.6;`                          |
| `text-align`           | 对齐方式                | `text-align: center;`                        |
| `text-shadow`          | 文字阴影                | `text-shadow: 2px 2px 2px gray;`             |
| `text-decoration-style | 用于设置文本装饰线为点状线。      | text-decoration-style: dotted;               |

- **字体栈**：多写几个备用字体，浏览器找不到第一个就用下一个，最后写 `sans-serif` 一类通用族兜底；带空格的字体名要加引号
- 想给一段文字里的某几个字单独设样式，得先用 `<span>`、`<strong>` 等标签把它包起来

# 一切皆盒子（盒模型）
在 CSS 眼里，页面上的元素都是一个个堆叠的**盒子**，从内到外是：
```
content（内容）→ padding（内边距）→ border（边框）→ margin（外边距）
```

| 属性                 | 作用                                    |
| ------------------ | ------------------------------------- |
| `width` / `height` | 内容区域的宽高                               |
| `padding`          | 内容和边框之间的空隙                            |
| `border`           | 边框，如 `border: 1px solid black;`       |
| `margin`           | 盒子与其他盒子之间的距离，`margin: 0 auto;` 可以水平居中 |
| `background-color` | 内容与内边距下方的背景色                          |
| `display`          | 元素的显示模式，决定它是块级、行内还是隐藏                 |

- 默认 `box-sizing: content-box`，设置的 `width` 只算内容区；加 `box-sizing: border-box` 后，`width` 包含 padding 和 border，布局更好算

# 浏览器如何应用 CSS
浏览器拿到 HTML 后解析成 **DOM 树**，再解析 CSS 生成 **CSSOM 树**，两者合并成**渲染树**，最后布局、绘制到屏幕上。详细过程见 [[浏览器的运行原理]]。
