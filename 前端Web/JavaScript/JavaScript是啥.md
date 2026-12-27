---
summary: JavaScript 是给网页添加交互的编程语言，涵盖变量、条件、循环、函数、事件和 DOM 操作等基础
tags:
  - 前端
  - JavaScript
created: 2026-12-27
updated: 2026-12-27
---
相关网址：
[JavaScript 基础 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Getting_started/Your_first_website/Adding_interactivity)
[JavaScript 动态脚本 - 学习 Web 开发 | MDN](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting)

相关笔记：
[[html是什么]]
[[浏览器的运行原理]]
[[_JavaScript]]


---
# JavaScript 是什么？
- JavaScript（简称 JS）是一门**真正的编程语言**，和 HTML（结构）、CSS（外观）并称网页三件套，专门负责**行为和交互**
- 没有 JS，网页只能看不能动；有了 JS，就有了点击响应、表单校验、动态改样式、游戏逻辑、动画、请求后端数据等能力
- 它不只是跑在浏览器里，也能跑在服务器（Node.js）、桌面应用、小程序等环境里
- 浏览器里 JS 有两层能力：**语言本身**（变量、函数、循环……）+ **Web API**（浏览器提供的 `document`、`addEventListener`、网络请求等，用来操作页面和浏览器）

# 在 HTML 中使用 JS
**内部脚本**，直接写在 `<script>` 标签里：
```html
<script>
  console.log("Hello, JavaScript!");
</script>
```
**外部脚本**，写到独立的 `.js` 文件再用 `src` 引入（推荐）：
```html
<script src="scripts/main.js" defer></script>
```
- `defer`：等 HTML 解析完再按顺序执行；`async`：下载完立即执行、**不保证顺序**
- 常见执行结果查看方式：浏览器开发者工具（F12）的 Console，用 `console.log()` 打印

# 语言基础
## 变量与数据类型
```js
const myName = "张三";   // 常量，声明后不能再改
let age = 18;            // 变量，可以重新赋值
age = 19;
```
- 用 `let` / `const` 声明，老代码里的 `var` 现在基本不用
- 常见类型：字符串 `"abc"`、数字 `123`、布尔值 `true/false`、数组 `[1, 2, 3]`、对象 `{ name: "张三", age: 18 }`、`null`、`undefined`
- 对象用点号访问属性：`user.name`；数组用下标访问：`arr[0]`

## 运算符与条件语句
```js
if (score >= 60) {
  console.log("及格");
} else if (score >= 50) {
  console.log("差一点");
} else {
  console.log("不及格");
}
```
- 常用比较运算符：`===`（全等，推荐）、`!==`、`>`、`<`
- 逻辑运算：`&&`（与）、`||`（或）、`!`（非）
- 还有 `switch` 和三元运算符 `条件 ? 值1 : 值2`

## 循环
```js
for (let i = 0; i < 5; i++) {
  console.log(i);
}
// 遍历数组更常用 forEach
items.forEach((item) => {
  console.log(item);
});
```
- `for...of` 遍历集合，`break` 跳出循环，`continue` 跳过本次

## ⭐函数
把一段可复用的代码包起来，定义一次、调用多次：
```js
function greet(name) {
  return "你好，" + name;
}
greet("李四"); // "你好，李四"

// 箭头函数（更简短的写法）
const add = (a, b) => a + b;
```
- 调用函数时传进去的值叫**参数**，`return` 是返回值
- **回调函数**：把函数当参数传给另一个函数，等合适时机再执行，比如 `addEventListener`、`forEach`
- 作用域：在函数或块内用 `let`/`const` 声明的变量只在该范围内可见

# ⭐事件：交互的核心
事件是浏览器里发生的"事情"，比如点击、鼠标移动、键盘按下、页面加载。用**事件监听器**响应它：
```js
const btn = document.querySelector("button");
btn.addEventListener("click", () => {
  console.log("按钮被点了");
});
```
- `addEventListener("事件名", 处理函数)` 给元素绑定事件，`removeEventListener` 解绑
- 常见事件：`click`、`mouseover`、`keydown`、`input`、`submit`
- **事件对象**：处理函数可以接收一个参数 `event`，里面有事件信息（如 `event.target` 是被点的元素）
- `event.preventDefault()` 阻止默认行为，比如阻止表单提交刷新页面
- **事件冒泡**：事件会从触发元素向上冒泡到父元素；**事件委托**就是利用冒泡在父元素上统一监听子元素，性能更好
- 不推荐在 HTML 里写 `onclick="..."` 这种内联事件属性
## JavaScript的执行时机
问题：JavaScript是在加载后就执行，那像时间这种需要触发它的执行时机是什么呢？为什么可以做到时间触发的时候执行的呢？

**一句话回答**：JS 并不是"加载后从头到尾跑一遍就结束"，而是**事件驱动**的——代码先同步执行一遍，期间把"以后要做的事"（回调函数）登记给浏览器；之后由浏览器的**事件循环**在条件满足时（时间到了、被点击了）把回调拿来执行。

### 先看一个例子
```js
console.log("1");
setTimeout(() => {
  console.log("3"); // 1 秒后执行的回调
}, 1000);
console.log("2");

// 实际输出顺序：1 → 2 → 3
```
- `setTimeout(回调, 1000)` 调用后**不会原地等 1 秒**，只是告诉浏览器："1000 毫秒后帮我调用一下这个函数"
- 然后代码继续往下执行 `console.log("2")`，所以 `2` 比 `3` 先打印
- 被传进去的那个函数就是**回调函数**：现在不执行，等时机到了再由别人调用

### 谁在计时？为什么 JS 不用停下来等？
- **计时不是 JS 引擎做的，而是浏览器做的**。JS 引擎把回调和时间交给浏览器的定时器模块，自己继续干活
- 就像定了个闹钟：你设完闹钟照样做别的事，闹钟响了它才来提醒你
- 到点后，浏览器把回调放到一个**任务队列**里排队，等主线程空闲时再取出来执行

### 点击事件也是同一个道理
```js
btn.addEventListener("click", () => {
  console.log("按钮被点了");
});
```
- 这行代码只做一件事：把函数"登记"到按钮上，**不会立即执行**
- 用户点击按钮时，浏览器把这次点击变成事件，把对应回调放进任务队列，主线程空闲时取出执行
- 所以即使 JS 是单线程，也能随时响应点击——JS 不管"什么时候点"，浏览器负责监听并把事情排好队

### 事件循环：JS 的调度员
浏览器的事件循环在不停做这样一件事：
```
① 执行当前所有同步代码（调用栈清空）
② 看有没有排队的任务（比如到点的定时器、用户事件、Promise 回调）
③ 有就取出来执行，然后回到 ②
```
- **宏任务**：定时器回调（`setTimeout`/`setInterval`）、点击等事件处理
- **微任务**：`Promise.then` 等回调，优先级比宏任务高，当前同步代码跑完就先执行它们
- 主线程空闲时才有机会取下一个任务，这也是为什么**耗时 JS 会卡住页面上的点击响应**

### 几个常见注意点
- `setTimeout(fn, 0)` 不是"立刻执行"，而是"等当前同步代码全部跑完后再执行"
- 定时器时间**不保证精确**：如果主线程正被一段耗时代码占着，到点的回调也要等它跑完
- 回调**一定会在未来某次事件循环中执行**，但具体延迟受主线程忙碌程度影响
- 相关笔记参考 [[浏览器的运行原理]] 中的"主线程上的其他工作"

# 操作 DOM
DOM 是浏览器把 HTML 解析出来的对象树，JS 通过它来改页面：
```js
const heading = document.querySelector("h1"); // 选第一个匹配的元素
heading.textContent = "新标题";               // 改文字
heading.style.color = "red";                 // 改样式
heading.classList.toggle("done");            // 切换 class
```

| 操作    | 常用写法                                                      |
| ----- | --------------------------------------------------------- |
| 选中元素  | `document.querySelector("CSS选择器")`、`getElementById("id")` |
| 改内容   | `textContent`、`innerHTML`                                 |
| 改属性   | `setAttribute("src", "...")`、`el.src = "..."`             |
| 创建/插入 | `document.createElement("li")`、`appendChild()`            |
| 删除    | `removeChild()`、`el.remove()`                             |

> `querySelector` 用的就是 CSS 选择器，所以学好 CSS 对写 JS 很有帮助。

# 一个完整的小例子：图片切换器
```html
<img src="images/image1.jpg" alt="示例图片" />
<button>切换图片</button>
```
```js
const img = document.querySelector("img");
const btn = document.querySelector("button");
btn.addEventListener("click", () => {
  if (img.getAttribute("src") === "images/image1.jpg") {
    img.setAttribute("src", "images/image2.jpg");
  } else {
    img.setAttribute("src", "images/image1.jpg");
  }
});
```
这个小例子把变量、`if...else`、函数、事件和 DOM 操作都用上了。

# 补充：JS 在浏览器里怎么跑
- JS 是**单线程**的，同一时间只做一件事，靠**事件循环**处理异步任务（定时器、网络请求等）
- JS **执行和页面渲染共用主线程，互相阻塞**，详细机制见 [[浏览器的运行原理]]
