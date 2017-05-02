### 本章主要内容 
- 什么是observable的？
- observable 的生命周期
- 创建一个observable
- 订阅一个observable
- Disposing and terminating
- Creating observable factories
- Challenges

### 什么是observable
observable 是 Rx 的核心概念
你看到的“observable”，“observable sequence”， “sequence” 在Rx 中交替使用，其实它们指的都是一回事。
其他语言中可能有 stream ---流 ----的概念，但习惯上我们在RxSwift 中用sequence 来称呼

在RxSwift 中，或者一些sequence 相关的一些东西中，我们都为sequence。
一个observable 就是一个sequence ，它附带了一些增强的特性。其实最终要的特性就是 **asynchronous**

