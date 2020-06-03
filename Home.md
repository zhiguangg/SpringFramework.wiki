Welcome to the SpringFramework Notes!

## Main Modules
![](https://howtodoinjava.com/wp-content/uploads/2015/02/spring-modules.png)

# IoC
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
## life cycles of bean
  init-method, destroy-method. 
  * Destroy method is not called for beans of scope prototype. This is because the context doesn't keep track of the prototype scope objects (if it does, it will cause a memory leak as spring doesn't know when to dispose it).

## Dependency Injection 
* constructor based -- strong dependency
  map, list, set, properties,
  vs properties file,
  another bean: `<ref bean="beanName" />`
* setter based -- 
  `<property name="color" value="red"></property>`
* autowiring -- byName, byType, byContructor. eg <bean id="xxx" class="xxx" autowire="byName"></bean>
## bean configuration -- xml vs annotation
* @Component: define bean
* @Value: properties
* @Autowired & @Resource (JSR) (if remove spring later):
* @PostContruct & @PreDestroy: life cycle 

# AOP
### pros -- remove redundant code, decouple business logic from non business logic (log, security etc)
* Aspect -- function to be executed, such as log, security etc
* Join point -- function execution or property visit
* Advice -- the method to be executed at the specific point of function execution. Before, After returning, After throwing,After finally, around
* Pointcut -- expression to match 
* * 
### Spring AOP vs AOP vs AspectJ 
### Spring AOP: 
* XML schema-based AOP, 
* @AspectJ annotation-based AOP --aspectjewaver.jar or maven 
### define Aspect: <bean id= class= />; @Aspect
### define Pointcut: @Pointcut("designator(modifier? return-type declaring-type? name(param) throws?)execution, within; public private; package; () (..); returning=; throwing=;
### define Advice: 
* @Before(pointcut="", returning="retVal", throwing="ex") public void doLog(JointPoint jp) {}
* @AfterReturning("")
* @AfterThrowing("")
* @After("")
* @Around("")public void doLog(ProceedingJointPoint jp) {}

## Controller
###  @RequestMapping: 
* name
* value & path
* method - GET POST PUT DELETE 
* params - headers 
* consumes - "Content-Type"
* produces -
### method parameters
* HttpServletRequest/HttpServletResponse, HttpSession (Servlet API)
* Reader/Writer  
* @PathVariable
* @RequestParam
* @RequestHeader
* HttpEntity
* @RequestBody
* Map/Model/ModelMap
### return type
* void
* String - view name, @ResponseBody
* HttpEntity
* View
* Map
* Model
* ModelAndView
## ViewResolver
### InternalResourceViewResolver
* org.springframework.web.servlet.view.InternalResouceViewResolver
### FreeMarkerViewResolver
* FreeMarker
* need a bean org.springframework.web.servlet.view.freemarker.FreeMarkerConfigurer, property templateLoaderPath
* org.springframework.web.servlet.view.freemarker.FreeMarkerViewResolver
### ContentNegotiatingViewResolver
* VireResolver combo
* postfix: user.json, user.xml, user.pdf
* Accept (media types: application/json, application/xml
### DefaultRequestToViewNameTranslator

# *** Annotation-based development  ***
![Spring Annotation Based](https://user-images.githubusercontent.com/29063915/83683364-46932980-a5b3-11ea-9f70-a76eab8e73a8.png)