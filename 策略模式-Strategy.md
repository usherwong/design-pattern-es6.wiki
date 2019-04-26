# 定义

定义一系列算法，将每一个算法封装起来，并让它们可以相互替换。策略模式让算法独立于使用它的客户而变化，也称为政策模式(Policy)

# 目的

将算法的使用与算法的实现分离开来。

# 角色[代码](xxxx)

- Context: 环境类
- Strategy: 抽象策略类
- ConcreteStrategy: 具体策略类

> 说明： 定义一个 Context 类，在 Context 类的构造函数中判断执行哪一个策略。ConcreteStrategy类继承 Strategy 类实现具体的策略

# 适用场景
- [表单校验](xxx)