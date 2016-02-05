Dagger2的演进历程略过不表，这里仅从[这篇博文](https://blog.gouline.net/2015/05/04/dagger-2-even-sharper-less-square/)里抽一些最基本的解说，然后简略回顾下qualitymatters工程使用Dagger2的情况．在基本了解Dagger2的使用后，可以考虑来自大谷歌的视频演说，和官方文档．

* [官方文档](http://google.github.io/dagger/)
* [Youtube视频](https://www.youtube.com/watch?v=oK_XtfXPkqw) Dagger2 - 依赖注入的新世界

App一个简单的场景是这样的，①在主界面MainActivity启动后，需要读取用户上次离开这个界面的时间．②当用户按下BACK键，退出这个界面前，需要保存时间戳．

保存和读取的这个时间值，在安卓的世界里可以有很多种实现方式：读写sqlite数据库，读写本地私有文件，读写系统提供的SharedPreference，甚至可以调用REST api读取/保存到远程服务器．为简单起见，我们选用SharedPreference．至此，我们便有了这两个类和对象：

* 依赖主MainActivity
* 可依赖的SharedPreference

不使用任何DI框架，我们可以①在MainAcitivity声明SharedPreference类型的成员　②在onCreate函数里new出SharedPreference实例对象　③从SharedPreference对象读值或者在退出时向对象写入值．实现良好．

有一千一万个理由继续这么写代码，不为任何DI框架所动．而使用Dagger2的方式来写这段程序的理由也可以很简单：爱觉不累．很多时候框架或者库，乃至任一种方法论，深究下去，到后面都如同放大镜般，好多人看来都有点小题大作的赶脚，有点心生畏惧：＂用好了固然不错，用不好的话，怕是要被虐出翔来＂，或者怕被少数需要培训提高的成员没用好，把工程搞成翔，很多团队leader/manager统统选择了明智的临渊羡鱼．

无论后面会不会退而结网，就让我们先临临渊，看看有没有鱼可羡吧．按照我目前对Dagger2和DI较为肤浅的理解，框架先给上面的MainActivity和SharedPreferece两个明确的身份定位：Inject target和injectable dependency.前者依赖后者，持有对后者的引用；后者被前者依赖，是前者的一个依赖项，他们俩在一起产生了依赖关系．DI框架一个主要的任务就是解耦合，让有依赖关系的两个类对象尽可能独立开来，为应对设计变化，进行测试，都有深远的意义．

MainActivity现在直接实例化并持有SharePreference，如果实例化工作放在MainActivity之外，甚至由Dagger2之类的框架，在MainActivity运行时准备好，那么这种依赖关系就弱了很多，甚至可以指定在编译测试版本，调试版本，发布版本实例化不同的SharedPreference实例对象．

为了达到这样的效果，DI需要做些额外的框架的事:

* 定义Module, 实例化被依赖项对象
* 定义Component，指定要关联的Module名，同时声明函数供将要依赖该Module的宿主(如MainActivity)稍后调用，进行注入．
* 定义Component容器，在这里new出Module的实例，并作为参数提供给要new出来的Component实例，保存下来，供依赖主（MainActivity)稍后访问Component对象，进行注入．简单起见可以放在Application类里．
* 依赖主(MainActivity)声明所依赖的依赖项，并从Component容器获得Component对象，进而调用注入方法，把自己和Module关联在同一个Component里．

此后，调用Module里实例化被依赖项SharedPreference的任务，就完全有Dagger2去干了．

有两种情况需要讨论下，相应的修改已完成目标

* 当需要多个SharedPreference实例，以供不同的用途时． Module里用@Name(xxx)提供多个实例，依赖主(如MainActivity)声明是相应用同样的@Name(xxx)声明实例．
* 当有时候并不一定会需要SharedPreference的实例，在代码路径被执行出发时才需要，若用户操作不触发，完全不需要．在依赖宿主（MainActivity)声明依赖时，使用@Inject Lazy<SharedPreference> mPref; 访问时mPref.get().edit().xxxx (这看起来是不是很像弱引用WeakReference的用法？)

那么Dagger2有没有什么瑕疵呢？自己看博文列了两个．那用不用呢？也看博文说了，瑕不掩瑜，说用就用．^_^