---
summary:
tags:
created: 2026-12-03
updated: 2026-12-03
掌握:
复习时间: 2026-12-03
---
相关网址：
[LinkedList 源码分析 | JavaGuide](https://javaguide.cn/java/collection/linkedlist-source-code.html#linkedlist-%E7%AE%80%E4%BB%8B)
相关笔记：
[[迭代器]]

---
linkedList实际上并不在项目中常用，插入方法有两种，第一种是直接插入元素，会把元素放到链表尾部。第二种是有index和元素，这里会根据index获取index的节点，然后根据调整节点。
获取元素会可以获取first、last或者index的元素。都比较简单
删除元素有删除第一个元素、删除最后元素，删除首次出现元素的节点、删除index、删除所有元素
主要实现是unlink（node）这个方法，就是很经典的链表删除节点的方法，不过需要注意可能要重新设置first和last
使用for-each遍历元素，涉及到了java中的迭代器，相关内容可以查看迭代器