# 定义

运用共享技术有效地支持大量细粒度对象的复用。系统只使用少量的对象，而这些对象都很相似，状态变化很小，可以实现对象的多次复用。由于享元模式要求能够共享的对象必须是细粒度对象，因此它又称为轻量级模式，它是一种对象结构型模式。
![Flyweight pattern](https://design-patterns.readthedocs.io/zh_CN/latest/_images/Flyweight.jpg)

# 角色

- Flyweight: 抽象享元类
- ConcreteFlyweight: 具体享元类
- UnsharedConcreteFlyweight: 非共享具体享元类
- FlyweightFactory: 享元工厂类

# 经典场景

- 事件委托
- iPhone生产线制造iPhone[代码](https://github.com/usherwong/design-pattern-es6/blob/master/src/Flyweight.js)

# 占用内存对比

![diff Flyweight](https://github.com/usherwong/design-pattern-es6/blob/master/assets/diff.png?raw=true)