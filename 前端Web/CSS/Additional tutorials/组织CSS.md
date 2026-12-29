---
summary: 通过统一格式、分段和命名规则提升 CSS 的可维护性
tags: [CSS, 代码组织, BEM]
created: 2026-12-29
updated: 2026-12-29
---
相关网址：
[组织 CSS - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Organizing)
相关笔记：


---

## 为什么要组织 CSS

项目变大后，样式规则会越来越多。统一的格式和组织方式能帮助自己和团队成员快速找到规则、理解用途，并减少重复和互相覆盖。

## 基本整理方法

### 遵守统一规范

团队已有格式规范时优先遵守。个人项目也应统一缩进、空格、属性书写和类名风格，避免同一文件中混用多种写法。

### 一条规则一段，按用途分组

把选择器和每个属性放在单独的行上，并用注释标记主要区域。可以先放通用样式，再放实用类、全站组件和具体页面样式。

~~~css
/* 通用样式 */
body {
  margin: 0;
  font-family: sans-serif;
}

/* 实用类 */
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
}

/* 页面组件 */
.product-card {
  padding: 1rem;
  border: 1px solid #ddd;
}
~~~

注释主要解释分组或不明显的设计原因，不必给一眼就能看懂的每条声明都写注释。

### 选择容易复用的选择器

过度依赖 HTML 层级会让规则难以复用，也容易让选择器优先级变高。若样式描述的是一种可复用的外观，可以用清楚的类名表达：

~~~css
/* 绑定在特定页面结构上，复用时受限 */
article.main p.box {
  border: 1px solid #ccc;
}

/* 可用于不同位置的元素 */
.box {
  border: 1px solid #ccc;
}
~~~

### 按需拆分样式表

可以把全站共用规则放在公共样式表，把只属于某个页面或功能的规则放在独立文件。这样文件更容易定位，多个开发者同时修改时也较少冲突。拆分后要留意样式表的加载顺序，因为相同优先级的规则通常由后出现的声明胜出。

## 常见命名方法

### BEM

BEM 把类名分成块、元素和修饰符：块表示独立组件，元素属于块，修饰符表示状态或外观变化。常见写法是 block__element--modifier。

~~~html
<form class="form form--compact">
  <label class="form__label" for="email">邮箱</label>
  <input class="form__input" id="email" type="email">
  <button class="form__submit form__submit--disabled" type="submit">
    提交
  </button>
</form>
~~~

~~~css
.form__input {
  padding: 0.5rem;
}

.form--compact .form__input {
  padding: 0.25rem;
}

.form__submit--disabled {
  opacity: 0.5;
}
~~~

BEM 的价值在于类名能看出组件关系，便于多人协作；项目不一定要完整采用它，关键是团队使用同一套约定。

## 工具与规模

CSS 方法论可以帮助团队形成稳定的组织和命名规则，但大型项目的方法可能会让小项目变得繁琐。按项目规模选择即可。

预处理器（如 Sass）可以提供变量等编写能力，并把多个源文件编译成 CSS；后处理工具可以压缩或优化生成的样式。现代 CSS 已支持自定义属性，因此选用工具时应结合项目需要，不必为了工具而增加不必要的流程。

## 实践检查

- 先查看并遵守项目已有的 CSS 规范。
- 让文件分组顺序清楚，类名表达用途，选择器保持适度简单。
- 只注释重要的分组和不直观的决定。
- 页面或团队规模扩大后，再拆分文件或引入方法论和构建工具。
