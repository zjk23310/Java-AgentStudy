---
summary:
tags:
created:
updated:
掌握:
复习时间:
---
相关网址：
[如何基于Redis实现延时任务？ | JavaGuide](https://javaguide.cn/database/redis/redis-delayed-task.html)
相关笔记：


---
基于Redis实现延时任务可行方案有：
1.Redis过期事件监听
2.Redisson内置的延时队列
# 过期事件监听的原理
Redis2.0引入了发布订阅模型。其中有一个channel的概念，类似消息队列中的topic
发布者通过publish发送消息到channel，订阅者通过subscribe订阅关心的channel

Redis 中有很多默认的 channel，这些 channel 是由 Redis 本身向它们发送消息的，而不是我们自己编写的代码。其中，`__keyevent@0__:expired` 就是一个默认的 channel，负责监听 key 的过期事件。也就是说，当一个 key 过期之后，Redis 会发布一个 key 过期的事件到`__keyevent@<db>__:expired`这个 channel 中。
我们只需要监听这个 channel，就可以拿到过期的 key 的消息，进而实现了延时任务功能。这个功能被 Redis 官方称为 **keyspace notifications** ，作用是实时监控 Redis 键和值的变化

## 缺陷
### 1.时效性
我们知道key的删除并不是过期立即删除，Redis删除key的方式有两种
1.惰性删除
2.定期删除
定期删除对内存友好，惰性删除对cpu友好。会存在虽然时效性已经过了但是key没有被删除的情况
### 2.丢消息
Redis的发布者将消息发送到channel中，如果没有订阅者就意味着这个消息不会被所有人处理，而且发布者也不会再次发送，这样就会导致这个消息的丢失
### 3.多服务实例下消息重复消费
Redis只有广播模式，所以在多个实例的情况下可能会出现对于同一消息重复消费的问题

# 使用延迟队列
借助Redission内置的延时队列RDelayedQueue
Redisson 的延迟队列 RDelayedQueue 是基于 Redis 的 SortedSet 来实现的。SortedSet 是一个有序集合，其中的每个元素都可以设置一个分数，代表该元素的权重。Redisson 利用这一特性，将需要延迟执行的任务插入到 SortedSet 中，并给它们设置相应的过期时间作为分数。
Redisson 定期使用 `zrangebyscore` 命令扫描 SortedSet 中过期的元素，然后将这些过期元素从 SortedSet 中移除，并将它们加入到就绪消息列表中。就绪消息列表是一个阻塞队列，有消息进入就会被消费者监听到。这样做可以避免消费者对整个 SortedSet 进行轮询，提高了执行效率。
相比于 Redis 过期事件监听实现延时任务功能，这种方式具备下面这些优势：
1. **减少了丢消息的可能**：DelayedQueue 中的消息会被持久化，即使 Redis 宕机了，根据持久化机制，也只可能丢失一点消息，影响不大。当然了，你也可以使用扫描数据库的方法作为补偿机制。
2. **消息不存在重复消费问题**：每个客户端都是从同一个目标队列中获取任务的，不存在重复消费的问题。
跟 Redisson 内置的延时队列相比，消息队列可以通过保障消息消费的可靠性、控制消息生产者和消费者的数量等手段来实现更高的吞吐量和更强的可靠性，实际项目中首选使用消息队列的延时消息这种方案。