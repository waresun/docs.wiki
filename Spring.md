Spring的启动流程，通过AnnotationConfigApplicationContext的有参构造方法入手，重点分析了this()方法和refresh()方法。在this()中初始化了一个BeanFactory，即DefaultListableBeanFactory；然后向容器中添加了7个内置的bean，其中就包括ConfigurationClassPostProcessor。

在refresh()方法中，又重点分析了invokeBeanFactoryPostProcessor()方法和finishBeanFactoryInitialization()方法。

在invokeBeanFactoryPostProcessor()方法中，通过ConfigurationClassPostProcessor类扫描出了所有交给Spring管理的类，并将class文件解析成对应的BeanDefinition。

在finishBeanFactoryInitialization()方法中，完成了非懒加载的单例Bean的实例化和初始化操作，主要流程为getBean() ——>doGetBean()——>createBean()——>doCreateBean()。在bean的创建过程中，一共出现了8次BeanPostProcessor的执行，在这些后置处理器的执行过程中，完成了AOP的实现、bean的自动装配、属性赋值等操作。

最后通过一张流程图，总结了Spring中单例Bean的生命周期。

