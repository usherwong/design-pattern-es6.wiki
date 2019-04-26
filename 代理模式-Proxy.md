# 定义

为其他对象提供一种代理以控制对这个对象的访问。在某些情况下，一个对象不适合或者不能直接引用另一个对象，而代理对象可以在客户端和目标对象之间起到中介的作用。

# 详细描述

> 在某些情况下，一个客户不想或者不能直接引用一个对 象，此时可以通过一个称之为“代理”的第三者来实现 间接引用。代理对象可以在客户端和目标对象之间起到 中介的作用，并且可以通过代理对象去掉客户不能看到 的内容和服务或者添加客户需要的额外服务。

> 通过引入一个新的对象（如小图片和远程代理 对象）来实现对真实对象的操作或者将新的对 象作为真实对象的一个替身，这种实现机制即 为代理模式，通过引入代理对象来间接访问一 个对象，这就是代理模式的模式动机。

> 引用自https://design-patterns.readthedocs.io/zh_CN/latest/structural_patterns/proxy.html

# 角色

- Subject: 抽象主题角色
- Proxy: 代理主题角色
- RealSubject: 真实主题角色

![Proxy pattern](https://design-patterns.readthedocs.io/zh_CN/latest/_images/Proxy.jpg)

# 和Adapter模式的对比

他们放在一起有很强的相似性，可以看具体例子对比。但目的是不一样的，Adapter适配器模式目的是对源接口的适配，Proxy模式是对源接口的过滤及处理；

# 举例

图书馆有很多类别的书，包括历史，科技，和不对外的禁书。内部查阅都可以查，外部查阅就只能查到历史，科技的书目。对外的查阅就用Proxy实现。对于图书管理员查询可以用内部对象方法查询，对于客户只能用代理对象方法查询
[代码](https://github.com/usherwong/design-pattern-es6/blob/master/src/Proxy.js)

# 此外

ES6提供了Proxy修改默认行为的元编程方式。具体见[阮大大ES6入门-Proxy](http://es6.ruanyifeng.com/#docs/proxy)



