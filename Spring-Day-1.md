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

# Required Jars for Spring Core:
* core, beans, context, expression
* commons-logging

## Sample Bean.xml

`<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="person1" class="com.bcone.demo.Person">
    	<property name="name" value="Narendra"/>
    	<property name="age" value="68"/>
    	<property name="surName" value="Modi"/>
    	<property name="workPlace" value="India"/>
    </bean>
    <bean id="airtel" class="com.bcone.demo.nonIoC.Airtel"/>
    <bean id="sim" class="com.bcone.demo.nonIoC.Vodaphone"/>
</beans>`

