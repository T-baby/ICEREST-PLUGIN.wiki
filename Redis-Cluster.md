为了大家方便，征求原作者同意后移植了[redis cluster插件](http://blog.csdn.net/a7178077/article/details/50834575)

**依赖**

````xml

<!--jedis-->
<dependency>
  <groupId>redis.clients</groupId>
  <artifactId>jedis</artifactId>
  <version>2.8.1</version>
</dependency>
````

**使用**

在ICEREST config类的configPlugin下：

````java

// redis cluster集群节点  

Set<HostAndPort> jedisClusterNodes = new HashSet<HostAndPort>(); 

jedisClusterNodes.add(new HostAndPort("192.168.1.200", 7000));    

jedisClusterNodes.add(new HostAndPort("192.168.1.200", 7001));    

jedisClusterNodes.add(new HostAndPort("192.168.1.200", 7002));  
     
// 创建插件对象  
RedisClusterPlugin redisClusterPlugin = new RedisClusterPlugin("sxt", jedisClusterNodes);  

// 载入插件  
pluginLoader.add(redisClusterPlugin);

````

其它地方使用：

````java
// 获取redis使用对象  
JedisCluster redis = RedisCluster.use("sxt");  
// 设置值  
redis.set("f", "起飞");  
// 获取值  
String result = redis.get("f");  
// 输出  
System.out.println(result);

````