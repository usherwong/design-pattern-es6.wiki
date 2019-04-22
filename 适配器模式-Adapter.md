# 定义
适配器模式的作用是解决两个对象间的接口不兼容的问题。使用适配器模式之后，原本由于接口不兼容而不能工作的两个对象可以一起工作。

# 应用场景举例
## 例子：去香港旅游，大陆插头想要在香港插线板可用
> 说明：
- 源角色（Adaptee）：大陆的电器插头
- 目标角色（Target）: 港式的电器插头
- 适配器角色（Adapter）: 转换器，把大陆插头转换为支持香港插头方法

代码见[这里](https://github.com/usherwong/design-pattern-es6/blob/master/src/Adapter.js)