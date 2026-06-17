# API & Service Communication Contracts

The zheng platform exposes approximately 80+ HTTP endpoints spread across 12 independently deployable web services, all communicating internally via synchronous Dubbo RPC calls over ZooKeeper, with asynchronous event flows handled through Apache ActiveMQ and (in CMS) RocketMQ.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---|---|---|
| zheng-upms-server | 1111 | Infrastructure | SSO authentication server and UPMS (User Permission Management System) admin |
| zheng-cms-search | 2221 | Business | Full-text search service for CMS content |
| zheng-cms-admin | 2222 | Business | CMS back-office management (articles, categories, tags, comments) |
| zheng-cms-job | 2223 | Business | CMS scheduled jobs and message queue consumer |
| zheng-cms-web | 2224 | Business | CMS public-facing website (blog, news, Q&A, topics) |
| zheng-pay-admin | 3331 | Business | Payment management back-office |
| zheng-pay-web | 3332 | Business | Payment front-end / Alipay integration |
| zheng-ucenter-web | 4441 | Business | User center — registration, login, third-party OAuth |
| zheng-wechat-mp-admin | 5551 | Business | WeChat public account management back-office |
| zheng-api-server | 6666 | API Layer | Public API gateway / bus service |
| zheng-oss-web | 7771 | Business | Object storage front-end interface (Aliyun OSS / Qiniu) |
| zheng-oss-admin | 7772 | Business | Object storage back-office management |
| zheng-message-server | 8881 / 8882 | Infrastructure | Real-time notification server (HTTP + Socket.IO) |
| zheng-demo-web | 9999 | Business | Demo / example module |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| **zheng-upms-server** | GET | /sso/index | ?appid, ?backurl | Redirect |
| zheng-upms-server | GET | /sso/login | ?backurl | HTML or Redirect |
| zheng-upms-server | POST | /sso/login | username, password, rememberMe (form) | UpmsResult (JSON) |
| zheng-upms-server | POST | /sso/code | code (form) | UpmsResult (JSON) |
| zheng-upms-server | GET | /sso/logout | — | Redirect |
| zheng-upms-server | GET | /manage/user/index | — | HTML |
| zheng-upms-server | GET | /manage/user/list | page params | JSON (paginated) |
| zheng-upms-server | POST | /manage/user/create | User form | JSON |
| zheng-upms-server | GET | /manage/user/delete/{ids} | Path: ids | JSON |
| zheng-upms-server | GET/POST | /manage/user/update/{id} | Path: id, User form | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/user/role/{id} | Path: id, role ids | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/user/permission/{id} | Path: id | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/role/* | Role CRUD paths | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/permission/* | Permission CRUD paths | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/system/* | System CRUD paths | HTML / JSON |
| zheng-upms-server | GET/POST | /manage/organization/* | Org CRUD paths | HTML / JSON |
| zheng-upms-server | GET | /manage/session/list | — | JSON |
| zheng-upms-server | GET | /manage/session/forceout/{ids} | Path: ids | JSON |
| zheng-upms-server | GET | /manage/log/list | — | JSON |
| **zheng-cms-web** | GET | /blog | — | HTML |
| zheng-cms-web | GET | /blog/category/{alias} | Path: alias | HTML |
| zheng-cms-web | GET | /blog/tag/{alias} | Path: alias | HTML |
| zheng-cms-web | GET | /blog/details/{articleId} | Path: articleId | HTML |
| zheng-cms-web | POST | /blog/comment/{articleId} | Path: articleId, comment form | JSON |
| zheng-cms-web | GET | /news | — | HTML |
| zheng-cms-web | GET | /news/category/{alias} | Path: alias | HTML |
| zheng-cms-web | GET | /news/article/{articleId} | Path: articleId | HTML |
| zheng-cms-web | POST | /news/comment/{articleId} | Path: articleId, comment form | JSON |
| zheng-cms-web | GET | /qa | — | HTML |
| zheng-cms-web | GET | /qa/question/{articleId} | Path: articleId | HTML |
| zheng-cms-web | POST | /qa/answer/{articleId} | Path: articleId, answer form | JSON |
| zheng-cms-web | GET | /topic/list | — | HTML |
| zheng-cms-web | GET | /topic/{topicId} | Path: topicId | HTML |
| zheng-cms-web | GET | /page/{alias} | Path: alias | HTML |
| zheng-cms-web | GET | /search/{keyword} | Path: keyword | HTML |
| **zheng-cms-admin** | GET/POST | /manage/article/* | Article CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/category/* | Category CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/tag/* | Tag CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/comment/* | Comment CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/page/* | Page CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/menu/* | Menu CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/topic/* | Topic CRUD | HTML / JSON |
| zheng-cms-admin | GET/POST | /manage/setting/* | Setting CRUD | HTML / JSON |
| **zheng-pay-web** | POST | /alipay/pay/pc | Payment request (form) | HTML (Alipay redirect) |
| zheng-pay-web | POST | /alipay/pay/wap | Payment request (form) | HTML (Alipay WAP redirect) |
| zheng-pay-web | POST | /alipay/notifyUrl | Alipay async notify (form) | String "success" |
| **zheng-ucenter-web** | GET | /signup | — | HTML |
| zheng-ucenter-web | POST | /signup | User registration form | JSON (UpmsResult) |
| zheng-ucenter-web | GET | /signin | — | HTML |
| zheng-ucenter-web | POST | /signin | username, password, rememberMe | JSON (UpmsResult) |
| zheng-ucenter-web | GET | /signout | — | Redirect |
| zheng-ucenter-web | GET | /password_reset | — | HTML |
| **zheng-api-server** | GET | /test | — | JSON (test response) |
| **zheng-oss-web** | GET/POST | /aliyun/oss/* | OSS policy / upload endpoints | JSON |
| **zheng-message-server** | GET | /index | — | HTML (SocketIO client) |

## Management and Observability Endpoints

| Service | Endpoint | Notes |
|---|---|---|
| All services | No Spring Boot Actuator detected | Project uses Spring 4.x (non-Boot), no actuator dependency declared |
| zheng-upms-server | /sso/index?appid=X | Health-proxy: validates registered subsystems against DB |
| zheng-api-server | /test (GET) | Developer smoke-test endpoint only |
| All services | Swagger UI via `/swagger-ui.html` | Springfox 2.4.0 configured in zheng-common; actual exposure depends per-module Spring MVC config |

No Micrometer, Prometheus, or custom metric annotations (`@Timed`) were detected. There is no distributed tracing configuration (no Zipkin, Sleuth, or OpenTelemetry).

## DTOs and Contracts

**Service-level response wrapper**: `UpmsResult` (in `zheng-upms-common`) is the universal JSON response envelope used by all services that return JSON, containing a result code (from `UpmsResultConstant`) and a data payload. It is not immutable (plain POJO, no Lombok `@Value`).

**Domain entity POJOs** are generated by MyBatis Generator and reside in `*-dao` modules (e.g., `UpmsUser`, `CmsArticle`, `PayInOrder`). These serve as both persistence entities and API response types — there is no DTO/entity separation layer.

**Example entity classes by domain**:
- UPMS: `UpmsUser`, `UpmsRole`, `UpmsPermission`, `UpmsSystem`, `UpmsOrganization`, `UpmsLog`
- CMS: `CmsArticle`, `CmsCategory`, `CmsTag`, `CmsTopic`, `CmsComment`, `CmsPage`, `CmsSetting`
- Pay: `PayInOrder`, `PayOutOrder`, `PayPay`, `PayMch`, `PayVendor`, `PayType`, `PayVest`
- UCenter: `UcenterUser`, `UcenterUserOauth`, `UcenterUserLog`

No OpenAPI/Swagger YAML files, protobuf `.proto` schemas, or GraphQL schemas are present. API documentation is generated at runtime via Springfox Swagger2 annotations (`@Api`, `@ApiOperation`) found on `SSOController`. Serialization uses Jackson 2.9.9.3 with Spring MVC default configuration; FastJSON is also available as an alternative serializer, creating dual-serializer ambiguity.

## Communication Patterns

**Synchronous (Dubbo RPC)**: All inter-layer communication between web/admin services and their backend services is via Dubbo 2.5.6 RPC. Web controllers inject `*Service` interfaces from `*-rpc-api` modules and call them directly; Dubbo resolves the actual implementation from a ZooKeeper registry. No HTTP client (RestTemplate, Feign) is used for intra-platform calls.

**Asynchronous (JMS / MQ)**: `zheng-message-server` publishes and consumes messages via Apache ActiveMQ (Spring JMS, `failover:(tcp://mqserver:61616)`). `zheng-cms-web` additionally declares `rocketmq-client 3.6.2` for message consumption. `zheng-cms-job` handles scheduled job execution using TBSchedule.

**Resilience patterns**: No circuit-breaker, retry, or timeout policies are configured. Dubbo 2.5.x provides basic fail-fast and mock (see `*ServiceMock` classes in `*-rpc-api` modules) as a rudimentary fallback, but no Sentinel, Resilience4j, or Hystrix integration exists. Session timeout is configured at 1,800,000 ms (30 minutes) in UPMS client properties.

**Service discovery**: Dubbo registers and discovers services via ZooKeeper (zkclient 0.1). Service addresses are not hard-coded in source — they are resolved through ZooKeeper at runtime. No Kubernetes-native discovery or Eureka is used.

**API gateway / aggregation**: `zheng-api-server` (port 6666) acts as a public API bus but does not perform response aggregation or composition across multiple backend services. Each request is forwarded to a single `ApiService` Dubbo call. No gateway-level response merging was detected.

**Client-side load balancing**: Dubbo 2.5.6 provides built-in client-side load balancing (round-robin by default) across registered service providers.

**Startup dependency chain**: All RPC service providers must register with ZooKeeper before web services start consuming them. Redis must be available for Spring Session to function (session creation happens on first request). ActiveMQ must be reachable for `zheng-message-server` and `zheng-cms-job`. No container orchestration health probes or readiness checks are implemented.

**Security posture**: Authentication and SSO are enforced via Apache Shiro filters in each web module (configured via `zheng-upms-client`). Every web module includes the `zheng-upms-client` library which intercepts requests and validates session tokens against the UPMS SSO server (redirecting unauthenticated users to `http://upms.zhangshuzheng.cn:1111`). No TLS/HTTPS is configured in any properties files — all services communicate over plain HTTP. The `/alipay/notifyUrl` endpoint accepts unauthenticated POST callbacks from Alipay without any request signature validation visible in the controller layer. No OAuth2 resource server or JWT token validation is implemented on `zheng-api-server`.

## Service Technology Matrix

| Service | Web Framework | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| zheng-upms-server | Spring MVC + Thymeleaf | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | Redis (session) | None |
| zheng-cms-web | Spring MVC + Thymeleaf | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | EhCache (L2) | None |
| zheng-cms-admin | Spring MVC + Thymeleaf | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | EhCache (L2) | None |
| zheng-cms-job | Spring MVC | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | None | None |
| zheng-pay-web | Spring MVC + Thymeleaf | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | None | None |
| zheng-ucenter-web | Spring MVC + Thymeleaf | MyBatis (via RPC) | Dubbo/ZK consumer | No | No | Redis (session) | None |
| zheng-api-server | Spring MVC | MyBatis (via RPC) | Dubbo/ZK consumer | Yes (partial) | No | None | Swagger |
| zheng-oss-web | Spring MVC | Aliyun/Qiniu SDK | None | No | No | None | None |
| zheng-message-server | Spring MVC + Socket.IO | None | None | No | No | None | None |
| *-rpc-service | None (Dubbo provider) | MyBatis + Druid | Dubbo/ZK provider | No | No | EhCache | None |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant UpmsSvr as "zheng-upms-server :1111"
    participant Redis as "Redis (Session)"
    participant CmsWeb as "zheng-cms-web :2224"
    participant CmsRpc as "zheng-cms-rpc-service"
    participant DB as "MySQL"
    participant MQ as "ActiveMQ"

    Browser->>CmsWeb: GET /blog (no session)
    CmsWeb->>UpmsSvr: redirect /sso/index?appid=zheng-cms-web
    UpmsSvr->>Redis: check existing session code
    alt No active session
        Redis-->>UpmsSvr: null
        UpmsSvr-->>Browser: redirect /sso/login
        Browser->>UpmsSvr: POST /sso/login (username, password)
        UpmsSvr->>UpmsSvr: Shiro authenticate
        UpmsSvr->>Redis: store session + UUID code
        Redis-->>UpmsSvr: OK
        UpmsSvr-->>Browser: UpmsResult(SUCCESS, backurl?upms_code=UUID)
    else Session already active
        Redis-->>UpmsSvr: existing code
        UpmsSvr-->>Browser: redirect backurl?upms_code=UUID
    end

    Browser->>CmsWeb: GET /blog?upms_code=UUID
    CmsWeb->>UpmsSvr: POST /sso/code (code=UUID)
    UpmsSvr->>Redis: validate code
    Redis-->>UpmsSvr: code match
    UpmsSvr-->>CmsWeb: UpmsResult(SUCCESS)
    CmsWeb->>CmsRpc: Dubbo RPC listArticles(params)
    CmsRpc->>DB: SELECT articles (MyBatis + PageHelper)
    DB-->>CmsRpc: List of CmsArticle
    CmsRpc-->>CmsWeb: List of CmsArticle
    CmsWeb-->>Browser: Rendered HTML (Thymeleaf)

    Browser->>CmsWeb: POST /blog/comment/{articleId}
    CmsWeb->>CmsRpc: Dubbo RPC createComment(comment)
    CmsRpc->>DB: INSERT cms_comment
    DB-->>CmsRpc: OK
    CmsRpc->>MQ: publish CommentEvent (async)
    MQ-->>CmsRpc: ACK
    CmsRpc-->>CmsWeb: UpmsResult(SUCCESS)
    CmsWeb-->>Browser: JSON success response
```
