## 知识点小记
* 使用注解方式创建Bean  
一般的，Javaweb项目中分为Dao、Service、Controller三层，相对应的，Controller页面跳转层中的Java对象使用@Controller的方式通知spring将其纳入spring的管理；Service服务层中，一般会分别定义接口和接口对应的实现，只需要在实现类中加入@Service注解，既可以通知spring将其纳入spring的管理；Dao层比较特殊，因为Dao层只定义了接口，并没有手动定义接口实现，在该项目（SSM）中，Dao接口的实现是通过Mybatis，利用接口名映射到mybatis的sql配置文件，以反射的方式由框架自动实现接口的具体实现，所以不需要自己再手动的定义实现类，因此也没有类如Service层实现类加注解，这时候需要在spring的配置文件中手动创建一个org.mybatis.spring.mapper.MapperScannerConfigurer的Bean对象，其中还有两个属性，basepackage是定义dao层的路径，sqlSessionFactoryBeanName是定义sqlSessionFactory的name名称。到这里使用注解方式将Bean纳入spring管理的配置就差不多完成了。  
还要一点需要注意，容器在加载spring和springmvc时，是先加载spring，再加载springmvc，因为spring时由容器初始化开始阶段就加载，springmvc实际上是以一个servlet的方式加载到容器中的。spring加载过程中，spring会把声明注解的bean进行初始化的@Service的Bean是会将声明事务的Bean进行事务增强，但是如果没有特别配置，springmvc会重复创建bean但是不会将其进行事务增强，这就造成事务失效的问题。因此需要在spring-mvc.xml配置文件中，显示声明springmvc需要加载的类，其他类不再重新处理。声明格式如下：  
&lt;context:component-scan base-package="lingoHigh.controller" use-default-filter="false">
   &lt;context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>  
   &lt;context:include-filter type="annotation" expression="org.springframework.web.bind.annotation.ControllerAdvice"/>
&lt;/contect:component-scan>  
告诉springmvc只初始化添加了@Controller和@ControllerAdvice的注解：@ControllerAdvice的注解相当于对所有使用@Controller的bean加了一个切面，可以用于捕捉异常，将异常进行分类规范处理。


   