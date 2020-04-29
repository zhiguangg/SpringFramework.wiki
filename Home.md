Welcome to the SpringFramework wiki!

## Main Modules
![](https://howtodoinjava.com/wp-content/uploads/2015/02/spring-modules.png)

## IoC Container initialization

   IoC = ApplicationContext
          org.springframework.context spring-context

* web.xml

  `<context-param>`
     `<param-name>contextConfigLocation</param-name>`
     `<parem-value>classpath:application-context.xml</param-value>`
  `</context-param>`
  
  `<listener>`
    `<listener-class>org.springframeowork.web.context.ContextLoaderListener</listener-class>`
  `</listener>`
  
* `ApplicationContext cxt = new FileSystemXmlApplicationContext("/home/user/conf/application-context.xml");`
 
* `ApplicationContext cxt = new ClassPathXmlApplicationContext("application-context.xml");`

## bean definition

  `<bean id="ScrewDriver" class="com.java.course.ScrewDriver"></bean>`
## bean usuage
`ApplicationContext cxt = new ClassPathXmlApplicationContext("application-context.xml");`
`ScrewDriver screwDriver = cxt.getBean("ScrewDriver, ScrewDriver.class);`
`screwDriver.methodName();`

## scope of bean
singleton  -- default,    prototype,           request,   session, global session, application