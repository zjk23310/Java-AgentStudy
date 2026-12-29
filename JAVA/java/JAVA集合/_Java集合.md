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


- ArrayList可以添加null值吗？→可以，ArrayList允许存放 null 值。但是不推荐
- ArrayList和LinkedList区别→1.都不是线程安全的2.底层一个是数组一个是双向链表3.arrayList插入受元素位置印象，linkedList不受4.arrayList支持随机访问5.ArrayList的空间浪费在于列表结尾会预留空间，LinkedList体现在每个元素都要消费更大的空间
- 介绍一下ArrayList扩容的机制→arrayList在创建的时候是一个空数组，当第一次添加元素的时候会触发扩容，通过扩容算法，会把扩容的容量变为10.之后存放元素的时候不超过容量不会扩容，当再次到扩容时机的时候（也就是数组的容量已经是10）会把数组的容量扩容为原来的1.5倍，以此类推。如果扩容之后的容量大于最大容量会手动设置扩容容量。如果一次添加很多元素的时候推荐使用ensureCapacity，这样可以避免在添加元素的时候反复扩容，但是它对应性能的提升还是比较少的。
- LinkedList
- # HashMap
- hashMap的key如何计算hash值的→HashMap 首先调用键对象的 hashCode() 获得原始哈希值，然后将该值进行扰动计算以降低冲突，具体做法是：
    ```java
    int h = key.hashCode(); int hash = h ^ (h >>> 16);
    ```
- 最终使用这个 hash 值再取模（或位运算）定位到桶位。
- HashMap之前和现在都是如何实现的？→1.7之前是使用数组加链表，现在使用数组、链表、红黑树
- loadFactor和threshold有啥区别→LoadFactor 是哈希表在扩容前允许的最大装填比（默认 0.75），而 threshold 是实际触发扩容的元素数量上限，等于当前容量乘以 loadFactor。两者关系：threshold = capacity × loadFactor。
- hashmap的四种构造方法→HashMap()、HashMap(int 初始容量)、HashMap(int 初始容量, float 负载因子)、HashMap(Map\<? extends K, ? extends V> m)
- putVal的逻辑是什么→在 HashMap 中，`putVal` 的核心逻辑是： 1. 根据键的 hashCode 计算哈希值并定位到相应的桶（bucket）。 2. 若该桶为空，则创建一个新的节点 (Node) 并插入；若不为空，则遍历该桶内的链表或红黑树： - 若找到键相同的节点，则用新值替换旧值（返回旧值）。 - 若未找到，则在链表末尾或树的适当位置插入新节点。 3. 插入后检查是否需要扩容：当元素数量超过阈值 (load factor × capacity) 时，重新哈希所有节点并扩大容量。
- hashMap的resize的逻辑是什么→resize首先会判断容量是否已经最大，如果没有最大就扩容为原来的两倍。之后对原来桶中的数据进行迁移，首先需要考虑到桶中元素是否为单独节点，如果为单独节点只需要考虑移动到新节点就好，如果是树或者链表则把所有节点放入对应位置。这里还是有必要理解hashMap源码中的do-while部分逻辑的
- # ConcurrentHashMap
- ConcurrentHashMap在1.7之前和1.8之后的实现有什么不同→在 JDK 1.7 及以前，ConcurrentHashMap 采用 **分段锁（Segment）** 机制：内部维护一个 Segment 数组，每个 Segment 包含自己的哈希表和锁，访问不同 Segment 时可以并发。 在 JDK 1.8 及以后，ConcurrentHashMap 改为 **基于 CAS 的无锁分段**：内部仅有一个 Node 数组，使用 `synchronized` 锁定链表的头节点并配合 `volatile`、`CAS` 实现细粒度同步；当链表过长时会转为红黑树（TreeBin），进一步提高并发性能。
    - 这里介绍一下Segment分段锁，把一个大的ConcurrentHashMap分成多个区域，每个区域配一把锁