A.动态字节技术:
https://zhenbianshu.github.io/2018/11/control_jvm_byte_code.html
动态编译
https://zhenbianshu.github.io/2019/12/play_with_java_dynamic_compile.html
学习awatch(Java动态字节技术)
https://yuque.antfin.com/chaos/awatch/pc5axf?spm=ata.13261165.0.0.7f7c82d3csbewe
https://tech.meituan.com/2019/09/05/java-bytecode-enhancement.html
 
B.osgidemo工程,开发个插件。
c.rpc框架架构设计。
https://www.atatech.org/articles/173898?spm=ata.home.0.0.11fd7536HNKSqo&flag_data_from=
d.模版引擎框架设计。
 
E.类隔离机制。
https://www.atatech.org/articles/174281?spm=ata.13269325.0.0.651a49faWtzWWb
1.SPI使用
Dubbo的spi设计
https://blog.csdn.net/u013095337/article/details/78805914
https://blog.csdn.net/salerzhang/article/details/80093962
2.cola的extension设计。
整体设计思路:通过业务参数获取相应业务节点的扩展点，可以不同请求及业务参数获取不同的扩展点。可以很好的隔离系统耦合。
比如TIMALL交易请求的参数校验扩展点、交易业务逻辑扩展点。
https://www.jianshu.com/p/cf145e6338d8
 
3.Spring扩展方式:
https://blog.csdn.net/boling_cavalry/article/details/81611426
https://blog.csdn.net/boling_cavalry/article/details/82083889
1.vo、dto、do、po区别
https://blog.csdn.net/catoop/article/details/90053285
2.领域组件划分
web、service、domain、facade、integration、dal、util