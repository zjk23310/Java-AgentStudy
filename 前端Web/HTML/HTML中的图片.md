---
summary: 使用 HTML 展示图片，并兼顾替代文本、响应式显示和加载体验
tags:
  - HTML
  - Web
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[HTML 中的图片 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_images)

相关笔记：

---

HTML 使用 `<img>` 在页面中嵌入图片。图片可以传达信息、辅助说明内容，也可以只是装饰；先判断图片的用途，再决定替代文本和加载方式。

# 使用 `<img>`

```html
<img src="images/forest.jpg" alt="阳光照进一片绿色森林" />
```

- `src`：图片资源地址，可以是相对路径或 URL。
- `alt`：图片无法显示时的替代文字，也会被屏幕阅读器读取。
- `width`、`height`：图片固有尺寸，可帮助浏览器提前预留空间。

```html
<img
  src="images/team-photo.jpg"
  alt="开发团队在会议室合影"
  width="1200"
  height="800"
/>
```

通常用 CSS 控制图片在页面中的实际显示大小，同时保留正确的宽高比例：

```css
img {
  max-width: 100%;
  height: auto;
}
```

# 如何编写 `alt`

`alt` 应表达图片在当前上下文中的作用，而不是机械描述每个细节：

- 有信息的图片：描述读者理解内容所需的信息，例如 `alt="2025 年各季度销售额变化图"`。
- 图片作为链接或按钮内容：描述操作目标，例如 `alt="返回首页"`。
- 纯装饰图片：使用空替代文本 `alt=""`，让辅助技术跳过它。
- 图片附近已经有相同的文字说明：可使用空 `alt`，避免重复朗读。

不要省略 `alt`。省略时，屏幕阅读器可能直接读出文件名或图片地址。也不要把“图片”“照片”等无用前缀放进替代文本，除非图片类型本身对理解有帮助。

# 图片标题与说明

图片需要独立的可见说明时，可以使用 `<figure>` 和 `<figcaption>`：

```html
<figure>
  <img src="images/seedling.jpg" alt="幼苗从土壤中长出" />
  <figcaption>幼苗生长初期，需要保持土壤湿润。</figcaption>
</figure>
```

`<figure>` 不只用于图片，也适用于图表、代码示例等可独立说明的内容。图片本身仍要有合适的 `alt`；图注不能自动替代它。

# 响应式图片

## 使用 `srcset` 和 `sizes`

当同一图片有多个尺寸时，可让浏览器根据屏幕和布局选择资源：

```html
<img
  src="images/photo-800.jpg"
  srcset="images/photo-400.jpg 400w, images/photo-800.jpg 800w, images/photo-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, 800px"
  alt="湖边的山景"
  width="1200"
  height="800"
/>
```

- `srcset` 列出候选图片及其宽度描述符。
- `sizes` 告诉浏览器图片在不同视口条件下预计占据的布局宽度。
- `src` 作为回退地址，供不支持相关功能的浏览器使用。

浏览器会综合视口、设备像素比和网络情况选择图片。候选资源应是同一画面的不同尺寸，且描述符要与实际图片宽度一致。

## 使用 `<picture>` 切换图片来源

当不同屏幕需要不同裁切，或希望提供不同格式时，可使用 `<picture>`：

```html
<picture>
  <source media="(max-width: 600px)" srcset="images/banner-mobile.jpg" />
  <source type="image/avif" srcset="images/banner.avif" />
  <img src="images/banner.jpg" alt="夏季活动：探索海岸线" width="1200" height="500" />
</picture>
```

浏览器按顺序选择第一个可用的 `<source>`；`<img>` 是必需的回退内容，也提供图片的替代文本。`<picture>` 适合“艺术指导”场景，即移动端和桌面端使用不同构图；单纯提供同一图片的多个尺寸时，优先考虑 `srcset` 和 `sizes`。

# 加载方式与性能

## 延迟加载

```html
<img src="images/article-photo.jpg" alt="文章配图" loading="lazy" />
```

`loading="lazy"` 适合首屏之外、滚动后才可能看到的图片，可减少初始加载工作。首屏主要图片通常不应延迟加载，否则可能让页面内容出现得更晚。

## 解码提示

```html
<img src="images/card.jpg" alt="产品展示图" decoding="async" />
```

`decoding="async"` 提示浏览器可以异步解码图片，避免解码过程阻塞其他绘制；这是提示，最终策略仍由浏览器决定。

## 减少布局跳动

为图片声明正确的 `width` 和 `height`，或在 CSS 中设置 `aspect-ratio`，让浏览器在资源加载前预留空间：

```css
.product-image {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

`object-fit: cover` 会填满区域并裁切多余部分；`contain` 会完整显示图片，但可能留下空白。选择时应考虑图片内容是否允许裁切。

# 图片格式与资源地址

- 照片常用 JPEG、WebP 或 AVIF；图标和透明图常用 PNG、WebP 或 SVG。
- SVG 适合图标和矢量图形，放大时通常不会模糊；使用外部 SVG 文件时仍应提供适当的替代文本。
- 根据展示尺寸准备资源，避免用超大原图缩小显示，增加不必要的下载量。
- 检查 `src` 路径大小写和部署目录；本地正常但线上找不到图片，常见原因是路径或文件名大小写不匹配。

# `<img>` 还是 CSS 背景图

图片属于内容、需要替代文本或需要随内容阅读时，使用 `<img>`。纯装饰图形、纹理或布局背景通常用 CSS `background-image`。CSS 背景图没有 `alt`，重要信息不应只放在背景图片中。

# 常见问题

## 图片显示不出来怎么办？

检查 `src` 地址、文件名大小写、资源是否存在，以及浏览器开发者工具中的网络请求状态。`alt` 可以在图片失败时提供替代信息，但不能代替修复资源路径。

## 为什么图片变形了？

检查是否同时固定了不匹配的宽和高。若只调整一个方向，另一个方向应保持 `auto`；若需要填满固定区域，可使用 `object-fit` 并确认裁切效果合适。

## 图片上的文字应该写进 `alt` 吗？

如果文字是理解图片或完成操作所必需的，应在替代文本或相邻正文中提供。若图片只是装饰，空 `alt` 更合适；避免把过长内容塞进 `alt`，复杂图表应在正文中提供完整说明。
