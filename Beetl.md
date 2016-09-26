**依赖**

````xml
<dependency>
  <groupId>com.ibeetl</groupId>
  <artifactId>beetl</artifactId>
  <version>2.5.2</version>
</dependency>
````

**使用**

在ICEREST config类的configConstant下：

````java
//如果是这种方式的话，在url上加个.html结尾
BeetlRenderFactory factory = new BeetlRenderFactory("/")
//如果使用addDefaultRender的话，则所有的渲染都会是用beetl渲染，需要价格在url加个.json才会变成json
constantLoader.addRender("html", BeetlRender(factory.groupTemplate, "/"));

````

在控制器上：

````java
@GET(value = "")
public ModelView index() {
  ModelView view = new ModelView();
  view.setPara("传到渲染器的", "值");
  view.setView("index.html");
  return view;
}

````