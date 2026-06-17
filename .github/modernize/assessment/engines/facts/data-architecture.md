# Data Architecture & Persistence Layer

The zheng platform persists data for 4 bounded domains (UPMS, CMS, Pay, UCenter) across approximately 30 MyBatis-mapped entities, all stored in a single shared MySQL database (`zheng` schema) accessed via Alibaba Druid connection pools with master/slave routing.

## Database Configuration

| Service / Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| zheng-upms-rpc-service | MySQL | dev / test / prod | mysql-connector-java 5.1.34 | Master+Slave Druid pool; host `dbserver:3306/zheng` | None — schema managed manually; no Flyway or Liquibase |
| zheng-cms-rpc-service | MySQL | dev / test / prod | mysql-connector-java 5.1.34 | Master+Slave Druid pool; same `zheng` schema | None |
| zheng-pay-rpc-service | MySQL | dev / test / prod | mysql-connector-java 5.1.34 | Master+Slave Druid pool; same `zheng` schema | None |
| zheng-ucenter-rpc-service | MySQL | dev / test / prod | mysql-connector-java 5.1.34 | Master+Slave Druid pool; same `zheng` schema | None |
| zheng-api-rpc-service | MySQL | dev / test / prod | mysql-connector-java 5.1.34 | Master+Slave Druid pool; same `zheng` schema | None |
| All services (session) | Redis | all | Jedis 2.9.0 | `rdserver:6379`; Spring Session stores Shiro sessions | N/A |

Schema DDL is not managed by any migration tool. Database initialization is performed by running SQL scripts manually from `project-datamodel/` and `project-bootstrap/`.

## Data Ownership per Service

| Service | Tables / Entities Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| zheng-upms | upms_user, upms_role, upms_permission, upms_system, upms_organization, upms_log, upms_user_role, upms_user_permission, upms_user_organization, upms_role_permission | MyBatis 3.4.2 + MyBatis Generator | Redis (session), EhCache (L2 query) | Central identity provider; cross-referenced by all other services via userId |
| zheng-cms | cms_article, cms_category, cms_tag, cms_topic, cms_comment, cms_page, cms_menu, cms_system, cms_setting, cms_article_category, cms_article_tag, cms_category_tag | MyBatis 3.4.2 + MyBatis Generator | EhCache (L2 query) | References upms userId for article authorship; read-heavy workload |
| zheng-pay | pay_in_order, pay_out_order, pay_in_order_detail, pay_out_order_detail, pay_pay, pay_mch, pay_vendor, pay_type, pay_vest | MyBatis 3.4.2 + MyBatis Generator | None detected | Financial data; no explicit outbox or saga table |
| zheng-ucenter | ucenter_user, ucenter_user_oauth, ucenter_user_log, ucenter_oauth, ucenter_user_details | MyBatis 3.4.2 + MyBatis Generator | Redis (session) | Separate user store from UPMS; linked via userId across services |
| zheng-api | api_* (via ApiService) | MyBatis 3.4.2 | None detected | API token management |

## Entity Model

```mermaid
erDiagram
    UpmsUser ||--o{ UpmsUserRole : "has"
    UpmsUser ||--o{ UpmsUserPermission : "has"
    UpmsUser ||--o{ UpmsUserOrganization : "belongs to"
    UpmsUser ||--o{ UpmsLog : "generates"
    UpmsRole ||--o{ UpmsUserRole : "assigned via"
    UpmsRole ||--o{ UpmsRolePermission : "has"
    UpmsPermission ||--o{ UpmsRolePermission : "in"
    UpmsPermission ||--o{ UpmsUserPermission : "in"
    UpmsOrganization ||--o{ UpmsUserOrganization : "contains"

    CmsArticle }o--|| CmsTopic : "belongs to"
    CmsArticle ||--o{ CmsArticleCategory : "classified in"
    CmsArticle ||--o{ CmsArticleTag : "tagged with"
    CmsArticle ||--o{ CmsComment : "has"
    CmsCategory ||--o{ CmsArticleCategory : "groups"
    CmsCategory ||--o{ CmsCategoryTag : "has"
    CmsTag ||--o{ CmsArticleTag : "labels"
    CmsTag ||--o{ CmsCategoryTag : "in"

    PayInOrder ||--o{ PayInOrderDetail : "contains"
    PayInOrder }o--|| PayVendor : "via"
    PayInOrder }o--|| PayMch : "for"
    PayOutOrder ||--o{ PayOutOrderDetail : "contains"
    PayOutOrder }o--|| PayVendor : "via"
    PayOutOrder }o--|| PayMch : "for"
    PayPay }o--|| PayType : "uses"

    UcenterUser ||--o{ UcenterUserOauth : "has"
    UcenterUser ||--o{ UcenterUserLog : "has"
    UcenterUserOauth }o--|| UcenterOauth : "provider"

    UpmsUser {
        int userId PK
        string username
        string password
        string salt
        string realname
        string phone
        string email
        byte sex
        byte locked
        long ctime
    }
    UpmsRole {
        int roleId PK
        string name
        string title
        long orders
        long ctime
    }
    UpmsPermission {
        int permissionId PK
        int systemId FK
        int pid FK
        string name
        string type
        string uri
        long orders
    }
    UpmsSystem {
        int systemId PK
        string name
        string title
        string basepath
        string description
    }
    UpmsOrganization {
        int organizationId PK
        int pid FK
        string name
        long orders
    }
    UpmsLog {
        int logId PK
        int userId FK
        string description
        string ip
        long ctime
    }
    CmsArticle {
        int articleId PK
        int topicId FK
        int systemId FK
        int userId FK
        string title
        string author
        byte status
        byte type
        int readnumber
        int top
        long ctime
        long orders
        string content
    }
    CmsCategory {
        int categoryId PK
        int systemId FK
        int pid FK
        string name
        string alias
        long orders
    }
    CmsTag {
        int tagId PK
        int systemId FK
        string name
        string alias
    }
    CmsTopic {
        int topicId PK
        int systemId FK
        string title
        string description
    }
    CmsComment {
        int commentId PK
        int articleId FK
        int userId FK
        string content
        byte status
        long ctime
    }
    PayInOrder {
        int payInOrderId PK
        int payVendorId FK
        int payMchId FK
        long amount
        byte status
        long ctime
    }
    PayMch {
        int payMchId PK
        string name
        string description
    }
    PayVendor {
        int payVendorId PK
        int payTypeId FK
        string name
        string param
    }
    PayType {
        int payTypeId PK
        string name
        string description
    }
    UcenterUser {
        int userId PK
        string password
        string salt
        string nickname
        byte sex
        string avatar
        date createTime
        string createIp
        date lastLoginTime
        string lastLoginIp
    }
    UcenterUserOauth {
        int userOauthId PK
        int userId FK
        int oauthId FK
        string accessToken
        long ctime
    }
    UcenterOauth {
        int oauthId PK
        string name
        string clientId
        string clientSecret
    }
```

## Key Repository Methods

| Service | Mapper / Repository | Notable Custom Methods | Purpose |
|---|---|---|---|
| zheng-upms | UpmsApiMapper | `selectUpmsPermissionByUpmsUserId(Integer)` | Fetch all permissions for a user (across role + direct grants) for Shiro authorization |
| zheng-upms | UpmsApiMapper | `selectUpmsRoleByUpmsUserId(Integer)` | Fetch all roles for a user for Shiro role-check |
| zheng-upms | All generated mappers | `selectByExample(XxxExample)` | MBG-generated dynamic query with criteria builder pattern |
| zheng-upms | All generated mappers | `updateByPrimaryKeySelective(entity)` | Partial-update without overwriting null fields |
| zheng-cms | CmsArticleExtMapper | `selectCmsArticlesByCategoryId(categoryId, offset, limit)` | Paginated article listing by category |
| zheng-cms | CmsArticleExtMapper | `selectCmsArticlesByTagId(tagId, offset, limit)` | Paginated article listing by tag |
| zheng-cms | CmsArticleExtMapper | `countByCategoryId(categoryId)` | Total count for pagination by category |
| zheng-cms | CmsArticleExtMapper | `countByTagId(tagId)` | Total count for pagination by tag |
| zheng-cms | CmsArticleExtMapper | `up(articleId)` / `down(articleId)` | Increment / decrement article rank or read-count |
| zheng-cms | CmsCategoryExtMapper | Category-scoped queries | Hierarchical category navigation |
| zheng-cms | CmsTagExtMapper | Tag-scoped queries | Tag cloud / tag filtering |
| zheng-pay | All generated mappers | `selectByExample(XxxExample)` + CRUD | Standard MBG-generated payment entity operations |
| zheng-ucenter | UcenterUserMapper | `selectByExample(UcenterUserExample)` | User lookup by criteria (e.g., by email for OAuth linking) |

All standard mappers inherit MyBatis Generator's `selectByExample`, `selectByPrimaryKey`, `insert`, `insertSelective`, `updateByPrimaryKey`, `updateByPrimaryKeySelective`, `deleteByPrimaryKey`, and `deleteByExample` methods. No `@Transactional` annotations were detected in mapper interfaces; transaction management is configured declaratively in Spring XML configuration files within each `rpc-service` module.

## Caching Strategy

| Layer | Provider | Scope | Pattern | TTL / Eviction | Rationale |
|---|---|---|---|---|---|
| Distributed session | Redis + Spring Session | All web services | Session store (write-through on login) | 1,800,000 ms (30 min) configured in upms-client; 30-day remember-me cookie timeout | Enables SSO across multiple web services without sticky sessions |
| L2 query cache | EhCache 2.10.0 + MyBatis-EhCache | cms-rpc-service, upms-rpc-service | Read-through (MyBatis L2 cache) | Default EhCache disk/memory eviction (TTL not explicitly configured) | Reduces DB load for frequently read CMS content and UPMS permission lookups |
| In-process code store | Redis (raw key-value) | zheng-upms-server | Cache-aside: SSO code UUID stored per session with expiry | Same as session timeout (30 min) | Transient one-time-use code generated on login for cross-service SSO validation |

No JSR-107 (`@Cacheable`) Spring Cache abstraction annotations were detected. Caching is configured via MyBatis mapper XML `<cache/>` elements and Spring-Session Redis configuration.

## Data Ownership Boundaries

All four domain services (UPMS, CMS, Pay, UCenter) share a **single MySQL database instance** (`zheng` schema). There is no database-per-service isolation. Table ownership is logical only — any rpc-service can potentially access any table if the mapper XML and connection pool are configured. Cross-service data access (e.g., CMS referencing `userId` from UPMS) is handled by **embedding foreign key values** in entities rather than cross-service API calls: `CmsArticle.userId` and `CmsComment.userId` reference `upms_user.user_id` by integer ID, but the join is never performed through the UPMS RPC layer — it is resolved directly in SQL via MyBatis queries in the CMS service.

This shared-database pattern means there is no isolation boundary preventing one service from accidentally reading or writing another domain's tables. There is no CQRS separation; all services perform read/write operations against the same schema. The `upms_user` and `ucenter_user` tables represent **two separate user stores**: UPMS manages backend admin/operator identities, while UCenter manages public end-user identities. No synchronization mechanism between the two stores is visible in the codebase.

### Data Classification and Sensitivity

| Entity | Sensitive Fields | Classification | Controls in Place |
|---|---|---|---|
| UpmsUser | username, realname, phone, email, password, salt | PII + Credentials | Password stored as MD5(password+salt) — MD5 is cryptographically broken; no bcrypt or Argon2 used. No encryption-at-rest. |
| UcenterUser | nickname, avatar, createIp, lastLoginIp, password, salt | PII + Credentials + Network metadata | Same MD5+salt scheme; login IP addresses stored in plaintext. No field-level encryption or masking. |
| UcenterUserOauth | accessToken, clientId (via UcenterOauth) | OAuth Credentials | OAuth access tokens stored in plaintext in `ucenter_user_oauth`. No token encryption or expiry management detected. |
| PayInOrder / PayOutOrder | amount, payMchId, payVendorId, status | PCI-adjacent financial data | Payment amounts stored; no PAN or card data detected in entity fields. No encryption-at-rest configured. |
| UpmsLog | ip, description | Network / Audit metadata | Stored in plaintext; no access controls on log table beyond DB credentials. |
| CmsComment | userId, content | PII-adjacent (user-authored content) | No masking or moderation encryption. |

**Summary**: Multiple entities store PII (real names, phone numbers, email addresses, IP addresses) and credentials (passwords, OAuth tokens). Passwords use MD5+salt which is considered insecure by modern standards. No encryption-at-rest, field-level masking, or column-level encryption is configured at the application or database layer. OAuth access tokens are stored in plaintext.
