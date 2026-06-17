# Configuration & Externalized Settings Inventory

The zheng platform uses approximately 8 distinct property file types per service (config, redis, jdbc, log4j, i18n, client integration files, and Spring XML contexts), with a Maven-driven three-profile build system (`dev`/`test`/`prod`) that injects environment-specific values at compile time via property filtering.

## Configuration Sources

| Source | Type | Path / Location | Notes |
|---|---|---|---|
| `config.properties` | Runtime config (placeholder) | `src/main/resources/config.properties` per module | Contains `${...}` tokens resolved from the active profile file at build time |
| `profiles/dev.properties` | Build-time profile override | `src/main/resources/profiles/dev.properties` per module | Activated by default Maven profile `dev` |
| `profiles/test.properties` | Build-time profile override | `src/main/resources/profiles/test.properties` per module | Activated by Maven profile `-P test` |
| `profiles/prod.properties` | Build-time profile override | `src/main/resources/profiles/prod.properties` per module | Activated by Maven profile `-P prod` |
| `redis.properties` | Redis connection config | `src/main/resources/redis.properties` per module | Tokens resolved from profile files |
| `jdbc.properties` | JDBC datasource config | `src/main/resources/jdbc.properties` per rpc-service | Tokens resolved from profile files |
| `log4j.properties` | Logging config | `src/main/resources/log4j.properties` per module | Daily rolling file appender; hardcoded relative log path `../logs/<module>.log` |
| `zheng-upms-client.properties` | UPMS SSO client config | `src/main/resources/zheng-upms-client.properties` per web module | SSO type, session ID, timeouts, server URL, appID |
| `zheng-admin-client.properties` | Admin console client config | `src/main/resources/zheng-admin-client.properties` per web module | Admin template version |
| `zheng-oss-client.properties` | OSS client config | `src/main/resources/zheng-oss-client.properties` in web modules | Aliyun OSS policy URL |
| `applicationContext-dubbo-provider.xml` | Dubbo provider Spring XML | `META-INF/spring/` in each rpc-service | Declares ZooKeeper registry address and Dubbo port |
| `applicationContext-dubbo-consumer.xml` | Dubbo consumer Spring XML | `src/main/resources/` in each web module | References Dubbo services by interface |
| `applicationContext-activemq.xml` | ActiveMQ Spring XML | `src/main/resources/` in web modules | Broker URL and JMS connection factory |
| `applicationContext-ehcache.xml` | EhCache Spring XML | `src/main/resources/` in rpc-service modules | EhCache manager bean definition |
| `applicationContext-jdbc.xml` | JDBC/Druid datasource XML | `META-INF/spring/` in rpc-service modules | Master/slave Druid datasource bean definitions |
| `springMVC-servlet.xml` | Spring MVC dispatcher config | `src/main/resources/` per web module | View resolvers, component scan, interceptors |
| `dubbo.properties` (assembly) | Dubbo thread pool overrides | `src/main/assembly/conf/dubbo.properties` in rpc-services | `dubbo.service.min/max.thread.pool.size=200` |
| `ehcache.xml` | EhCache cache regions | `src/main/resources/ehcache.xml` in rpc-services | Cache region names, max entries, overflow settings |
| `i18n/messages_zh_CN.properties` | Localization messages | `src/main/resources/i18n/` | Chinese locale messages |
| `i18n/messages_en_US.properties` | Localization messages | `src/main/resources/i18n/` | English locale messages |
| `zheng-config` remote config | HTTP config server | `http://config.zhangshuzheng.cn:1000/${app.name}/${profile.env}` | Remote config server URL referenced in upms-server dev.properties; no Spring Cloud Config client detected |

No `bootstrap.properties`/`bootstrap.yml` or `application.yml` files are present. This is a traditional Spring MVC (non-Boot) project; all configuration is via XML and `.properties` files.

## Build Profiles

| Profile | Activation | Purpose | Key Mechanism |
|---|---|---|---|
| `dev` | **Active by default** (`<activeByDefault>true</activeByDefault>`) | Local development — points to `dbserver`, `rdserver`, `zkserver`, `mqserver` hostnames | Maven resource filter uses `src/main/resources/profiles/dev.properties` to replace all `${...}` tokens in `config.properties`, `redis.properties`, `jdbc.properties` |
| `test` | Manual: `-P test` | QA / integration test environment | Same filter mechanism pointing to test-environment hosts |
| `prod` | Manual: `-P prod` | Production deployment | Same filter mechanism with production hosts/credentials |

All three profiles share identical property keys; only values differ per environment. The build embeds the selected profile's values at package time — there is **no runtime profile switching**. The artifact produced by `mvn package -P prod` is hardcoded to production values.

## Runtime Profiles

There are **no runtime profiles** in this project. Profile selection is entirely a build-time concern achieved through Maven resource filtering. A WAR/JAR built with `-P dev` will always connect to dev infrastructure regardless of where it is deployed.

| Profile | Activation Method | Config Files Involved | Key Differences |
|---|---|---|---|
| dev | Maven build flag (default) | `profiles/dev.properties` | Hosts: `dbserver`, `rdserver`, `zkserver`, `mqserver`; encrypted credentials |
| test | `-P test` at build time | `profiles/test.properties` | Test environment hosts and credentials |
| prod | `-P prod` at build time | `profiles/prod.properties` | Production hosts; same encrypted credential format |

## Properties Inventory

### Common to All Services

| Property Key | Default (dev) | Override (prod/test) | Source |
|---|---|---|---|
| `app.name` | `zheng-<module>-<role>` | Same pattern | `profiles/dev.properties` |
| `profile.env` | `dev` | `test` / `prod` | `profiles/*.properties` |

### JDBC / Datasource (rpc-service modules)

| Property Key | dev Value | Notes |
|---|---|---|
| `datasource.master.jdbc.driver` | `com.mysql.jdbc.Driver` | Legacy JDBC3 driver class |
| `datasource.master.jdbc.url` | `jdbc:mysql://dbserver:3306/zheng?useUnicode=true&characterEncoding=utf-8&autoReconnect=true` | Hostname-resolved; no SSL/TLS parameter |
| `datasource.master.jdbc.username` | `root` | Root DB user across all envs |
| `datasource.master.jdbc.password` | `rWd3Hb+AzNg3IXF1b5vD+g==` (encrypted) | Appears Base64-encoded/encrypted; encryption library unknown |
| `datasource.slave.jdbc.url` | Same as master (dev) | Master = slave in dev |
| `datasource.slave.jdbc.username` | `root` | |
| `datasource.slave.jdbc.password` | `rWd3Hb+AzNg3IXF1b5vD+g==` (encrypted) | |

### Redis

| Property Key | dev Value | Notes |
|---|---|---|
| `master.redis.ip` | `rdserver` | Hostname-resolved |
| `master.redis.port` | `6379` | Default Redis port |
| `master.redis.password` | `FNFl9F2O2Skb8yoKM0jhHA==` (encrypted) | Encrypted value |
| `master.redis.max_active` | `500` | Max active connections |
| `master.redis.max_idle` | `5` | Min idle connections |
| `master.redis.max_wait` | `10000` | Wait timeout (ms) |
| `master.redis.timeout` | `10000` | Connection timeout (ms) |

### Messaging (ActiveMQ)

| Property Key | dev Value | Notes |
|---|---|---|
| `AvtiveMQ.brokerURL` | `failover:(tcp://mqserver:61616?wireFormat.maxInactivityDuration=0)` | Failover transport with activity timeout disabled |

### UPMS SSO Client (all web modules)

| Property Key | dev Value | Notes |
|---|---|---|
| `zheng.upms.type` | `client` (web) / `server` (upms-server) | Determines Shiro filter chain behavior |
| `zheng.upms.session.id` | `zheng-upms-client-session-id` | Cookie name for sub-system sessions |
| `zheng.upms.session.timeout` | `1800000` | Session TTL in ms (30 min) |
| `zheng.upms.sso.server.url` | `http://upms.zhangshuzheng.cn:1111` | SSO server redirect target |
| `zheng.upms.successUrl` | `/manage/index` | Post-login redirect |
| `zheng.upms.unauthorizedUrl` | `/403` | Unauthorized access page |
| `zheng.upms.rememberMe.timeout` | `2592000` | Remember-me cookie TTL in seconds (30 days) |
| `zheng.upms.appID` | `zheng-<module>-<role>` | Registered system name in UPMS |
| `zheng.upms.appSecret` | `` (empty) | App secret — empty in dev |

### Remote Config Server

| Property Key | dev Value | Notes |
|---|---|---|
| `zheng.config.path` | `http://config.zhangshuzheng.cn:1000/${app.name}/${profile.env}` | Remote config endpoint; accessed via HTTP at runtime in upms-server |

### Alipay (zheng-pay-web)

| Property Key | dev Value | Notes |
|---|---|---|
| `alipay.appid` | `` (empty) | Must be populated in test/prod |
| `alipay.gateway` | `https://openapi.alipaydev.com/gateway.do` | Alipay sandbox gateway (dev) |
| `alipay.rsa.private_key` | `` (empty) | RSA private key — must be provided per env |
| `alipay.rsa.public_key` | `` (empty) | App public key |
| `alipay.alipay_public_key` | `` (empty) | Alipay's own public key |
| `alipay.format` | `json` | |
| `alipay.charset` | `UTF-8` | |
| `alipay.sign_type` | `RSA2` | RSA2 signature algorithm |
| `alipay.returnUrl` | `http://pay.zhangshuzheng.cn/alipay/returnUrl` | Sync redirect after payment |
| `alipay.notifyUrl` | `http://pay.zhangshuzheng.cn/alipay/notifyUrl` | Async notification callback |

### Dubbo (XML-configured)

| Property Key | Value | Notes |
|---|---|---|
| Registry address | `zookeeper://zkserver:2181` | ZooKeeper host `zkserver` resolved via DNS/hosts |
| `dubbo.protocol.port` (upms-rpc-service) | 20881 | Dubbo provider port |
| `dubbo.protocol.port` (cms-rpc-service) | 20882 | |
| `dubbo.protocol.port` (pay-rpc-service) | 20883 | |
| `dubbo.protocol.port` (api-rpc-service) | 20880 | |
| `dubbo.service.min/max.thread.pool.size` | 200 | Configured via assembly `dubbo.properties` |
| Service timeout (all) | `10000` ms | Declared per `<dubbo:service timeout="10000"/>` |

## Startup Parameters and Resource Requirements

No Docker Compose files, Kubernetes manifests, or shell startup scripts were found in the repository. JVM heap settings, container resource limits, and instance counts are not declared in the project source.

| Service | Deployment Artifact | JVM Options | Notes |
|---|---|---|---|
| All web modules | WAR (deployed to external servlet container) | Not specified in source | Intended for Tomcat/Jetty deployment; heap settings are container-level |
| All rpc-service modules | JAR with embedded start script (Maven Assembly) | Not specified in source | Dubbo provider process; thread pool min/max = 200 |

## Startup Dependency Chain

No Docker Compose `depends_on`, Kubernetes readiness probes, or `dockerize` wait wrappers are present. The required startup order is implied by service dependencies:

1. **MySQL** — must be running before any rpc-service starts (Druid pool fails at startup if unavailable)
2. **Redis** — must be running before any web service starts (Spring Session fails on first request)
3. **ZooKeeper** (`zkserver:2181`) — must be running before Dubbo providers register and before Dubbo consumers start
4. **`*-rpc-service` providers** (upms, cms, pay, ucenter, api) — must register with ZooKeeper before web services start consuming them (Dubbo consumer will fail at service invocation time, not startup)
5. **`zheng-upms-server`** — must be running before other web services can validate SSO sessions
6. **ActiveMQ** (`mqserver:61616`) — must be running before `zheng-message-server` and `zheng-cms-job` start
7. **Web modules** (`zheng-cms-web`, `zheng-pay-web`, etc.) — can start after steps 1-5

There are no automated health checks, liveness probes, or retry mechanisms. If a dependency is unavailable, the service will typically fail at first use rather than at startup (Dubbo consumer discovery is lazy).

## Secrets and Sensitive Configuration

| Secret Reference | Type | Value in Source | Storage |
|---|---|---|---|
| `datasource.master.jdbc.password` | DB password | `rWd3Hb+AzNg3IXF1b5vD+g==` | Encrypted Base64 in `profiles/*.properties` (all envs share same encrypted value in source) |
| `datasource.slave.jdbc.password` | DB password | Same as above | Same |
| `master.redis.password` | Redis auth | `FNFl9F2O2Skb8yoKM0jhHA==` | Encrypted Base64 in `profiles/*.properties` |
| `alipay.rsa.private_key` | RSA private key | Empty in source; must be provided | Not in source control (empty placeholders) |
| `alipay.alipay_public_key` | RSA public key | Empty in source | Not in source control |
| `alipay.appid` | Alipay app ID | Empty in dev source | Not in source control |
| `zheng.upms.appSecret` | SSO app secret | Empty in source | Not in source control |

### Secrets Provisioning Workflow

Encrypted credential values (`rWd3Hb+AzNg3IXF1b5vD+g==`, `FNFl9F2O2Skb8yoKM0jhHA==`) in properties files appear to be encrypted using an unknown symmetric cipher (possibly Jasypt or a custom codec), but no Jasypt dependency or decryption configuration class was found in the project. These values are committed directly to source control, which is a high-severity security risk regardless of encryption, since the encryption key and algorithm are not documented.

Payment credentials (Alipay RSA keys, app ID) are empty in source control and must be injected manually before building for test/prod environments. No CI/CD pipeline, secrets manager (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault), or environment variable injection mechanism is configured in the project. Secrets provisioning is entirely manual and undocumented.

## Feature Flags

No feature flag framework (LaunchDarkly, Unleash, Spring Feature Flags) is used. No `@ConditionalOnProperty` annotations were detected (project does not use Spring Boot). Conditional behavior is achieved only through Maven profile selection at build time.

| Conditional Behavior | Mechanism | Default |
|---|---|---|
| Environment-specific hosts and credentials | Maven build profile (`dev`/`test`/`prod`) | `dev` (active by default) |
| SSO mode (`server` vs `client`) | `zheng.upms.type` property per module | `client` for all web modules except upms-server |
| Dubbo monitor (`<dubbo:monitor>`) | Commented out in all provider XML files | Disabled |
| Alipay payment (sandbox vs production gateway) | `alipay.gateway` URL in profile | Sandbox (`openapi.alipaydev.com`) in dev |

## Framework and Runtime Versions

| Component | Version | Source |
|---|---|---|
| Java / Target JVM | 1.7 | `maven.compiler.source/target` in all pom.xml files |
| Spring Framework | 4.3.20.RELEASE | `zheng-common/pom.xml` `spring.version` property |
| Spring MVC | 4.3.20.RELEASE | Included in `spring-webmvc` |
| Spring Security | 4.2.8.RELEASE | `zheng-common/pom.xml` `spring-security.version` |
| Spring Session Data Redis | 1.3.0.RELEASE | `zheng-common/pom.xml` |
| Spring Data Redis | 1.7.5.RELEASE | `zheng-common/pom.xml` |
| Apache Shiro | 1.3.2 | `zheng-common/pom.xml` `shiro.version` |
| Apache Dubbo | 2.5.6 | `zheng-common/pom.xml` |
| ZKClient (ZooKeeper) | 0.1 | `zheng-common/pom.xml` |
| MyBatis | 3.4.2 | `zheng-common/pom.xml` `mybatis.version` |
| MyBatis-Spring | 1.3.1 | `zheng-common/pom.xml` |
| MyBatis Generator | 1.3.5 | `zheng-common/pom.xml` |
| PageHelper | 5.0.1 | `zheng-common/pom.xml` |
| EhCache | 2.10.0 | `zheng-common/pom.xml` `ehcache.version` |
| Thymeleaf (Spring4) | 3.0.3.RELEASE | `zheng-common/pom.xml` `thymeleaf.version` |
| Apache Velocity | 1.7 | `zheng-common/pom.xml` |
| Apache ActiveMQ | 5.7.0 | `zheng-common/pom.xml` |
| RocketMQ Client | 3.6.2.Final | `zheng-cms/zheng-cms-web/pom.xml` |
| Jedis | 2.9.0 | `zheng-common/pom.xml` |
| Alibaba Druid | 1.0.14 | `zheng-common/pom.xml` |
| MySQL Connector/J | 5.1.34 | `zheng-common/pom.xml` |
| Springfox Swagger2 | 2.4.0 | `zheng-common/pom.xml` |
| Lombok | 1.16.18 | `zheng-common/pom.xml` |
| Jackson | 2.9.9.3 | `zheng-common/pom.xml` |
| FastJSON | 1.2.28 | `zheng-common/pom.xml` |
| Apache HttpClient | 4.5.2 | `zheng-common/pom.xml` |
| SLF4J | 1.7.12 | `zheng-common/pom.xml` |
| Log4j 1.x (via slf4j-log4j12) | 1.7.12 binding | `zheng-common/pom.xml` |
| Qiniu Java SDK | 7.0–7.1 | `zheng-oss/zheng-oss-sdk/pom.xml` |
| Aliyun OSS SDK | 2.5.0 | `zheng-oss/zheng-oss-sdk/pom.xml` |
| TBSchedule | 3.2.8-SNAPSHOT | `zheng-cms/zheng-cms-web/pom.xml` (system scope JAR) |
| Maven | 3.x (recommended) | Build tool; version not pinned in wrapper |
| JUnit | 4.12 | `zheng-common/pom.xml` (test scope) |
| Servlet API | 2.5 (provided) | `zheng-common/pom.xml` |
| Target servlet container | Tomcat 7+ or compatible | Implied by Servlet 2.5 + Spring MVC WAR packaging |
