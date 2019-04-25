# 定义

这种模式用于顺序访问集合对象的元素，不需要知道集合对象的底层表示。

# 适用场景 

需要顺序访问一个组合内的多个对象的时候使用。设计模式举例[点此](https://github.com/usherwong/design-pattern-es6/blob/master/src/Iterator.js)
- for of 循环，代码点击[这里](https://github.com/usherwong/design-pattern-es6/blob/master/src/Symbol.Iterator.js)
- 解构赋值
- 扩展运算符
- yield
- ...

> 强烈推荐阅读[阮一峰老师的ES6 Iterator 和 for of 章节](http://es6.ruanyifeng.com/#docs/iterator)