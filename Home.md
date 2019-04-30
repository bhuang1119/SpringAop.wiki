AOP面向切面
<aop:aspectj-autoproxy proxy-target-class="true"/>
声明自动为spring容器中那些配置@aspectJ切面的bean创建代理，织入切面。
proxy-target-class属性值决定是基于接口的还是基于类的代理被创建。首先说明下proxy-target-class="true"和proxy-target-class="false"的区别，为true则是基于类的代理将起作用（需要cglib库），为false或者省略这个属性，则标准的JDK 基于接口的代理将起作用。,即使设置为false,如果目标类没有生命接口,则Spring将自动使用CGLib动态代理.

Aspect(切面) :比如说事务、权限等，与业务逻辑没有关系的部分
joinpoint(连接点) :目标类的目标方法。(由客户端在调用的时候决定)
Pointcut(切入点) :所谓切入点是指我们要对那些拦截的方法的定义.被纳入 spring aop 中的目标类的方法
Advice(通知):所谓通知是指拦截到 joinpoint 之后所要做的事情就是通知.通知 分为前置通知,后置通知,异常通知,最终通知,环绕通知(切面要完成的功能)
Target(目标对象): 代理的目标对象
Weaving(织入): 是指把切面应用到目标对象来创建新的代理对象的过程.切面在指定的连接点织入到目标对象

aop实现的两种方式：
（1）xml配置形式
在 spring 配置文件中声明切面类：
 <bean id="aspectClass" class=""/>
在 spring 配置文件中声明目标类：
 <bean id="targetClass" class=""/>
定义切面、切入点、通知：
<aop:aspect id="aspectClassId" ref="aspectClass">
    <aop:pointcut id="pointId" expression="execution(* )"/>
    <aop:before method="aspectClass的方法" pointcut-ref="pointId"/>
</aop:aspect>
（1.1）前置通知
    <aop:before method="aspectClass的方法" pointcut-ref="pointId"/>
在切面类中，没有必要实现接口，但方法名称要与<aop:before method="aspectClass的方法" 中的aspectClass的方法 一样。
aspectClass的方法方法中通过 JoinPoint 参数可以获得目标类的目标方法名称、参数值等信息。
（1.2）后置通知
<aop:after-returning method="aspectClass的方法" pointcut-ref="pointId" returning="val"/>
在拦截器中的方法要和 checkSecurity 方法一样，有两个参数:
JoinPoint point 可以获得目标方法和参数值
Object val 这里的名字要和 returning=”val”中保持一致，指的是方法的返回值。
（1.3）异常通知
<aop:after-throwing method="aspectClass的方法" pointcut-ref="pointId" throwing="ex"/>
在异常通知中(拦截器)中，必须是aspectClass的方法。方法中有两个参数
JoinPoint point 可以获得方法的名称、参数
Throwable ex 利用 ex.getMessage()可以获得异常信息
（1.4）最终通知
<aop:after method="aspectClass的方法" pointcut-ref="pointId"/>
在最终通知中不受异常的影响。也就是说不论目标方法 执行的过程中是否抛出异常，最终通知都将执行
（1.5）环绕通知
<aop:around method="aspectClass的方法" pointcut-ref="pointId"/>
在环绕通知中，方法名称为"aspectClass的方法。参数 类型 为 ProceedingJoinPoint。
ProceedingJoinPoint 的 proceed 方法相当于 invoke 方法，调用目标类的目标方 法。ProceedingJoinPoint 继承了 JoinPoint 类。
能在方法执行的前后加入额外的代码。

（2）aop注解形式
启用Spring对@AspectJ切面的配置支持：
<aop:aspectj-autoproxy />

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd
        http://www.springframework.org/schema/aop
        http://www.springframework.org/schema/aop/spring-aop.xsd">

在 spring 配置文件中声明切面类：
 <bean id="aspectClass" class=""/>
在 spring 配置文件中声明目标类：
 <bean id="targetClass" class=""/>

定义切面、切入点、通知：
//声明切面
@Aspect
public class AspectClass{
    @Pointcut("execution(* )")
    private void pointcutMethod(){
    }
    
    @Before("pointcutMethod()&&args(String val1,String val2)")
    public void beforeAdvice(String val1,String val2){
    }
    
    @AfterReturning(pointcut="pointcutMethod()",return="value")
    public void afterReturnAdvice(String value){
    }
    
    @AfterThrowing(pointcut="pointcutMethod()",throwing="ex")
    public void afterThrowAdvice(Exception ex){
    }
    
    @After(pointcut="pointcutMethod()")
    public void afterAdvice(){
    }
    
     @Around(pointcut="pointcutMethod()")
    public void aroundAdvice(ProceedingJoinPoint point) throw Throwable{
    }
}


注意:@Aspectj 是按照类型匹配的。