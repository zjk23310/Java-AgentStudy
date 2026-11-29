---
summary:
tags:
created:
updated:
掌握:
复习时间:
---
相关网址：
[Java IO 设计模式总结 | JavaGuide](https://javaguide.cn/java/io/io-design-patterns.html)
[观察者模式解释 - DeepSeek](https://chat.deepseek.com/a/chat/s/f5b92b1e-99a1-4f21-8d33-85c6de56f666)
相关笔记：


---
装饰器模式、适配器模式、工厂模式、观察者模式
装饰器模式我觉得还是比较好理解的，就是使用了组合，来扩展一下原先流的功能。这样还能够保障之前流的功能不适用继承也能够理解，毕竟流本来就很多，如果一个一个继承反而不显示，但是把流作为参数，这样的话反而使用多态就更加清晰了
适配器模式主要是为了让接口不兼容而不能够交互的类可以一起工作。比如FutureTask类使用了适配器模式，`Executors` 的内部类 `RunnableAdapter` 实现属于适配器，用于将 `Runnable` 适配成 `Callable`。
工厂模式是为了创建对象，我在大二上学期的一门课的课程作业中在C++还 创建过对应的工厂呢
观察者模式:说实话，这个设计模式部分其实我不怎么理解，可以查看一下对应的连接，在相关网址那里。