---
summary:
tags:
created: 2026-12-02
updated: 2026-12-02
掌握:
复习时间: 2026-12-02
---
相关网址：
[Redis持久化机制详解 | JavaGuide](https://javaguide.cn/database/redis/redis-persistence.html#%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86)
[为什么AOF重写能够压缩文件大小 - DeepSeek](https://chat.deepseek.com/a/chat/s/8d98fd42-9dc0-4e71-9d5c-718712f07306)
相关笔记：


---

# Redis支持持久化操作
## 1.快照
Redis可以通过创建快照获得存储在内存里面的数据某个时间点的副本
快照持久化是Redis的默认持久化方式
### RDB创建快照会阻塞主线程吗？
save是同步保存操作，会阻塞。bgsave会fork子进程，子进程执行
### fork性能开销
bgsave在子进程中执行但fork操作是阻塞的，会带来额外的内存开销
根据数据集的大小，fork的延迟、额外内存占用等都要考虑到，并且他们的风险等级是不同的。
RDB持久化还是AOF持久化都要考虑到fork的性能开销
### COW机制
fork后，子进程共享父进程内存页。父进程或子进程修改内存页的时候内核会复制该页。大数据集+高写负载会导致大量页面复制，影响性能。
