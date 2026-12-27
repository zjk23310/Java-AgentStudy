# Flyway 介绍

## 1. Flyway 是什么

Flyway 是一个数据库版本迁移（Database Migration）工具。它把数据库结构和数据的变更写成脚本，并将这些脚本纳入代码版本控制，使数据库可以像应用程序代码一样进行演进。

在没有迁移工具时，开发人员通常需要手工记录“执行过哪些 SQL”，再在测试、预发布和生产环境中逐个执行。这种方式容易漏执行、重复执行，或者因为不同环境的数据库结构不一致而产生问题。Flyway 通过迁移脚本和数据库中的历史表记录执行状态，自动将数据库更新到目标版本。

Flyway 支持 MySQL、PostgreSQL、Oracle、SQL Server 等多种数据库，并可以通过命令行、Maven、Gradle、Java API 或 Spring Boot 集成。

## 2. 核心工作原理

Flyway 的基本流程如下：

1. 在约定的目录中扫描迁移脚本。
2. 解析脚本的版本号、描述和类型。
3. 读取数据库中的 `flyway_schema_history` 历史表。
4. 比较本地脚本与已经执行的迁移。
5. 按版本顺序执行尚未执行的迁移。
6. 成功后把版本、校验和、执行时间、执行人和执行结果写入历史表。

默认情况下，执行 `migrate` 时 Flyway 会自动创建历史表。该表不仅记录已经执行过哪些脚本，还会保存脚本的 checksum，用于发现已经执行的脚本是否被修改。

## 3. 迁移脚本类型

### 3.1 版本化迁移（Versioned Migration）

版本化迁移有唯一版本号，通常只执行一次，适合创建表、增加字段、建立索引、修改约束和数据修复等变更。

命名格式：

```text
V<版本号>__<描述>.sql
```

例如：

```text
V1__create_user_table.sql
V2__add_user_status.sql
V3_1__create_order_index.sql
```

其中 `V` 表示版本化迁移，两个下划线用于分隔版本号和描述。Flyway 会按照版本号排序执行 `V1`、`V2`、`V3_1` 等脚本。版本号一旦在共享环境执行，通常不应再修改原文件；后续变更应该新增一个更高版本的脚本。

### 3.2 可重复迁移（Repeatable Migration）

可重复迁移没有版本号，只要文件内容的 checksum 发生变化，Flyway 就会再次执行。它适合视图、存储过程、函数和其他需要整体重建的数据库对象。

命名格式：

```text
R__<描述>.sql
```

例如：

```text
R__refresh_user_view.sql
R__create_order_procedure.sql
```

在一次迁移过程中，Flyway 会先执行待执行的版本化迁移，再执行发生变化的可重复迁移。可重复迁移按描述排序，因此描述应保持清晰、稳定。

### 3.3 撤销迁移（Undo Migration）

撤销脚本可以描述如何撤销某个版本化迁移，命名形式通常为：

```text
U<版本号>__<描述>.sql
```

例如 `U2__remove_user_status.sql`。撤销迁移只适合明确支持回退的场景，不能替代生产环境的备份和恢复策略。很多数据库 DDL 不具备完整的事务回滚能力，执行失败后可能仍需要人工清理。

## 4. 目录结构与命名约定

Java 项目中常见的目录结构如下：

```text
src/
└── main/
    └── resources/
        └── db/
            └── migration/
                ├── V1__create_user_table.sql
                ├── V2__add_user_status.sql
                └── R__refresh_user_view.sql
```

常见约定：

- 迁移文件放在 `db/migration`，默认位置是 `classpath:db/migration`。
- 版本号必须唯一，不能出现两个相同版本的脚本。
- 描述使用英文、数字或下划线，避免使用会影响文件名解析的字符。
- 已经在测试或生产环境执行的版本化脚本不要修改；需要改动时新增迁移脚本。
- 一个迁移尽量只完成一个逻辑变更，并在提交代码时一起提交对应的迁移脚本。

## 5. 常用命令

Flyway 常用命令包括：

| 命令 | 作用 |
| --- | --- |
| `migrate` | 执行所有待执行的迁移，更新到最新版本 |
| `info` | 查看迁移的版本、状态、执行时间和描述 |
| `validate` | 校验本地迁移与历史记录是否一致，包括 checksum |
| `baseline` | 为一个已经存在但没有迁移历史的数据库建立基线 |
| `repair` | 修复历史表中的失败记录或重新对齐校验信息 |
| `clean` | 删除配置范围内的数据库对象，开发环境使用时要特别谨慎 |

一个简单的命令行示例：

```bash
flyway -url=jdbc:mysql://localhost:3306/demo \
       -user=root \
       -password=secret \
       -locations=filesystem:./sql \
       migrate
```

`validate` 发现 checksum 不一致时，优先确认脚本是否被意外修改。只有在变更确实经过评审、且历史记录需要同步的情况下才使用 `repair`；不要把 `repair` 当作修改已执行脚本的常规做法。

## 6. Spring Boot 集成

引入 Flyway 依赖后，Spring Boot 可以在应用启动时自动执行迁移。以 Maven 为例：

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
```

部分数据库还需要额外的数据库支持模块，具体依赖以使用的 Spring Boot 和 Flyway 版本文档为准。

常见配置如下：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: secret
  flyway:
    enabled: true
    locations: classpath:db/migration
    table: flyway_schema_history
    baseline-on-migrate: true
```

配置含义：

- `enabled`：是否启用 Flyway。
- `locations`：迁移脚本位置，可以配置多个位置。
- `table`：保存迁移历史的表名。
- `baseline-on-migrate`：面对已有数据库时是否自动建立基线。生产环境应谨慎开启，并明确基线版本和数据库现状。

应用启动时执行迁移会让数据库变更和应用发布绑定在一起，适合中小型服务或由应用负责数据库初始化的场景。大型系统也可以在 CI/CD 流程中单独执行 `validate` 和 `migrate`，再启动应用。

## 7. 新项目和已有数据库的使用方式

### 新项目

1. 创建第一个版本化脚本，例如 `V1__init_schema.sql`。
2. 把后续每次数据库变更分别写成 `V2`、`V3` 等新脚本。
3. 在本地、测试和生产环境使用同一套迁移文件。

新环境从空数据库开始按顺序执行全部脚本，最终得到最新结构。

### 已有数据库

已有数据库通常不能直接从 `V1` 开始执行，因为其中的表可能已经存在。一般做法是：

1. 根据现有数据库生成一个可重建当前结构的基线脚本。
2. 使用 `baseline` 或 `baseline-on-migrate` 将现有数据库标记到约定版本。
3. 从下一个版本开始编写新的迁移脚本。
4. 在新环境验证“基线 + 后续迁移”是否可以完整创建数据库。

基线版本必须与实际数据库结构相符，否则不同环境仍然会出现隐蔽差异。

## 8. 数据库变更的兼容发布

数据库迁移不仅要考虑数据库本身，还要考虑旧版本和新版本应用在发布过程中的共存。推荐采用向后兼容的变更顺序：

1. 先新增可选字段或新表。
2. 发布同时兼容旧结构和新结构的应用代码。
3. 回填数据并验证结果。
4. 再让应用切换到新字段或新表。
5. 在确认没有旧版本应用使用后，再删除旧字段。

例如给用户表增加 `nickname` 字段时，先执行 `ADD COLUMN` 并允许为空，再发布代码写入该字段，最后根据业务情况补充非空约束。不要在旧版本应用仍在线时直接删除它还会访问的字段。

## 9. 优点与局限

### 优点

- 迁移脚本可以进入 Git，与应用代码一起评审和发布。
- 通过历史表避免重复执行，并记录数据库变更轨迹。
- 支持多种数据库和多种执行方式，容易接入 CI/CD。
- 通过 checksum、`validate` 等机制发现脚本被修改或环境漂移。
- 约定简单，学习成本低，适合从小型项目逐步扩展到多环境部署。

### 局限

- Flyway 主要解决“按顺序执行数据库变更”的问题，不会自动为复杂业务设计安全的回滚方案。
- 某些数据库 DDL 会隐式提交，迁移失败时可能留下部分已执行的变更。
- 迁移脚本一旦在共享环境执行就不应随意修改，因此需要在提交前充分测试。
- 多个服务共享同一数据库时，需要明确谁负责迁移，以及不同服务之间的版本协调方式。
- `clean`、`repair`、撤销迁移等操作具有较高风险，生产环境应限制权限并做好备份。

## 10. 实践建议

- 将迁移脚本作为正式代码审查，检查锁表时间、数据量、索引影响和兼容性。
- 生产发布前先执行 `validate`，确认迁移文件与目标数据库历史一致。
- 大表加字段、建索引或回填数据时，评估执行时间、锁和资源占用，必要时拆成多个迁移阶段。
- 不要把数据库密码硬编码在脚本、配置文件或命令历史中，使用环境变量或密钥管理服务。
- 为迁移失败准备恢复方案，包括备份、人工修复步骤和重试策略。
- 在测试环境验证从空库创建和从现有库升级两条路径。

## 11. 总结

Flyway 的核心思想是：**把数据库变更写成有序、可追踪、可复现的迁移脚本，并由工具负责记录和执行。**

最常用的做法是使用 `V` 脚本管理一次性版本变更，使用 `R` 脚本管理可重复对象，利用 `flyway_schema_history` 记录执行状态，并在 CI/CD 中配合 `validate` 和 `migrate`。真正上线时，还需要结合数据库事务能力、锁表风险、应用兼容性以及备份恢复方案来设计迁移流程。

参考资料：

- [Flyway 官方文档](https://documentation.red-gate.com/flyway)
- [Flyway Migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations)
- [Flyway Schema History Table](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/flyway-schema-history-table)
