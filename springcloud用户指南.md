###  springcloud用户指南(jar包的版本问题可以自己git源代码，然后编译上传到自己公司的私服)


* 配置并且启动txManager,在aoolication.properties修改你的服务端口，redis配置，具体可以参考[配置详解](https://github.com/yu199195/happylifeplat-transaction/wiki/configuration%EF%BC%88%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3%EF%BC%89)

* 在你的springcloud服务端添加jar包，并在需要参与分布式事务的方法上添加 @TxTransaction注解
```java
<dependency>
    <groupId>com.happylifeplat.transaction</groupId>
    <artifactId>happylifeplat-transaction-tx-springcloud</artifactId>
</dependency>
```

* 配置applicationContext.xml,如下所示，如有其他问题可以参考[配置详解](https://github.com/yu199195/happylifeplat-transaction/wiki/configuration%EF%BC%88%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3%EF%BC%89)
```xml
<!-- Aspect 切面配置，是否开启AOP切面-->
   <aop:aspectj-autoproxy expose-proxy="true"/>
   <!--扫描分布式事务的包-->
   <context:component-scan base-package="com.happylifeplat.transaction.*"/>
   <!--启动类属性配置-->
   <bean id="txTransactionBootstrap" class="com.happylifeplat.transaction.core.bootstrap.TxTransactionBootstrap">
       <!--这里的url是txMangager的ip+端口-->
       <property name="txManagerUrl" value="http://192.168.1.66:8761"/>
       <property name="serializer" value="kryo"/>
       <property name="nettySerializer" value="kryo"/>
       <property name="blockingQueueType" value="Linked"/>
       <property name="compensation" value="true"/>
       <property name="compensationCacheType" value="db"/>
       <property name="txDbConfig">
           <bean class="com.happylifeplat.transaction.core.config.TxDbConfig">
               <property name="url"
                         value="jdbc:mysql://192.168.1.78:3306/order?useUnicode=true&amp;characterEncoding=utf8"/>
               <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
               <property name="password" value="password"/>
               <property name="username" value="xiaoyu"/>
           </bean>
       </property>
   </bean>
```

* 在springcloud的消费方，也是如上配置，配置好以后，启动项目.

* 如果有任何问题可以参考[springcloud-sample](https://github.com/yu199195/happylifeplat-transaction/tree/master/happylifeplat-transaction-tx-sample/happylifeplat-transaction-tx-springcloud-sample)

