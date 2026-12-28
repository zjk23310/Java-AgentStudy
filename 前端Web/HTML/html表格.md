---
summary: 使用 HTML 表格展示有行列关系的数据，并建立清楚的表头关联
tags:
  - HTML
  - Web
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[HTML 表格基础 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
[HTML 表格进阶特性和无障碍 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Table_accessibility)
[HTML 中的表单和按钮 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_forms)

相关笔记：

---

HTML 表格用于展示按行和列组织的数据，例如课程安排、成绩或价格对照。表格适合表达数据之间的对应关系，不应当用来制作网页整体布局；页面布局应使用 CSS。

# 基本结构

```html
<table>
  <caption>课程安排</caption>
  <thead>
    <tr>
      <th scope="col">课程</th>
      <th scope="col">时间</th>
      <th scope="col">地点</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">HTML 入门</th>
      <td>周一 09:00</td>
      <td>教室 A</td>
    </tr>
    <tr>
      <th scope="row">CSS 入门</th>
      <td>周三 14:00</td>
      <td>教室 B</td>
    </tr>
  </tbody>
</table>
```

- `<table>`：整个表格。
- `<caption>`：表格标题或简短说明，通常放在 `<table>` 的第一个子元素位置。
- `<tr>`：一行（table row）。
- `<th>`：表头单元格（table header），用于行标题或列标题。
- `<td>`：普通数据单元格（table data）。

表格行中的单元格应保持结构完整。浏览器会自动补全部分省略的标签，但建议明确写出，便于阅读和维护。

# 表头和可访问性

表头能告诉读者每个数据的含义。简单表格中，可用 `scope` 明确表头对应行还是列：

```html
<th scope="col">月份</th>
<th scope="row">一月</th>
```

- `scope="col"`：该表头说明所在列。
- `scope="row"`：该表头说明所在行。
- `scope="colgroup"` 和 `scope="rowgroup"`：用于说明一组列或行。

复杂表格可能有多个层级表头。此时可以给每个 `<th>` 设置唯一 `id`，再通过数据单元格的 `headers` 属性列出关联表头的 ID：

```html
<table>
  <caption>各组月度成绩</caption>
  <tr>
    <th id="student">学生</th>
    <th id="group-a">A 组</th>
    <th id="group-b">B 组</th>
  </tr>
  <tr>
    <th id="alice" headers="student">小林</th>
    <td headers="alice group-a">88</td>
    <td headers="alice group-b">92</td>
  </tr>
</table>
```

能用简单行列结构和 `scope` 表达时，不必增加复杂的 `id`/`headers` 关系。表格也应有清楚的标题，避免只靠颜色区分数据含义。

# 表格分区

较长的表格可以按内容分成表头、主体和页脚：

```html
<table>
  <caption>商品库存</caption>
  <thead>
    <tr><th scope="col">商品</th><th scope="col">库存</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">键盘</th><td>12</td></tr>
    <tr><th scope="row">鼠标</th><td>8</td></tr>
  </tbody>
  <tfoot>
    <tr><th scope="row">合计</th><td>20</td></tr>
  </tfoot>
</table>
```

- `<thead>`：表头行。
- `<tbody>`：主要数据行。可以有多个主体分组。
- `<tfoot>`：总结或汇总行。

这些元素提供结构语义，本身不负责完整的视觉样式。

# 合并单元格

`colspan` 让单元格横跨多列，`rowspan` 让单元格纵跨多行：

```html
<table>
  <tr>
    <th scope="col">时间</th>
    <th scope="col" colspan="2">课程</th>
  </tr>
  <tr>
    <th scope="row">上午</th>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>
```

```html
<table>
  <tr>
    <th scope="rowgroup" rowspan="2">周一</th>
    <td>上午：HTML</td>
  </tr>
  <tr>
    <td>下午：CSS</td>
  </tr>
</table>
```

合并单元格后，同一行或列中其他单元格的位置要相应调整。复杂合并会增加阅读和维护难度，应只在数据关系确实需要时使用。

# 使用 CSS 设置样式

HTML 负责表格结构，CSS 负责边框、间距和对齐：

```css
table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  border: 1px solid #ccc;
  padding: 0.5rem 0.75rem;
  text-align: left;
}

thead {
  background: #f3f4f6;
}
```

`border-collapse: collapse` 会让相邻边框合并。不要使用已过时的 HTML 展示属性来控制颜色或边框。

# 窄屏下的表格

列较多时，强行压缩每列会让文字难以阅读。可以给表格外层增加横向滚动容器：

```html
<div class="table-scroll">
  <table>
    <!-- 表格内容 -->
  </table>
</div>
```

```css
.table-scroll {
  overflow-x: auto;
}
```

也可以根据页面设计将部分数据转换为卡片式展示，但要确保窄屏下数据标题与对应值仍能被清楚识别。

# 常见误用

- 不要使用表格来排列页面中的导航栏、侧边栏或整页布局。
- 不要用空行或空单元格制造间距，应使用 CSS。
- 不要只通过粗体样式模拟表头，表达标题关系时使用 `<th>`。
- 不要省略表格的上下文说明；数据较多时添加 `<caption>`，并设置清楚的行列标题。
- 纯展示数据的表格不需要把每个单元格都做成表单控件；只有确实需要编辑时再嵌入输入控件。
