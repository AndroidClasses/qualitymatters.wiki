工程目录结构

* app/ 应用程序app工程源码，资源,签名文件
* code_quality_tools/ 静态代码质量工具的配置文件, checkstyle, finbug和pmd的配置xml，还有jacoco.gradle
* rest_api/ 远程服务器相关的资源图片和列表元素的json内容
* site/ 工程README用到的插图．
* build.gradle
* settings.gradle　工程的设置脚本，
* ci.sh 持续集成的启动shell脚本

gradle是一个自动化构建工具，如之前的ant, maven等，要深刻用好这个工具，要去了解它能做什么，是怎么做的，了解它背后所使用的语言groovy相当必要．这篇[深入理解Android之gradle](http://wenku.baidu.com/link?url=pvwDrgcQWACaES0mVeNCXvQelVMND7VKGwdePv7IXN2iZuaJoDcAiYQmCDP-jRGpn3-XXR8zY9f6KknvItFzK930uMUJPcyocu_YDI7Lln7)可以作为扫盲之帖．苹果梨都吃过么，看着苹果的样，吃着梨的味，groovy则是具备了脚本语言的形，带着java的芯．

* 原文安装groovy的命令已经失效，请访问groovy官网，使用新的安装命令
* 既然是一门语言，我们就可以主动去抓取一些基本的语法规则：变量和函数的声明，调用，数据类型及变量和函数的静态／动态类型，一行语句的格式与结束（话说表示范围的数据类型Range很有新意）
* Groovy底下是和Java一样的动态语言，经常查看[SDK文档](http://www.groovy-lang.org/api.html)在所难免
* 成员变量的getter和setter竟然还有潜规则，哈哈，好欢乐．
* 闭包Closure这种数据类型蛮有意思，可有参数，以及完成某些工作的代码，很像C++的函数指针，和响应式变成里combine类操作符也有异曲同工之妙．闭包Closure常被作为调用函数时的参数传递，groovy函数调用还可以不写圆括号()，尤其在最后一个参数是Closure的时候，这一点在gradle的task定义里很普遍，会造成一定的阅读困难．这时的Closure很像好多语言里的回调．
* groovyc命令把groovy源文件编译成了java类文件，再用jd-gui工具从class文件反向编译出java源码，对理解groovy运行时行为甚有帮助．
* 导入其他包，变量作用域vs定义语句
* groovy在gradel常被用到的io文件操作，xml内容读取

回到gradle，我们可以只把他当一个打包编译工具，学习怎么配置，用好就行．也可能需要上升到编程语言框架，做更多智能工作．先看gradle的组件：

* Project: 待编译的工程
* Task队列: 一个工程构建过程由多个task组成，如Android apk编译：源码编译task，资源编译task, JNI编译task, Lint检查task, 打包task， 签名task...
* 插件Plugin:每个task的完成都需要在编译脚本里指定插件，由插件定义并执行任务

