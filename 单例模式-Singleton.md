# 定义

单例模式，也叫单子模式，是一种常用的软件设计模式。 在应用这个模式时，单例对象的类必须保证只有一个实例存在。 许多时候整个系统只需要拥有一个的全局对象，这样有利于我们协调系统整体的行为。

# 举例

单例模式比较简单,这里举例两个：
1. 通用的单例例子，[这里](https://github.com/usherwong/design-pattern-es6/blob/master/src/Singleton.js)
2. localStorage实现的缓存，实现最大缓存5M，超过5M按照日期删掉最早的纪录，更新缓存。[这里](https://github.com/usherwong/design-pattern-es6/blob/master/src/Singleton.js)
3. redux的Store