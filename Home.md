## 本版说明(AC_v2.x)

### 特性

- 优化
   - 优化代码结构
   - 明确BO职责


- 新增
   - 编号生成组件
   - 工作空间概念
   - 消息队列组件
   - ThreadLocal管理组件
   - 标准脚手架的示例项目

---

### AC_v2.x 运行环境

#### 必备

 - JAVA
 - JDK1.8 + 

#### 可选

 - Maven 3.5.x + 
 - Redis 4.x +
 - RabbitMq 3.7.x + 

---

### AC_v2.x 技术选型
- 核心依赖

依赖 | 版本 | 备注
---|---|---
[spring-boot-dependencies](https://spring.io/projects/spring-boot/) | 1.5.8.RELEASE | 不解释
[spring-cloud-dependencies](https://spring.io/projects/spring-cloud) | Edgware.SR5 | 不解释
[mybatis-plus-boot-starter](https://mp.baomidou.com/) | 3.1.1 | Mybatis增强组件
[commons-lang](http://commons.apache.org/proper/commons-lang/) | 2.6 | 公共组件
[commons-collections](http://commons.apache.org/proper/commons-collections/) | 3.2.2| 集合工具组件
[fastjson](https://mvnrepository.com/artifact/com.alibaba/fastjson) | 1.2.55 | JSON序列化和反序列化组件
[lombok](https://www.projectlombok.org/) | 1.18.4 | 简化JAVA代码组件

- 基础依赖
 
依赖 | 版本 | 备注
---|---|---
[hutool](http://hutool.mydoc.io/) | 4.1.21 | 符合国人习惯的工具组件

- 数据库连接池

依赖 | 版本 | 备注
---|---|---
[HikariCP](https://github.com/brettwooldridge/HikariCP) | 2.5.1 | 光速连接池
[sharding-jdbc-core](https://shardingsphere.apache.org/) | 2.0.3 | 分表分库组件

- 缓存组件

类型 | 客户端 | 版本 | 备注
---|---|---|---
[Redis](https://redis.io/) | [spring-boot-starter-data-redis](https://redis.io/) | 1.5.8.RELEASE | Redis客户端

- 消息组件

类型 | 客户端 | 版本 | 备注
---|---|---|---
[RabbitMQ](https://www.rabbitmq.com/)|[spring-boot-starter-amqp](https://github.com/brettwooldridge/HikariCP) | 1.5.8.RELEASE | 消息队列客户端

- 代码生成组件

客户端 | 版本 | 备注
---|---|---
[mybatis-plus-generator](https://baomidou.gitee.io/mybatis-plus-doc/#/generate-code) | 3.1.1 | 代码生成组件

- 其他组件

客户端 | 版本 | 备注
---|---|---
[mapstruct](http://mapstruct.org/) | 1.2.0.Final | 实体转化组件
[jjwt](https://mvnrepository.com/search?q=jjwt) | 0.9.1 | JWT加解密

---

### AC_v2.x 使用说明

名称 | 备注
---|---
[code-generator](/easy-cloud_v2.x/code-generator) | 代码生成器
[common](/easy-cloud_v2.x/common) | 不依赖于第三方组件的公共包
[database](/easy-cloud_v2.x/database) | 数据库组件
[hutool-starter](/easy-cloud_v2.x/hutool-starter) | hutool传递依赖
[mq](/easy-cloud_v2.x/mq) | 消息队列公共组件
[mq-rabbit](/easy-cloud_v2.x/mq-rabbit) | rabbitMq消息队列组件
[redis](/easy-cloud_v2.x/redis) | redis缓存组件
[standard-footer](/easy-cloud_v2.x/standard-footer) | 基于easy-cloud-core的标准脚手架组件
[standard-footer-demo](/easy-cloud_v2.x/standard-footer-demo) | 基于standard-footer的示例项目
[starter](/easy-cloud_v2.x/starter) | easy-cloud的传递依赖组件