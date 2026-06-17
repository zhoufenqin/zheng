# Architecture Diagram

The zheng project is a distributed, multi-module Java platform built with Spring MVC and Dubbo RPC, providing subsystems for UPMS (User Permissions), CMS, Payment, User Center, OSS, WeChat, Shop, and API Gateway.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser / Mobile"]
    end

    subgraph Gateway["API Gateway Layer"]
        ApiServer["zheng-api-server\nSpring MVC + Shiro"]
    end

    subgraph Web["Web / Admin Layer - Spring MVC 4.3"]
        UpmsServer["zheng-upms-server\nSSO Server + Shiro"]
        CmsWeb["zheng-cms-web\nThymeleaf"]
        CmsAdmin["zheng-cms-admin"]
        PayWeb["zheng-pay-web"]
        PayAdmin["zheng-pay-admin"]
        UcenterWeb["zheng-ucenter-web"]
        MessageServer["zheng-message-server"]
        Admin["zheng-admin\nAdmin Console"]
    end

    subgraph RPC["RPC Service Layer - Dubbo 2.5.6"]
        UpmsRpc["zheng-upms-rpc-service"]
        CmsRpc["zheng-cms-rpc-service"]
        PayRpc["zheng-pay-rpc-service"]
        UcenterRpc["zheng-ucenter-rpc-service"]
        ApiRpc["zheng-api-rpc-service"]
    end

    subgraph Data["Data Layer"]
        MyBatis["MyBatis 3.4.2 + PageHelper"]
        DB[("MySQL 5.x\nzheng DB")]
        Cache[("Redis\nSession + Cache")]
        EhCache[("EhCache 2.10\nLocal Cache")]
    end

    subgraph Registry["Service Registry"]
        ZK["ZooKeeper\n(zkclient)"]
    end

    subgraph External["External Services"]
        ActiveMQ["Apache ActiveMQ\nMessage Broker"]
        Alipay["Alipay\nPayment Gateway"]
        AliyunOSS["Aliyun OSS\nObject Storage"]
        WeChat["WeChat API"]
    end

    Browser -->|"HTTP/HTTPS"| ApiServer
    Browser -->|"HTTP/HTTPS"| UpmsServer
    Browser -->|"HTTP/HTTPS"| CmsWeb
    Browser -->|"HTTP/HTTPS"| PayWeb
    Browser -->|"HTTP/HTTPS"| UcenterWeb
    Browser -->|"HTTP/HTTPS"| Admin

    ApiServer -->|"Dubbo RPC"| ApiRpc
    UpmsServer -->|"Dubbo RPC"| UpmsRpc
    CmsWeb -->|"Dubbo RPC"| CmsRpc
    CmsAdmin -->|"Dubbo RPC"| CmsRpc
    PayWeb -->|"Dubbo RPC"| PayRpc
    PayAdmin -->|"Dubbo RPC"| PayRpc
    UcenterWeb -->|"Dubbo RPC"| UcenterRpc

    UpmsRpc -->|"SQL via MyBatis"| MyBatis
    CmsRpc -->|"SQL via MyBatis"| MyBatis
    PayRpc -->|"SQL via MyBatis"| MyBatis
    UcenterRpc -->|"SQL via MyBatis"| MyBatis
    ApiRpc -->|"SQL via MyBatis"| MyBatis

    MyBatis -->|"JDBC + Druid pool"| DB
    UpmsServer -->|"Spring Session"| Cache
    CmsRpc -->|"read-through"| EhCache
    MyBatis -->|"L2 cache"| EhCache

    RPC -->|"register / discover"| ZK

    MessageServer -->|"JMS"| ActiveMQ
    PayWeb -->|"REST"| Alipay
    ApiServer -->|"REST"| AliyunOSS
    UcenterWeb -->|"OAuth2"| WeChat
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | Spring MVC + Thymeleaf | 4.3.20 / 3.0.3 | Server-side web rendering |
| Security | Apache Shiro + Spring Security | 1.3.2 / 4.2.8 | Authentication, SSO, RBAC |
| RPC | Apache Dubbo | 2.5.6 | Distributed service invocation |
| Service Registry | ZooKeeper (zkclient) | 0.1 | Dubbo service discovery |
| Data Access | MyBatis + MyBatis-Spring | 3.4.2 / 1.3.1 | ORM and SQL mapping |
| Connection Pool | Alibaba Druid | 1.0.14 | JDBC connection pooling |
| Database | MySQL | 5.x | Relational data store |
| Session Store | Redis + Spring Session | 2.9.0 / 1.3.0 | Distributed session management |
| Local Cache | EhCache + MyBatis-EhCache | 2.10.0 | L2 query cache |
| Messaging | Apache ActiveMQ + Spring JMS | - | Asynchronous messaging |
| Templating | Apache Velocity | 1.7 | Code generation / email templates |
| Logging | SLF4J + Log4j | 1.7.12 | Application logging |
| Build | Maven | 3.x | Multi-module project build |

### Data Storage and External Services

The platform uses **MySQL** as the primary relational database (shared `zheng` schema, accessed via master/slave Druid connection pools), **Redis** for distributed session management (Spring Session) and general caching, and **EhCache** as a local L2 cache for MyBatis queries. Externally, the system integrates with **Apache ActiveMQ** for async messaging, **Alipay** for payment processing, **Aliyun OSS** for object storage, and **WeChat API** for OAuth2 social login.

### Key Architectural Decisions

- **Dubbo RPC with ZooKeeper registry**: Each business subsystem is split into an `rpc-api` (interface contract) and `rpc-service` (implementation) module, wired together via Dubbo over ZooKeeper, enabling deployment-time decoupling between web layers and service layers.
- **Centralised SSO via zheng-upms-server**: All subsystems delegate authentication to the UPMS SSO server (Apache Shiro + Spring Session on Redis), avoiding per-service authentication logic and enabling single sign-on across the entire platform.
- **Profile-based configuration**: Every module uses multi-profile properties files (`dev`, `test`, `prod`) so environment-specific values (JDBC URLs, Redis hosts, MQ broker URLs) can be switched at build time without code changes.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation Layer"]
        UpmsCtrl["UpmsController"]
        CmsWebCtrl["CmsWebController"]
        PayCtrl["PayController"]
        ApiCtrl["ApiController"]
        UcenterCtrl["UcenterController"]
    end

    subgraph Business["Business Logic - RPC Services"]
        UpmsSvc["UpmsService\n(RPC impl)"]
        CmsSvc["CmsArticleService\n(RPC impl)"]
        PaySvc["PayPayService\n(RPC impl)"]
        ApiSvc["ApiService\n(RPC impl)"]
        UcenterSvc["UcenterUserService\n(RPC impl)"]
    end

    subgraph DataAccess["Data Access Layer"]
        UpmsMapper["UpmsMapper\n(MyBatis)"]
        CmsMapper["CmsMapper\n(MyBatis)"]
        PayMapper["PayMapper\n(MyBatis)"]
        UcenterMapper["UcenterMapper\n(MyBatis)"]
    end

    subgraph Infra["Infrastructure / Cross-cutting"]
        ShiroFilter["ShiroAuthFilter\n(UPMS Client)"]
        SessionMgr["RedisSessionManager\n(Spring Session)"]
        MsgListener["ActiveMQ MessageListener"]
        OssClient["OssClient\n(Aliyun OSS)"]
    end

    UpmsCtrl -->|"delegates via Dubbo"| UpmsSvc
    CmsWebCtrl -->|"delegates via Dubbo"| CmsSvc
    PayCtrl -->|"delegates via Dubbo"| PaySvc
    ApiCtrl -->|"delegates via Dubbo"| ApiSvc
    UcenterCtrl -->|"delegates via Dubbo"| UcenterSvc

    UpmsSvc -->|"CRUD"| UpmsMapper
    CmsSvc -->|"CRUD"| CmsMapper
    PaySvc -->|"CRUD"| PayMapper
    UcenterSvc -->|"CRUD"| UcenterMapper

    ShiroFilter -.->|"intercepts"| UpmsCtrl
    ShiroFilter -.->|"intercepts"| CmsWebCtrl
    ShiroFilter -.->|"intercepts"| ApiCtrl
    ShiroFilter -.->|"session lookup"| SessionMgr
    MsgListener -.->|"consumes events"| Business
    OssClient -.->|"used by"| ApiSvc
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| UpmsController | Presentation | Spring MVC Controller | Handles UPMS SSO login/logout and user management web requests |
| CmsWebController | Presentation | Spring MVC Controller | Handles CMS blog, article, news and page rendering |
| PayController / AlipayController | Presentation | Spring MVC Controller | Handles payment initiation and Alipay callback processing |
| ApiController | Presentation | Spring MVC Controller | Handles public API gateway requests |
| UcenterController / SignController | Presentation | Spring MVC Controller | Handles user registration, login, and profile management |
| UpmsService (RPC impl) | Business Logic | Dubbo Service | RBAC permission and session management business logic |
| CmsArticleService (RPC impl) | Business Logic | Dubbo Service | CMS article CRUD and category/tag management |
| PayPayService (RPC impl) | Business Logic | Dubbo Service | Payment order processing and payment gateway orchestration |
| ApiService (RPC impl) | Business Logic | Dubbo Service | API token validation and request routing |
| UcenterUserService (RPC impl) | Business Logic | Dubbo Service | User registration, OAuth2 binding, and credential management |
| UpmsMapper | Data Access | MyBatis Mapper | SQL operations for UPMS entities (users, roles, permissions) |
| CmsMapper | Data Access | MyBatis Mapper | SQL operations for CMS entities (articles, categories, tags) |
| PayMapper | Data Access | MyBatis Mapper | SQL operations for payment entities (orders, vendors, types) |
| UcenterMapper | Data Access | MyBatis Mapper | SQL operations for user-center entities (users, OAuth bindings) |
| ShiroAuthFilter (UPMS Client) | Infrastructure | Servlet Filter | Intercepts requests for SSO authentication via UPMS server |
| RedisSessionManager | Infrastructure | Spring Session | Distributes HTTP sessions via Redis for SSO coherence |
| ActiveMQ MessageListener | Infrastructure | JMS Listener | Consumes asynchronous messages from ActiveMQ broker |
| OssClient | Infrastructure | Integration Client | Uploads and retrieves files from Aliyun OSS |
