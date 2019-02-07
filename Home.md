RxCache 是一款支持 Java 和 Android 的 Local Cache 。目前，支持堆内存、堆外内存、磁盘缓存。

# 功能特点：

* 拥有二级缓存：Memory、Persistence
* 各个缓存可以拥有有效时间，超过时间缓存会过期
* Memory 默认支持 FIFO、LRU、LFU 算法的实现
* Memory 额外支持 Guava Cache、Caffeine、MapDB 的实现
* Memory 支持显示缓存使用的统计数据。
* Memory 支持堆外内存(off-heap)
* Persistence 默认使用 gson 实现对象的序列化和反序列化
* Persistence 额外支持使用 fastjson、moshi 实现对象的序列化和反序列化
* Persistence 的 DiskImpl 拥有加密功能，默认支持 AES 128、DES 加密
* 使用 Builder 模式生成 Type
* 线程安全
* 支持 Retrofit 风格使用缓存
* 支持 RxJava 2

# 三. RxCache 的设计：

下图是 rxcache-core 模块的 uml 类图

![](https://github.com/fengzhizi715/RxCache/blob/master/images/rxcache_uml.png)