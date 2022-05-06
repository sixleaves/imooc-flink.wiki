## 需求
#### 1.按操作系统唯独进行新老用户统计。
- 需求一的技术细节难点有两个。
- - 第一，很可能会因为包冲突而引起，数据无法写入Redis。
- - 第二，很可能不懂得自己如何编译Maven项目里对应子模块。

#### 2.按省份为度统计新老用户。
- 需求二的技术细节难点有六个。
- - 第一，是关于高德开发者Key的申请流程和IP接口梳理。
- - 第二，是熟练使用HttpClint这个包进行Get请求。
- - 第三，是因为高德对于个人开发这QPS限制是200，如果没有先过滤出启动事件，而是对于所有事件都进行接口调用，很容易抛出异常导致失败。
- - 第四，掌握基于RichMapFunction自定义Map函数的方法，要在open中创建，close中关闭
- - 第五，掌握如何使用redis-cli查看中文。`redis-cli --raw`
- - 第六，掌握基于异步流的方式，自定义异步函数，大多数的数据库现在都支持异步操作，这可以极大的提高效率。再真实的生产环境中，我们也一般用的异步的方法。需要继承RichAsyncFunction实现自己的异步函数。同时流也得用异步流



## 经验总结
一、**NoSuchMethodError java.lang.Long redis.clients.jedis.Jedis.hset**
- 编写OsUserCntAppV1类中的ETL代码的完成清洗后，需要将数据写入Redis，但是报出如下错误: **NoSuchMethodError java.lang.Long redis.clients.jedis.Jedis.hset**

1.1 分析:
- 1.证明Flink在调用的时候找不到该方法。
- 2.查看了Jedis的API文档，确实hset方法的签名没有一个返回Long类型的重载。
- 3.基本定位到了问题，导入的Jedis包有问题。再看POM文件，指定导入了4.1.0的Jedis，但是本省Redis Connector已经会自动带入Jedis，该包中才有该方法。所以导致Flink在使用反射进行方法调用的时候，调用成了4.1.0 Jedis包，所以报 方法找不到异常。

1.2 解决:
- 1.去掉自己导入的Jedis包。
- 2.自己从Flink Redis Connector中下载源代码编译Connector
```bash
mvn -DskipTests clean -pl flink-connector-redis -am install
```
- pl: 表示编译某个模块。--project简写
- am: 表示编译该模块的依赖的所有子模块。--also-make简写
- DskipTests: 跳过单元测试，但是会继续编译。如果没时间修改单元测试的bug，或者单元测试编译错误。使用Dmaven.skip.test=True