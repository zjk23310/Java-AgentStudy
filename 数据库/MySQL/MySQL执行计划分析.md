---
summary:
tags:
created:
updated:
掌握:
复习时间:
---
相关网址：
[MySQL执行计划分析 | JavaGuide](https://javaguide.cn/database/mysql/mysql-query-execution-plan.html#%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92)
如果想要查看一些题目的话可以查看：[执行计划的一些题目](https://remnote.com/a/MySQL/6b30fd4526e5e7d341c3cbec)
相关笔记：


---
读懂SQL的执行计划时优化SQL的第一步
执行计划是一条SQL经过mySQL查询优化器优化后具体的执行方式。通过explain可以获取执行计划的相关信息。标准 explain 语句并不会真的去执行相关的语句，而是通过查询优化器对语句进行分析，找出最优的查询方案，并显示对应的信息。
`EXPLAIN FORMAT=JSON` 可以输出优化器的成本模型数据（`query_cost`），比表格形式更能反映各步骤的实际代价，在多表 JOIN 或子查询调优时尤为有用
```sql
mysql> EXPLAIN FORMAT=JSON SELECT * FROM users WHERE age = 25\G
*************************** 1. row ***************************
EXPLAIN: {
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "1.52"
    },
    "table": {
      "table_name": "users",
      "access_type": "ref",
      "key": "idx_age_score_name",
      "rows_examined_per_scan": 12,
      "filtered": "100.00",
      "using_index": true
    }
  }
}
```
# 读懂explain结果
## id
select标识符，表示每个select语句执行顺序。
id相同从上往下执行，id不同执行较大的，id为null则可能是合并结果之类的
## select_type
查询类型、主要区分普通查询、联合查询、子查询
## table
查询使用的表名，表名除了正常的表也可能是<unionM,N>之类的
## type
## possible_keys
## key
## key_len
## rows
## filtered
## Extra