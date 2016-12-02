# Tomcat 系统架构

`注`以Tomcat5 为基础，作为学习的版本，兼顾Tomcat6、Tomcat4 但是在Tomcat8中设计上面做了较大的修改，文章是转载于http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/，在基础上加入一点个人对源码的理解

## 工作原理

### 1.Tomcat总体结构

![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/image001.gif)

### 以Service作为“蜜蜂的婚姻”

  在这里，我认为Service的婚姻是类似蜜蜂的婚姻，将Connector、Container 作为一个整体比作一堆情侣的话，Connector主要负责对外交流，可以比作为Boy，Container主要处理Connector接受的请求，主要处理内部事务，可以比作为Girl。那么这个Service就是连接这对男女的结婚证。但是一个Service可以设置多个Connector，但是只能有一个Container容器。所以，我把这理解成是蜜蜂的婚姻，因为在一个蜂巢中，只有一只母蜂王，其他的都是工蜂。
  
  这个Sevice接口的方法列表如下：
  
 ![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/image002.png)
 
 从接口定义的方法中可以看出，它主要是为了关联Connector和Container，同时会初始化下面的其他组件，注意接口中它并没有管理生命周期。生命周期在一个Lifecycle的接口中控制。
 
 在这个版本中Service接口的标准实现类是StandardService,它还实现了Lifecycle接口。
 
 ![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/image003.png)
 
 下面看下其中的几个方法实现的代码：
 
### StandardService.SetContainer
 
 ```
 public void setContainer(Container container) {
    Container oldContainer = this.container;
    if ((oldContainer != null) && (oldContainer instanceof Engine))
        ((Engine) oldContainer).setService(null);
    this.container = container;
    if ((this.container != null) && (this.container instanceof Engine))
        ((Engine) this.container).setService(this);
    if (started && (this.container != null) && (this.container instanceof Lifecycle)) {
        try {
            ((Lifecycle) this.container).start();
        } catch (LifecycleException e) {
            ;
        }
    }
    synchronized (connectors) {
    	//while(true) 在Tomcat6 优化了这里
        for (int i = 0; i < connectors.length; i++)
            connectors[i].setContainer(this.container);
    }
    if (started && (oldContainer != null) && (oldContainer instanceof Lifecycle)) {
        try {
            ((Lifecycle) oldContainer).stop();
        } catch (LifecycleException e) {
            ;
        }
    }
    support.firePropertyChange("container", oldContainer, this.container);
}
 ```
 
 在设置Container中，可以看到先让Container和旧的Service断开关联，然后设置上新的Service。同时，开启Container，并且遍历所有的Connector，为其设置Container。最后判断旧Container是否存在，有的话尝试关闭它。
 
 `注：在Tomcat6中，优化了遍历Connector，为其设置Container的环节。优化方式是在锁内，通过while（true）的无限循环来防止遗漏掉的Connector`
 
 
### StandardService.addConnector

```
public void addConnector(Connector connector) {
    synchronized (connectors) {
        connector.setContainer(this.container);
        connector.setService(this);
        Connector results[] = new Connector[connectors.length + 1];
        System.arraycopy(connectors, 0, results, 0, connectors.length);
        results[connectors.length] = connector;
        connectors = results;
        if (initialized) {
            try {
                connector.initialize();
            } catch (LifecycleException e) {
                e.printStackTrace(System.err);
            }
        }
        if (started && (connector instanceof Lifecycle)) {
            try {
                ((Lifecycle) connector).start();
            } catch (LifecycleException e) {
                ;
            }
        }
        support.firePropertyChange("connector", null, connector);
    }
}
```

首先还是设置与Container的关联，设置Service关联。同时，初始化处理并且开始新的生命周期。

## 以Server为居

	前面说一对情侣因为 Service 而成为一对夫妻，有了能够组成一个家庭的基本条件，但是它们还要有个实体的家，这是它们在社会上生存之本，有了家它们就可以安心的为人民服务了，一起为社会创造财富。
	
	Server 要完成的任务很简单，就是要能够提供一个接口让其它程序能够访问到这个 Service 集合、同时要维护它所包含的所有 Service 的生命周期，包括如何初始化、如何结束服务、如何找到别人要访问的 Service。还有其它的一些次要的任务，如您住在这个地方要向当地政府去登记啊、可能还有要配合当地公安机关日常的安全检查什么的。
	
	
![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/image004.png)

它的标准实现类 StandardServer 实现了上面这些方法，同时也实现了 Lifecycle、MbeanRegistration 两个接口的所有方法，下面主要看一下 StandardServer 重要的一个方法 addService 的实现：


### StandardServer.addService

```
public void addService(Service service) {
    service.setServer(this);
    synchronized (services) {
        Service results[] = new Service[services.length + 1];
        System.arraycopy(services, 0, results, 0, services.length);
        results[services.length] = service;
        services = results;
        if (initialized) {
            try {
                service.initialize();
            } catch (LifecycleException e) {
                e.printStackTrace(System.err);
            }
        }
        if (started && (service instanceof Lifecycle)) {
            try {
                ((Lifecycle) service).start();
            } catch (LifecycleException e) {
                ;
            }
        }
        support.firePropertyChange("service", null, service);
    }
}
```

代码的实现原理和之前提到的addContainer差不多。

### 组件的生命线“Lifecycle”

	Tomcat 中组件的生命周期是通过 Lifecycle 接口来控制的，组件只要继承这个接口并实现其中的方法就可以统一被拥有它的组件控制了，这样一层一层的直到一个最高级的组件就可以控制 Tomcat 中所有组件的生命周期，这个最高的组件就是 Server，而控制 Server 的是 Startup，也就是您启动和关闭 Tomcat。

 ![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/image005.png)
 
 下面我们看下StandardServer.start()
 
 ```
  public void start() throws LifecycleException {
        if(this.started) {
            log.debug(sm.getString("standardServer.start.started"));
        } else {
            this.lifecycle.fireLifecycleEvent("before_start", (Object)null);
            this.lifecycle.fireLifecycleEvent("start", (Object)null);
            this.started = true;
            Service[] var1 = this.services;
            synchronized(this.services) {
                int i = 0;
                while(true) {
                    if(i >= this.services.length) {
                        break;
                    }
                    if(this.services[i] instanceof Lifecycle) {
                        ((Lifecycle)this.services[i]).start();
                    }
                    ++i;
                }
            }
            this.lifecycle.fireLifecycleEvent("after_start", (Object)null);
        }
    }
 ```
 
 上面的代码是Tomcat6的实现方式，可以看到在Server开启生命周期，会无限循环的遍历Service，并且开启其生命周期。同样，while(true)是在Tomcat6优化的处理。
 
### Connector组件

	Connector组件是Tomcat中两个核心组件之一。它的主要任务是负责接收浏览器的发过来的 tcp 连接请求，创建一个 Request 和 Response 对象分别用于和请求端交换数据，然后会产生一个线程来处理这个请求并把产生的 Request 和 Response 对象传给处理这个请求的线程，处理这个请求的线程就是 Container 组件要做的事了。
	
`注：由于这个组件是 可以替换的，所以在5、6之后的实现差异比较大，建议想要深入了解的话，可以下载源码查看`
	
#### Connector 处理一次请求顺序图

![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/origin_image006.png)

#### Connector 的主要类图

![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/origin_image007.png)


### Servlet 容器“Container”

	Container 是容器的父接口，所有子容器都必须实现这个接口，Container 容器的设计用的是典型的责任链的设计模式，它有四个子容器组件构成，分别是：Engine、Host、Context、Wrapper，这四个组件不是平行的，而是父子关系，Engine 包含 Host,Host 包含 Context，Context 包含 Wrapper。通常一个 Servlet class 对应一个 Wrapper，如果有多个 Servlet 就可以定义多个 Wrapper，如果有多个 Wrapper 就要定义一个更高的 Container 了，如 Context，Context 通常就是对应下面这个配置：
	
	
![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/origin_image008.png)

清单 10. Server.xml

```
<Context 
    path="/library"
    docBase="D:\projects\library\deploy\target\library.war" 
    reloadable="true"
/>
```

	容器的总体设计
	Context 还可以定义在父容器 Host 中，Host 不是必须的，但是要运行 war 程序，就必须要 Host，因为 war 中必有 web.xml 文件，这个文件的解析就需要 Host 了，如果要有多个 Host 就要定义一个 top 容器 Engine 了。而 Engine 没有父容器了，一个 Engine 代表一个完整的 Servlet 引擎。
	那么这些容器是如何协同工作的呢？先看一下它们之间的关系图：
	
![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/origin_image009.png)

![](http://www.ibm.com/developerworks/cn/java/j-lo-tomcat1/origin_image010.png)

从协同工作的流程图，可以看到Connector的调度经过了：Engine -> Host -> Context -> wrapper的invoke方法处理

翻开源码可以看到 

- Engine： 只是简单的判断请求是否有host，有的话直接传给Host处理

- Host：也是判断是否有Context，并传递给Context处理

- Context：1.获取ApplicationEventListener,并循环调用requestInitialized()方法
           2.调用wrapper的invoke()
           3.最后调用listener的requestDestroyed()
           
- Wrapper：处理filter，Servlet请求


 