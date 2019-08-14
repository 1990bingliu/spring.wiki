## IOC的概念
ioc-Inversion of Contol,即控制返转，不是什么新技术，只是一种设计思想，其核心就是工厂模式。

一般的设计思路是，把设计的好的对象，直接交给另一个需要使用的对象来使用。这意味着两个对象的耦合度极高。

而IOC则是，把设计好的对象交给一个叫IOC容器控制，这个容器有一张配置表，可通过这张配置表配置需要使用的对象。当我需要修改对象或改用新设计的、新扩充的对象时，直接使用修改配置表即可。

为什么要使用IOC？ 在第一种思路，当我们改了对象，只要把新的对象覆盖了，不就好啦。是的，这种情况下，当业务逻辑中，使用的对象只有一种，或者两种情况下里，可以这么玩。但是，当新的对象可能经常改变，怎么办？难道每次都手动覆盖那个class？

所以IOC就是解决这种痛点的设计思路。

### 再解释一下控制了什么、谁来控制，什么是反转
谁控制谁：IOC控制了需要使用的对象
怎么个反转： 由IOC容器帮我们查找对象创建对象，再把这个对象返回给请求者，这就是依赖注入。原本可直接创建对象的（正转），现在需要使用IOC容器来创建，并返回对象，这就叫反转。

## DI(依赖注入)
DI-Dependency Injection，依赖注入。

上面说的挺美好的，然而，我们平时在写代码时，通常都是先声明的，意味着对象早就创建了的，声明没有的对象时编译可通过不了的。也就是说，要使用上面的IOC，需要在代码执行过程中动态创建一个对象。

这就是依赖注入，依赖注入实现的关键-反射（reflection），它允许程序在运行时，动态的生成对象、执行对象的方法、改变对象的属性，spring就是通过反射来实现注入的。

**理解了IoC和DI的概念后，一切都将变得简单明了，剩下的工作只是在spring的框架中堆积木而已。**

## 怎么实现IOC？来点代码才痛快

### 1.搭建spring核心框架
1) 创建Maven Project
2) 确保项目在java7以上，在eclipse左侧栏中右键项目->properties->Java Compiler -> 使用 "Compiler compliance level:1.8" -> OK
3) 引用Spring库(核心库即可)。打开pom.xml，输入如下内容：
```
      <dependencies>
 
        <!-- Spring Core -->
        <!-- http://mvnrepository.com/artifact/org.springframework/spring-core -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>4.1.4.RELEASE</version>
        </dependency>
         
        <!-- Spring Context -->
        <!-- http://mvnrepository.com/artifact/org.springframework/spring-context -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>4.1.4.RELEASE</version>
        </dependency>
         
    </dependencies>

```

### 2.开始开心鲁代码了
1) HelloWorld.java

```
/* 
  这是接口，ioc尽管可以松耦合实现对象的注入，但是，注入的对象总得怎么怎么识别，有点规范吧，不能乱来吧 
  所以新创建的ioc可识别的类，还必须申请中能识别的类，这些类应都继承了某个接口，HelloWorld就是这样一种接口
*/
package com.bing.spring.helloworld;
 
public interface HelloWorld {
     
    public void sayHello();
     
}
```

2) HelloWorldService.java

```
/*
  这个对象是用来容纳 注入的对象的，之所以叫服务，依赖对象的使用者是通过这个服务对象得到依赖对象的。
  那么为什么可通过这个对象来获取需要的依赖呢，这就IOC容器的作用了，IOC容器管理得一对的对象
*/

package com.bing.spring.helloworld;
  
public class HelloWorldService {
  
    private HelloWorld helloWorld;
  
    public HelloWorldService() {
  
    }
  
    public void setHelloWorld(HelloWorld helloWorld) {
        this.helloWorld = helloWorld;
    }
  
    public HelloWorld getHelloWorld() {
        return this.helloWorld;
    }
  
}
```

3) SpringHelloWorld.java

这是被IOC控制的对象1，这个对象将被注入到别的对象中（HelloWorldService）
```
package com.bing.spring.helloworld.impl;
  
import com.bing.spring.helloworld.HelloWorld;
  
public class SpringHelloWorld implements HelloWorld {
  
    @Override
    public void sayHello() {
        System.out.println("Spring Say Hello!!");
    }
  
}
```

4) StrutsHelloWorld.java

这是被IOC控制的对象2，这个对象将被注入到别的对象中（HelloWorldService）
```
package com.bing.spring.helloworld.impl;
  
import com.bing.spring.helloworld.HelloWorld;
  
public class StrutsHelloWorld implements HelloWorld {
  
    @Override
    public void sayHello() {
        System.out.println("Struts Say Hello!!");
    }
  
}
```

5) HelloProgram.java

这是主程序，用来演示使用结果
```
package com.bing.spring;

import com.bing.spring.helloworld.HelloWorld;
import com.bing.spring.helloworld.HelloWorldService;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;
  
public class HelloProgram {
  
	public static void main(String[] args) {
		ApplicationContext context = 
				new ClassPathXmlApplicationContext("beans.xml");
		//====
                //eg.1
		HelloWorldService service =
				(HelloWorldService) context.getBean("helloWorldService");
		
		HelloWorld hw = service.getHelloWorld();
		
		hw.sayHello();
		
		//====
		//eg.2
		HelloWorld testHW = (HelloWorld) context.getBean("testHelloWorld");
		testHW.sayHello();
	}
}

/*
  通过这个程序，我们可以知道 context.getBean可以动态获取 beans.xml 中配置过的类。那么，为什么不是`eg.2`的方式得到期望
  HelloWorld，而是通过`eg.1`中先获取HelloWorldServer，再通过HelloWorldServer来得到呢。
  主要原因是，直接获取HelloWorld，虽然可以通过修改beans.xml来实现类的更换，但是就没有一个中间的类来管理HelloWorld了，如果
  我需要在获取HelloWorld的具体依赖对象时，再做点别的什么时，那怎么办呢。
  所以这个模型特别美好，需要注入的依赖在IOC容器中，你可随时调用，IOC容器的依赖对象又可通过beans.xml配置文件进行配置这些对象，
  不仅仅是声明这些对象引用，而是可以配置某个对象的依赖的注入对象（即，配置好后，IOC会自动调用setAttr注入依赖）。
  同时，怎么管理这些依赖对象，通过自定义一个叫服务的对象来管理
  你需要的依赖。
*/
```

6) src/main/resources/beans.xml

beans.xml就是配置对象的配置文件，可通过修改这个文件而改变程序的对象使用
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
                        http://www.springframework.org/schema/beans/spring-beans.xsd">
  
    <bean id="springHelloWorld"
        class="com.bing.spring.helloworld.impl.SpringHelloWorld"></bean>
    <bean id="strutsHelloWorld"
        class="com.bing.spring.helloworld.impl.StrutsHelloWorld"></bean>

    <bean id="helloWorldService"
        class="com.bing.spring.helloworld.HelloWorldService">
        <property name="helloWorld" ref="springHelloWorld"/>
    </bean>
 
     <bean id="testHelloWorld"
        class="com.bing.spring.helloworld.impl.StrutsHelloWorld"></bean>
  
</beans>
```