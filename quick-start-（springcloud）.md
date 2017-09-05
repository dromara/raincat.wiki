## 快速体检，运行[springcloud-sample](https://github.com/yu199195/happylifeplat-transaction/tree/master/happylifeplat-transaction-tx-sample/happylifeplat-transaction-tx-springcloud-sample)（ 使用者JDK必须为1.8）
  ##### 步揍一：
    配置txManaager, 修改application.properties中你自己的redis配置    
    启动TxManagerApplication
  #####   注意：如果需要修改服务端口，则应该保证与eureka:client:serviceUrl:defaultZone中的端口一致

  #### 步揍二：
  *  引入依赖包（sample已经引入）
      ```
      <dependency>
             <groupId>com.happylifeplat.transaction</groupId>
             <artifactId>happylifeplat-transaction-tx-springcloud</artifactId>
             <exclusions>
                 <exclusion>
                     <groupId>org.mongodb</groupId>
                     <artifactId>mongo-java-driver</artifactId>
                 </exclusion>
             </exclusions>
         </dependency>
      ```
  *   执行 happylifeplat-transaction-tx-springcloud-sample 工程  sql文件 springcloud-sample.sql
  *   在每个工程下 application.yml 中配置您的数据库连接(只需要改ip和端口)
  *   在每个工程下 applicationContext.xml中的TxDbConfig 配置您的补偿数据库连接，最好与模块数据库一致  
  *   在需要做分布式事务的接口上加上注解  @TxTransaction （sample已经加上）
  *   依次启动AliPayApplication，WechatApplication ,PayApplication
  *   发起pay模块中的rest请求
       ```
       http://pay的ip:port/pay-service/pay/orderPay 可以看到三个数据库均插入数据
       http://pay的ip:port/pay-service/pay/aliPayFail 当alipay支付异常的时候，pay表的数据不会新增 alipay表不会新增 wechat表不会新增
       具体的请看项目中代码和描述
      ```