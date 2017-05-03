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
一个observable 就是一个sequence ，它附带了一些增强的特性。其实最重要的特性就是 **asynchronous**

observable 制造出 事件 （event），这个制造的过程被称之为发射(emitting）。
这些事件可以是 值，比如 numbers ，或者自定义的实例对象，他们可以是识别了的手势，比如：tap


### 生命周期
next event ： observable emit 的一个element 
a---b---c---- ...-->

completed  ： emit 出去别人接盘后，不在emit了，就算terminated 了，之后就不能再emit了  
a---b---c ---| -->

error      :  是一种特殊的complete，发生之后也不能再emit了。 
a---- b ---X---

总之observable 发射 next 事件，事件中包裹了一些元素，他们一直进行着，直到发生 错误，或者任务完成。

查看源代码：[Event的定义](https://github.com/ReactiveX/RxSwift/blob/master/RxSwift/Event.swift) 

```
// Represents a sequence event.
///
/// Sequence grammar:
/// **next\* (error | completed)**
public enum Event<Element> {
    /// Next element is produced.
    case next(Element)  // 包含了 Element元素
    /// Sequence terminated with an error.
    case error(Swift.Error) // 不包含 Element元素，只包含错误信息
    /// Sequence completed successfully.
    case completed // 也不包含Element 元素
}

```

### 创建一个Observable

```
example(of: "just, of, from") {
    // 1 定义 一些整数常量，
    let one = 1
    let two = 2
    let three = 3
    // 2 创建一个整数类型的可观察序列， 用了just 方法
    let observable: Observable<Int> = Observable<Int>.just(one)
}
```
just 方法的作用是：其实就是说创建一个可观察序列，它只包含(just)了一个元素
just is a type method on Observable (Doubt) ----- just 是Observable
方法的一种，但是在Rx 中，method 被称作是operators（运算符？）

observable 只有字被订阅了的时候，才能发送事件


## 小结
写playground 的小 tips： 可以定义一个函数隔离命名域

```
public func example(of description: String, action: () -> Void) {
  print("\n--- Example of:", description, "---")
  action()
}

```

## 文章中的伏笔
Note: If you have code completion suggestions turned on in Xcode preferences, you may be asked for handlers for the other events. Ignore these for now.

But what use is an empty observable? Well, they’re handy when you want to return an observable that immediately terminates, or intentionally has zero values.
 
Infinite duration   ---- hang on until the Challenges section


There’s actually a better place, than in the onNext handler, to put code that transforms the emitted element . You’ll learn about that in Chapter 7, “Transforming Operators.”


