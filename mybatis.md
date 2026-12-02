# MyBatis

> 了解[MyBatis](https://zhida.zhihu.com/search?content_id=252361319&content_type=Article&match_order=1&q=MyBatis&zhida_source=entity)是什么？

MyBatis是一个持久层框架，是对JDBC的封装，主在简化JDCB代码，解决JDBC中结果集封装对象的麻烦，通过Mybatis封装， 使开发者只需要关注Sql本身。MyBaits原是一个开源项目iBatis， 所以使用时引用空间都是iBatis.， 后来迁移到google code并改名为MyBatis，最终迁移到了Github中。

它简化了 Java 应用程序与关系型数据库之间的交互。MyBatis 通过 XML 或注解的方式将 SQL 语句与 Java 对象进行映射，避免了传统 JDBC 编程中的大量样板代码。

> MyBatis与[ORM](https://zhida.zhihu.com/search?content_id=252361319&content_type=Article&match_order=1&q=ORM&zhida_source=entity)

MyBatis实现了半自动化的ORM， 实现了将Java方法与Sql语句关联在一起，没有将Java对象与数据库表进行直接的映射。ORM，是一种技术，用于关系数据库表和编程语言对象之间进行转换。O，Object对象，对应编程语言的具体实例；R，Relation，即可以理解为关系数据库；M，Mapping, 映射，对象和表进行映射。

## MyBatis 的核心特性

### 1. SQL 与代码分离

MyBatis 允许开发者将 SQL 语句从 Java 代码中分离出来，存储在 XML 文件或注解中，使得代码更加清晰易维护。

### 2. 自动映射

MyBatis 能够自动将数据库查询结果映射到 Java 对象，大大减少了数据转换的工作量。

### 3. 动态 SQL

MyBatis 提供了强大的动态 SQL 功能，可以根据不同条件生成不同的 SQL 语句。

### 4. 缓存机制

MyBatis 内置了一级缓存和二级缓存，可以有效提高应用程序的性能。

------

## MyBatis 的基本架构

### 1. 核心组件

- **SqlSessionFactory**：创建 SqlSession 的工厂类
- **SqlSession**：执行 SQL 命令的主要接口
- **Mapper 接口**：定义数据库操作的方法
- **Mapper XML**：包含 SQL 语句的配置文件

### 2. 工作流程

1. 应用程序通过 SqlSessionFactoryBuilder 创建 SqlSessionFactory
2. SqlSessionFactory 创建 SqlSession
3. SqlSession 获取 Mapper 接口的实例
4. 调用 Mapper 方法执行数据库操作
5. 提交事务并关闭 SqlSession

## MyBatis核心对象

MyBatis中主要的对象SqlSessionFactoryBuilder、SqlSessionFactory 、SqlSession， 简单使用如下：

```java
   String resource = "mybatis-config.xml";
   InputStream inputStream = Resources.getResourceAsStream(resource);
   SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
   //使用try(), 可以避免漏写 ，session.commit() ,session.close()
   try (SqlSession session = sqlSessionFactory.openSession()) {
     BlogMapper mapper = session.getMapper(BlogMapper.class);
     // sqlId ,对应sql配置文件mapper.xml中的id属性，执行对应id的sql语句
     Blog blog = mapper.selectOne("sqlId");
   }
```

> MyBatis核心配置文件：mybatis-config.xml

主要包括连接实例数据库的信息配置、控制事务管理器配置（使用JDBC还是MANAGED）、数据库连接池配置（UNPOOLED、POOLED、JNDI）以及Sql语句的**mapper.xml文件配置，具体如下：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/test"/>
        <property name="username" value="root"/>
        <property name="password" value="root"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="userMapper.xml"/>
  </mappers>
</configuration>
```

> MyBatis映射Sql配置文件：userMappper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="xxxx">
  <insert id="insertUser">
    insert into user (id,name) values(1,'test')
  </insert>
  <select id="selectUserById" resultType="com.test.user">
    select * from user where id = #{id}
  </select>
  <delete id="deleteUserById" >
    delete from user where id=#{id}
  </delete>
</mapper>
```



## MyBatis示例

1. 创建一个Maven项目：

![img](https://pica.zhimg.com/v2-5b3a55e77914d52227c161995c11531c_1440w.jpg)

2. 打开项目的pom.xml文件，配置需要的maven依赖，主要有mysql驱动依赖、mybatis依赖以及junit单元测试依赖，具体依赖如下：

![img](https://pic1.zhimg.com/v2-9ab3973ec2695a94cff738ca45485b1e_1440w.jpg)

```xml
<!-- mysql驱动 -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.29</version>
</dependency>

<!-- mybatis依赖 -->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
    <version>3.5.10</version>
</dependency>

<!-- junit单元测试依赖 -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>
</dependency>
```

3. 创建Mybatis核心配置文件MyBatis-config.xml， 在resources目录下右键“File”，并命名为“MyBatis-config.xml” , 其具体内容如下，需要根据本机环境调整响应参数：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
 PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/platdb"/>
                <property name="username" value="root"/>
                <property name="password" value="123456"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <mapper resource="UserMapper.xml"/>
    </mappers>
</configuration>
```

4. 创建Sql映射配置文件UserMapper.xml，配置CRUD相关Sql语句， 变量使用“#{变量名}”的方式占位，示例配置如下：

```xml
<!DOCTYPE mapper
 PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="xxx">
    <insert id="insertUser">
 insert into t_user (id,name) values (#{id},#{name})
 </insert>

    <delete id="deleteById">
 delete from t_user where id = #{id}
 </delete>

    <update id="updateById">
 update t_user set name=#{name} where id = #{id}
 </update>

    <select id="selectOne"  resultType="cn.test.pojo.User">
 select * from t_user where id = #{id}
 </select>

    <select id="selectAll" resultType="cn.test.pojo.User">
 select * from t_user
 </select>
</mapper>
```

5. 创建一个java普通类User， 包含两个简单的属性id，name ，具体如下：

```java
/**
 * java普通对象类
 */
public class User {

 private Long id;
    private String name;

    public User() {
    }

 public User(Long id, String name) {
 this.id = id;
        this.name = name;
 }

 @Override
 public String toString() {
 return "User{" +
 "id=" + id +
 ", name='" + name + '\'' +
 '}';
 }

 public Long getId() {
 return id;
 }

 public void setId(Long id) {
 this.id = id;
 }

 public String getName() {
 return name;
 }

 public void setName(String name) {
 this.name = name;
 }
}
```

6. 在Mysql创建映射的User表 ， 包含两个字段id ,name， 这个根据情况自行创建就行；

7. 完成上面步骤准备工作就完成了， 可以写单元测试进行验证了 ；

8. 在test目录下创建单元测试类，如下图：

![img](https://pic4.zhimg.com/v2-62fcb237cb13344bb47119e123b06b3d_1440w.jpg)

单元测试代码如下：

```java
package cn.test;

import cn.test.pojo.User;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import org.junit.Test;

import java.io.IOException;
import java.util.List;

public class MybatisTest {

 @Test
 public void testInsert() throws IOException {
 //通过SqlSessionFactoryBuilder创建SqlSessionFactory
 SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(Resources.getResourceAsStream("MyBatis-config.xml"));

 //通过sqlSessionFactory创建 SqlSession
 SqlSession sqlSession = sqlSessionFactory.openSession();

 //创建新增的用户实例
 User user = new User(3L, "wangwu" );

 //根据命名空间+sqlid 执行sql语句
 int insertCount = sqlSession.insert("xxx.insertUser", user);

 System.out.println("影响的记录行数：" + insertCount);

 //提交
 sqlSession.commit();

 //关闭
 sqlSession.close();

 }

 @Test
 public void testSelectOne() throws IOException {

 //通过SqlSessionFactoryBuilder创建SqlSessionFactory
 SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(Resources.getResourceAsStream("MyBatis-config.xml"));

 //通过sqlSessionFactory创建 SqlSession
 SqlSession sqlSession = sqlSessionFactory.openSession();

 //执行sql语句，
 User user = (User) sqlSession.selectOne("selectOne", 1);
 System.out.println(user);

 //关闭
 sqlSession.close();
 }

 @Test
 public void testSelectAll() throws IOException {
 //通过SqlSessionFactoryBuilder创建SqlSessionFactory
 SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(Resources.getResourceAsStream("MyBatis-config.xml"));

 //通过sqlSessionFactory创建 SqlSession
 SqlSession sqlSession = sqlSessionFactory.openSession();

 //执行
 List<Object> selectAll = sqlSession.selectList("selectAll");

 //遍历输出
 selectAll.forEach(item ->{
            System.out.println(item);
 });

 //关闭
 sqlSession.close();

 }
}
```

# Java Spring 框架

pring 是一个开源的 Java 企业级应用开发框架，由 Rod Johnson 于 2003 年创建。它提供了一套全面的编程和配置模型，用于构建现代化的 Java 应用程序。

Spring 框架的核心特点：

- **轻量级**：Spring 的核心容器非常小巧
- **依赖注入(DI)**：通过 IoC(控制反转)容器管理对象依赖关系
- **面向切面编程(AOP)**：支持横切关注点的模块化
- **一站式解决方案**：提供数据访问、事务管理、Web 开发等模块

------

## Spring 框架的核心模块

### 1. 核心容器 (Core Container)

核心容器是 Spring 框架的基础，包括：

- **Beans**：提供 BeanFactory，实现控制反转模式
- **Core**：框架的基础工具类
- **Context**：建立在 Core 和 Beans 模块之上，提供框架式访问对象的方式
- **SpEL**：Spring 表达式语言

### 2. 数据访问/集成 (Data Access/Integration)

- **JDBC**：简化 JDBC 使用
- **ORM**：支持 Hibernate、JPA 等 ORM 框架
- **JMS**：Java 消息服务支持
- **Transactions**：声明式事务管理

### 3. Web 模块

- **Web**：基本的 Web 功能
- **Web-MVC**：实现了 MVC 设计模式的 Web 框架
- **Web-Socket**：WebSocket 支持
- **Web-Flux**：响应式 Web 框架

### 4. 其他重要模块

- **AOP**：面向切面编程支持
- **Aspects**：AspectJ 集成
- **Instrumentation**：类加载器实现和类检测支持
- **Test**：支持 JUnit 和 TestNG 测试框架

------

## Spring 的核心概念

### 1. 控制反转 (IoC) 和依赖注入 (DI)

IoC 是 Spring 的核心概念，它将对象的创建和依赖关系的管理从应用程序代码转移到容器中。

**实例**

```java
// 传统方式
public class UserService {
   private UserRepository userRepository = new UserRepositoryImpl();
}

// Spring DI 方式
public class UserService {
  private UserRepository userRepository;
  
  // 通过构造器注入
  public UserService(UserRepository userRepository) {
    this.userRepository = userRepository;
  }
}
```



### 2. 面向切面编程 (AOP)

AOP 允许将横切关注点（如日志、事务、安全等）从业务逻辑中分离出来。

**实例**

```java
@Aspect
@Component
public class LoggingAspect {
  
  @Before("execution(* com.example.service.*.*(..))")
  public void logBefore(JoinPoint joinPoint) {
    System.out.println("方法执行前: " + joinPoint.getSignature().getName());
  }
}
```

### 3. Spring Bean

Spring 容器管理的对象称为 Bean。Bean 可以通过 XML 配置或注解方式定义。

**实例**

```java
// 注解方式定义 Bean
@Component
public class MyService {
  // ...
}

// XML 配置方式
<bean id="myService" class="com.example.MyService"/>
```

------

## Spring Boot 简介

Spring Boot 是 Spring 框架的扩展，旨在简化 Spring 应用的初始搭建和开发过程。

Spring Boot 主要特性：

- **自动配置**：根据类路径中的 jar 包自动配置 Spring 应用
- **起步依赖**：简化依赖管理
- **内嵌服务器**：无需部署 WAR 文件
- **Actuator**：提供生产级监控功能

创建一个简单的 Spring Boot 应用：

**实例**

```java
@SpringBootApplication
public class MyApp {
  public static void main(String[] args) {
    SpringApplication.run(MyApp.class, args);
  }
}

@RestController
class HelloController {
  @GetMapping("/hello")
  public String hello() {
    return "Hello, Spring Boot!";
  }
}
```

------

## Spring 框架的优势

1. **模块化设计**：可以根据需要选择使用哪些模块
2. **简化开发**：通过 DI 和 AOP 减少样板代码
3. **测试友好**：设计时就考虑了可测试性
4. **强大的生态系统**：丰富的第三方库和扩展
5. **活跃的社区**：持续更新和维护

------

## 学习 Spring 的建议路径

1. 先掌握 Java 核心知识
2. 学习 Spring Core 和 DI/AOP 概念
3. 实践 Spring MVC 开发 Web 应用
4. 学习 Spring Data 进行数据库操作
5. 掌握 Spring Boot 简化开发流程
6. 探索 Spring Cloud 构建微服务

Spring 框架是现代 Java 开发的基础，掌握它将大大提升你的开发效率和项目质量。