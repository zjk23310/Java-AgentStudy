---
summary: 使用 @font-face 加载并应用网页自定义字体，解决一些字体阅读者没有的问题
tags:
  - CSS
created: 2026-12-29
updated: 2026-12-29
---
相关网址：
[Web 字体 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Web_fonts)
相关笔记：


---

## Web 字体是什么

font-family 只能从访问者设备已有的字体中选择。Web 字体允许网页提供字体文件，让浏览器下载后用于显示页面文字；设备上没有安装该字体也能呈现设计效果。

## 使用 @font-face

@font-face 为字体文件定义一个 CSS 内部名称，之后通过 font-family 使用这个名称。src 中的路径相对于 CSS 文件所在位置。

~~~css
@font-face {
  font-family: "StudySans";
  src: url("../fonts/study-sans-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

body {
  font-family: "StudySans", Arial, sans-serif;
}
~~~

format() 标明字体文件格式，帮助浏览器识别资源。WOFF2 通常是现代网页的优先选择；项目若需要覆盖较旧浏览器，可根据目标范围提供其他格式。最后保留系统字体作为加载失败时的后备。

## 声明粗细和斜体

每种字体文件都应声明对应的 font-weight 和 font-style。若普通体、粗体和斜体是独立文件，应分别声明，浏览器才能按 CSS 请求选择正确文件。

~~~css
@font-face {
  font-family: "StudySans";
  src: url("../fonts/study-sans-bold.woff2") format("woff2");
  font-style: normal;
  font-weight: 700;
  font-display: swap;
}

h1 {
  font-family: "StudySans", sans-serif;
  font-weight: 700;
}
~~~

font-display: swap 允许字体加载期间先显示后备字体，字体准备好后再切换，避免文字长时间不可见。

## 通过字体服务加载

在线字体服务通常提供一段 HTML link 或 CSS 引用代码。将服务提供的引用放入页面，再在 CSS 中设置对应的 font-family。使用第三方服务时，还要考虑网络请求、隐私要求和服务可用性；自托管字体则需要自行管理文件和许可。

## 许可与性能

- 使用前确认字体许可允许网页嵌入及预期的商业用途，不要直接上传来源不明的字体文件。
- 只加载页面实际使用的字体家族、粗细和样式，减少下载量。
- 中文字体通常包含大量字符，文件可能较大；可选择合适的字体子集或由可信工具生成子集。
- 保留通用字体后备，并检查后备字体与目标字体切换时的排版差异。
- 字体文件路径错误或服务器未正确提供资源类型时，浏览器可能回退到后备字体；可在开发者工具的网络面板检查请求。

## 完整示例

~~~css
@font-face {
  font-family: "NoteText";
  src: url("/fonts/note-text-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: "NoteText";
  src: url("/fonts/note-text-bold.woff2") format("woff2");
  font-style: normal;
  font-weight: 700;
  font-display: swap;
}

body {
  font-family: "NoteText", "Microsoft YaHei", sans-serif;
}

strong {
  font-weight: 700;
}
~~~
