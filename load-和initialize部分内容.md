日期：2018-03-31
# 关于load 和 initialize
参考内容：
Effective Objective-C 2.0编写高质量 iOS 与OSX代码的52个有效方法第51条

相关的内容
* [class_initialize](https://opensource.apple.com/source/objc4/objc4-208/runtime/objc-class.m.auto.html)
* [_objc_call_loads_for_image](https://opensource.apple.com/source/objc4/objc4-208/runtime/objc-runtime.m.auto.html)
* [深入剖析 iOS 编译 Clang / LLVM](http://www.starming.com/2017/03/01/deeply-analyse-llvm/)
* [NSObject的load和initialize方法](http://www.cocoachina.com/ios/20161012/17732.html)
* [细说OC中的load和initialize方法](http://ios.jobbole.com/84088/)
* [iOS Block源码分析系列（一）————2分钟明白Block究竟是什么？](https://blog.csdn.net/deft_mkjing/article/details/53143076)

个人理解：
* 使用方面：使用initialize方法
  * 更多使用内容
    * 目前我用的有在initialize方法中写定导航栏 和TabBar的背景色 背景图片等相关的内容 书上有提到单例中可以使用initialize方法写一些首次使用前的相关操作
相关内容：
* 调用次数：load 和 initialize 都是调用一次
* 调用时机：
  * 从测试上来看加载顺序上来说 load方法要早于initialize方法
  * load方法是应用一启动 不管有没有调用相关的类 就开始调用load方法了 所以这可能也是书上说她处于脆弱状态的原因吧
  * initialize 方法只有在被实例化相关类的时候被调用
* 测试来看她们都是正常的继承
  * 如果是子类先调用父类的方法再执行自己的实现的方法
  * 如果是子类没实现相关方法 会执行父类相关方法
  * load方法执行顺序 父类 -> 子类 -> 分类 
    * 其实load方法貌似又不能用正常的继承来讨论 因为load方法是只要是应用一启动 load方法就会调用
  * initialize 执行顺序 父类 -> 子类