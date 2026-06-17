# Core Business Workflows

The zheng platform is an integrated enterprise web application providing six business capabilities to its users: single sign-on identity and permission management, content publishing (blog, news, Q&A), payment processing, user account management, object storage, and real-time notifications.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| UpmsUser | UPMS — Identity | Operator / administrator account with credentials and profile | Has roles, permissions, organizations, and generates audit logs |
| UpmsRole | UPMS — Identity | Named role grouping (e.g., admin, editor) | Assigned to users; carries permissions |
| UpmsPermission | UPMS — Access Control | Fine-grained permission node (URL, menu, button) belonging to a registered system | Assigned to roles and directly to users; organised in a parent-child tree |
| UpmsSystem | UPMS — Access Control | Registered sub-system / application registered in the SSO server | Owns permissions; used as the `appid` during SSO handshake |
| UpmsOrganization | UPMS — Identity | Hierarchical organisational unit | Users belong to organisations; tree structure via parent ID |
| UpmsLog | UPMS — Audit | Immutable audit record of user actions with IP and timestamp | Belongs to a user |
| CmsArticle | CMS — Content | Content item (blog post, news item, Q&A entry) with lifecycle status | Belongs to a topic; categorised and tagged; has comments |
| CmsCategory | CMS — Content | Hierarchical content classification | Groups articles; may have child categories |
| CmsTag | CMS — Content | Flat taxonomy label | Labels articles and categories |
| CmsTopic | CMS — Content | Named topic grouping multiple articles | Contains articles |
| CmsComment | CMS — Content | User comment on an article pending moderation | Belongs to an article; has approval status |
| CmsPage | CMS — Content | Static page with alias-based routing | Standalone page independent of articles |
| CmsSystem | CMS — Content | CMS sub-system record (e.g., blog, news, Q&A) | Articles, categories, tags are scoped to a system |
| PayInOrder | Pay — Payment | Inbound payment order created when a user initiates payment | Links to a vendor and merchant; has line items |
| PayOutOrder | Pay — Payment | Outbound refund or withdrawal order | Links to a vendor and merchant; has line items |
| PayMch | Pay — Payment | Registered merchant (app / business using the payment system) | Linked to in/out orders |
| PayVendor | Pay — Payment | Payment channel (e.g., Alipay, WeChat Pay) | Used by orders |
| PayType | Pay — Payment | Payment method type | Categorises vendors |
| UcenterUser | UCenter — User Account | Public end-user account with login credentials and profile | Linked to OAuth providers and activity logs |
| UcenterUserOauth | UCenter — User Account | Third-party OAuth binding (WeChat, QQ, etc.) | Links a user to an OAuth provider |
| UcenterOauth | UCenter — User Account | Registered OAuth provider configuration (client ID, secret) | Used by user-oauth bindings |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| zheng-upms-server | Identity and Access Management | UpmsUser, UpmsRole, UpmsPermission, UpmsSystem, UpmsOrganization, UpmsLog | Redis (session store), ZooKeeper (Dubbo registry) |
| zheng-upms-rpc-service | Identity and Access Management (data) | Same as above (persistence layer) | MySQL (`zheng` schema), ZooKeeper |
| zheng-cms-web | Content Delivery | Read-only view of CmsArticle, CmsCategory, CmsTag, CmsTopic, CmsComment | zheng-upms-server (SSO), zheng-cms-rpc-service (Dubbo), ActiveMQ |
| zheng-cms-admin | Content Management | CmsArticle, CmsCategory, CmsTag, CmsPage, CmsMenu, CmsComment, CmsSetting | zheng-upms-server (SSO), zheng-cms-rpc-service (Dubbo) |
| zheng-cms-rpc-service | CMS (persistence layer) | All CMS entities | MySQL, ZooKeeper |
| zheng-cms-job | CMS Scheduling | None directly; triggers CMS operations via RPC | zheng-cms-rpc-service (Dubbo), ActiveMQ, TBSchedule |
| zheng-pay-web | Payment Processing | PayInOrder (created on checkout) | Alipay (external), zheng-pay-rpc-service (Dubbo), zheng-upms-server (SSO) |
| zheng-pay-admin | Payment Administration | All Pay entities | zheng-pay-rpc-service (Dubbo), zheng-upms-server (SSO) |
| zheng-pay-rpc-service | Payment (persistence layer) | All Pay entities | MySQL, ZooKeeper |
| zheng-ucenter-web | User Registration and Profile | UcenterUser, UcenterUserOauth | zheng-ucenter-rpc-service (Dubbo), Redis |
| zheng-ucenter-rpc-service | User Account (persistence layer) | UcenterUser, UcenterUserOauth, UcenterOauth, UcenterUserLog | MySQL, ZooKeeper |
| zheng-api-server | API Bus / Gateway | None (delegates to ApiService) | zheng-api-rpc-service (Dubbo), zheng-upms-server (SSO) |
| zheng-oss-web | Object Storage | None (proxies to cloud storage SDKs) | Aliyun OSS, Qiniu |
| zheng-message-server | Real-time Notifications | None persisted locally | ActiveMQ (consumes), Socket.IO clients |

## Primary Workflows

### Workflow 1: SSO Authentication and Session Establishment

When a user first accesses any protected sub-system (e.g., CMS admin), the following cross-service SSO handshake occurs:

1. **Request intercepted**: The `zheng-upms-client` Shiro filter intercepts the HTTP request and finds no valid session.
2. **Redirect to SSO server**: The filter redirects the browser to `zheng-upms-server` at `/sso/index?appid={appId}&backurl={returnUrl}`.
3. **Appid validation**: The SSO server validates the `appid` against registered systems in `upms_system` via Dubbo call to `UpmsSystemService`.
4. **Session check**: The server checks Redis for an existing global session code for this browser session. If found, it redirects back with the code; otherwise it shows the login page.
5. **Credential validation**: The user submits username/password. Apache Shiro performs authentication using `UsernamePasswordToken`. MD5+salt password is verified against `upms_user.password`.
6. **Code generation**: On successful login, a UUID code is generated and stored in Redis (`ZHENG_UPMS_SERVER_SESSION_ID_{sessionId} → code`). The session ID is also added to a Redis list for session management.
7. **Redirect with code**: The browser is redirected back to the originating service with `?upms_code={code}`.
8. **Code validation**: The receiving service calls `POST /sso/code` on the SSO server, which validates the code against Redis. On success, the sub-system establishes a local Shiro session.
9. **Permission loading**: Shiro's `UpmsApiMapper` loads the user's permissions and roles for subsequent `@RequiresPermissions` checks.

### Workflow 2: CMS Article Browse and Comment

1. **Entry**: Visitor navigates to `/blog`, `/news`, `/qa`, or `/topic`.
2. **System lookup**: `BlogController` resolves the CMS system by code (`"blog"`, `"news"`, etc.) via `CmsSystemService.selectFirstByExample`.
3. **Category and tag navigation**: Controller fetches all categories and tags for the system via Dubbo RPC.
4. **Article listing**: Controller calls `CmsArticleService.selectByExampleForOffsetPage` filtering by `status=1` (approved) with pagination. Results are ordered by `orders` or other sort criteria.
5. **Article detail**: On `/blog/details/{articleId}`, the controller fetches the article and all approved comments (`status=1`) in descending time order.
6. **Comment submission**: A visitor POSTs to `/blog/comment/{articleId}`. The controller sets `status=1` (auto-approved), records the current time, user IP, user agent, and a hardcoded `userId=1` (placeholder — full user binding is not implemented).
7. **Persistence**: `CmsCommentService.insertSelective` persists the comment via Dubbo to `cms-rpc-service`.

### Workflow 3: Alipay Payment Processing

1. **Payment initiation**: User accesses `/alipay/pay/pc` (desktop) or `/alipay/pay/wap` (mobile).
2. **Order creation**: `AlipayController` constructs an Alipay `bizContent` JSON with a time-based order number (`pay2017{currentTimeMillis}`), amount, subject, and product code.
3. **Alipay API call**: The controller calls `AlipayClient.pageExecute()` (desktop) or `pageExecute()` with WAP request, which submits the request to Alipay's gateway and returns an HTML form (auto-submit redirect to Alipay).
4. **User payment**: Alipay handles the payment on its platform and redirects the user back.
5. **Async notification**: Alipay POSTs to `/alipay/notifyUrl` asynchronously. The controller validates the RSA signature using `AlipaySignature.rsaCheckV1` against Alipay's public key.
6. **Result**: Returns `"success"` on valid signature (PayConstant.SUCCESS) or `"fail"` on invalid signature. **Note**: No order status update in the local database is performed in the current code — this is an incomplete implementation.

### Workflow 4: UPMS Role and Permission Management

1. **Admin action**: Authenticated admin accesses `/manage/role` or `/manage/permission`.
2. **Role CRUD**: `UpmsRoleController` delegates to `UpmsRoleService` for create / read / update / delete operations against `upms_role`.
3. **Role-Permission assignment**: Admin submits a JSON array of permission objects with `checked` flag via `UpmsRolePermissionService.rolePermission(JSONArray, roleId)`.
4. **Transactional update**: The service iterates the array: unchecked permissions are collected for bulk delete; checked permissions are individually inserted. The entire operation is wrapped in a Spring `@Transactional` boundary.
5. **User-Role assignment**: Similarly, `UpmsUserController` provides `/manage/user/role/{id}` for assigning roles directly to users.
6. **Session cache invalidation**: No automatic cache invalidation is triggered — permission changes take effect only after the affected user's session expires or they log out and back in.

### Workflow 5: Object Storage Upload

1. **Policy request**: Client requests an upload policy from `/aliyun/oss/policy` on `zheng-oss-web`.
2. **Policy generation**: `AliyunOssController` calls Aliyun OSS SDK to generate a pre-signed policy.
3. **Direct upload**: The client uploads directly to Aliyun OSS using the policy — the upload does not pass through the zheng server.
4. **Fallback storage**: The `zheng-oss-sdk` also supports Qiniu as an alternative storage backend, configurable at the SDK level.

## Cross-Service Data Flows

All inter-service data flows in the platform use the Dubbo RPC layer over ZooKeeper — there is no REST-based inter-service communication within the platform itself.

**SSO Code Flow (UPMS → All services)**: Every web service depends on the UPMS SSO server for session establishment. User identity (`userId`, roles, permissions) flows from `upms_user` through `UpmsApiMapper` into Shiro's session on the consuming service. After the initial handshake, session data is stored in Redis and shared across services — this is the primary cross-context data channel.

**Content authorship cross-reference (UPMS → CMS)**: `CmsArticle.userId` references `upms_user.user_id` by integer ID. The CMS service does not call UPMS via RPC to resolve the author's name — it stores the integer ID only and the view layer does not join across the two domains.

**Comment submission (CMS web → CMS rpc-service)**: The CMS web layer calls `CmsCommentService` via Dubbo. Comments are owned by the CMS bounded context. User attribution is stored as a `userId` integer without cross-service validation.

**Payment order lifecycle (Pay web → Pay rpc-service → Alipay)**: Payment requests originate in `zheng-pay-web`, which both creates order records (via Dubbo to `PayPayService`) and communicates with Alipay's external gateway directly. No saga or compensating transaction exists — if the Alipay callback fails validation, no rollback is triggered for previously created order records.

**No circuit-breaker fallback paths**: None of the Dubbo service calls have configured fallback handlers beyond the stub `*ServiceMock` classes in the `*-rpc-api` modules, which return empty/null results. If a Dubbo provider is unavailable, the consumer will receive a `RpcException`, which propagates as an unhandled HTTP 500 to the user.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User as "User Browser"
    participant CmsWeb as "zheng-cms-web"
    participant UpmsSvr as "zheng-upms-server"
    participant Redis as "Redis"
    participant CmsRpc as "zheng-cms-rpc-service"
    participant DB as "MySQL"

    User->>CmsWeb: GET /blog (no session)
    CmsWeb->>UpmsSvr: redirect /sso/index?appid=zheng-cms-web
    UpmsSvr->>DB: validate appid in upms_system
    DB-->>UpmsSvr: system found
    UpmsSvr->>Redis: check existing session code
    alt No active session
        Redis-->>UpmsSvr: null
        UpmsSvr-->>User: show login form /sso/login
        User->>UpmsSvr: POST credentials
        UpmsSvr->>UpmsSvr: Shiro MD5+salt verify
        alt Credentials valid
            UpmsSvr->>Redis: store session + UUID code
            UpmsSvr-->>User: redirect to /blog?upms_code=UUID
        else Invalid credentials
            UpmsSvr-->>User: return error INVALID_USERNAME or INVALID_PASSWORD
        end
    else Session active
        Redis-->>UpmsSvr: existing code
        UpmsSvr-->>User: redirect to /blog?upms_code=UUID
    end

    User->>CmsWeb: GET /blog?upms_code=UUID
    CmsWeb->>UpmsSvr: POST /sso/code (validate UUID)
    UpmsSvr->>Redis: lookup code
    Redis-->>UpmsSvr: code match
    UpmsSvr-->>CmsWeb: SUCCESS
    CmsWeb->>CmsRpc: Dubbo - resolve system by code
    CmsRpc->>DB: SELECT cms_system WHERE code=blog
    DB-->>CmsRpc: CmsSystem
    CmsRpc-->>CmsWeb: CmsSystem record
    CmsWeb->>CmsRpc: Dubbo - list categories and tags
    CmsRpc->>DB: SELECT cms_category, cms_tag
    DB-->>CmsRpc: lists
    CmsRpc-->>CmsWeb: category + tag lists
    CmsWeb->>CmsRpc: Dubbo - paginate approved articles
    CmsRpc->>DB: SELECT cms_article WHERE status=1 LIMIT 10
    DB-->>CmsRpc: article page
    CmsRpc-->>CmsWeb: List of CmsArticle
    CmsWeb-->>User: rendered blog page (Thymeleaf)

    User->>CmsWeb: POST /blog/comment/articleId
    CmsWeb->>CmsRpc: Dubbo - insertSelective comment (status=1)
    CmsRpc->>DB: INSERT cms_comment
    DB-->>CmsRpc: OK
    CmsRpc-->>CmsWeb: row count
    CmsWeb-->>User: CmsResult SUCCESS
```

## Business Rules and Decision Logic

### Authentication and Authorization

- **Username empty check**: Login form rejects empty username with `EMPTY_USERNAME` result code before any Shiro call.
- **Password empty check**: Login form rejects empty password with `EMPTY_PASSWORD` result code.
- **Credential errors**: Shiro throws `UnknownAccountException` (unknown user), `IncorrectCredentialsException` (wrong password), or `LockedAccountException` (locked account) — each maps to a distinct `UpmsResultConstant` error code.
- **Session timeout**: 30 minutes (`1,800,000 ms`) for standard sessions; 30 days (`2,592,000 seconds`) for remember-me sessions.
- **One-time SSO code**: The UUID code stored in Redis is validated once during the SSO handshake and expires with the session. Blank or mismatched codes return a `FAILED` result.
- **System registration check**: An incoming `appid` is validated against `upms_system` before any login is initiated. Unregistered systems throw a runtime exception.
- **Permission checks**: Controllers use `@RequiresPermissions` (Apache Shiro) to enforce method-level RBAC. Unauthenticated requests redirect to `/403`.

### Content Management

- **Article status lifecycle**: Articles have three states: `0` = pending moderation, `1` = approved/published, `-1` = rejected. Only `status=1` articles are displayed on the public site.
- **Comment status**: Comments are set to `status=1` (auto-approved) at submission time — there is no pending-moderation queue for comments in the current implementation.
- **Article filtering**: Public article lists filter strictly on `status=1`; search and sort criteria (by `orders`, `ctime`) are applied server-side.
- **Pagination**: All list views use the `Paginator` utility class with 10 items per page.

### Payment Processing

- **Alipay signature verification**: All incoming Alipay async notifications (`/alipay/notifyUrl`) must pass RSA signature validation (`AlipaySignature.rsaCheckV1`). Requests failing validation return `PayConstant.FAILED` without database mutation.
- **Order number uniqueness**: Order numbers are generated as `"pay2017" + System.currentTimeMillis()` — millisecond-precision timestamps provide de-facto uniqueness but are not formally enforced with a database unique constraint in the current code.

### Role and Permission Management

- **Transactional assignment**: Role-permission assignment is `@Transactional` — either all checked permissions are inserted and all unchecked ones are deleted in a single transaction, or none are.
- **No cache invalidation on permission change**: Permission changes affect only users whose sessions are re-established after the change. Active sessions retain old permissions until expiry.
- **Master/slave routing**: All write operations (`INSERT`, `UPDATE`, `DELETE`) route to the master datasource via `DynamicDataSource`; all reads route to the slave. This is enforced at the `BaseServiceImpl` level through `DynamicDataSource.setDataSource(DataSourceEnum.MASTER/SLAVE)`.

### Data Integrity

- **Partial updates**: All services use `updateByPrimaryKeySelective` to avoid overwriting unintended fields — null values in the entity are not persisted.
- **No cascading deletes**: No cascade-delete configuration exists in MyBatis XML — orphaned child records (e.g., role-permission entries when a role is deleted) must be cleaned up by the application or manually.
- **Audit logging**: `UpmsLog` captures user actions including IP address and description. No structured event schema or append-only enforcement is implemented.
