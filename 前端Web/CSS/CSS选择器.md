---
summary: 使用 CSS 选择器定位 HTML 元素并应用样式
tags:
  - CSS
  - Web
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[CSS 选择器 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)

相关笔记：
[[属性选择器]]
[[伪类和伪元素]]
[[关系选择器]]

---

CSS 选择器用于选中需要设置样式的 HTML 元素。选择器写在 CSS 规则的声明块之前：

```css
p {
  color: #333;
}
```

这里的 `p` 是选择器，表示选中页面中的所有 `<p>` 元素。

# 基础选择器

| 类型 | 写法 | 选中内容 |
| --- | --- | --- |
| 通用选择器 | `*` | 所有元素 |
| 类型选择器 | `h1`、`p` | 指定类型的元素 |
| 类选择器 | `.notice` | 带有 `class="notice"` 的元素 |
| ID 选择器 | `#header` | 带有 `id="header"` 的元素 |
| 属性选择器 | `[disabled]` | 带有指定属性的元素 |

```css
* {
  box-sizing: border-box;
}

h1 {
  color: navy;
}

.notice {
  background: #fff4cc;
}

#main-title {
  font-size: 2rem;
}
```

类名可以复用，一个元素也可以有多个类：`<p class="notice compact">`。`id` 在同一页面应唯一，通常用类选择器编写可复用样式。

# 属性选择器

属性选择器按属性是否存在或属性值匹配元素：

```css
/* 存在 title 属性 */
[title] {
  cursor: help;
}

/* 属性值完全相等 */
input[type="email"] {
  border-color: royalblue;
}

/* 属性值以指定文本开头 */
a[href^="https"] {
  color: seagreen;
}

/* 属性值以指定文本结尾 */
a[href$=".pdf"] {
  font-weight: bold;
}

/* 属性值中包含指定文本 */
[class*="card"] {
  padding: 1rem;
}
```

常见匹配符：`=` 完全匹配，`^=` 以某文本开头，`$=` 以某文本结尾，`*=` 包含某文本，`~=` 匹配空格分隔值中的一个完整单词，`|=` 匹配指定值或以该值加连字符开头的值。

# 组合选择器

组合选择器根据元素之间的关系缩小匹配范围：

| 符号 | 名称 | 示例含义 |
| --- | --- | --- |
| 空格 | 后代选择器 | `.menu a`：菜单内部任意层级的链接 |
| `>` | 子元素选择器 | `.menu > a`：菜单的直接子链接 |
| `+` | 相邻兄弟选择器 | `h2 + p`：紧跟在 h2 后面的 p |
| `~` | 后续兄弟选择器 | `h2 ~ p`：同一父元素中位于 h2 后面的 p |

```css
article p {
  line-height: 1.6;
}

ul > li {
  margin-block: 0.25rem;
}
```

`.card.featured` 表示同时具有 `card` 和 `featured` 两个类的同一个元素；`.card .featured` 则表示 `.card` 内部的 `.featured` 后代，空格会改变含义。

# 选择器列表

逗号可以把多个选择器合并，让它们共用一组声明：

```css
h1,
h2,
.page-title {
  font-family: sans-serif;
}
```

逗号表示“分别选中这些目标”。如果列表中任一选择器存在语法错误，整条规则会被浏览器忽略，因此修改后要检查逗号和选择器拼写。

# 伪类

伪类用冒号开头，按元素状态、位置或结构关系选中元素：

```css
a:hover {
  text-decoration: underline;
}

button:focus-visible {
  outline: 3px solid orange;
}

li:first-child {
  font-weight: bold;
}

tr:nth-child(even) {
  background: #f5f5f5;
}

input:checked {
  accent-color: seagreen;
}
```

常见伪类还有 `:focus`、`:disabled`、`:last-child`、`:not(...)`、`:is(...)` 和 `:where(...)`。`:hover` 只表示指针悬停，交互状态还应考虑键盘焦点和触屏设备。

# 伪元素

伪元素用双冒号表示，选中元素的一部分或创建的虚拟内容：

```css
p::first-line {
  font-weight: bold;
}

.required::after {
  content: "（必填）";
  color: crimson;
}
```

常见伪元素有 `::before`、`::after`、`::first-letter`、`::first-line` 和 `::selection`。`::before`、`::after` 通常需要 `content` 才会生成内容。重要文字不宜只放在伪元素中，因为辅助技术和复制操作对生成内容的处理可能不同。

# 选择器与优先级

多个规则选中同一元素时，浏览器会结合层叠顺序和优先级决定最终样式。一般优先级从高到低是：

1. ID 选择器，如 `#title`。
2. 类、属性和伪类选择器，如 `.active`、`[disabled]`、`:hover`。
3. 类型和伪元素选择器，如 `p`、`::before`。

比较时按各类选择器的数量逐级判断；通用选择器 `*` 和组合符本身不增加优先级。相同优先级下，通常后出现的声明生效。`!important` 会改变常规层叠结果，不应作为解决选择器设计问题的常规办法。

# 编写建议

- 优先使用清楚、可复用的类选择器，避免依赖过长的嵌套路径。
- 选择器应表达元素用途或状态，便于 HTML 结构变化时维护。
- 用浏览器开发者工具查看元素匹配了哪些规则，以及哪些声明被覆盖。
- 避免为了压过已有样式不断提高选择器优先级；先检查规则来源和层叠顺序。
