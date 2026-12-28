---
summary: HTML 文档的基本结构、常用标签、属性和语义化写法
tags: [HTML, Web, 前端基础]
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[HTML 基础语法 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
[HTML 的标题和段落 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs)
[强调与重要性 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Emphasis_and_importance)
[列表 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Lists)

相关笔记：
[[html是什么]]
[[创建超链接]]
[[构建文档]]
[[HTML中的图片]]
[[视频和音频]]
[[html表格]]

---

# 一个最小的 HTML 文档

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>我的网页</title>
  </head>
  <body>
    <h1>你好，HTML</h1>
    <p>这是网页中展示的一段文字。</p>
  </body>
</html>
```

- `<!doctype html>`：声明使用 HTML5，必须放在文档第一行。
- `<html>`：根元素，`lang` 用来说明页面的主要语言，有利于搜索引擎和辅助工具识别内容。
- `<head>`：存放页面信息，一般不会直接显示在页面中。
- `<meta charset="UTF-8">`：指定字符编码，避免中文乱码。
- `<meta name="viewport">`：让页面在移动设备上按设备宽度显示。
- `<title>`：浏览器标签页显示的标题。
- `<body>`：存放页面中真正展示的内容。

# 元素、标签与属性

## 元素的基本形式

```html
<p class="intro">这是一段文字。</p>
```

上例中，`<p>` 和 `</p>` 是开始标签和结束标签，连同中间的文字一起构成一个元素。`class="intro"` 是属性，属性用于补充元素的信息或调整元素的行为。

属性通常写在开始标签中，格式为 `属性名="属性值"`。属性名不区分大小写，但建议统一使用小写，并为属性值加上双引号。

```html
<a href="https://example.com" target="_blank">打开网站</a>
<input type="text" disabled />
```

`disabled` 是布尔属性，出现就表示启用该状态，不需要写属性值。一个元素可以同时拥有多个属性，属性之间用空格分隔。

## 嵌套规则

元素可以相互嵌套，但必须正确闭合，先打开的元素后关闭。

```html
<!-- 正确：p 先打开，后关闭 -->
<p>这是一段<strong>重点文字</strong>。</p>

<!-- 错误：标签交叉嵌套 -->
<!-- <p>这是一段<strong>文字</p></strong> -->
```

不要为了换行或缩进随意嵌套不允许作为子元素的标签。浏览器遇到错误结构时可能会自动修正，但不同浏览器的修正结果不一定相同。

## 空元素

空元素没有内容，也没有结束标签，例如：

```html
<br />
<hr />
<img src="avatar.png" alt="头像" />
<input type="text" />
```

在 HTML5 中，`/` 可以省略，但保留它能更直观地表示这是一个空元素。

# 常用内容标签

## 标题和段落

标题有六级，从 `<h1>` 到 `<h6>`。`<h1>` 通常表示页面最主要的标题，标题级别应按内容层次使用，不要只为了改变字号而选择标签。

```html
<h1>前端开发</h1>
<h2>HTML</h2>
<h3>基础语法</h3>
<p>HTML 用来描述网页的结构。</p>
```

`<p>` 表示段落。段落之间的间距应交给 CSS 控制，不要连续写很多 `<br>` 来模拟布局。

## 强调和文本语义

```html
<strong>重要内容</strong>
<em>需要强调的内容</em>
<mark>标记内容</mark>
<code>console.log()</code>
<small>补充说明</small>
```

`<strong>` 和 `<em>` 不只是改变粗细或倾斜，它们还表达了内容的重要性和强调语气。不要仅为了视觉效果使用语义不匹配的标签，样式应优先交给 CSS。

## 链接

```html
<a href="/about.html">站内页面</a>
<a href="https://developer.mozilla.org/" target="_blank" rel="noreferrer">
  MDN
</a>
<a href="mailto:hello@example.com">发送邮件</a>
```

- `href`：链接目标，可以是相对地址、绝对地址、锚点或协议地址。
- `target="_blank"`：在新标签页打开链接；打开外部页面时可配合 `rel="noreferrer noopener"`。
- `#id`：跳转到当前页面中 `id` 对应的位置，例如 `<a href="#contact">联系我们</a>`。

## 图片

```html
<img src="images/logo.png" alt="公司 Logo" width="160" height="40" />
```

`src` 指向图片地址，`alt` 是图片无法加载或使用屏幕阅读器时的替代文本。图片如果只是装饰，可以使用 `alt=""`；不要省略 `alt`。提前声明 `width` 和 `height` 有助于浏览器预留空间，减少页面跳动。

## 列表

```html
<!-- 无序列表 -->
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>

<!-- 有序列表 -->
<ol>
  <li>准备数据</li>
  <li>提交表单</li>
</ol>

<!-- 描述列表 -->
<dl>
  <dt>HTML</dt>
  <dd>用于描述网页结构的标记语言。</dd>
</dl>
```

`<ul>` 适合没有顺序要求的项目，`<ol>` 适合步骤或排名，`<dl>` 适合术语与说明的对应关系。列表项必须使用 `<li>`，不要用多个 `<div>` 伪造列表。

# 页面结构与语义化

常见的页面结构如下：

```html
<header>网站或页面的头部</header>
<nav>主要导航</nav>
<main>
  <article>可以独立阅读的文章内容</article>
  <aside>与主内容相关的补充内容</aside>
</main>
<footer>页面或网站的底部</footer>
```

- `<header>`：页面或某个区域的头部。
- `<nav>`：一组主要导航链接。
- `<main>`：页面的核心内容，一个页面通常只有一个。
- `<article>`：可以独立分发或阅读的内容，如文章、评论、帖子。
- `<section>`：有明确主题的内容区域，通常应配合标题使用。
- `<aside>`：与主内容相关但不是核心内容的区域。
- `<footer>`：页面或区域的底部信息。

语义化标签能让结构更容易阅读，也能帮助搜索引擎、屏幕阅读器和其他工具理解页面。没有合适语义时再使用 `<div>`；`<div>` 是通用块级容器，`<span>` 是通用行内容器。

# 表格

表格适合展示具有行列关系的数据，不应当用来实现页面布局。

```html
<table>
  <caption>课程安排</caption>
  <thead>
    <tr>
      <th scope="col">课程</th>
      <th scope="col">时间</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>HTML</td>
      <td>周一</td>
    </tr>
  </tbody>
</table>
```

`<tr>` 表示行，`<th>` 表示表头单元格，`<td>` 表示普通单元格。`<caption>` 说明表格主题，`scope` 帮助辅助工具判断表头对应的行或列。

# 表单

表单用于收集用户输入，并通过提交动作发送数据。

```html
<form action="/login" method="post">
  <label for="email">邮箱</label>
  <input id="email" name="email" type="email" required />

  <label for="password">密码</label>
  <input id="password" name="password" type="password" minlength="8" required />

  <button type="submit">登录</button>
</form>
```

- ⭐`<label>` 应与输入框关联，`for` 的值要等于输入框的 `id`。
- `name` 是提交数据时使用的字段名，没有 `name` 的输入框通常不会被提交。
- `type` 决定输入类型，如 `text`、`email`、`number`、`password`、`date`、`checkbox`、`radio`。
- `required`、`minlength`、`maxlength`、`min`、`max` 等属性可以提供基础校验，但服务端仍必须再次校验。 注意：也就是会进行基础的校验功能
- `<textarea>` 用于多行文本，`<select>` 和 `<option>` 用于下拉选择。
- `<button>` 在表单中建议明确写出 `type`，常见值有 `submit`、`reset` 和 `button`。

# 注释、字符实体与特殊字符

```html
<!-- 这段内容不会显示在页面中，但仍可能出现在源代码里，不要放置密码等敏感信息。 -->
<p>5 &lt; 10，版权符号：&copy;</p>
```

常见字符实体包括：

- `&lt;`：`<`
- `&gt;`：`>`
- `&amp;`：`&`
- `&quot;`：双引号
- `&nbsp;`：不换行空格

# 编写 HTML 时的注意事项

1. 保持标签正确嵌套和缩进，结构复杂时优先拆分为有意义的区域。
2. 使用语义化标签表达含义，不要只依靠颜色、字号或视觉位置传递信息。
3. 图片提供合适的 `alt`，表单控件提供对应的 `<label>`，表格提供表头。
4. `id` 在同一页面中应保持唯一；需要复用的样式或行为通常使用 `class`。
5. HTML 负责内容和结构，CSS 负责外观和布局，JavaScript 负责交互逻辑。
6. 用户输入不能直接当作可信 HTML 插入页面，动态渲染时要注意 XSS 风险。
