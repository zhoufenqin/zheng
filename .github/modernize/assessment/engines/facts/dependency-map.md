# Dependency Map

The zheng platform is a multi-module Java project (Java 1.7, Maven) declaring approximately 50 external dependencies across 12 business modules. All modules inherit from `zheng-common`, which defines the canonical set of shared library versions.

## Dependencies

```mermaid
flowchart LR
    App["zheng Platform\n(12 modules)"]

    subgraph Web["Web Frameworks"]
        SpringMVC["Spring MVC 4.3.20"]
        Thymeleaf["Thymeleaf-Spring4 3.0.3"]
        Swagger["Springfox Swagger2 2.4.0"]
        ServApi["Servlet API 2.5 (provided)"]
        JSTL["JSTL 1.2"]
    end

    subgraph DB["Database / ORM"]
        MyBatis["MyBatis 3.4.2"]
        MBSpring["MyBatis-Spring 1.3.1"]
        PageHelper["PageHelper 5.0.1"]
        MBGenerator["MyBatis-Generator 1.3.5"]
        MySQL["MySQL Connector 5.1.34"]
        Druid["Alibaba Druid 1.0.14"]
    end

    subgraph Msg["Messaging"]
        ActiveMQ["Apache ActiveMQ 5.7.0"]
        RocketMQ["RocketMQ Client 3.6.2"]
        SpringJMS["Spring JMS 4.3.20"]
    end

    subgraph Cache["Caching"]
        EhCache["EhCache 2.10.0"]
        MBEhCache["MyBatis-EhCache 1.0.0"]
        Jedis["Jedis 2.9.0"]
        SDRedis["Spring Data Redis 1.7.5"]
        SpSession["Spring Session Data Redis 1.3.0"]
    end

    subgraph RPC["RPC / Service Discovery"]
        Dubbo["Dubbo 2.5.6"]
        ZKClient["ZKClient 0.1"]
    end

    subgraph Storage["Cloud Storage"]
        Qiniu["Qiniu Java SDK 7.0-7.1"]
        AliyunOSS["Aliyun OSS SDK 2.5.0"]
    end

    subgraph Sec["Security"]
        SpringSec["Spring Security 4.2.8"]
        Shiro["Apache Shiro 1.3.2"]
    end

    subgraph Log["Logging"]
        SLF4J["SLF4J API 1.7.12"]
        Log4j["SLF4J-Log4j12 1.7.12"]
    end

    subgraph Util["Utilities"]
        Lombok["Lombok 1.16.18"]
        Jackson["Jackson 2.9.9.3"]
        FastJson["FastJSON 1.2.28"]
        HttpClient["Apache HttpClient 4.5.2"]
        Velocity["Apache Velocity 1.7"]
        CommonsLang["Commons-Lang 2.6"]
        CommonsUtils["4 Commons libs"]
        HibernateVal["Hibernate Validator 5.2.2"]
        AspectJ["AspectJ Weaver 1.8.8"]
        JavaMail["JavaMail 1.4.7"]
        TBSchedule["TBSchedule 3.2.8 (system)"]
    end

    App -->|"web layer"| Web
    App -->|"persistence"| DB
    App -->|"messaging"| Msg
    App -->|"caching"| Cache
    App -->|"rpc"| RPC
    App -->|"storage"| Storage
    App -->|"security"| Sec
    App -->|"logging"| Log
    App -->|"utilities"| Util

    SLF4J -.->|"binding"| Log4j
    MBEhCache -.->|"depends on"| EhCache
    SpSession -.->|"stores via"| Jedis
    Dubbo -.->|"registers with"| ZKClient
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---|---|---|
| Web Frameworks | 5 | Spring MVC 4.3.20, Thymeleaf 3.0.3, Springfox Swagger 2.4.0 | Spring 4.x / Thymeleaf 3.x — both end-of-life |
| Database / ORM | 6 | MyBatis 3.4.2, MySQL Connector 5.1.34, Druid 1.0.14 | MySQL driver 5.1.34 is very old; modern driver is 8.x |
| Messaging | 3 | Apache ActiveMQ 5.7.0, RocketMQ Client 3.6.2 | Two separate MQ clients — ActiveMQ 5.7.0 is end-of-life |
| Caching | 5 | EhCache 2.10.0, Jedis 2.9.0, Spring Data Redis 1.7.5, Spring Session 1.3.0 | All outdated; Spring Data Redis 1.7.x is EOL |
| RPC / Service Discovery | 2 | Dubbo 2.5.6, ZKClient 0.1 | Dubbo 2.5.x is EOL; ZKClient 0.1 is unmaintained |
| Cloud Storage | 2 | Qiniu Java SDK 7.x, Aliyun OSS SDK 2.5.0 | Aliyun OSS SDK 2.5.0 is outdated (current 3.x) |
| Security | 2 | Spring Security 4.2.8, Apache Shiro 1.3.2 | Both at EOL versions; known CVEs exist in these versions |
| Logging | 2 | SLF4J 1.7.12, slf4j-log4j12 1.7.12 | Using Log4j 1.x (via slf4j-log4j12) which is EOL |
| Utilities | 11 | Lombok 1.16.18, Jackson 2.9.9.3, FastJSON 1.2.28, Velocity 1.7 | FastJSON 1.2.28 has known deserialization CVEs; Velocity 1.7 is EOL |

### Version and Compatibility Risks

Nearly all core dependencies are several major versions behind current stable releases. **Spring Framework 4.3.x** and **Spring Security 4.2.x** reached end-of-life and have not received security patches since 2019. **Apache Dubbo 2.5.6** is an extremely outdated version of the RPC framework with known security vulnerabilities; current stable is 3.x. **MySQL Connector/J 5.1.34** is incompatible with MySQL 8.x servers and is no longer supported. **Log4j 1.x** (transitively pulled via `slf4j-log4j12`) has been EOL since 2015 and has an unpatched remote code execution vulnerability (CVE-2019-17571). **FastJSON 1.2.28** is subject to well-documented RCE deserialization vulnerabilities (CVE-2017-18349 and others) that are fixed only in 1.2.83+. **Apache ActiveMQ 5.7.0** is many major versions behind and carries multiple critical CVEs. The project targets **Java 1.7**, which has been unsupported since July 2019.

### Notable Observations

- **Dual JSON serialization libraries**: Both FastJSON (`com.alibaba:fastjson`) and Jackson (`com.fasterxml.jackson.core`) are declared as compile-scope dependencies throughout the project. This creates ambiguity around serialization behavior and doubles the attack surface for deserialization vulnerabilities.
- **Two competing message broker clients**: Apache ActiveMQ (`activemq-core 5.7.0`) is included in `zheng-common` and therefore available to all modules, while RocketMQ (`rocketmq-client 3.6.2`) is declared only in `zheng-cms-web`. Maintaining two independent messaging systems increases operational complexity.
- **System-scope JAR for TBSchedule**: `tbschedule-3.2.8-SNAPSHOT` is declared with `<scope>system</scope>` pointing to a local JAR file inside the project. This is a Maven anti-pattern that breaks portable builds; the artifact appears to be an unreleased snapshot with no Maven Central equivalent.
- **Outdated ZooKeeper client**: `zkclient 0.1` was the last release of this library and is unmaintained. Dubbo 3.x has removed the zkclient dependency entirely in favour of the official Curator ZooKeeper client.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| JUnit | 4.12 | Classic JUnit 4 — no migration to JUnit 5 detected |
| Spring Test | 4.3.20.RELEASE | Matches Spring Framework version; test scope in common |

Total test-scope dependencies: 2

Only JUnit 4 and Spring Test are declared with `test` scope. No mocking framework (Mockito, EasyMock), no integration-test framework (Testcontainers, Arquillian), and no assertion library (AssertJ, Hamcrest) are declared. The `maven-surefire-plugin` is configured with `<skipTests>true</skipTests>` across all modules, indicating tests are not executed during the build.
