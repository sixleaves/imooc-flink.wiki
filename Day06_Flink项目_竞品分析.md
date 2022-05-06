## 需求
- 1.按操作系统唯独进行新老用户统计。
- 2.按省份为度统计新老用户。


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