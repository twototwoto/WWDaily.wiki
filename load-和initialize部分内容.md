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
* 使用方面：使用initialize方法 不要调用执行太多操作
    * 目前我用的有在initialize方法中写定导航栏 和TabBar的背景色 背景图片等相关的内容 书上有提到单例中可以使用initialize方法写一些首次使用前的相关操作

相关内容：
* 调用次数：每个类中的load 和 initialize 都是调用一次 我要表达的意思是每个类都是对load 和 initialize发送一次消息
* 调用时机：运行期系统调用的 不要代码调用
  * 在子类和父类都实现了initialize和load方法的情况下 
    * 应用一启动 不管有没有调用相关的类 就开始调用了
    * 从测试上来看加载顺序上来说 initialize方法要早于load方法 
  * 如果子类或者父类包括分类都没有实现load方法
    * 在没有实例化相关类的时候 initialize方法是不会被调用的 书上提到load方法执行时 运行期正处于脆弱状态
    * 测试情景是：Xcode9.2 iPhone6 EOCSubClass 继承自 EOCBaseClass <br/>
+[EOCBaseClass initialize] [Line 17] EOCBaseClass <br/>
+[EOCBaseClass load] [Line 13] EOCBaseClass <br/>
+[EOCSubClass initialize] [Line 17] EOCSubClass <br/>
+[EOCSubClass load] [Line 13] EOCSubClass <br/>
+[NSObject(WWAdd) load] [Line 13] NSObject <br/>
    * 在EOCSubClass 和 EOCBaseClass 都没有实现load的情况下 实例化EOCSubClass 的时候<br/>
+[EOCBaseClass initialize] [Line 17] EOCBaseClass<br/>
+[EOCSubClass initialize] [Line 17] EOCSubClass<br/>
    * 在EOCSubClass 没有实现initialize的时候 <br/>
+[EOCBaseClass initialize] [Line 17] EOCBaseClass <br/>
+[EOCBaseClass load] [Line 13] EOCBaseClass <br/>
+[EOCBaseClass initialize] [Line 17] EOCSubClass <br/>

* 测试来看她们都是正常的继承(其实load谈不上)
  * 如果是子类先调用父类的方法 再执行自己的实现的方法
  * 如果是子类没实现相关方法 父类方法先执行 会执行父类相关方法 然后子类发消息给父类 调用父类实现了的方法
  * load方法执行顺序 父类 -> 子类 -> 分类 
    * 其实load方法貌似又不能用正常的继承来讨论 因为load方法是只要是应用一启动 load方法就会调用
    * 而且子类没实现load方法的时候 只是父类正常调用load方法 子类没有发消息给父类的load方法
  * initialize 执行顺序 父类 -> 子类

在使用clang分析源码实现的时候 注意待分析的文件里边不要使用那些引入了UIKit.h头文件的 可以考虑使用继承自NSObject引入了Foundation.h或者 使用main.m引入了stdio.h这种头文件