---
summary:
tags:
created: 2026-12-01
updated: 2026-12-01
掌握:
复习时间: 2026-12-01
---
相关网址：
[MySQL自增主键一定是连续的吗？ | JavaGuide](https://javaguide.cn/database/mysql/mysql-auto-increment-primary-key-continuous.html)
[自增ID申请耗时原因 - DeepSeek](https://chat.deepseek.com/a/chat/s/221b619c-0736-43d7-b8fb-13a62f029c58)
相关笔记：


---
自增主键让聚集索引尽量保持递增顺序插入，避免随机查询提升查询效率
# 自增值在什么情况下不连续呢
1.auto_increment_offset和auto_increment_increment。
如果我当前插入的ID小于当前自增值，自增值并不会改变。如当前自增ID为100，实际插入为90，则自增ID会改变，如果插入的ID变为110，自增ID会变成111吗？这就要考虑到步长这个参数了。比如步长为2，我的自增ID从90开始以步长累加，最后的结果是112。这样自增ID就不连续了。
除此之外就算步长为1，也会有各种情况导致自增键不连续

1.唯一键冲突
2.事务回滚的时候自增ID并不会进行回滚（这样做可以提升性能）
3.使用批量插入（采用批量申请ID也是为了提升速度）
上面给出的文章中对这些问题都有比较清楚的介绍可以去看，除此之外不知道是否有一个疑问：申请ID为什么会是一个耗时的操作呢？（可以自己询问一下AI）（与并发和写日志有关）
这里需要注意的一点是：自己手动携带ID和数据库自己插入相关行中的ID策略并不一样。我在[自增ID申请耗时原因 - DeepSeek](https://chat.deepseek.com/a/chat/s/221b619c-0736-43d7-b8fb-13a62f029c58)中也聊天分析了。