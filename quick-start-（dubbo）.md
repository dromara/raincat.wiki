  ### 快速体检，运行[dubbo-sample](https://github.com/yu199195/happylifeplat-transaction/tree/master/happylifeplat-transaction-tx-sample/happylifeplat-transaction-tx-dubbo-sample)（ 使用者JDK必须为1.8）
##### 步揍一：
  配置txManaager, 修改application.properties中你自己的redis配置    
  启动TxManagerApplication
#####   注意：如果需要修改服务端口，则应该保证与eureka:client:serviceUrl:defaultZone中的端口一致

#### 步揍二：
1.  引入依赖包（sample已经引入）
    ```java
    <dependency>
          <groupId>com.happylifeplat.transaction</groupId>
          <artifactId>happylifeplat-transaction-tx-dubbo</artifactId>
      </dependency>
    ```
2.   执行 happylifeplat-transaction-tx-dubbo-sample 工程  sql文件 dubbo-sample.sql
3.   在每个工程下的application.yml 中配置您的数据库连接(只需要改ip和端口)
4.   在工程下的spring-dubbo.xml 中配置您的zookeeper注册中心
5.   在每个工程下 applicationContext.xml中的TxDbConfig 配置您的补偿数据库连接，最好与模块数据库一致
6.   在需要做分布式事务的接口上加上注解  @TxTransaction （sample已经加上）
7.   依次启动order模块，stock 模块 ,consume模块
8.   访问http://192.168.1.73:8888/swagger-ui.html 进行测试体验