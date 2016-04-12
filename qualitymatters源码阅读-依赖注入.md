* Dagger2使用的依赖关系
* DeveloperSettings的实现

# 从QualityMattersApp类开始
* Component - `ApplicationComponent`
* Model - `AnalyticsModel`和`Lazy<DeveloperSettingsModel>`注入

## Component - `ApplicationComponent`
Dagger2依赖相关的类都组织在ApplicationComponent这里，派生自Application的QualityMattersApp类保存它的一个私有对象applicationComponent。应用其他地方代码需要的时候可以调用静态方法QualityMattersApp.get(Context context)，传入上下文，可得到返回的QualityMattersApp对象，再调用该对象的applicationComponent()方法，就能🉐到这个保存的ApplicationComponent对象。

私有ApplicationComponent成员对象的初始化工作是在onCreate里，调用函数prepareApplicationComponent构造出它的builder对象，调用builder对象的build()方法即可。构造builder对象的时，新生成ApplicationModule对象（传入Application对象）和ApiModule对象（传入api的url）并指定给该对象。
    _`@NonNull`_
    _`protected DaggerApplicationComponent.Builder prepareApplicationComponent() {`_
        _`return DaggerApplicationComponent.builder()`_
                _`.applicationModule(new ApplicationModule(this))`_
                _`// This url may be changed dynamically for tests! See ChangeableBaseUrl.`_
                _`.apiModule(new ApiModule("https://raw.githubusercontent.com/artem-zinnatullin/qualitymatters/master/rest_api/"));`_
    _`}`_

QualityMattersApp在onCreate函数里准备好ApplicationComponent对象后，马上调用inject(this)把自己注进去。(另一个调用ApplicationComponent.inject注入对象的地方是MainActivity的onCreate里，`QualityMattersApp.get(this).applicationComponent().inject(this);`



## Model - `AnalyticsModel`和`Lazy<DeveloperSettingsModel>`,`Lazy<DevMetricsProxy>`注入
通过`@Inject`声明的成员变量，Dagger2去找`AnalyticsModel`和`DeveloperSettingsModel`,`DevMetricsProxy`的类声明. 结合[Dagger2学习笔记](http://blog.csdn.net/handsome_926/article/details/50195165)的说法“@Inject声明的成员依赖项，Dagger2会试图满足依赖：查找Module类的provideXxxxXxxx方法提供依赖需要的对象实例，或者执行对应的类型里有@Inject标示的构造函数生成要依赖的对象实例，或者最后执行类型的默认构造函数来生成所依赖的对象实例。”

AnalyticsModel类型的依赖对象，在ModelsModule类里的provideAnalyticsModel方法实例化，入参是Application实例，实例对象类型为派生自AnalyticsModel的YandexAppMetricaAnalytics。

DeveloperSettingsModel类型的依赖对象，DeveloperSettingsModule类的provideDeveloperSettingsModel方法返回该实例，入参(debug build)是DeveloperSettingsModelImpl类型的对象，该类型派生自DeveloperSettingsModel，重载apply函数，完成debug版本下开发者设置各种功能。而release版本也提供DeveloperSettingsModule，它的provideDeveloperSettingsModel返回另一个DeveloperSettingsModel的派生类，重载函数apply什么也不需要做。

DevMetricsProxy类型的依赖对象，同样在DeveloperSettingsModule类的provideDevMetricsProxy方法返回实例，入参是Application对象，该方法(debug build)以Application实例为构造函数的参数，新建类型为派生自DevMetricsProxy的DevMetricsProxyImpl的对象。在release版本提供的DeveloperSettingsModule的provideDevMetricsProxy方法返回另一个DevMetricsProxy的派生类，该类重载的实现函数什么也不需要做。

AnalyticsModel类型的依赖和两外两个声明为Lazy的依赖略有差别，Dagger2在解析依赖的时候，AnalyticsModel的对象即刻实例化出来，而另外两个Lazy对象要到他们的函数get第一次被调用时实例化。在onCreate函数里，可以看到analyticsModel.init()函数直接被调用，而另俩的apply函数都是在BuildConfig.DEBUG为true的条件下，先调用.get()后再调用apply()。