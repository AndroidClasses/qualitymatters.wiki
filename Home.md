欢迎来到qualitymatters wiki!中文集注

## 安卓开发文化.文档.qualitymatters[英文原文](http://artemzin.com/blog/android-development-culture-the-document-qualitymatters/)

亲爱的读者，愿你是安卓开发者，或者即将成为之一。
Hello, dear reader, hope you are Android Developer, or you're going to be one.

安卓开发一直在NB和SB之间摇摆（七年了，痒啊）。绝大多数工程没有测试（单元测试，集成测试和功能测试）；编译和lint的警告基本被无视；代码就像有味道的意大利粉，如此等等。
Android Development is in trouble (for about 7 years). Most of the projects does not have tests (unit, integration, functional); compilation and lint warnings ignored; code is kind of smelling spaghetti (hopefully, reactive-spaghetti) and so on.

整个人都不好了的内幕：谷歌自安卓伊始就参与到这种开发文化中来。
Bad news: Google participated in such development culture right from the beginning of Android.

#perfmatters #qualitymatters

谷歌开搞[#perfmatters](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE)(需翻墙)蛮好的，但更重要点，急需上马的应该是[#qualitymatters](https://twitter.com/hashtag/qualitymatters)。
Yes, Google, #perfmatters, but #qualitymatters is something more important and should be done first.

缺乏良好代码质量等级的优化是一种早熟的优化，早熟的优化常常被看作万恶之源（虽偶有例外，但绝大多数情形下它是邪恶的）。
Optimization without a good level of code quality is a kind of premature optimization, premature optimization is also known as the root of all evil (not in all situations, but mostly it is evil).

好消息：业界良心公司如Square,SoundCloud,Twitter和一些开发者义士发表演讲和技术帖，力图让安卓开发变得更好些，太TM感谢他们了。同时，谷歌似乎也终于有所感动并对提高安卓应用的质量也来电了：在AndroidDevSummit和近期其他大会上，我们看到了一些关于测试的内容，力顶啊！
Good news: companies like Square, SoundCloud, Twitter and just some developers are trying to make Android Development better via giving talks and writing posts, many thanks to them. Also, looks like Google is finally interested in improving quality of Android apps: on AndroidDevSummit and other recent conferences we saw some content about testing, please keep it going!

也是到了给安卓开发护菊花的时候了。
It's time to fix Android Development.

## 安卓开发文化.文档.
Android Development Culture. The Document.

0. 有事早奏
0. Fail fast, fail early

为什么？－因为可以在产品送达用户手里之前抓住问题－我们应当这么做。本文档每一项都遵循这个原则。
Why? — Because if you can catch problems before shipping the product to the users — you should do that. 
Each item in this Document will follow this principle.

1. 拉取请求，代码审查和持续集成
1. Pull Requests, Code Review and Continuous Integration

项目开发应当使用版本控制系统。开发过程应该采用代码审查后拉请求（Pull Requests)，绝不直接推送往主线进任何东西。每次拉代码都触发项目在持续集成系统上的一次编译。编译应该可以重复执行，每个团队成员都能轻松编译整个项目。
Project development should be done under version control system. Development process should happen via Pull Requests (PRs) with code review, nothing should be pushed to the main development branch directly. Each PR should trigger a build of the project on the Continuous Integration (CI) system. Builds should be reproducible, each member of the team should be able to build the project easily.

有事早奏：若一次拉代码在持续集成系统编译不过，这部分代码要等到完全修复后才可能合并进来。
Fail early: If a build of a PR fails on the CI — PR should not be merged until fixed.

2. 代码质量
2. Code quality

代码应该S.O.L.I.D，或接近S.O.L.I.D。[SOLID参考](https://mmiika.wordpress.com/oo-design-principles/)。这境界完全取决于我们怎么去达到。它不仅和MVP/MVVM/MVC之类的架构模式有关，同样关乎应用每个部分的每一代码片段。优先写纯粹的函数和不可变的对象。
Your code should be SOLID, or near to SOLID. It's totally up to you how you'll achieve that. It's not only about MVP/MVVM/MVC/etc, but also about each piece of code in each part of your app. Prefer writing pure functions and immutable objects.

有事早奏：在写可维护代码的路上结伴而行，不苦逼地做个孤独的前行者，凝聚其他成员也写好的代码（跟他们聊，谈论文档，激励他们！）－通过一起审查代码来阻止烂代码。
Fail early: do not be the only developer in the project who writes maintainable code, make sure that others write good code too (talk to them, discuss this Document, motivate them!) — prevent bad code during the code review.

3. 静态代码／资源分析
3. Static Code/Resources Analysis

静态代码分析可以在发布产品之前发现代码的问题。同样，代码审查时也很有帮助。
Static code analysis allows you find issues in your code before you ship it to production. Also, it greatly helps on code review.

安卓Lint，FindBugs, PMD， SonarQube, FB Infer,等等。
Android Lint, FindBugs, PMD, SonarQube, FB Infer, etc.

有事早奏：在持续集成系统运行静态分析工具，并把他们发现警告（而非仅限于错误时）就中断编译示警。
Fail early: run static analyzers during the CI and configure them to fail the build if project has warnings (not only errors).

4. 单元测试
4. Unit tests

没错。测试。单元测试通常检查一些函数／对象工作正确。工程里的测试越多且代码覆盖越高－发布给用户的产品越好越稳定。实际上，很多很多低级错误引发的bug可以为单元测试发现，当然如果应用包含数据处理－单元测试将帮助我们确保代码工作正确。
Yes. Tests. Unit tests usually check that some function/object does its work correctly. The more tests and the greater code coverage you have in the project — the better and more stable product you ship to the users. In fact, most of the stupid bugs can be found via Unit tests, and of course if your app does some data processing — Unit tests will help you be sure that your code works correctly.

安卓工程单元测试的简要指南：
A short guide to Unit testing for Android projects:

优先考虑在JVM运行单元测试因为这比在设备／模拟器上运行要快太多太多。安卓的Gradle插件可以在JVM里运行单元测试。只需把测试实现在test/java_or_other_lang里。从IDE运行测试(右键点击test->run）或者从终端运行./gradlew test。在JVM中运行的单元测试如果使用了SDK的类就会抛出异常。要依赖SDK的安卓测试可以考虑使用Robolectric（谷歌官方已经推出Espresso，更推荐）。
JUnit提供了NB的Runner和很好的规则概念，但JUnit的断言略显SB，想用好的的可以考虑AssertJ, Truth之类的，然后在JUnit（或TestNG/Spock等)中运行。
如果需要使用模拟对象来进行检查－可以用Mockito之类的模拟类库。
测试驱动开发TDD要不要－完全取决于你们团队，但无底线推荐一试（快10年前，我和另外一个工程师在一个项目上彻底TDD了三个月，最后鲜有被自己感动的我小有感动了，不知道他感受怎么样）。
Prefer running Unit tests on JVM because it's much faster than running them on the device/emulator.
Android Gradle Plugin can run your unit tests on JVM. Just put your tests into test/java_or_other_lang.
You can run tests from IDE (right click on the test -> run) or from the Terminal ./gradlew test
You'll soonly realize that Android SDK classes are stubbed and throw exceptions when you touch them in your Unit tests if you run them on JVM. That's sad but fixable. You can run tests that need Android SDK classes under Robolectric test runner and Robolectric will provide you working implementation of most of the Android SDK classes.
JUnit offers great runners and pretty good Rules concept, but JUnit assertions suck. You can use nicer assertions from AssertJ, Truth, etc and run them under JUnit (or TestNG/Spock/etc).
If you need to check the behavior and mock some objects — you can use mocking libraries such as Mockito.
TDD or not — up to you, but definitely try it!

有事早奏：在持续集成系统运行单元测试，若不通过，中断编译过程。
Fail early: run Unit tests during the CI and fail the build if some of the tests fail.

5. 代码覆盖
5. Code Coverage

一旦开始了单元测试我们需要知道测试是否充分覆盖了我们的代码。像Jacoco这样的工具可以检查都测了哪些代码路径。代码覆盖在测试那些依赖某些条件有不同行为的代码尤其有用，需要确保所有可能的代码执行路径都检查通过。
As soon as you start writing Unit tests you'll need to know if your code covered well enough. You can use tools like Jacoco to check what code paths were touched by tests. Code Coverage is especially helpful if you're testing code which behavior depends on some conditions and you need to be sure that all possible variants of code execution were checked.

可以通过应用插件'jacoco'来启用Jacoco。然后在Gradle任务jacocoReport里配置要检查哪些类／包。
You can enable Jacoco via apply plugin: 'jacoco'. You can configure what classes/packages should be checked via jacocoReport Gradle task.

配置代码覆盖工具来让编译中断不太够。如果我们对一个现有项目开始单元测试－排除那些暂时不测的类，以后测试一旦覆盖即从白名单的排除列表删除它们。这个规则帮助我们保证新代码充分被测试覆盖。可以使用jacoco-coverage插件让编译过程根据覆盖报告来中断。
Configure Code Coverage tool to fail the build if coverage is not big enough. If you're just starting with Unit tests in an existent project — exclude non-tested classes and then remove them from the exclude-list as soon as you'll cover them with tests. This rule will help you make sure that new code is covered well enough. You can use jacoco-coverage plugin to fail the build according to coverage report.

有事早奏：当代码覆盖不充分时中断编译，在持续集成时确保代码覆盖。
Fail early: fail the build if Code Coverage is not big enough, make sure you check Code Coverage during the CI.

6. 功能(UI)测试
6. Functional (UI) tests

没错。多测试。功能测试从用户的视角检查应用的功能。功能测试启动应用并验证某些功能集运行正确，比如加载的数据显示在UI上等等。QA团队的大部分工作可以通过功能测试来自动化完成，但这不意味我们不在需要QA组了。
Yes. More tests. Functional tests check the functionality of your app from the user's point of view. Functional test launches your app and verifies that certain feature works correctly, ie loaded data displayed in the UI and so on. Most of the work that your QA team do can be automated via Functional tests, but this does not mean you don't need QA team.

功能测试有两套实现方案。可以借安卓Instrumentation或UIAutomator运行(再推荐用谷歌新出Espresso库)。主要差别在于安卓Instrumentation运行的测试需要和应用一起工作，它需要能读到应用代码等。再UIAutomator运行测试跑在系统进程，可以通过可访问的API和应用交互。一定要测应用和其他应用的交互－可以用UIAutomator，很多时候可以模拟这些外部交互则只需安卓Instrumentation进行测试而不依赖外部因素。
There are two general approaches to run Functional tests. You can run them under Android Instrumentation or UIAutomator. Main difference here is that tests running under Android Instrumentation can work only with your application, they can touch your code and so on. Tests running under UIAutomator run under system process and interacts with your app via Accessibility APIs (which is much more limited than the abilities of the Android Instrumentation). If you need to test interactions of your app with other apps — you can use UIAutomator, but usually you can mock such interactions and test them via Android Instrumentation and your tests won't depend on external factors.

推荐：
Recommendations:

优先安卓Instrumentation和Espresso。
面向页面的测试架构有助于编写维护测试，更容易和更快些。（如用一个页面类描述应用的一屏或一屏的某部分）。
模拟后端的交互，可以让测试完全独立开，进而可以并行运行切保证各个测试间不共享状态。MockWebServer这时很NB的存在。
开发者也应该写功能测试。
教会QA团队写功能测试－通常QA思考会有所不同且知道哪些cases需要检查。
检查功能测试的代码覆盖率。
Prefer Android Instrumentation and Espresso.
Page oriented architecture of the tests will help you write and maintain tests easier and faster. (ie when you have a Page class describing a Screen or part of the Screen of your app).
Mock interactions with the backend, it'll make your tests fully isolated, and you'll be able to run them in parallel and be sure that you're not sharing the state between tests. MockWebServer is a great helper here.
Developers should write functional tests, yep.
Teach your QA team to write Functional test — usually QAs think differently and know what cases need to be checked.
Check Code Coverage of the Functional tests.

有事早奏：再持续集成系统运行功能测试，测试不通过中断编译。
Fail early: run Functional tests during the CI and fail the build if some of the tests fail.

7. 集成测试
7. Integration tests

对。测个不停。集成测试不是功能测试。通常，集成测试检查应用不同组件怎么一起工作的：HTTP层，REST API层，执行层（RxJava,等）之类的。
Yes. Even more tests. Integration tests are not Functional tests. Usually, Integration tests check how different components of your app work together: HTTP layer, REST API layer, Execution layer (RxJava, etc) and so on.

想象一下我们有一个类使用了一大帮子其他类，从后端加载数据，处理他们，保存到数据库。我们用单元测试覆盖了每个类，这里用集成测试覆盖他们复杂的组合。
Imagine you have a class that uses a bunch of other classes and loads the data from a backend, then processes it and stores in the database. You should cover each class with Unit tests, but you can also cover such complex composition with Integration tests.

和单元测试主要不同在于这里不使用模拟对象而在真实实现的对象上进行测试。可以模拟数据传输(MockWebServer)和数据库状态并在真实代码里运行查看是否工作正常。
The main difference from the Unit tests here is that you're using not the mocks, but real implementations of the objects under the test. You can mock data transfer (MockWebServer) and database state and then run real code to see how it'll do its work.

可以在设备／模拟器上用安卓Instrumentation运行集成测试或者作为部分单元测试在JVM上运行，因为JVM运行要快得多－优先考虑JVM。
You can run Integration tests on the device/emulator under Android Instrumentation or on the JVM as part of Unit tests, since tests on the JVM runs much faster — prefer JVM.

有事早奏：在持续集成系统运行集成测试，测试通过方可完成编译。
Fail early: run Integration tests during the CI and fail the build if some of the tests fail.

8. 开发者设置菜单
8. Developer Settings Menu (aka Debug Drawer)

这个debug编译菜单允许启用／禁止像Stetho,LeakCanary,TinyDancer这些工具，模拟／改变应用的某些行为。
Such menu in your debug builds allows you enable/disable tools like Stetho, LeakCanary, TinyDancer, mock/change some behavior of the app and so on.

可以不用修改代码而动态改变和检查应用的能力将大大节约我们以及QA团队的时间。
Ability to change and inspect the app on the fly without need in changing the code will save tons of your and QA team's time.

有事早奏：像LeakCanary之类的工具在分析系统收到真实用户发生的崩溃报告前检测到问题。教会QA团队作为可接受测试一部分在每次发版前使用这些工具。
Fail early: tools like LeakCanary will help you detect problems before you receive crash reports from real users into your analytics system. Teach your QA team to use such tools as a part of acceptance tests before each release.

钦此。
That's it.

请思考你的开发文化，和团队成员讨论这个主题，作为输出，你团队开发过程和你正在构建的产品的质量将会牛逼闪闪的提升！
Please think about your development culture, discuss the topic with your team members and, as a result, your development process and quality of the product you're building can be significantly improved!
 
[QualityMatters app](https://github.com/artem-zinnatullin/qualitymatters)

现在，你对完全遵守这些规则的实例应用感兴趣了？来自Jake Wharton的一个[U2020](https://github.com/JakeWharton/u2020)从设计上遵循了绝大部分规则. 另一个全部遵守这些规则的有[QualityMatters app](https://github.com/artem-zinnatullin/qualitymatters)应用。
So, you're interested in a sample app that follows all these rules? There is a U2020 from Jake Wharton that follows most of these rules just by design. And here is QualityMatters app that follows all of these rules.

[QualityMatters app](https://github.com/artem-zinnatullin/qualitymatters)希望你能找到美丽新事物，有趣的事：
QualityMatters app, hope you'll find something new and interesting:

单元测试
Unit tests;

集成测试
Integration tests;

功能测试
Functional tests;

静态代码分析
Static code analyzers;

代码覆盖
Code coverage;

开发者设置菜单
Developer Settings Menu;

MVP，RxJava, Dagger2, Retrofit2，等等；
MVP, RxJava, Dagger 2, Retrofit 2, …;

致谷歌的公开信
Open letter to Google

如前所述，#qualitymatters > #perfmatters:
As said before, #qualitymatters > #perfmatters:

请发布更多关于测试的内容！
Please post more content about testing!

请进行测试（单元测试，集成测试，功能测试）所有库和实例应用。
Please test (unit, integration, functional) libraries and sample apps.

安卓需要一个高大上的模拟器，而不是现在矮戳穷慢的仿真器，因为Robolectric是...有用，真的，但应该有更好点的方式。
Android Needs A Simulator, Not An Emulator, because Robolectric is… it's helpful, no doubt, but there should be a better way.

一起吧，Google＋社区，让我们修复安卓开发文化。
Together, Google + Community, we can fix Android Development Culture.

我们需要安卓开发文化。这里是文档。[#qualitymatters](https://twitter.com/hashtag/qualitymatters)
We need Android Development Culture. And this is The Document. #qualitymatters