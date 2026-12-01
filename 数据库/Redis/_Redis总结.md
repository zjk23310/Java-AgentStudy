---
summary:
tags:
created:
updated:
掌握:
复习时间:
---
相关网址：

相关笔记：


---
# Redis相关

# Redis为何这么快

# 为什么使用Redis
# Redis的应用
redis除了缓存之外还能够做以下内容：
## 1.分布式锁
如果想要了解可以查看[[如何使用Redis实现分布式锁]]
## 2.限流
## 3.消息队列
如果业务简单、量比较小Redis Stream很好，它还可以省去维护MQ的成本，如果要求成熟的MQ则要有其他选择
## 4.延时队列

## 5.分布式Session
## 6.复杂业务场景
（如使用bitmap统计活跃用户、通过sorted set维护排行榜、hyperloglog统计uv、pv）
# Redis数据类型
