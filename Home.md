---
	

---



# **SpringCloud 伴我随行**



[TOC]



TODO:

  ![image-20210408222057883](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408222057883.png)



### SpringCloud介绍



![img](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/44a20wpkvtn.png)

![image-20210407170707704](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210407170707704.png)

**SpringClound**

就是分布式微服务架构的一站式解决方案，是多种微服务架构落地技术的集合体，俗称微服务全家桶。

**功能：**

服务注册与发现、服务调用、服务熔断、负载均衡、服务降级、服务消息队列、配置中心管理、服务网关、

服务监控、全链路追踪、自动化构建部署、服务定时任务调度操作

**版本对应**：https://start.spring.io/actuator/info

**Cloud升级与技术选型：**

![Cloud升级](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/Cloud升级.png)





### **父工程的创建**

路线：

![父工程的创建](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/父工程的创建.png)

`创建`

![image-20210408193923573](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408193923573.png)

`编辑器编码`

![image-20210408193812398](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408193812398.png)

`开启注解`

![image-20210408193825474](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408193825474.png)

`选择java版本`

![image-20210408194328379](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408194328379.png)

`在编辑器中隐藏不想显示的文件后缀类型`

![image-20210408193906937](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408193906937.png)



`pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.atguigu.springcloud</groupId>
  <artifactId>cloud2020</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>pom</packaging><!--1-->

  <name>Maven</name>
  <!-- FIXME change it to the project's website -->
  <url>http://maven.apache.org/</url>
  <inceptionYear>2001</inceptionYear>

  <distributionManagement>
    <site>
      <id>website</id>
      <url>scp://webhost.company.com/www/website</url>
    </site>
  </distributionManagement>

  <!--统一管理jar包版本-->
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
    <junit.version>4.12</junit.version>
    <log4j.version>1.2.17</log4j.version>
    <lombok.version>1.16.18</lombok.version>
    <mysql.version>5.1.47</mysql.version>
    <druid.version>1.1.16</druid.version>
    <mybatis.spring.boot.version>1.3.0</mybatis.spring.boot.version>
  </properties>

  <!--子模块继承之后，提供作用：锁定版本+子module不用groupId和version-->
  <dependencyManagement>
    <dependencies>
      <!--spring boot 2.2.2-->
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>2.2.2.RELEASE</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <!--spring cloud Hoxton.SR1-->
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>Hoxton.SR1</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <!--spring cloud alibaba 2.1.0.RELEASE-->
      <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-alibaba-dependencies</artifactId>
        <version>2.1.0.RELEASE</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>${mysql.version}</version>
      </dependency>
      <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid</artifactId>
        <version>${druid.version}</version>
      </dependency>
      <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>${mybatis.spring.boot.version}</version>
      </dependency>
      <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>${junit.version}</version>
      </dependency>
      <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
        <optional>true</optional>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <configuration>
          <fork>true</fork>
          <addResources>true</addResources>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```



最终父工程：

![image-20210408203151556](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210408203151556.png)

### Model

![image-20210409214641100](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210409214641100.png)

#### 建model

#### pom依赖

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>cloud2020</artifactId>
        <groupId>com.atguigu.springcloud</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-provider-payment8001</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid-spring-boot-starter</artifactId>
            <version>1.1.10</version>
        </dependency>
        <!--mysql-connector-java-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

#### 写yml

```yml
server:
  port: 8001  #服务端口号

spring:
  application:
    name: cloud-provider-service  #服务名
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource      #当前数据源操作类型
    driver-class-name: org.gjt.mm.mysql.Driver        #mysql驱动包
    url: jdbc:mysql://localhost:3306/db2019?useUnicode=true&characterEncoding-utr-8&useSSL=false
    username: root
    password: 3333

mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.atguigu.springcloud.entities       #所有Entity别名类所在包

```



#### 主启动类

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PaymentMain8001 {
    public static void main(String[] args) {
        SpringApplication.run(PaymentMain8001.class,args);
    }
}

```

#### 业务类

##### `建表sql`

```sql
CREATE TABLE `payment`(
	`id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT 'ID',
	`serial` varchar(200) DEFAULT '',
	PRIMARY KEY (`id`)
) ENGING=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8

```

##### `entities`

```java
package com.atguigu.springcloud.entities;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.io.Serializable;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class Payment implements Serializable { /*继承用于自动化部署*/
    private Long id;
    private String serial;
}

```



```java
//Json封装体CommentResult,传给前端，判断编码是否成功，成功才显示
package com.atguigu.springcloud.entities;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class CommonResult<T> {
    private Integer code;
    private String message;
    private T data;
    public CommonResult(Integer code,String message) { //泛型：如果装的payment 返回payment,装的order 返回order
        this(code,message,null);
    }
    //new CommonResult(200,'成功')。。？

}

```



##### `dao`

```java
package com.atguigu.springcloud.dao;

import com.atguigu.springcloud.entities.Payment;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;

@Mapper
public interface PaymentDao {
    int create(Payment payment);

    Payment getPaymentById(@Param("id") Long id);
}

```



```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.atguigu.springcloud.dao.PaymentDao">
    <insert id="create" parameterType="Payment" useGeneratedKeys="true" keyProperty="id" >
        insert into payment(serial) values (#{serial})
    </insert>


    <resultMap id="BaseResultMap" type="com.atguigu.springcloud.entities.Payment">
        <id column="id" property="id" jdbcType="BIGINT" />
        <result column="serial" property="serial" jdbcType="VARCHAR" />
    </resultMap>
    <select id="getPaymentById" parameterType="Long" resultMap="BaseResultMap" >
        select * from payment where id=#{id}
    </select>


</mapper>
```



##### `service`

```java
package com.atguigu.springcloud.service;

import com.atguigu.springcloud.entities.Payment;
import org.apache.ibatis.annotations.Param;

public interface PaymentService {
    int create(Payment payment);
    Payment getPaymentById(@Param("id") Long id);
}

```



```java
package com.atguigu.springcloud.service.impl;

import com.atguigu.springcloud.dao.PaymentDao;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.service.PaymentService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import javax.annotation.Resource;

@Service
public class PaymentServiceImpl implements PaymentService {
    @Resource
    private PaymentDao paymentDao;

    public int create(Payment payment) {
        return paymentDao.create(payment);
    }
    public Payment getPaymentById(Long id) {
        return paymentDao.getPaymentById(id);
    }
}

```



##### `controller`

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.service.PaymentService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.*;

import javax.annotation.Resource;

@RestController
@RequestMapping("/payment")
@Slf4j
public class PaymentController {
    @Resource
    private PaymentService paymentService;

    //只传给前端CommonResult，不需要前端了解其他的组件
    @PostMapping(value = "/create")
    public CommonResult create(Payment payment) {
        int result = paymentService.create(payment);
        log.info("*****插入结果："+result);
        if(result > 0) {
            return new CommonResult(200,"插入数据成功",result);
        }else {
            return new CommonResult(444,"插入数据失败",null);
        }
    }

    @GetMapping(value = "/get/{id}")
    public CommonResult getPaymentById(@PathVariable("id") Long id) {
        Payment payment = paymentService.getPaymentById(id);
        log.info("*****查询结果："+payment);
        if(payment != null) {
            return new CommonResult(200,"查询成功",payment);
        }else {
            return new CommonResult(444,"没有对应记录，查询ID:"+id,null);
        }

    }

}

```



#### devtools热部署

![image-20210409214726625](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210409214726625.png)

`模块`

```xml
        <!--热部署-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
```

`父工程`

```xml
  <!--热部署-->
  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <configuration>
          <fork>true</fork>
          <addResources>true</addResources>
        </configuration>
      </plugin>
    </plugins>
  </build>
```

`IDEA设置`

![image-20210409214329373](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210409214329373.png)

`ctrl+shift+alt+/`

![image-20210409214433230](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210409214433230.png)

![image-20210409214413380](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210409214413380.png)

`重启IDEA`



### 消费者模块

![image-20210410180546928](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210410180546928.png)



`创建model`

普通Maven

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>cloud2020</artifactId>
        <groupId>com.atguigu.springcloud</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-consumer-order80</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>



</project>
```

`写yml`

```yml
server:
  port: 86
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrderMain80 {
    public static void main(String[] args) {
        SpringApplication.run(OrderMain80.class,args);
    }
}
```

`entities`

```java
package com.atguigu.springcloud.entities;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class CommonResult<T>{
    private Integer code;
    private String message;
    private T data;
    public CommonResult(Integer code,String message) {
        this(code,message,null);
    }
}

```



```java
package com.atguigu.springcloud.entities;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import sun.rmi.runtime.Log;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class Payment {
    private Log id;
    private String serial;
}

```

`config`

```java
package com.atguigu.springcloud.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ApplicationContextConfig {
    @Bean
    public RestTemplate getRestTemplate() {
        return new RestTemplate();
    }
}
```

`controller`

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderController {
    private static final String PAYMENT_URL="http://localhost:8001";
    @Resource
    private RestTemplate restTemplate;

    @GetMapping("/consumer/payment/create")
    public CommonResult<Payment> create(Payment payment) {

        return restTemplate.postForObject(PAYMENT_URL+"/payment/create",payment,CommonResult.class);
    }

    @GetMapping("/consumer/payment/get/{id}")
    public CommonResult<Payment> getPayment(@PathVariable("id") Long id) {
        return restTemplate.getForObject(PAYMENT_URL+"/payment/get/"+id,CommonResult.class);
    }

}
```



![image-20210410181056211](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210410181056211.png)

重构：

`common模块`



```java
package com.atguigu.springcloud.entities;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class Payment {
    private Long id;
    private String serial;

}
```



```java
package com.atguigu.springcloud.entities;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
@Data
@AllArgsConstructor
@NoArgsConstructor
public class CommonResult<T> {  //泛型：如果装的payment 返回payment,装的order 返回order

    private Integer code;
    private String message;
    private T data;

    public CommonResult(Integer code,String message){
        this(code,message,null);
    }
}
```



```java
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-common</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>cn.hutool</groupId>
            <artifactId>hutool-all</artifactId>
            <version>5.1.0</version>
        </dependency>
    </dependencies>
</project>
```





# 核心知识学习

## Eureka

### 注册中心 Eureka

![img](https://img2018.cnblogs.com/blog/1117146/201905/1117146-20190510153141906-1290481315.png)

![image-20210417182416549](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210417182416549.png)

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-eureka-server7001</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>

        <!--引入我的自己的模块-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <!--eureka-server-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
        </dependency>
        <!--boot web actuator-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <!--一般通用配置-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
        </dependency>
    </dependencies>

</project>
```



`写yml`

```yaml
server:
  port: 7001

eureka:
  instance:
    hostname: eureka7001.com #eureka服务端的实例名称
  client:
    #false表示不向注册中心注册自己
    register-with-eureka: false
    #false表示自己端就是注册中心，我的职责就是维护服务实例，并不需要去检索服务
    fetch-registry: false
    service-url:
      #设置与Eureka Server交互的地址查询服务和注册服务都需要依赖这个地址，相互注册
      defaultZone: http://7002.cn.utools.club/eureka/


```



​	`主启动`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
//Eureka服务端
@EnableEurekaServer
public class EurekaMain7001 {
    public static void main(String[] args) {
        SpringApplication.run(EurekaMain7001.class,args);
    }
}

```





`入住服务`

```xml
        <!--eureka-client client入驻server -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
```



```yaml
server:
  port: 8002

spring:
  application:
    name: cloud-provider-service
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource      #当前数据源操作类型
    driver-class-name: org.gjt.mm.mysql.Driver        #mysql驱动包
    url: jdbc:mysql://localhost:3306/db2019?useUnicode=true&characterEncoding=utf-8&useSSL=false
    username: root
    password: 3333


mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.atguigu.springcloud.entities       #所有Entity别名类所在包

#服务入驻
eureka:
  client:
    #表示是否将自己注册进EurekaServer默认为true
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
  instance:
    instance-id: payment-8002
    prefer-ip-address: true  #mouse hover时显示IP地址
```



```java
@SpringBootApplication
@EnableEurekaClient
public class PaymentMain8002 {
    public static void main(String[] args) {
        SpringApplication.run(PaymentMain8002.class,args);
    }
}

```



`集群`

就是多注册几个。

<span id="logonRestTemplate" >`RestTemplate负载均衡`</span>



```java
package com.atguigu.springcloud.config;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ApplicationContextConfig {

    @Bean
    @LoadBalanced  //赋于 负载均衡的能力
    public RestTemplate getRestTemplate(){
        return new RestTemplate();
    }
}

```



```java
package com.atguigu.springcloud.controller;
import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;
import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderController {
    //    private static final String PAYMENT_URL="http://localhost:8001";
    //通过在eureka上注册过的微服务名称调用
    private static final String PAYMENT_URL = "http://CLOUD-PROVIDER-SERVICE";
    @Resource
    private RestTemplate restTemplate;

    @GetMapping("/consumer/payment/create")
    public CommonResult<Payment> create(Payment payment){
        return restTemplate.postForObject(PAYMENT_URL+"/payment/create",payment,CommonResult.class);
    }

    @GetMapping("/consumer/payment/get/{id}")
    public CommonResult<Payment> getPayment(@PathVariable("id") Long id){
        return restTemplate.getForObject(PAYMENT_URL+"/payment/get/"+id,CommonResult.class);
    }
}

```



`可选： mouse hover 显示ip`

```java
#服务入驻
eureka:
  client:
    #表示是否将自己注册进EurekaServer默认为true
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
  instance:
    instance-id: payment-8002
    prefer-ip-address: true  #mouse hover时显示IP地址
```



### 服务发现 Discovery



![image-20210417182416549](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210417182416549.png)



`注入与使用Discovery`

```java
//PaymentController
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.service.PaymentService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.client.discovery.DiscoveryClient;
import org.springframework.web.bind.annotation.*;

import javax.annotation.Resource;
import java.util.List;

@RestController
@Slf4j
public class PaymentController {
    @Resource
    private PaymentService paymentService;

    @Value("${server.port}")
    private String serverPort;

    @Resource
    private DiscoveryClient discoveryClient;
    //只传给前端CommonResult，不需要前端了解其他的组件
    @PostMapping(value = "/payment/create")
    public CommonResult create(@RequestBody Payment payment){
        int result = paymentService.create(payment);
        log.info("*****插入结果："+result);
        if(result > 0){
            return new CommonResult(200,"插入数据成功,serverPort="+serverPort,result);
        }else{
            return new CommonResult(444,"插入数据失败",null);
        }
    }
    @GetMapping(value = "/payment/get/{id}")
    public CommonResult getPaymentById(@PathVariable("id") Long id){
        Payment payment = paymentService.getPaymentById(id);
        log.info("*****查询结果："+payment);
        if(payment != null){
            return new CommonResult(200,"查询成功,serverPort="+serverPort,payment);
        }else{
            return new CommonResult(444,"没有对应记录,查询ID："+id,null);
        }
    }

    @GetMapping(value = "/payment/discovery")
    public Object discovery() {
        List<String> services = discoveryClient.getServices();
        for (String element :services) {
            log.info("*********element:"+element);
        }
        List<ServiceInstance> instances = discoveryClient.getInstances("CLOUD-PROVIDER-SERVICE");
        for (ServiceInstance instance : instances) {
            log.info(instance.getServiceId()+"\t"+instance.getHost()+"\t"+instance.getPort()+"\t"+instance.getUri());

        }
        return this.discoveryClient;
    }
}

```

`效果`

![image-20210417175651591](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210417175651591.png)

![image-20210417175612544](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210417175612544.png)

`禁止自我保护`

`--服务端`

```yaml
server:
  port: 7001

eureka:
  instance:
    hostname: eureka7001.com #eureka服务端的实例名称
  client:
    #false表示不向注册中心注册自己
    register-with-eureka: false
    #false表示自己端就是注册中心，我的职责就是维护服务实例，并不需要去检索服务
    fetch-registry: false
    service-url:
      #设置与Eureka Server交互的地址查询服务和注册服务都需要依赖这个地址
      defaultZone: http://7002.cn.utools.club/eureka/

  # ******下面的代码用来关闭Eureka服务端的自我保护机制******
  server:
    # 关闭自我保护机制，保证不可用的服务被及时剔除
    enable-self-preservation: false
    # 如果2秒内没有收到某个微服务的心跳，那就剔除该微服务，单位为毫秒
    eviction-interval-timer-in-ms: 2000
```

`客户端`

```yaml
server:
  port: 8002

spring:
  application:
    name: cloud-provider-service
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource      #当前数据源操作类型
    driver-class-name: org.gjt.mm.mysql.Driver        #mysql驱动包
    url: jdbc:mysql://localhost:3306/db2019?useUnicode=true&characterEncoding=utf-8&useSSL=false
    username: root
    password: 3333


mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.atguigu.springcloud.entities       #所有Entity别名类所在包

#服务入驻
eureka:
  client:
    #表示是否将自己注册进EurekaServer默认为true
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
  instance:
    instance-id: payment-8002
    prefer-ip-address: true  #mouse hover时显示IP地址

    #Eureka客户端向服务器端发送心跳的时间间隔 ，单位为秒（默认是30秒）
    lease-renewal-interval-in-seconds: 1
    #Eureka 服务端在收到最后一次心跳后等待时间上限，单位为秒（默认是90秒）,超时剔除服务
    lease-expiration-duration-in-seconds: 2
```



`效果`



## zookeeper

### zookeeper注册中心

概览：

> Linux端环境：就是在Linux上启用zookeeper,与查看上zookeeper注册的服务。

步骤说明：因为zookeeper要用到jdk,所以我们需要在linux上安装jdk，然后再配置使用zookeeper.也就是先配置jdk再配置zookeeper，才能使用zookeeper。

效果：我们使用Linux的ip地址与一般固定的2181端口用于注册中心给模块注册。然后我们用命令来查看在上面的服务列表可以看到我们注册的服务-> 模块上的具体信息, 这不懂？？

------

全局使用：解压命令：tar -zxvf 压缩包.tar.gz

**1、java-jdk **
【下载jdk1.8】（(我选择的是jdk-8u281-linux-x64.tar.gz)）:
https://www.oracle.com/cn/java/technologies/javase/javase-jdk8-downloads.html 
【配置环境变量】
export JAVA_HOME=/opt/jdk1.8.0_281
export CLASSPATH=.:$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar 
export PATH=$JAVA_HOME/bin:$HOME/bin:$HOME/.local/bin:$PATH

**2、zookeeper** 

(下载:  http://archive.apache.org/dist/zookeeper/zookeeper-3.4.9/?C=S;O=A)

【修改zookeeper包配置】

进入包根目录，mkdir data

进入包下的conf ,将 zoo_sample.cfg 复制一份并命名为 zoo.cfg

​	cp zoo_sample.cfg zoo.cfg

编辑  vi  zoo.cfg  修改dataDir为你的包路径下的data,这不会？？

【环境变量】
打开vim /etc/profile,在最后加入
export ZOOKEEPER_HOME=/opt/zookeeper-3.4.9
export PATH=.:$HADOOP_HOME/bin:$ZOOKEEPER_HOME/bin:$JAVA_HOME/bin:$PATH 

【设置zookeeper开机自启】
	1）进入/etc/init.d 然后  vi zookeeper,内容是：

```
#!/bin/sh
#chkconfig: 2345 80 90
#description:auto_run
#description:zookeeper
#processname:zookeeper
ZK_PATH=/opt/zookeeper-3.4.9
export JAVA_HOME=/opt/jdk1.8.0_281
case $1 in
         start) sh  $ZK_PATH/bin/zkServer.sh start;;
         stop)  sh  $ZK_PATH/bin/zkServer.sh stop;;
         status) sh  $ZK_PATH/bin/zkServer.sh status;;
         restart) sh $ZK_PATH/bin/zkServer.sh restart;;
         *)  echo "require start|stop|status|restart"  ;;
esac
```

​	2）注册为服务(就可以使用service来操作zookeeper了)
chkconfig --add zookeeper

​	3）添加操作zookeeper文件权限,否则4会提示没有权限
chmod a+xwr zookeeper  #如果没有权限

​	4）然后以服务的方式启动zookeeper
service zookeeper start

【关闭防火墙 !!】
[rooMode: standalone
t@localhost bin]#  systemctl stop firewalld   #关闭防火墙
[root@localhost bin]#  systemctl status firewalld   #查看防火墙是否关闭
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead) since 一 2021-04-19 21:01:41 PDT; 13s ago
...

【开启zookeeper注册中心功能】
service zookeeper start  #启动服务
ZooKeeper JMX enabled by default
Using config: /opt/zookeeper-3.4.9/bin/../conf/zoo.cfg
Starting zookeeper ... already running as process 2765.

service zookeeper status  #查看状态
ZooKeeper JMX enabled by default
Using config: /opt/zookeeper-3.4.9/bin/../conf/zoo.cfg
Mode: standalone

**<span id="zookeeper_show_service">【查看注册情况】</span>**
zookeeper>bin执行命令：
[root@localhost opt]# cd zookeeper-3.4.9/bin  #1、进入zookeeper的bin目录下
[root@localhost bin]# ./zk
zkCleanup.sh  zkCli.cmd     zkCli.sh      zkEnv.cmd     zkEnv.sh      zkServer.cmd  zkServer.sh   
[root@localhost bin]# ./zkCli.sh  #2、执行zkCli.sh
Connecting to localhost:2181
2021-04-19 21:39:27,413 [myid:] - INFO  [main:Environment@100] - Client environment:zookeeper.version=3.4.9-1757313, built on 08/23/2016 06:50 GMT
2021-04-19 21:39:27,423 [myid:] - INFO  [main:Environment@100] - Client environment:host.name=localhost
2021-04-19 21:39:27,423 [myid:] - INFO  [main:Environment@100] - Client environment:java.version=1.8.0_282
....
WatchedEvent state:SyncConnected type:None path:null
[zk: localhost:2181(CONNECTED) 0]    #3、说明代表成功



[zk: localhost:2181(CONNECTED) 9] ls /      #查看

[services, zookeeper]
[zk: localhost:2181(CONNECTED) 10] ls /services  #查看服务
[cloud-provider-payment, cloud-provider-payment-test]    #哪些服务注册在zookeeper上了
[zk: localhost:2181(CONNECTED) 11] ls /services/cloud-provider-payment       #查看服务名下有哪些模块
[ec071f77-3477-4be1-a625-ab5a015f6719]
[zk: localhost:2181(CONNECTED) 13]  get /services/cloud-provider-payment/ec071f77-3477-4be1-a625-ab5a015f6719     #查看模块具体信息（下面json字符串）
{"name":"cloud-provider-payment","id":"ec071f77-3477-4be1-a625-ab5a015f6719","address":"DESKTOP-HPKMNTJ","port":8004,"sslPort":null,"payload":{"@class":"org.springframework.cloud.zookeeper.discovery.ZookeeperInstance","id":"application-1","name":"cloud-provider-payment","metadata":{}},"registrationTimeUTC":1618903366771,"serviceType":"DYNAMIC","uriSpec":{"parts":[{"value":"scheme","variable":true},{"value":"://","variable":false},{"value":"address","variable":true},{"value":":","variable":false},{"value":"port","variable":true}]}}

...



> 服务模块: zookeeper注册中心在Linux中部署好后，我们可以让服务模块注册上传，那怎么写这样的模块呢？也就是创建一个可以注册到时注册中心上的服务模块。

效果：注册上去后，我们在Linux中使用命令可以看到服务名下的节点（服务模块）

`创建模块`

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-provider-payment8004</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--springboot整合zookeeper客户端-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-zookeeper-discovery</artifactId>
            <!--先排除自带的zookeeper3.5.3-->
            <exclusions>
                <exclusion>
                    <groupId>org.apache.zookeeper</groupId>
                    <artifactId>zookeeper</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!--添加zookeeper3.4.14版本-->
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.14</version>
            <exclusions>
                <exclusion>
                    <groupId>log4j</groupId>
                    <artifactId>log4j</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>org.slf4j</groupId>
                    <artifactId>slf4j-log4j12</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!--Springboot整合web组件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--引入自定义的api通用包，可以使用payment支付Entity-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yml`

```yaml
#8004表示注册到zookeeper服务器的支付服务提供者端口号
server:
  port: 8004

#服务别名----注册zookeeper到注册中心名称
spring:
  application:
    name: cloud-provider-payment
  cloud:
    zookeeper:
      connect-string: 192.168.44.130:2181

```

`主启动类`

```java
package com.atguigu.springcloud;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient  //该注解用于想使用consul或者zookeeper作为注册中心时注册服务
public class PaymentMain8004 {
    public static void main(String[] args) {
        SpringApplication.run(PaymentMain8004.class,args);
    }
}
```

`业务`

controller

```java
package com.atguigu.springcloud.controller;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.UUID;

@RestController
@Slf4j
public class PaymentController {
    @Value("${server.port}")
    private String serverPort;

    @GetMapping(value = "/payment/zk")
    public String paymentzk(){
        return "springcloud with zookeeper："+serverPort+"\t"+ UUID.randomUUID().toString();
    }
}
```



`在linux上查看服务` <a href="#zookeeper_show_service">按住ctr去看</a>





>3、zookeeper是临时还是持久节点

简要： 当我们注册上去后，是可以在zookeeper注册中心看到某服务名的节点的，但如果该节点对应的服务关闭了，也就是zookeeper接收不到该服务的心跳了，等下就会该节点主会被删除，下次恢复后，节点值不是之前的节点值了，也就是zookeeper一定时间接收不到服务的心跳后一定时间后服务对应的节点会被删除，下次注册进来与前一次无关系。



### zookeeper服务发现

> 概述： 当我们的生产都注册zookeeper后，我们注册上面的消费都需要调用zookeeper上的生产者。也就是生产者与消费者都注册进zookeeper后，我们消费都用RestTemplate来调用生产都接口。

步骤说明： 创建消费者服务模块 ->RestTemplate通过服务发现来调用生产者中的接口。

开始：

`建model` 

创建名为 cloud-consumerzk-order8080 的maven模块。

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-consumerzk-order8080</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--springboot整合zookeeper客户端-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-zookeeper-discovery</artifactId>
            <!--先排除自带的zookeeper3.5.3-->
            <exclusions>
                <exclusion>
                    <groupId>org.apache.zookeeper</groupId>
                    <artifactId>zookeeper</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!--添加zookeeper3.4.14版本-->
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.14</version>
            <exclusions>
                <exclusion>
                    <groupId>log4j</groupId>
                    <artifactId>log4j</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>org.slf4j</groupId>
                    <artifactId>slf4j-log4j12</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!--Springboot整合web组件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--引入自定义的api通用包，可以使用payment支付Entity-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yml`

```yaml
server:
  port: 8080
spring:
  application:
    name: cloud-consumer-order
  cloud:
    #注册到zookeeper地址
    zookeeper:
      connect-string: 192.168.44.130:2181
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class OrderZKMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(OrderZKMain8080.class,args);
    }
}
```

`业务`

将RestTemplate注入Springboot作为组件

```java
package com.atguigu.springcloud.config;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ApplicationContextConfig {
    @Bean
    @LoadBalanced
    public RestTemplate getRestTemplate() {
        return new RestTemplate();
    }
}

```

controller

```java
package com.atguigu.springcloud.controller;

import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderZKController {
    public static final String INVOKE_URL = "http://cloud-provider-payment";
    @Resource
    private RestTemplate restTemplate;

    @GetMapping(value = "/consumer/payment/zk")
    public String paymentInfo() {
        String result = restTemplate.getForObject(INVOKE_URL + "/payment/zk", String.class);
        return result;
    }
}

```



`测试`

http://127.0.0.1:8080/consumer/payment/zk







## Consul



### Consul 注册中心

> Consul简介： 提供服务发现，健康监测、KV存储、多数据中心、可视化Web界面，它是用Go语言编写的。

官网：https://learn.hashicorp.com/consul

下载：https://www.consul.io/downloads   /   https://releases.hashicorp.com/consul/

使用：

> 它是一个可直接命令运行程序，在consul所在目录下查看版本 consul --version,运行 consul agent -dev
>
> 浏览器打开web界面：http://127.0.0.1:8500/ ，到此Consul 注册中心完成了，就这不懂？？



> 消费者模块：创建一个浪费者模块与上面zookeeper一样，只是换了注册中心的yml配置与pom的依赖。
>
> 也就是想要加入在Consul注册中心中，需要加入Consul的依赖与对应的yml配置。这不懂？？

步骤说明：创建一个模块，改pom，写yml, 主启动， 业务controll

消费模块开始：

`创建一个模块` ：创建 cloud-providerconsul-payment8006  Maven模块

`改pom`  ：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-providerconsul-payment8006</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>


    <dependencies>
        <!--springboot整合consul客户端-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-consul-discovery</artifactId>
        </dependency>
        <!--consul 建康检测报错用到,如果不报错可不用-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!--Springboot整合web组件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--引入自定义的api通用包，可以使用payment支付Entity-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yml`

```yaml
server:
  port: 8006
spring:
  application:
    name: consul-provider-payment
#####consul 注册中心地址
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        #hostname: 127.0.0.1
        service-name: ${spring.application.name}
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class PaymentMain8006 {
    public static void main(String[] args) {
        SpringApplication.run(PaymentMain8006.class,args);
    }
}
```

`业务`

```java
package com.atguigu.springcloud.controller;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.UUID;

@RestController
@Slf4j
public class ConsulPaymentController {
    @Value("${server.port}")
    private String serverPort;

    @RequestMapping(value = "/payment/consul")
    public String paymentConsul() {
        return "springCloud with consul: "+serverPort+"\t   "+ UUID.randomUUID().toString();
    }
}
```



### Consul 服务发现

> 消费者模块： Consul 注册中心及消费者注册到Consul上去后，下面我们需要创建一个消费者模块，像zookeeper与Eureka一样进行服务发现，也就是创建一个消费模块并将之注册到Consul注册中心上，然后再进行调用消费者接口，这不懂？？

步骤：创建模块 ->改pom ->写yml ->主启动类 ->业务

`创建模块`  创建 cloud-consumerconsul-order8080

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-consumerconsul-order8080</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--springboot整合consul客户端-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-consul-discovery</artifactId>
        </dependency>
        <!--consul 建康检测报错用到-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!--Springboot整合web组件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--引入自定义的api通用包，可以使用payment支付Entity-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yml `

```yaml
server:
  port: 8080
spring:
  application:
    name: consul-consumer-payment
  #####consul 注册中心地址
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        #hostname: 127.0.0.1
        service-name: ${spring.application.name}
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class ConsulPaymentMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(ConsulPaymentMain8080.class,args);
    }
}
```

`业务`

注册RestTemplate组件到springboot

```java
package com.atguigu.springcloud.config;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ApplicationContextConfig {
    @Bean
    @LoadBalanced
    public RestTemplate getRestTemplate() {
        return new RestTemplate();
    }
}
```

controller

```java
package com.atguigu.springcloud.controller;

import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import javax.annotation.Resource;

@RestController
@Slf4j
public class ConsulPaymentController {
    public static final String INVOKE_URL = "http://consul-provider-payment";
    @Resource
    private RestTemplate restTemplate;

    @GetMapping(value = "/consumer/payment/consul")
    public String paymentInfo() {
        String result = restTemplate.getForObject(INVOKE_URL + "/payment/consul", String.class);
        return result;
    }
}
```



## CAP 说明

分布式系统（distributed system）正变得越来越重要，大型网站几乎都是分布式的。分布式系统的最大难点，就是各个节点的状态如何同步。CAP 定理是这方面的基本定理，也是理解分布式系统的起点。

分区：一台服务器放在中国，另一台服务器放在美国，这就是两个区；

> 一致性（C）：写操作之后的读操作，是立即返回，还是等分区数据同步保证数据一致性再可读操作。

> 可用性（A）：Availability 中文叫做"可用性"，意思是只要收到用户的请求，服务器就必须给出回应。

> 分区容错性（p）：一台服务器放在中国，另一台服务器放在美国，这就是两个区，它们之间可能无法通信。

> 相互关系

![img](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/bg2018071607.jpg)

一般来说，分区容错无法避免，因此可以认为 CAP 的 P 总是成立。CAP 定理告诉我们，剩下的 C 和 A 无法同时做到。

只能CP与AP，因为CA是相互矛盾的，如果想要保存数据一致性就不能保证可用性，可用性又要求请求即返回，所以不能保证数据一致性。

Eureka(AP),而zookeeper与consul是CP.

还不懂？强烈推荐阅读：https://www.ruanyifeng.com/blog/2018/07/cap.html



## Ribbon 服务调用（负载均衡）

>Ribbon是进程内的LB，还有一种是集中式的LB  (nginx) ，LB是负均衡，比如一个人去医院，人家一看你口腔肿了，好那你去口腔科，这是集中式的LB，而口腔科有很多医生，谁给你看这时就是进程内的LB。这不懂？？也就是都是属性LB负载均衡，只不过集中式在进程内的前面。
>
>具体：集中式负责把访问请求通过某种策略发至服务提供方；进程内的集成于消费方进程。且RestTemplate + 负载均衡 = Ribbon



#### RestTemplate学习

> RestTemplate: 上面也用到了RestTemplate，因为Ribbon是是RestTemplate的包装，所以我们需要再认识认识RestTemplate.
>
> <a href="#logonRestTemplate">RestTemplate注册到SpringBoot组件</a>后，我们在使用RestTemplate进行负载均衡访问API时有两种，分别get/postForObject返回的是json,与get/postForEntity它返回的是更详细的内容entity.getBody也是json。也是一个直接json，另一种是更详细的信息，不仅包含json还是状态码等。不懂？？

以下步骤： 是get/postForObject与get/postForEntity 的示例



```java
package com.atguigu.springcloud.controller;
import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;
import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderController {
    //    private static final String PAYMENT_URL="http://localhost:8001";
    //通过在eureka上注册过的微服务名称调用
    private static final String PAYMENT_URL = "http://CLOUD-PROVIDER-SERVICE";
    @Resource
    private RestTemplate restTemplate;

    //get/postForObject --!!!----------
    @GetMapping("/consumer/payment/create")
    public CommonResult<Payment> create(Payment payment){
        return restTemplate.postForObject(PAYMENT_URL+"/payment/create",payment,CommonResult.class);
    }

    @GetMapping("/consumer/payment/get/{id}")
    public CommonResult<Payment> getPayment(@PathVariable("id") Long id){
        return restTemplate.getForObject(PAYMENT_URL+"/payment/get/"+id,CommonResult.class);
    }

    
    //get/postForEntity --!!!----------
    @GetMapping("/consumer/payment/getForEntity/{id}")
    public CommonResult<Payment> getPayment2(@PathVariable("id") Long id){
        ResponseEntity<CommonResult> entity = restTemplate.getForEntity(PAYMENT_URL + "/payment/get/" + id, CommonResult.class);
        if(entity.getStatusCode().is2xxSuccessful()) {
            return entity.getBody();
        }else {
            return new CommonResult<>(444,"操作失败");
        }
    }
    @GetMapping("/consumer/payment/createForEntity")
    public CommonResult<Payment> create2(Payment payment){
        ResponseEntity<CommonResult> entity = restTemplate.postForEntity(PAYMENT_URL + "/payment/create", payment, CommonResult.class);
        if(entity.getStatusCode().is2xxSuccessful()) {
            return entity.getBody();
        }else {
            return new CommonResult<>(444,"操作失败");
        }
    }
}

```

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210422170313954.png)



#### Ribbon默认负载均衡轮询算法

>简介：Ribbon有很多负载均衡的算法。下面演示的是随机的。不懂？也就是使用Ribbon进行服务调用，负载均衡演示的是随机。

以下步骤：引入pom，因为Eureka已经依赖了 spring-cloud-starter-netflix-ribbon ,不信？你点击Eureka的依赖，搜索一下ribbon ——>

注意： 官方文档明确给出了警告：

![在这里插入图片描述](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/20200313152118177.png)

这个自定义配置类不能放在 @ComponentScan 所扫描的当前包下以及子包下，否则自定义的配置类就会被所有的 Ribbon 客户端所共享，达不到特殊化定制的目的了。也就是我们在创建与启动类不同目录下。我们选择在`com.atguigu.myRule`与`com.atguigu.springcloud`同级，即myRule下创建自定义的配置类。——>

再在主启动类将服务与策略绑定。



具体：

`依赖`

写Eureka依赖后，无须再写Ribbon的依赖  spring-cloud-starter-netflix-ribbon

`自定义配置类`

```java
package com.atguigu.myRule;

import com.netflix.loadbalancer.IRule;
import com.netflix.loadbalancer.RandomRule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * 自定义负载均衡规则类
 */
@Configuration
public class MySelfRule {
    @Bean
    public IRule myRule(){
        return new RandomRule();
    }
}
```

`主启动类`

```java
package com.atguigu.springcloud;
import com.atguigu.myRule.MySelfRule;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;
import org.springframework.cloud.netflix.ribbon.RibbonClient;

@SpringBootApplication
@EnableEurekaClient
//服务与策略绑定
@RibbonClient(name = "CLOUD-PROVIDER-SERVICE",configuration = MySelfRule.class)
public class OrderMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(OrderMain8080.class,args);
    }
}
```

`使用`

RestTemplate就是使用。不知道？？ <a href="#logonRestTemplate">学习</a>  使用过程就是将RestTemplate注入到Springboot组件中，然后在Controller使用RestTemplate进行`服务`调用即可。



`手写轮询算法`

一以下步骤：不用原来的算法，即注释掉RestTemplate注册到Springboot组件上的@LoadBalanced，没有该注释当不具备负载均衡。我们写轮询，该算法的使用是，输入该服务下的所有节点List<ServiceInstance>,输出其中某个节点，即让我们选择出一个节点。返回给调用者（Controller中的API方法），获取调用节点的getUri方法获取uri,然后api方法再具体访问某个请求。 不懂？？也就是帮人家在指定服务中选一个节点。

——注释——

```java
package com.atguigu.springcloud.config;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ApplicationContextConfig {

    @Bean
    //@LoadBalanced  //赋于 负载均衡的能力  轮询算法第一步
    public RestTemplate getRestTemplate(){
        return new RestTemplate();
    }
}
```

——开始我们的轮询算法：创建一个接口——

```
package com.atguigu.springcloud.lb;

import org.springframework.cloud.client.ServiceInstance;

import java.util.List;
//第二步
public interface LoadBalancer {
    ServiceInstance instances(List<ServiceInstance> serviceInstances);
}

```

——实现类——

```java
package com.atguigu.springcloud.lb;

import org.springframework.cloud.client.ServiceInstance;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

@Component //第三步
public class MyLB implements LoadBalancer{
    private AtomicInteger atomicInteger = new AtomicInteger(0);
    //作用： 记录访问次数
    public  int getAndIncrement() {

        int current;//0/1
        int next;//1/2
        do {
            current = this.atomicInteger.get(); //0-1/1-2
            next = current >= 2147483647 ? 0 : current+1;
        }while (! this.atomicInteger.compareAndSet(current,next));
        System.out.println("*****next: "+next);
        return next;//1/2/3/4/5
    }


    @Override
    public ServiceInstance instances(List<ServiceInstance> serviceInstances) {
        int index = getAndIncrement() % serviceInstances.size();
        //返回要访问的具体server
        return serviceInstances.get(index);
    }
}

```

——使用——

```java
package com.atguigu.springcloud.controller;
import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.lb.LoadBalancer;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.client.discovery.DiscoveryClient;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;
import javax.annotation.Resource;
import java.net.URI;
import java.util.List;

@RestController
@Slf4j
public class OrderController {
    //通过在eureka上注册过的微服务名称调用
    private static final String PAYMENT_URL = "http://CLOUD-PROVIDER-SERVICE";
    //1、依赖注入
    @Resource
    private RestTemplate restTemplate;
    @Resource
    private LoadBalancer loadBalancer;	
    @Resource
    private DiscoveryClient discoveryClient;

    
    @GetMapping(value = "/consumer/payment/lb")
    public String getPaymentLB() {
        List<ServiceInstance> instances = discoveryClient.getInstances("CLOUD-PROVIDER-SERVICE");
        if(instances == null || instances.size() <= 0) {
            return  null;
        }
        //使用！！
        ServiceInstance serviceInstance = loadBalancer.instances(instances);
        URI uri = serviceInstance.getUri();
        System.out.println("****选中server的uri："+uri);
        return restTemplate.getForObject(uri+"/payment/lb",String.class);
    }
}

```



## OpenFeign 服务调用（负载均衡）

![在这里插入图片描述](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/20200518135903121.JPG)

>它的使用方式非常简单，我们概述一下，Feign是Springcloud组件中的一个轻量级Restful的HTTP服务客户端，Feign内置了Ribbon，用来做客户端负载均衡，去调用服务注册中心的服务。Feign的使用方式是：使用Feign的注解定义接口，调用这个接口，就可以调用服务注册中心的服务
>`OpenFeign是springcloud在Feign的基础上支持了SpringMVC的注解，如@RequestMapping等等。`OpenFeign的@FeignClient可以解析SpringMVC的@RequestMapping注解下的接口，并通过动态代理的方式产生实现类，实现类中做负载均衡并调用其他服务。

>使用说明：创建一个module，引入OpenFeign的依赖，就一个 `spring-cloud-starter-openfeign`, 且它
>
>也像`spring-cloud-starter-netflix-eureka-client`依赖一样引入了ribbon,因为openfeign是内置了ribbon的。yml就eureka的注册中心与服务端口配置，主启动类加一个注解激活OpenFeign, 主要是业务类，openfeign使我们像调用service一样使用生产者的API，但我们需要写配配置这个”浮在表面“的service，也就是注解+方法，这个方法就是消费端Controller方法上的注解与方法声明（复制过来即可）。不懂？？也就是配置好模块的必须环境后，如依赖，激活OpenFeign后，余下工作就是service了，而service就是注解+复制过来的方法头。

OpenFeign做负载均衡步骤： 创建module，改pom,写yml，主启动类，业务

`创建模块`

cloud-consumer-feign-order8080

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-consumer-feign-order8080</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--openfeign-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
        <!--eureka client-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        <!--引入自定义的api通用包，可以使用Payment支付Entity-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <!--web-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <!--一般基础通用配置-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yml`

```yaml
server:
  port: 8080
eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients  //激活OpenFeign
public class OrderFeignMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(OrderFeignMain8080.class,args);
    }
}
```

`业务`

service

```java
package com.atguigu.springcloud.service;

import com.atguigu.springcloud.entities.CommonResult;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@Component
@FeignClient(value = "http://CLOUD-PROVIDER-SERVICE")  ////指定调用哪个微服务
public interface PaymentFeignService {

    @GetMapping(value = "/payment/get/{id}")
    public CommonResult getPaymentById(@PathVariable("id") Long id);
}
```

controller调用service

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.service.PaymentFeignService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderFeignController {
    @Resource
    private PaymentFeignService paymentFeignService;

    @GetMapping("/consumer/payment/get/{id}")
    public CommonResult<Payment> getPaymentById(@PathVariable("id") Long id) {
        return paymentFeignService.getPaymentById(id);
    }
}
```



> OpenFeign超时控制 : 两端，消费者调用生产者超时控制，有两种，即两种建立连接的超时控制与建立连接到返回资源给消费者的超时控制。不懂？？就是生产者可能获取资源需要3秒，但消费端它只能等1秒。且OpenFeign 默认超时时候是1秒，这里我们可能需要修改超时时间，这就是超时控制。

以下测试步骤：在消费者端创建一个耗时的API -> 消费者OpenFeign写入到Service接口 -> Controller调用service -> 访问出现500超时错误 -> 进行超时控制 -> 访问正常

`消费端写一个耗时的API`

```java
...
@GetMapping(value = "/payment/timeout")
    public String getPaymentTimeout() {
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        return serverPort;
    }
...
```

` 消费者OpenFeign写入到Service接口`

```java
package com.atguigu.springcloud.service;

import com.atguigu.springcloud.entities.CommonResult;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@Component
@FeignClient(value = "http://CLOUD-PROVIDER-SERVICE")  ////指定调用哪个微服务
public interface PaymentFeignService {

    @GetMapping(value = "/payment/get/{id}")
    public CommonResult getPaymentById(@PathVariable("id") Long id);

    //”浮在表面“的耗时API
    @GetMapping(value = "/payment/timeout")
    public String getPaymentTimeout();
}
```

`OpenFeign消费端 Controller调用service`

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.entities.CommonResult;
import com.atguigu.springcloud.entities.Payment;
import com.atguigu.springcloud.service.PaymentFeignService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderFeignController {
    @Resource
    private PaymentFeignService paymentFeignService;

    @GetMapping("/consumer/payment/get/{id}")
    public CommonResult<Payment> getPaymentById(@PathVariable("id") Long id) {
        return paymentFeignService.getPaymentById(id);
    }
    @GetMapping(value = "/consumer/payment/timeout")
    public String getPaymentTimeout() {
        return paymentFeignService.getPaymentTimeout();
    }
}

```

`访问测试`

http://127.0.0.1:8080/consumer/payment/timeout

![image-20210424002504424](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424002504424.png)

`超时控制`

```yaml
server:
  port: 8080
eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
ribbon:
  ReadTimeout: 5000  #建立连接超时时间
  ConnectTimeout: 5000 #建立连接到服务器读取到杉资源所用的时间
```

`结果`

访问正常

步骤：对fs 模块的方法进行逐一讲解



>OpenFeign日志增强： 就是对OpenFeign负载均衡的API进行日志增强。我们访问被日志增强的API，在控制台就可以看到详细的日志输出。

以下步骤：向SpringBoot注册加入`Logger.Level` 为组件。 ->  然后进行日志配置，即哪些Service进行日志增强。-> 测试 -> 查看控制台

`注册组件`

```java
package com.atguigu.springcloud.config;

import feign.Logger;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FeignConfig {
    @Bean
    Logger.Level feignLoggerLevel() {
        return Logger.Level.FULL;
    }

}
```

`yml配置`

```yaml
server:
  port: 8080
eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
ribbon:
  ReadTimeout: 5000  #建立连接超时时间
  ConnectTimeout: 5000 #建立连接到服务器读取到杉资源所用的时间
logging:
  level:
    #feign日志以什么级别监控哪个接口
    com.atguigu.springcloud.service.PaymentFeignService: debug
```

`测试`

启动注册中心与生产者端，再启动我们消费端，访问调用了 PaymentFeignService 接口API的Controller方法。

`查看控制台`

![image-20210424200356472](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424200356472.png)

## Hystrix 

> Hystrix ：为解决服务雪崩而生，形成原因分为三个阶段，服务提供者不可用，重试加大请求流量，服务调用者不可用。
>
> Hystrix是一个用于处理分布式系统的延迟和容错的开源库，在分布式系统里，许多依赖不可避免的会调用失败，比如超时，异常等，Hystrix能够保证在一个依赖出问题的情况下，不会导致整体服务失败，避免级联故障，以提高分布式系统的弹性。
>
> ”断路器“本身是一种开关装置，当某个服务单元发生故障之后，通过断路器的故障监控（类似熔断保险丝），向调用方返回一个符合预期，可处理的备选响应（FallBack） ，而不是长时间的等待或者抛出调用方无法处理的异常，这样就保证了服务调用方的线程不会地被长时间，不必要地占用，从而避免了故障在分布式系统中蔓延，乃至雪崩。



![这里写图片描述](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/20171108164858509)

![这里写图片描述](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/20171108170359201)



> Hystrix 重要概念
>
> 服务降级（fallback）：不让客户端等待并立刻返回一个友好提示。导致服务降级的原因有以下几点，程序运行异常，超时，服务熔断触发服务降级，线程池/信号量打满也会导致服务降级
>
> 服务熔断（break）：类比保险丝达到最大服务访问后，直接拒绝访问，拉闸限电，然后调用服务降级的方法并返回友好提示。
>
> 服务限流(flowlimit)： 都给我一个一个来。

>开始：我们先开始创建基本的模块`cloud-provider-hystrix-payment8001`，有两个方法一个正常的API一个延时的API，然后进行高并发测试，用的是JMeter，使用方式是先添加线程组，再配置并发量，线程组上加http请求。然后查看我们正常API的访问速度，结果由秒开变为要等待。不懂？？也就是创建一个用于高并发测试的模块。
>
>

以下步骤：创建模块 cloud-provider-hystrix-payment8001 -> 改pom -> 写yml -> 业务 -> JMeter高并发测试

`创建模块`

 cloud-provider-hystrix-payment8001

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-provider-hystrix-payment8001</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>
    <dependencies>
        <!--hystrix-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
        </dependency>

        <!--Eureka依赖-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        <!--引入公共模块坐标-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <!--热部署插件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>


</project>
```



`写yml`

```yaml
server:
  port: 8001

#微服务名称
spring:
  application:
    #入驻进Eureka服务器的名称
    name: cloud-provider-hystrix-payment

#Eureka
eureka:
  client:
    #表示是否将自己注册进EurekaServer，默认为true
    register-with-eureka: true
    #表示是否从EurekaServer中抓取已有的注册信息，默认为true，单节点无所谓，集群必须设置为true才能默认ribbon使用负载均衡
    fetch-registry: true
    service-url:
      #注册地址
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
```

`业务`

service

```java
package com.atguigu.springcloud.service;

import org.springframework.stereotype.Service;

import java.util.concurrent.TimeUnit;

@Service
public class PaymentHystrixService {
    /**
     * 正常访问
     */
    public String paymentInfo_OK(Long id) {
        return "线程池： "+Thread.currentThread().getName()+"   paymentInfo_OK id: "+id+"\t哈哈";
    }
    /**
     * 模拟出错
     */
    public String paymentInfo_TimeOut(Long id){
        int timeNum = 3;
        try {
            TimeUnit.SECONDS.sleep(timeNum);
        }catch (InterruptedException e) {
            e.printStackTrace();
        }
        return "线程池：   "+Thread.currentThread().getName()+"   paymentInfo_Timeout id: "+id+"\t耗时"+timeNum+"秒钟";
    }
}
```

controller

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.service.PaymentHystrixService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
public class PaymentController {
    @Resource
    private PaymentHystrixService paymentHystrixService;
    @Value("${server.port}")
    private String serverPost;

    //正常访问
    @GetMapping("/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id){
        return paymentHystrixService.paymentInfo_OK(id);
    }
    //延时访问
    @GetMapping("/payment/hystrix/Timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Long id){
        return paymentHystrixService.paymentInfo_TimeOut(id);
    }

}
```



<span id="test_8001">`高并发测试`</span>

![image-20210424222721020](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424222721020.png)

![image-20210424222733151](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424222733151.png)

![image-20210424222755162](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424222755162.png)

![image-20210424222809043](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210424222809043.png)



> Hystrix 加入8080高并发测试 ： 就是完成了8001即消费端API的高压测试后，再加入8001的消费端8080，再调用其API进行高并发测试。

以下步骤： 创建模块 `cloud-consumer-feign-hystrix-order-8080` -> 改pom ->  写yml -> 主启动类  -> 业务类 -> 测试

`创建模块`

模块名：cloud-consumer-feign-hystrix-order-8080

`改pom`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>springcloud2021</artifactId>
        <groupId>com.atguigu</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>cloud-consumer-feign-hystrix-order-8080</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--openfeign-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
        
        <!--hystrix-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
        </dependency>

        <!--Eureka依赖-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        <!--引入公共模块坐标-->
        <dependency>
            <groupId>com.atguigu</groupId>
            <artifactId>cloud-common</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <!--热部署插件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`写yaml`

```yaml
server:
  port: 8080

eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
ribbon:
  ReadTimeout: 5000  #建立连接超时时间
  ConnectTimeout: 5000 #建立连接到服务器读取到杉资源所用的时间
```

`主启动类`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients
public class OrderHystrixMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(OrderHystrixMain8080.class,args);
    }
}
```

`业务类`

service

```java
package com.atguigu.springcloud.service;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@Component
@FeignClient(value = "CLOUD-PROVIDER-HYSTRIX-PAYMENT")
public interface PaymentHystrixService {
    //正常访问
    @GetMapping("/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id);
    //延时访问
    @GetMapping("/payment/hystrix/Timeout/{id}")``
    public String paymentInfo_TimeOut(@PathVariable("id") Long id);
}
```


controller

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.service.PaymentHystrixService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderHystrixController {
    @Resource
    private PaymentHystrixService paymentHystrixService;

    //正常访问
    @GetMapping("/consumer/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id) {
        String info_ok = paymentHystrixService.paymentInfo_OK(id);
        return info_ok;
    }
    //延时访问
    @GetMapping("/consumer/payment/hystrix/Timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Long id) {
        String timeOut = paymentHystrixService.paymentInfo_TimeOut(id);
        return timeOut;
    }
}
```

`测试`

测试对象就是8001  <a href="#test_8001">还不会?</a>

结果：访问秒开变转圈，甚至超时



>服务降级(FallBack)： 即当我们方法比如8001服务提供者，服务超时、程序出错、消费端宕机与服务熔断时，就进行服务降级，返回给用户一个友好的提示。不懂？？ 即访问的API 出现问题了，转调用其它API，该API可以返回友好提示。

以下步骤：在可能会出错访问超时的模块的主启动类加入服务降级的激活注解 `@EnableCircuitBreaker`  ,然后在可能会服务超时或出错的API加入注解 ->  然后进行方法超时（注解指定超时触发降级时间）与设置API出错进行测试 -> 浏览器查看是否触发服务降级返回的内容 -> 消费端也进行服务降级 -> 浏览器测试是否触发消费端服务降级 -> 全局默认FallBack ->  测试消费方调用生产方，服务端宕机，进行服务降级

`主启动类加注解`

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;

@SpringBootApplication
@EnableEurekaClient
@EnableCircuitBreaker  //服务降级
public class PaymentHystrixMain8001 {
    public static void main(String[] args) {
        SpringApplication.run(PaymentHystrixMain8001.class,args);
    }
}
```



`APIl加服务降级注解`

```java
package com.atguigu.springcloud.service;

import com.netflix.hystrix.contrib.javanica.annotation.HystrixCollapser;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixCommand;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixProperty;
import org.springframework.stereotype.Service;

import java.util.concurrent.TimeUnit;

@Service
public class PaymentHystrixService {
    /**
     * 正常访问
     */
    public String paymentInfo_OK(Long id) {
        return "线程池： "+Thread.currentThread().getName()+"   paymentInfo_OK id: "+id+"\t哈哈";
    }
    /**
     * 模拟出错
     */
    @HystrixCommand(fallbackMethod = "paymentInfo_TimeOutHandler", commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds",value = "3000")}
    )
    public String paymentInfo_TimeOut(Long id){
        int timeNum = 5000;//超时
        //int timeNum = 5000;//程序出错
        try {
            TimeUnit.MILLISECONDS.sleep(timeNum);
        }catch (InterruptedException e) {
            e.printStackTrace();
        }
        return "线程池：   "+Thread.currentThread().getName()+"   paymentInfo_Timeout id: "+id+"\t耗时(毫秒)"+timeNum;
    }

    //服务降级FallBack
    public String paymentInfo_TimeOutHandler(Long id){
        return "线程池：   "+Thread.currentThread().getName()+"   paymentInfo_TimeOutHandler id: "+id+"现访问人数过多或服务出错，请悄后再试 /(ㄒoㄒ)/~~";
    }
}
```



`测试`

分别测试服务超时与程序出错测试

![image-20210425181002396](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210425181002396.png)

`消费端8080服务降级`

在8080模块，`yml`中加入配置 用于Feign开启hystrix  ->  主启动类加入 `@EnableCircuitBreaker`  -> controller中使用服务降级，具体是写FallBack，FallBack方法参数可以与原API可相同，然后在调用的API上加入注解 

**yml :  feign.hystrix.enabled=true**

```yaml
server:
  port: 8080

eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: https://7001.cn.utools.club/eureka,https://7002.cn.utools.club/eureka
ribbon:
  ReadTimeout: 5000  #建立连接超时时间
  ConnectTimeout: 5000 #建立连接到服务器读取到杉资源所用的时间
#开启feign:hystrix属性 
feign:
  hystrix:
    enabled: true
```

主启动类:  加入 @EnableCircuitBreaker  //激活Hystrix

```java
package com.atguigu.springcloud;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients
@EnableCircuitBreaker  //激活Hystrix
public class OrderHystrixMain8080 {
    public static void main(String[] args) {
        SpringApplication.run(OrderHystrixMain8080.class,args);
    }
}
```

业务 Controller: 即写FallBack 方法，然后配置注解，不清楚？ 即在可能出现服务调用与程序出错的API上加入注解，

@HystrixCommand(fallbackMethod = "paymentInfo_TimeOutHandler",commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds",value = "1500")
    })

且依赖FallBack 方法:

//FallBack
public String paymentInfo_TimeOutHandler (@PathVariable("id") Long id) {
    return "我是消费者8080，对方制度系统繁忙，请10秒后再试，参数是"+id+"或者自己运行出错请自行检查，/(ㄒoㄒ)/~~";
}

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.service.PaymentHystrixService;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixCommand;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixProperty;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
public class OrderHystrixController {
    @Resource
    private PaymentHystrixService paymentHystrixService;

    //正常访问
    @GetMapping("/consumer/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id) {
        String info_ok = paymentHystrixService.paymentInfo_OK(id);
        return info_ok;
    }
    //延时访问
    @HystrixCommand(fallbackMethod = "paymentInfo_TimeOutHandler",commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds",value = "1500")
    })
    @GetMapping("/consumer/payment/hystrix/Timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Long id) {
        int i = 1/0;
        String timeOut = paymentHystrixService.paymentInfo_TimeOut(id);
        return timeOut;
    }
    //FallBack
    public String paymentInfo_TimeOutHandler (@PathVariable("id") Long id) {
        return "我是消费者8080，对方制度系统繁忙，请10秒后再试，参数是"+id+"或者自己运行出错请自行检查，/(ㄒoㄒ)/~~";
    }

}
```

`全局默认BackFall` :如果第个API都进行服务降级FallBack的话，按上面都要写一个FallBack方法，那就非常傻X的，于是我们要写一个全局的FallBack 再在Controll类上加一个注解。不懂？？即创建一个全局的FallBack再API在类上加注解`@DefaultProperties(defaultFallback = "payment_Global_FallbackMethod")`，然后原来的API只需加`@HystrixCommand` 即可 注解中指定了全局的FallBack方法。

```java
package com.atguigu.springcloud.controller;

import com.atguigu.springcloud.service.PaymentHystrixService;
import com.netflix.hystrix.contrib.javanica.annotation.DefaultProperties;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixCommand;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixProperty;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.Resource;

@RestController
@Slf4j
@DefaultProperties(defaultFallback = "payment_Global_FallbackMethod")
public class OrderHystrixController {
    @Resource
    private PaymentHystrixService paymentHystrixService;

    //正常访问
    @GetMapping("/consumer/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id) {
        String info_ok = paymentHystrixService.paymentInfo_OK(id);
        return info_ok;
    }
    //延时访问
    @HystrixCommand 
    @GetMapping("/consumer/payment/hystrix/Timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Long id) {
        int i = 1/0;
        String timeOut = paymentHystrixService.paymentInfo_TimeOut(id);
        return timeOut;
    }
    public String paymentInfo_TimeOutHandler (@PathVariable("id") Long id) {
        return "我是消费者8080，对方制度系统繁忙，请10秒后再试，参数是"+id+"或者自己运行出错请自行检查，/(ㄒoㄒ)/~~";
    }
    public String payment_Global_FallbackMethod() {
        return "Global异常处理信息，请稍后再试，/(ㄒoㄒ)/~~";
    }

}
```

`生产端宕机Feign服务端服务降级`

以下步骤：在yml中加入配置，因为我们要在Feign接口上使用hystrix的注解 -> 继承消费端Feign接口 -> 在消费端Feign接口上加上`@FeignClient(value = "CLOUD-PROVIDER-HYSTRIX-PAYMENT",fallback = OrderHystrixFallback.class)` 表示当调用对应`CLOUD-PROVIDER-HYSTRIX-PAYMENT` 服务上的API失败，即宕机时，用哪个继承类当作Fallback

开始：

`yml配置`

```yaml
#开启feign:hystrix属性
feign:
  hystrix:
    enabled: true
```

`业务`

Feign service接口

```yaml
package com.atguigu.springcloud.service;

import com.atguigu.springcloud.service.impl.OrderHystrixFallback;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@Component
@FeignClient(value = "CLOUD-PROVIDER-HYSTRIX-PAYMENT",fallback = OrderHystrixFallback.class)
public interface OrderHystrixService {
    //正常访问
    @GetMapping("/payment/hystrix/OK/{id}")
    public String paymentInfo_OK(@PathVariable("id") Long id);
    //延时访问
    @GetMapping("/payment/hystrix/Timeout/{id}")
    public String paymentInfo_TimeOut(@PathVariable("id") Long id);
}

```

Feign 服务接口的impl （宕机FeignBack）

```yaml
package com.atguigu.springcloud.service.impl;

import com.atguigu.springcloud.service.OrderHystrixService;
import org.springframework.stereotype.Component;

@Component
public class OrderHystrixFallback implements OrderHystrixService {

    @Override
    public String paymentInfo_OK(Long id) {
        return "---OrderHystrixFallback fall back-paymentInfo_OK,/(ㄒoㄒ)/~~";
    }

    @Override
    public String paymentInfo_TimeOut(Long id) {
        return "---OrderHystrixFallback fall back-paymentInfo_TimeOut,/(ㄒoㄒ)/~~";
    }
}

```

`测试`

正常运行注册中心与生产端消费端，消费端调用生产端正常，然后关闭生产端（宕机，启用后备），再测试服务降级：



![image-20210427091904198](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210427091904198.png)



> 服务熔断： 熔断机制是应对雪崩的一种微服务链路保护机制，当扇出链路的某个微服务出错不可用或者 响应时间太长时，会进行服务降级，进而熔断该节点微服务的调用，快速返回错误的响应 信息。
>
> **当检测到该节点微服务调用响应正常，恢复调用链路。**
>
> 不懂？？服务熔断会触发服务降级，准确地来说，服务熔断也是服务降级的一种，但又不完全是。
>
> **ps:**   马丁福勒关于服务熔断的论文：https://martinfowler.com/bliki/CircuitBreaker.html



![服务熔断](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/20200908212740704.png)



以下步骤（服务熔断）：

在 `cloud-provider-hystrix-payment8001`  PaymentHystrixService类写方法（id是正数访问正常，负数访问出错），该方法具有服务熔断（具体怎么会熔断，请看下面PaymentHystrixService 类 41行开始的代码注释）说的是当时间窗内，访问次数达到阀值，并失败率也达到阀值，断路器就会打开 ->并在该类下写服务熔断后服务降级的方法FallBack ->　测试  ->  `HystrixCommandPropertiesHystrix配置类`

开始：

`服务熔断方法`   `服务熔断后服务降级的方法FallBack `

```java
package com.atguigu.springcloud.service;

import cn.hutool.core.util.IdUtil;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixCollapser;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixCommand;
import com.netflix.hystrix.contrib.javanica.annotation.HystrixProperty;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.PathVariable;

import java.util.concurrent.TimeUnit;

@Service
public class PaymentHystrixService {
    /**
     * 正常访问
     */
    public String paymentInfo_OK(Long id) {
        return "线程池： "+Thread.currentThread().getName()+"   paymentInfo_OK id: "+id+"\t哈哈";
    }
    /**
     * 模拟出错
     */
    @HystrixCommand(fallbackMethod = "paymentInfo_TimeOutHandler", commandProperties = {
            @HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds",value = "3000")}
    )
    public String paymentInfo_TimeOut(Long id){
        int timeNum = 5000;
        try {
            TimeUnit.MILLISECONDS.sleep(timeNum);
        }catch (InterruptedException e) {
            e.printStackTrace();
        }
        return "线程池：   "+Thread.currentThread().getName()+"   paymentInfo_Timeout id: "+id+"\t耗时(毫秒)"+timeNum;
    }

    //服务降级FallBack
    public String paymentInfo_TimeOutHandler(Long id){
        return "线程池：   "+Thread.currentThread().getName()+"   paymentInfo_TimeOutHandler id: "+id+"现访问人数过多或服务出错，请悄后再试 /(ㄒoㄒ)/~~";
    }

    //==============================服务熔断================================
    @HystrixCommand(fallbackMethod = "paymentCircuitBreaker_fallback",commandProperties = {
            @HystrixProperty(name = "circuitBreaker.enabled",value = "true"),//是否开启断路器
            @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold",value = "10"),//请求次数
            @HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds",value = "10000"),//时间窗日期
            @HystrixProperty(name = "circuitBreaker.errorThresholdPercentage",value = "60"),//失败率达到多少后跳闸
    })
    public String paymentCircuitBreaker(@PathVariable("id") Integer id){
        if(id < 0){
            throw new RuntimeException("**********id不能为负数***********");
        }
        String serialNnmber = IdUtil.simpleUUID();
        return Thread.currentThread().getName()+"\t调用成功，流水号："+serialNnmber;
    }
	//服务熔断后服务降级的方法FallBack
    public String paymentCircuitBreaker_fallback(@PathVariable("id") Integer id){
        return "id不能为复数，请稍后再试，/(ㄒoㄒ)/~~    id:"+id;
    }
}

```

`测试`

开启  cloud-provider-hystrix-payment8001 ，访问服务熔断的方法 

测试过程： 

访问 http://localhost:8001/payment/circuit/1 正数，测试访问正常

访问  http://localhost:8001/payment/circuit/-1  负数访问异常，同时Ctrl+R不断刷新，提高失败率以触发服务熔断

![image-20210427111021863](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210427111021863.png)

访问 http://localhost:8001/payment/circuit/1  正数，发现会触发FallBack,因为这时已经不是闭合状态了，不断刷新，提高成功率，熔断器闭合，访问正常

![image-20210427111030944](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/image-20210427111030944.png)



`all配置`   All全部配置 :   探寻HystrixCommandPropertiesHystrix配置类, 部分如下：

```java
//如果 滚动时间窗（默认10秒） 内仅收到19个请求，即使这19个请求都失败了，断路器也不会打开 （75行）
@HystrixProperty(name = "circuitBreaker.requestVolumeThreshold",value = "20")
//该属性用来设置滚动时间窗中，表示在滚动时间窗中，在请求数量超时,circuitBreaker.requestVolumeThreshold 的情况下，如果错误请求数的百分比超过50
//就把断路器设置为“打开”状态，否则就设置为“关闭”状态
@HystrixProperty(name = "circuitBreaker.errorThresholdPercentage",value = "50")
//该属性用来设置当断路器打开之后的休眠时间窗，休眠时间窗结束之后，会将断路器设置为“半开” 状态，尝试熔断的请求命令，如果依然失败就将断路器设置为“打开”状态
@HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds",value = "5000")
//断路器强制打开
@HystrixProperty(name = "circuitBreaker.forceOpen",value = "false")
//断路器强制关闭
@HystrixProperty(name = "circuitBreaker.forceClosed",value = "false")
//滚动时间窗设置，该时间用于断路器判断健康度时需要收集信息的持续时间
@HystrixProperty(name = "metrics.rollingStats.timeInMilliseconds", value = "10000")
//该属性用来设置滚动时间窗统计指标信息时划分“桶”的数量，断路器在收集指标信息的时候会根据设置的时间长度拆分成多个“桶”来累计各度量值，每个“桶”记录了一段时间内的采集指标。比如10秒内拆分成10个“桶”收集这样，所以timeinMilliseconds，必须能被NumBuckets整除，否则会抛出异常
@HystrixProperty(name = "metrics.rollingStats.numBuckets",value = "10")
//该属性用来设置对命令执行的延迟是否使用百分位数来跟踪和计算，如果设置为false ，那么所有的概要统计都将返回-1
@HystrixProperty(name = "metrics.rollingPercentile.enabled",value = "false")
```





