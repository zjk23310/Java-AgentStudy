---
summary: 了解 SVG 矢量图形，并选择合适的方式嵌入网页
tags: [HTML, Web, SVG, 矢量图形]
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[向 web 中添加矢量图形 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Including_vector_graphics_in_HTML)

相关笔记：

---

矢量图形通过线条、形状和路径等描述图像。网页常用 SVG（Scalable Vector Graphics，可缩放矢量图形）格式。SVG 是基于 XML 的标记语言，可以用文本描述图形。

# 矢量图与位图

- 位图由像素组成，适合照片和细节复杂的图像；放大后可能出现锯齿或模糊，常见格式有 JPEG、PNG、WebP。
- 矢量图由形状和路径等规则构成，浏览器可以按显示尺寸重新绘制，适合图标、标志和简单插图，放大后仍保持清晰。
- SVG 不一定总比位图小。图形复杂或包含大量细节时，SVG 文件可能很大，也会增加浏览器绘制负担。

# SVG 基本结构

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 120" role="img" aria-labelledby="shape-title">
  <title id="shape-title">蓝色圆形</title>
  <rect width="200" height="120" fill="#f3f4f6" />
  <circle cx="100" cy="60" r="40" fill="royalblue" />
</svg>
```
这个图形表示的是生成一个背景是灰色的一个蓝色圆形

- `<svg>`：SVG 根元素。
- `viewBox="x y width height"`：定义图形内部的坐标范围，使图形能够随容器缩放。
- `width`、`height`：可设置图形的默认显示尺寸；也可以用 CSS 控制显示大小。
- `<rect>`、`<circle>`：矩形和圆形等基础图形元素。
- `<path>`：通过路径指令描述复杂形状，常由绘图工具生成。
- `fill`、`stroke`：分别设置填充色和描边。

对于独立的 `.svg` 文件，通常需要包含 `xmlns="http://www.w3.org/2000/svg"`。SVG 的形状属性也可以由 CSS 控制；简单示例可以直接写在 SVG 上，复用或交互样式则更适合放入样式表。

# 将 SVG 添加到页面

## 使用 `<img>` 引入外部文件

```html
<img src="images/logo.svg" alt="示例公司" width="160" height="40" />
```

这是最简单、常用的方式。浏览器可以像其他图片资源一样缓存 SVG 文件，也可以通过 `alt` 提供替代文本。把 `<img>` 放进 `<a>` 中，还能让图片成为链接。

这种方式适合静态图标、标志和插图。页面中的 CSS 和 JavaScript 通常不能直接访问外部 SVG 文件内部的元素；若只需整体控制尺寸或位置，直接给 `<img>` 设置 CSS 即可。

## 使用 `<picture>` 提供回退格式

```html
<picture>
  <source srcset="images/diagram.svg" type="image/svg+xml" />
  <img src="images/diagram.png" alt="系统流程示意图" />
</picture>
```

浏览器会尝试使用 `<source>` 提供的资源，不支持时使用 `<img>`。实际项目通常不需要为现代浏览器专门回退到旧浏览器；只有支持范围确有要求时才增加额外格式。

## 直接写内联 SVG

```html
<svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
  <path d="M4 12h16M12 4v16" />
</svg>
```

内联 SVG 直接成为 HTML 文档的一部分，可以用页面 CSS 控制其中的形状，也便于脚本操作；它适合少量、需要换色或动画的图标。代价是 SVG 标记会增加 HTML 体积，重复使用也会让维护变麻烦，而且不能像独立图片文件那样单独缓存。

## 使用 CSS 背景图

```css
.brand-mark {
  width: 2rem;
  height: 2rem;
  background: url("images/mark.svg") center / contain no-repeat;
}
```

背景图适合纯装饰图形。背景图没有 `alt`，因此重要信息或承担操作含义的图形应使用 `<img>` 或带有可访问名称的内联 SVG。

# SVG 的可访问性

图片传递信息时，应提供文本等效内容：

```html
<svg role="img" aria-labelledby="chart-title chart-desc" viewBox="0 0 300 180">
  <title id="chart-title">季度销售额</title>
  <desc id="chart-desc">销售额从第一季度到第四季度逐步上升。</desc>
  <!-- 图形内容 -->
</svg>
```

简单图形可用 `<title>` 命名；复杂图表可再用 `<desc>` 或相邻正文提供说明。若 SVG 只是装饰且信息已由附近文字表达，可用 `aria-hidden="true"` 避免重复朗读。外部 SVG 通过 `<img>` 加载时，优先用 `<img alt="...">` 提供替代文本。

# 样式与响应式显示

外部 SVG 作为图片时，可以设置整体大小：

```css
img.logo {
  width: 10rem;
  height: auto;
}
```

内联 SVG 可以通过 CSS 设置尺寸和图形样式：

```css
.icon {
  width: 1.5rem;
  height: 1.5rem;
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
}
```

`currentColor` 会使用当前文本颜色，适合需要跟随主题变色的内联图标。SVG 是否按预期缩放，常取决于 `viewBox` 是否设置正确。

# 选择方式

| 需求 | 建议方式 |
| --- | --- |
| 普通静态图标、标志或插图 | `<img src="...svg" alt="...">` |
| 图标需要随文字颜色变化或参与交互 | 内联 SVG |
| 纯装饰性背景图形 | CSS `background-image` |
| 照片或非常复杂的图像 | JPEG、WebP、AVIF 等位图格式 |
| 需要兼容不支持 SVG 的特定环境 | `<picture>` 提供回退资源 |

# 常见问题

## SVG 放大后仍然模糊

确认引用的确实是 SVG，而不是导出后嵌入位图的文件；也检查 SVG 是否设置了合理的 `viewBox`。SVG 内部如果本身包含位图，放大该部分仍可能模糊。

## SVG 没有显示

检查资源路径、文件是否存在，以及服务器是否能正确提供 SVG 文件。若图形超出画布或比例异常，也要检查 `viewBox` 和宽高设置。

## SVG 和 `<canvas>` 有什么区别？

SVG 以文档元素表示图形，适合图标、图表等需要清晰缩放或单独设置样式的内容；`<canvas>` 通过脚本绘制像素，适合大量动态图形或游戏画面。二者的绘制方式和交互模型不同。
