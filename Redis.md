为了大家方便，直接移植了JFinal的[redis插件](https://git.oschina.net/jfinal/jfinal)

**依赖**

````xml

<!--jedis-->
<dependency>
  <groupId>redis.clients</groupId>
  <artifactId>jedis</artifactId>
  <version>2.8.1</version>
</dependency>

<!--fst序列化-->
<dependency>
  <groupId>de.ruedigermoeller</groupId>
  <artifactId>fst</artifactId>
  <version>2.29</version>
</dependency>
````

**使用**

在ICEREST config类的configPlugin下：

````java

RedisPlugin bbsRedis = new RedisPlugin("bbs", "localhost"); 

pluginLoader.add(bbsRedis);

````

其它地方使用：

````java

Cache bbsCache = Redis.use("bbs");

bbsCache.set("key", "value");

bbsCache.get("key");

// 获取名称为news的Redis Cache对象 

Cache newsCache = Redis.use("news"); 

newsCache.set("k", "v");

newsCache.get("k");

// 最先创建的Cache将成为主Cache,所以可以省去cacheName参数来获取

bbsCache = Redis.use(); // 主缓存可以省去cacheName参数

bbsCache.set("xxx", "awesome");

````