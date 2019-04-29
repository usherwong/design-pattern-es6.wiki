# 定义

> In software engineering, the composite pattern is a partitioning design pattern. The composite pattern describes a group of objects that is treated the same way as a single instance of the same type of object. The intent of a composite is to "compose" objects into tree structures to represent part-whole hierarchies. from Wikipedia.

组合模式又叫部分-整体模式，它将所有对象组合成树形结构。使得用户只需要操作最上层的接口，就可以对所有成员做相同的操作。

# 图例

![composite pattern](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Composite_UML_class_diagram_%28fixed%29.svg/600px-Composite_UML_class_diagram_%28fixed%29.svg.png)

# 角色

- Component抽象构件角色
定义参加组合对象的共有方法和属性，可以定义一些默认的行为或属性。


- Leaf叶子构件
Leaf叶子构件叶子对象，其下再也没有其他的分支，也就是遍历的最小单位。


- Composite树枝构件
树枝对象，它的作用是组合树枝节点和叶子节点形成一个树形结构。组合模式的重点就在树枝构件。

# 举例说明

`jQuery的$('.className').addClass('xxx').removeClass('xxx')`

这句简单的代码就是获取class包含className的元素，然后进行addClass和removeClass处理，其中不论$(“.className”)是一个元素，还是多个元素，最终都是通过统一的addClass和removeClass接口进行调用。

# 使用场景

- 只要是树形结构或者只要是要体现局部和整体的关系的时候，而且这种关系还可能比较深，就要考虑一下组合模式。

- 从一个整体中能够独立出部分模块或功能的场景。

- 维护和展示部分-整体关系的场景。


# ES6再举一个例子

携程网，既可以创建机票订单，也可以创建酒店订单也可以一起下单。[点击看代码](https://github.com/usherwong/design-pattern-es6/blob/master/src/Composite.js)

# 解决的问题

主要解决的是单一对象和组合对象在使用方式上的一致性问题。如果对象具有明显的层次结构并且想要统一地使用它们，这就非常适合使用组合模式。
