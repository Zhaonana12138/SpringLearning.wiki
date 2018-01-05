## Spring核心容器
 
核心容器包含了Spring-core，spring-beans，spring-context，spring-expression四个模块。

Spring-core和spring-beans模块提供了整个框架最基础的部分，包括了IOC（控制反转）和Dependency Injection（依赖注入）特性。BeanFactory实现了工厂模式。它提供对Factory模式的经典实现来消除对程序性单例模式的需要，并真正地允许你从程序逻辑中分离出依赖关系和配置。

context（上下文）模块建立在Core and Beans模块提供的基础之上：它提供了用一种框架风格的方式来访问对象，类似于JNDI注册。Context模块继承了beans模块的功能，还增加了国际化（I18N）（用于规范resource bundle）,事件传播，资源装载，以及透明创建上下文，例如通过servlet容器。

Spring-expression模块提供了一种强大的用于在运行时查询操作对象的表达式语言。它是对于在JSP2.1规范中所声明的unified expression语言(统一表达式语言)的扩展。 这种语言支持对属性值, 属性参数, 方法调用, 获得数组内容, 收集器和索引, 算术和逻辑运算, 变量命名和从Spring IoC容器中根据名称获得对象。它也为列表映射和选择提供了支持，就像常见的列表操作一样。

## AOP和Instrumentation

Spring-aop模块提供了符合 AOP Alliance规范的面向方面的编程（aspect-oriented programming）实现，让你可以定义，例如方法拦截器（method-interceptors）和切点（pointcuts），从逻辑上讲，从而减弱代码的功能耦合，清晰的被分离开。而且，利用source-level的元数据功能，还可以将各种行为信息合并到你的代码中，这有点象.Net的attribute的概念。

分离的spring-aspects模块集成了AspectJ。

spring-instrument模块提供了类instrumentation支持和使用在某些应用服务器上的类加载器实现。

## Messaging

Spring 4框架包含了spring-messaging模块，包含了 Spring Integration项目的高度抽象，比如Message, MessageChannel, MessageHandler和其他元素，共同作为基石来服务于一个基于Message的应用。 这个模块同时包含了一系列用来将messages映射到方法的注解，类似于Spring MVC中基于编程的注解。

## web

web层由spring-web，Spring-webmvc，spring-websocket，spring-webmvc-portlet模块组成。

spring-Web模块提供了基础的针对Web开发的集成特性，例如多方文件上传，利用Servlet listeners进行IoC容器初始化和针对Web的application context。当与WebWork或Struts一起使用Spring时，这个包使Spring可与其他框架结合。

spring-MVC 封装包提供了Web应用的Model-View-Controller（MVC）实现。Spring的MVC框架并不是仅仅提供一种传统的实现，它提供了一种清晰的分离模型，在领域模型代码和web form之间。并且，还可以借助Spring框架的其他特性。



DAO 提供了JDBC的抽象层，它可消除冗长的JDBC编码和解析数据库厂商特有的错误代码。 并且，JDBC 封装包还提供了一种比编程性更好的声明性事务管理方法，不仅仅是实现了特定接口，而且对所有的POJOs（plain old Java objects）都适用。 

ORM 封装包提供了常用的“对象/关系”映射APIs的集成层。 其中包括JPA、JDO、Hibernate 和 iBatis 。利用ORM封装包，可以混合使用所有Spring提供的特性进行“对象/关系”映射，如前边提到的简单声明性事务管理。






