为了大家方便，移植了[cron4j插件](http://github.com/b1412/jfinal-ext/)

需要进行的调度任务实现必须实现java.lang.Runnable接口

插件默认加载classpath根目录下job.properties文件。

如果需要加载指定的配置文件，需要在构造方法中传入参数。

***配置文件说明***

job.properties配置示例

````java
#JobA
a.job=test.com.icerest.plugin.quzrtz.JobA
a.cron=*/5 * * * * ?
a.enable=true
#JobB
b.job=test.com.icerest.plugin.quartz.JobB
b.cron=*/10 * * * * ?
b.enable=false
`````
配置说明

job cron enable为配置关键字。

a和b为任务的名字，仅作为标识，无其他用处。

| 任务名字.job    | 调度任务的类全名     |

| 任务名字.cron   | 调度任务的cron表达式 |

| 任务名字.enable | 调度任务是否启用     |



**依赖**

````xml
<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava-base</artifactId>
  <version>r03</version>
</dependency>

<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava-collections</artifactId>
  <version>r03</version>
</dependency>

<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava-io</artifactId>
  <version>r03</version>
</dependency>

<dependency>
  <groupId>it.sauronsoftware.cron4j</groupId>
  <artifactId>cron4j</artifactId>
  <version>2.2.5</version>
</dependency>
````

**使用**

在ICEREST config类的configPlugin下：

````java

pluginLoader.add(new Cron4jPlugin());

````