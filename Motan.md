为了大家方便，特别开发motan插件用于注册服务到注册中心，推荐使用zookeeper作为依赖。其它的motan的依赖请见[官方文档](https://github.com/weibocom/motan/wiki/zh_userguide#%E5%B7%A5%E7%A8%8B%E4%BE%9D%E8%B5%96)。

**依赖**

````xml
<dependency>
  <groupId>com.weibo</groupId>
  <artifactId>motan-registry-zookeeper</artifactId>
  <version>0.1.1</version>
  <scope>provided</scope>
</dependency>
````

**使用**

在ICEREST config类的configPlugin下：

````java

//先载入ICEREST自带的Spring插件（ICEREST已自带，需要依赖spring），方法中填入motan的xml文件名或地址或对象。

pluginLoader.add(new SpringPlugin("classpath:motan_server.xml"));

//然后载入motan插件

pluginLoader.add(new MotanPlugin());

````