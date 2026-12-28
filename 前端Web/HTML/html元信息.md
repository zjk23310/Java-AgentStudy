---
summary: HTML head 中元信息、资源引用和页面配置的使用方式
tags:
  - HTML
  - Web
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[“头”里有什么——HTML 元信息 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata#%E5%9C%A8_html_%E4%B8%AD%E5%BA%94%E7%94%A8_css_%E5%92%8C_javascript)

相关笔记：

---

HTML 元信息是描述网页本身的信息，通常写在 `<head>` 中。它们一般不会直接显示在页面上，却会影响浏览器如何解析页面、搜索引擎如何理解页面，以及网页在分享时如何展示。

# `<head>` 的基本结构

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="HTML 元信息的学习笔记" />
    <title>HTML 元信息</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>HTML 元信息</h1>
  </body>
</html>
```

`<head>` 中常见的内容包括：

- 页面标题：`<title>`
- 字符编码和其他元数据：`<meta>`
- 外部资源引用：`<link>`
- 页面级 CSS：`<style>`
- JavaScript：`<script>`
- 页面基础地址：`<base>`

# `<title>`：页面标题

```html
<title>HTML 元信息 - 前端笔记</title>
```

`<title>` 的内容会显示在浏览器标签页、书签和搜索结果中。每个页面都应有一个简短且能说明页面内容的标题，不要把多个页面都写成同一个标题。

# `<meta>`：页面元数据

## 字符编码

```html
<meta charset="UTF-8" />
```

它声明文档使用的字符编码。建议将它放在 `<head>` 的前面，避免中文等字符出现乱码。

## 移动端视口

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

- `width=device-width`：视口宽度使用设备宽度。
- `initial-scale=1.0`：页面初始缩放比例为 1。

这是响应式网页的常用配置。没有它时，移动浏览器可能会按照较宽的虚拟页面渲染，导致页面缩放异常。

## 页面描述

```html
<meta name="description" content="介绍 HTML 元信息和 head 标签用法的笔记。" />
```

`description` 用一句话概括页面内容，搜索引擎可能将它作为搜索结果摘要。它应该准确、简洁，不要堆砌关键词。

## 主题颜色

```html
<meta name="theme-color" content="#ffffff" />
```

在支持的浏览器中，它可以影响移动端浏览器地址栏或窗口的主题颜色。

## 作者和主题

```html
<meta name="author" content="作者名" />
<meta name="keywords" content="HTML, Web, 前端" />
```

`author` 可以记录页面作者。`keywords` 曾经常用于搜索引擎优化，但现代搜索引擎通常不会依赖它进行排名，因此不应把重点放在堆积关键词上。

## `http-equiv`

`http-equiv` 可以让浏览器按照类似 HTTP 响应头的方式处理一些信息：

```html
<meta http-equiv="refresh" content="5;url=/home.html" />
```

上例会在 5 秒后跳转到 `/home.html`。自动跳转可能影响用户体验和无障碍使用，除非确有必要，否则不建议使用。缓存、内容安全策略等重要安全配置应优先通过服务端 HTTP 响应头设置，而不是依赖 `<meta>`。

# `<link>`：声明外部资源或关系

## 引入 CSS

```html
<link rel="stylesheet" href="styles/main.css" />
```

`rel` 表示当前页面与目标资源的关系，`href` 表示资源地址。外部 CSS 通常写在 `<head>` 中。

还可以用 `media` 指定资源适用的媒体条件：

```html
<link rel="stylesheet" href="print.css" media="print" />
```

## 网站图标

```html
<link rel="icon" href="/favicon.ico" />
<link rel="icon" type="image/png" href="/favicon.png" />
```

网站图标会显示在浏览器标签页、收藏夹等位置。现代项目也可能提供不同尺寸的图标：

```html
<link rel="icon" type="image/png" sizes="32x32" href="/icons/favicon-32.png" />
<link rel="apple-touch-icon" sizes="180x180" href="/icons/apple-touch-icon.png" />
```

## canonical：规范地址

```html
<link rel="canonical" href="https://example.com/articles/html-meta" />
```

当同一内容可以通过多个 URL 访问时，`canonical` 用来告诉搜索引擎哪个 URL 是主要地址，有助于减少重复内容问题。它应指向页面真实、可访问的规范地址。

## 预加载和预连接

```html
<link rel="preconnect" href="https://fonts.example.com" />
<link rel="preload" href="/fonts/site.woff2" as="font" type="font/woff2" crossorigin />
```

- `preconnect`：提前建立与外部域名的连接，适合确实会使用的关键域名。
- `preload`：提前加载当前页面很快就要用到的重要资源，必须正确填写 `as`，否则可能浪费带宽。

性能提示不能随意添加。预加载过多资源会与真正关键的资源竞争网络带宽。

# `<style>`：页面内 CSS

```html
<style>
  body {
    color: #222;
  }
</style>
```

`<style>` 适合少量页面专用样式。可复用的样式通常放在独立 CSS 文件中，通过 `<link>` 引入，便于缓存和维护。

# `<script>`：引入 JavaScript

## 外部脚本

```html
<script src="app.js" defer></script>
```

- 默认情况下，浏览器解析到 `<script>` 会暂停 HTML 解析，下载并执行脚本。
- `defer`：脚本在后台下载，等 HTML 解析完成后按出现顺序执行，适合依赖页面 DOM 的普通脚本。
- `async`：脚本下载完成后立即执行，多个脚本的执行顺序不保证，适合互不依赖的脚本，如统计脚本。
- `type="module"`：以 ES Module 方式加载脚本，模块脚本默认具有类似 `defer` 的行为。

```html
<script src="analytics.js" async></script>
<script type="module" src="main.js"></script>
```

不要同时使用 `async` 和 `defer` 来表达不同意图；应根据脚本是否依赖执行顺序和 DOM 来选择。

# Open Graph 与社交分享信息

很多平台会读取 Open Graph 元信息来生成分享卡片：

```html
<meta property="og:title" content="HTML 元信息" />
<meta property="og:description" content="学习 HTML head 中的常用元信息。" />
<meta property="og:type" content="article" />
<meta property="og:url" content="https://example.com/html-meta" />
<meta property="og:image" content="https://example.com/images/html-meta.png" />
```

常见字段：

- `og:title`：分享标题。
- `og:description`：分享摘要。
- `og:type`：内容类型，如 `website` 或 `article`。
- `og:url`：页面规范地址。
- `og:image`：分享卡片图片，通常使用绝对 URL。

如果需要兼容特定平台，可以额外设置它们支持的专用元信息，但不要把页面核心内容只放在这些字段中。

# 移动端和搜索相关配置示例

```html
<meta name="robots" content="index, follow" />
<meta name="theme-color" content="#1f2937" />
<link rel="canonical" href="https://example.com/page" />
```

`robots` 可以向搜索引擎表达页面是否允许建立索引、是否跟踪页面中的链接：

- `index` / `noindex`：允许 / 不允许建立索引。
- `follow` / `nofollow`：允许 / 不允许跟踪页面链接。

它只是给搜索引擎的提示，不应当作为权限控制手段。禁止访问敏感内容应使用登录校验、服务端权限控制等方式。

# 常见注意事项

1. `<head>` 用来描述页面和引用资源，页面中真正展示的内容应放在 `<body>`。
2. 每个页面设置唯一、清晰的 `<title>` 和合适的 `description`。
3. `charset` 和 `viewport` 是现代网页通常需要的基础配置。
4. 外部 CSS 使用 `<link rel="stylesheet">`，外部 JavaScript 使用 `<script src="...">`。
5. 根据脚本是否依赖 DOM 和执行顺序选择 `defer` 或 `async`。
6. `meta` 信息不能替代服务端的安全响应头、权限控制和数据校验。
7. 不要为了 SEO 重复堆砌关键词，页面内容本身的准确性和可读性更重要。
