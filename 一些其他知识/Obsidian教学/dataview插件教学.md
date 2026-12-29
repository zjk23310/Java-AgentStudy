---
summary: 使用 Dataview 按笔记元数据查询并生成动态列表和表格
tags:
  - Obsidian
  - 插件
created: 2026-12-28
updated: 2026-12-28
---

相关网址：
[Dataview 项目与使用说明 | GitHub](https://github.com/blacksmithgu/obsidian-dataview)
[Dataview 官方文档](https://blacksmithgu.github.io/obsidian-dataview/)

相关笔记：

---

Dataview 是 Obsidian 社区插件，可以读取仓库中 Markdown 笔记的属性和任务，再按条件筛选、排序和展示。它更像针对笔记的查询工具：笔记负责记录数据，查询块负责展示符合条件的结果。

# 安装与启用

1. 在 Obsidian 设置中打开“第三方插件”，如安全模式已开启，先关闭安全模式。
2. 打开“社区插件”，浏览并搜索 **Dataview**。
3. 安装插件并启用。
4. 新建一篇笔记，添加 frontmatter 属性，再插入 Dataview 查询代码块。

插件设置中的索引选项可以控制 Dataview 读取哪些文件夹。大型仓库可以排除不需要查询的目录，减少索引工作。

# 给笔记添加可查询的数据

## Frontmatter 属性

在 Markdown 文件开头用 YAML frontmatter 添加属性：

```yaml
---
type: book
author: Ursula K. Le Guin
rating: 5
read: true
tags:
  - fiction
  - favorite
---

# 黑暗的左手
```

属性名可使用有意义的名称，类型尽量保持一致。例如日期属性统一写成日期，评分统一用数字；这样筛选和排序更可靠。

## 行内字段

也可以在正文中用 `字段名:: 值` 写入 Dataview 行内字段：

```markdown
作者:: Ursula K. Le Guin
评分:: 5
阅读状态:: 已读
```

字段可用来记录局部信息。若字段是整篇笔记的主要属性，通常放入 frontmatter 更直观。

# DQL 查询块

Dataview Query Language（DQL）通过 `LIST`、`TABLE`、`TASK` 等命令输出结果。查询块的第一行必须是 `dataview`：

```dataview
LIST
FROM "Books"
```

`FROM` 可按文件夹、标签或文件链接指定查询范围。常见来源写法：

```dataview
LIST FROM "Books"
LIST FROM #reading
LIST FROM "Books" AND #favorite
```

# 常用查询示例

## 列出笔记

```dataview
LIST
FROM "Books"
WHERE read = true
SORT file.name ASC
```

`WHERE` 筛选条件，`SORT` 排序；`ASC` 是升序，`DESC` 是降序。

## 生成表格

```dataview
TABLE author AS "作者", rating AS "评分", read AS "已读"
FROM "Books"
WHERE rating >= 4
SORT rating DESC
```

`TABLE` 后列出要展示的字段。常见文件信息有 `file.name`、`file.path`、`file.ctime` 和 `file.mtime`；frontmatter 中的自定义属性可直接按属性名引用。

## 分组展示

```dataview
TABLE rows.author AS "作者", rows.rating AS "评分"
FROM "Books"
GROUP BY read
```

`GROUP BY` 按某字段分组，分组结果可以用 `rows` 访问。具体显示字段可按自己的元数据结构调整。

## 查询任务

```dataview
TASK
FROM "Projects"
WHERE !completed
SORT file.name ASC
```

`TASK` 查询 Markdown 任务项。 `WHERE !completed` 只显示未完成任务。

# 内联查询

在正文中用单反引号插入表达式，适合显示简短的动态值：

```markdown
当前笔记：`= this.file.name`
```

`this` 表示当前笔记。内联表达式适合显示日期、属性或文件信息，不适合代替复杂表格查询。

# Dataview 的查询方式

- **DQL**：用 `dataview` 代码块编写，适合列表、表格、任务和分组等常规查询。
- **内联表达式**：在正文中显示一个动态值。
- **DataviewJS**：用 `dataviewjs` 代码块调用 JavaScript API，适合 DQL 难以表达的复杂展示。
- **内联 JavaScript 表达式**：用 `$= ...` 在正文中运行 JavaScript 并显示结果。

常规查询优先用 DQL。JavaScript 查询能力更强，也需要更多代码和维护。

# DataviewJS 安全提醒

DataviewJS 与普通 DQL 的安全边界不同。JavaScript 查询拥有插件级别的权限，理论上可以创建、修改或删除文件，也可以发起网络请求。只运行自己编写或已理解、来源可信的 JavaScript 查询；不要随意复制运行陌生脚本。

# 常见问题

## 查询结果为空

检查查询范围、文件夹名称和标签是否写对；确认笔记属性位于 YAML 分隔线内，冒号、缩进和数据类型格式正确；再确认插件已启用且索引完成。

## 属性无法筛选或排序

检查属性名拼写是否一致，以及不同笔记中该字段的值类型是否统一。例如数字 `5` 与字符串 `"5"` 并不总能按相同方式比较。

## 标签来源怎么写？

可用 `FROM #tag` 查询带有该标签的笔记。frontmatter 的 `tags` 属性也可作为标签数据，但应保持标签写法一致。

## 文件改动后结果没更新

确认笔记已保存、Dataview 索引没有排除该目录。必要时查看插件设置或重载 Obsidian，再检查查询是否有语法错误。
