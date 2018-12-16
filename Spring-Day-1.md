# Day-1
## Pre-requisite
## Eclipse
* https://www.eclipse.org/downloads/packages/
* https://www.eclipse.org/downloads/packages/release/2018-09/r/eclipse-ide-java-ee-developers

## Java
* https://www.oracle.com/technetwork/java/javase/downloads/index.html
* https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## Spring
* https://repo.spring.io/release/org/springframework/spring/

## Core XML config:
* file:///downloaded-location/spring-framework-5.1.3.RELEASE-dist/spring-framework-5.1.3.RELEASE/docs/spring-framework-reference/core.html#spring-core

## Required Jars for Spring Core:
* core, beans, context, expression
* commons-logging

## Sample Bean.xml


` <beans xmlns="http://www.springframework.org/schema/beans"`
     `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
     `xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd"></beans>`

## Spring Bean
Spring Bean is nothing special, any object in the Spring framework that we initialize through Spring container is called Spring Bean. Any normal Java POJO class can be a Spring Bean if it’s configured to be initialized via container by providing configuration metadata information.

## Spring Bean Scopes
* **Singleton** – Only one instance of the bean will be created for each container. This is the default scope for the spring beans. While using this scope, make sure bean doesn’t have shared instance variables otherwise it might lead to data inconsistency issues.
* **Prototype** – A new instance will be created every time the bean is requested.
* **Request** – This is same as prototype scope, however it’s meant to be used for web applications. A new instance of the bean will be created for each HTTP request.
* **Session** – A new bean will be created for each HTTP session by the container.
* **Global-session** – This is used to create global session beans for Portlet applications.

## Spring Bean Configuration
* **Annotation Based Configuration** – By using `@Service` or `@Component` annotations. Scope details can be provided with `@Scope` annotation.
* **XML Based Configuration** – By creating Spring Configuration XML file to configure the beans. If you are using Spring MVC framework, the xml based configuration can be loaded automatically by writing some boiler plate code in web.xml file.
* **Java Based Configuration** – Starting from Spring 3.0, we can configure Spring beans using java programs. Some important annotations used for java based configuration are `@Configuration`, `@ComponentScan` and `@Bean`.

## Define setup and teardown for a bean: AbstractApplicationContext 
**Class**
1. InitializingBean 
2. DisposableBean 

**XML**
1. init-method
2. destroy-method

## Inheritance
`<bean id="beanId" parent="parentBeanId">`

In Spring, the inheritance is supported in bean configuration for a bean to share common values, properties or configurations.

A child bean or inherited bean can inherit its parent bean configurations, properties and some attributes. In additional, the child beans are allow to override the inherited value.

### Inheritance with abstract
If you want to make this base bean as a template and not allow others to instantiate it, you can add an ‘abstract‘ attribute in the <bean> element. 

If you try to instantiate it, you will encounter the following error message.

`org.springframework.beans.factory.BeanIsAbstractException: 
	Error creating bean with name 'BaseCustomerMalaysia': 
	Bean definition is abstract`

* **You are still allow to override the inherited value by specify the new value in the child bean.**

## Dependency Injection
* **Constructor-based dependency injection** : Constructor-based DI is accomplished when the container invokes a class constructor with a number of arguments, each representing a dependency on the other class.

* **Setter-based dependency injection** : Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.

### Constructor-based dependency injection
* **Constructor arguments resolution** : index

### Injecting Inner Beans
* inner beans are beans that are defined within the scope of another bean. Thus, a <bean/> element inside the <property/> or <constructor-arg/> elements is called inner bean

###  Injecting Collection
Spring offers four types of collection configuration elements

* **list** : This helps in wiring ie injecting a list of values, allowing duplicates.
* **set** : This helps in wiring a set of values but without any duplicates.
* **map** : This can be used to inject a collection of name-value pairs where name and value can be of any type.
* **props** : This can be used to inject a collection of name-value pairs where the name and value are both Strings.

**Spring Collection List Injection**
* Spring provides `<list>` tag to inject java `List `using spring application context XML. `<list>` is used within `<property>` or `<constructor-arg>`. To add values in the `List`, spring provides `<value>` that is nested within `<list>`.

      `<property name="myList">`
	  `<list>`
	       `<value>List Value A</value>`
	       `<value>List Value B</value>`
	  `</list>`
      `</property> `
**Spring Collection Set Injection**
* Spring provides `<set>` tag to inject java `Set `using spring application context XML. `<set>` is used within `<property>` or `<constructor-arg>`. To add values in the `Set`, spring provides `<value>` that is nested within `<set>`.
      
`<property name="mySet">`
          `<set>`
            `<value>Set Value A</value>`
            `<value>Set Value B</value>`
          `</set>`
      `</property> `

**Spring Collection Map Injection**
* Spring provides `<map>` tag to inject java `Map` using spring application context XML. `<map>` is used within `<property>` or `<constructor-arg>`. To add values in the Map, spring provides `<entry>` that is nested within` <map>`.

     ` <property name="myMap">`
	 `<map>`
            `<entry key="0" value="Map Value A"/>           `
            `<entry key="1" value="Map Value B"/>`
         `</map>`
      `</property>` 

**Spring Collection Properties Injection**
* Spring provides `<props>` tag to inject java `Properties `using spring application context XML. `<props>` is used within `<property>` or `<constructor-arg>`. To add values in the Properties, spring provides `<prop>` that is nested within `<props>`.

     ` <property name="myProp">`
	`<props>`
	    `<prop key="propKeyA">Prop Value A</prop>`
	    `<prop key="propKeyB">Prop Value B</prop>`
	`</props>`
      `</property> `  
### Injecting null and empty string values
*  `<property name = "fieldValue" value = ""/>`
* `<property name = "fieldValue"><null/></property>`