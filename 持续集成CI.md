[qualitymatters](https://github.com/AndroidClasses/qualitymatters)的持续集成使用

[Travis CI](https://travis-ci.org/)作为Web持续集成工具．

手工触发Shell脚本: sh ci.sh (脚本文件就在工程的根目录下), 触发此命令后，借助gradle编译系统，依次完成以下任务：①编译工程　②在JVM里运行测试(与安卓框架，库无关的单元测试)　③打包apk　④静态代码扫描，检查代码质量　⑤在模拟器和真实设备上运行测试（UI功能测试，验收集成测试，依赖于安卓框架，库及真实网络等环境）

关于持续集成的Web工具，长期以来Jenkins占据半壁江山， 如今Tranvis CI的异军突起，虽说目前只支持托管在Github上的项目，由于和Github配合良好，已经火得一塌糊涂．

[qualitymatters](https://github.com/artem-zinnatullin/qualitymatters)就使用了Tranvis CI，在[README](https://github.com/artem-zinnatullin/qualitymatters/blob/master/README.md)就可以直接发起编译．

从源repo克隆到我自己的账号空间后，发起编译的功能没有了，到[Tranvis CI](https://travis-ci.org/getting_started)去看文档，大概需要用自己的账号登录以后，在自己的profile设置启用功能．源工程已经含有文件.travis.yml，可以同过git push去出发第一个编译．

网上有一些文章介绍Travis CI的使用

[基于Travis CI搭建Android自动打包发布工作流（支持Github Release及fir.im）](http://avnpc.com/pages/android-auto-deploy-workflow-on-travis-ci)

[Travis CI会替代Jenkins吗？](http://www.larrycaiyu.com/2012/03/06/travis-ci-is-evolution.html)

[从0到1：搭建基于Travis CI和GitHub的自动化测试工作流](http://dockone.io/article/962)

[为iOS项目搭建Travis CI服务器](http://blog.jobbole.com/52116/)

[Travis Ci的最接底气的中文使用教程](http://www.jianshu.com/p/8308b8f08de9)