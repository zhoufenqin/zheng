# zheng

## Summary

| Metric | Value |
|--------|-------|
| Total Issues | 15 |
| Mandatory Blockers | 11 |
| Potential Issues | 2 |

## Component Information

| Property | Value |
|----------|-------|
| Language | Java, JavaScript |
| Frameworks | Spring |
| Build tools | Maven |
| JDK version | 1.7 |

## Cloud Readiness Issues

| Issue Name | Criticality | Story Points | Occurrences |
|------------|-------------|--------------|-------------|
| Avoid File System Logging in Configuration | Mandatory | 1 | [76](#Avoid_File_System_Logging_in_Configuration) |
| Use of unsecured network protocols or URI libraries | Mandatory | 3 | [59](#Use_of_unsecured_network_protocols_or_URI_libraries) |
| CRA: Hard-coded credentials in configuration files | Mandatory | 5 | [38](#CRA_Hard-coded_credentials_in_configuration_files) |
| CRA: Hard-coded password in Java source code | Mandatory | 8 | [3](#CRA_Hard-coded_password_in_Java_source_code) |
| CRA: Use of insecure random number generator java.util.Random | Mandatory | 5 | [2](#CRA_Use_of_insecure_random_number_generator_java_util_Random) |
| CRA: Default or well-known password detected | Mandatory | 3 | [2](#CRA_Default_or_well-known_password_detected) |
| Hardcoded IP Address | Mandatory | 3 | [2](#Hardcoded_IP_Address) |
| No Dockerfile found | Mandatory | 3 | 1 |
| CRA: Use of weak hash algorithm MD5 | Mandatory | 5 | [1](#CRA_Use_of_weak_hash_algorithm_MD5) |
| Local HTTP Calls | Mandatory | 3 | [1](#Local_HTTP_Calls) |
| ActiveMQ found | Potential | 5 | [5](#ActiveMQ_found) |
| CRA: Use of Math.random() which is not cryptographically secure | Potential | 3 | [1](#CRA_Use_of_Math_random_which_is_not_cryptographically_secure) |
| Avoid using hardcoded URLs (HTTP protocol) in source code | Optional | 3 | [59](#Avoid_using_hardcoded_URLs_HTTP_protocol_in_source_code) |
| Localhost Usage | Optional | 3 | [8](#Localhost_Usage) |

### Issue Details

<details id="Avoid_File_System_Logging_in_Configuration">
<summary><b>Avoid File System Logging in Configuration</b> — affected files</summary>

- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-admin/src/main/resources/log4j.properties (line 12)`
- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-admin/src/main/resources/log4j.properties (line 13)`
- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-admin/src/main/resources/log4j.properties (line 21)`
- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-admin/src/main/resources/log4j.properties (line 22)`
- `zheng-oss/zheng-oss-admin/src/main/resources/log4j.properties (line 12)`
- `zheng-oss/zheng-oss-admin/src/main/resources/log4j.properties (line 13)`
- `zheng-oss/zheng-oss-admin/src/main/resources/log4j.properties (line 21)`
- `zheng-oss/zheng-oss-admin/src/main/resources/log4j.properties (line 22)`
- `zheng-api/zheng-api-server/src/main/resources/log4j.properties (line 12)`
- `zheng-api/zheng-api-server/src/main/resources/log4j.properties (line 13)`
- `zheng-api/zheng-api-server/src/main/resources/log4j.properties (line 21)`
- `zheng-api/zheng-api-server/src/main/resources/log4j.properties (line 22)`
- `zheng-cms/zheng-cms-admin/src/main/resources/log4j.properties (line 12)`
- `zheng-cms/zheng-cms-admin/src/main/resources/log4j.properties (line 13)`
- `zheng-cms/zheng-cms-admin/src/main/resources/log4j.properties (line 21)`
- `zheng-cms/zheng-cms-admin/src/main/resources/log4j.properties (line 22)`
- `zheng-oss/zheng-oss-web/src/main/resources/log4j.properties (line 12)`
- `zheng-oss/zheng-oss-web/src/main/resources/log4j.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/log4j.properties (line 21)`
- `zheng-oss/zheng-oss-web/src/main/resources/log4j.properties (line 22)`
- `zheng-cms/zheng-cms-job/src/main/resources/log4j.properties (line 12)`
- `zheng-cms/zheng-cms-job/src/main/resources/log4j.properties (line 13)`
- `zheng-cms/zheng-cms-job/src/main/resources/log4j.properties (line 21)`
- `zheng-cms/zheng-cms-job/src/main/resources/log4j.properties (line 22)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/log4j.properties (line 12)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/log4j.properties (line 13)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/log4j.properties (line 21)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/log4j.properties (line 22)`
- `zheng-cms/zheng-cms-search/src/main/resources/log4j.properties (line 12)`
- `zheng-cms/zheng-cms-search/src/main/resources/log4j.properties (line 13)`
- `zheng-cms/zheng-cms-search/src/main/resources/log4j.properties (line 21)`
- `zheng-cms/zheng-cms-search/src/main/resources/log4j.properties (line 22)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/log4j.properties (line 12)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/log4j.properties (line 13)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/log4j.properties (line 21)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/log4j.properties (line 22)`
- `zheng-cms/zheng-cms-web/src/main/resources/log4j.properties (line 12)`
- `zheng-cms/zheng-cms-web/src/main/resources/log4j.properties (line 13)`
- `zheng-cms/zheng-cms-web/src/main/resources/log4j.properties (line 21)`
- `zheng-cms/zheng-cms-web/src/main/resources/log4j.properties (line 22)`
- `zheng-api/zheng-api-rpc-service/src/main/resources/log4j.properties (line 12)`
- `zheng-api/zheng-api-rpc-service/src/main/resources/log4j.properties (line 13)`
- `zheng-api/zheng-api-rpc-service/src/main/resources/log4j.properties (line 21)`
- `zheng-api/zheng-api-rpc-service/src/main/resources/log4j.properties (line 22)`
- `zheng-demo/zheng-demo-web/src/main/resources/log4j.properties (line 12)`
- `zheng-demo/zheng-demo-web/src/main/resources/log4j.properties (line 13)`
- `zheng-demo/zheng-demo-web/src/main/resources/log4j.properties (line 21)`
- `zheng-demo/zheng-demo-web/src/main/resources/log4j.properties (line 22)`
- `zheng-pay/zheng-pay-web/src/main/resources/log4j.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/log4j.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/log4j.properties (line 21)`
- `zheng-pay/zheng-pay-web/src/main/resources/log4j.properties (line 22)`
- `zheng-upms/zheng-upms-server/src/main/resources/log4j.properties (line 12)`
- `zheng-upms/zheng-upms-server/src/main/resources/log4j.properties (line 13)`
- `zheng-upms/zheng-upms-server/src/main/resources/log4j.properties (line 21)`
- `zheng-upms/zheng-upms-server/src/main/resources/log4j.properties (line 22)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/log4j.properties (line 12)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/log4j.properties (line 13)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/log4j.properties (line 21)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/log4j.properties (line 22)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/log4j.properties (line 12)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/log4j.properties (line 13)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/log4j.properties (line 21)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/log4j.properties (line 22)`
- `zheng-message/zheng-message-server/src/main/resources/log4j.properties (line 12)`
- `zheng-message/zheng-message-server/src/main/resources/log4j.properties (line 13)`
- `zheng-message/zheng-message-server/src/main/resources/log4j.properties (line 21)`
- `zheng-message/zheng-message-server/src/main/resources/log4j.properties (line 22)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/log4j.properties (line 12)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/log4j.properties (line 13)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/log4j.properties (line 21)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/log4j.properties (line 22)`
- `zheng-pay/zheng-pay-admin/src/main/resources/log4j.properties (line 12)`
- `zheng-pay/zheng-pay-admin/src/main/resources/log4j.properties (line 13)`
- `zheng-pay/zheng-pay-admin/src/main/resources/log4j.properties (line 21)`
- `zheng-pay/zheng-pay-admin/src/main/resources/log4j.properties (line 22)`

</details>

<details id="Use_of_unsecured_network_protocols_or_URI_libraries">
<summary><b>Use of unsecured network protocols or URI libraries</b> — affected files</summary>

- `zheng-oss/zheng-oss-web/src/main/java/com/zheng/oss/web/controller/AliyunOssController.java (line 58)`
- `zheng-oss/zheng-oss-web/src/main/java/com/zheng/oss/web/controller/DemoController.java (line 71)`
- `zheng-oss/zheng-oss-web/src/main/java/com/zheng/oss/web/service/AliyunOssService.java (line 49)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 16)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 16)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 16)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/dev.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/dev.properties (line 39)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/prod.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/prod.properties (line 39)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 36)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 36)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 36)`
- `zheng-demo/zheng-demo-web/src/main/java/com/zheng/demo/web/controller/IndexController.java (line 45)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/dev.properties (line 9)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/prod.properties (line 9)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/test.properties (line 9)`
- `zheng-message/zheng-message-sdk/src/main/java/com/zheng/message/sdk/MessageHelper.java (line 58)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/test.properties (line 3)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/dev.properties (line 22)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/prod.properties (line 22)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/test.properties (line 22)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/dev.properties (line 18)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/prod.properties (line 18)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/test.properties (line 18)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/test.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/test.properties (line 39)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/test.properties (line 3)`

</details>

<details id="CRA_Hard-coded_credentials_in_configuration_files">
<summary><b>CRA: Hard-coded credentials in configuration files</b> — affected files</summary>

- `zheng-cms/zheng-cms-dao/src/main/resources/generator.properties (line 4)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/jdbc.properties (line 4)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/jdbc.properties (line 8)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/dev.properties (line 8)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/prod.properties (line 8)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/test.properties (line 8)`
- `zheng-cms/zheng-cms-rpc-service/src/main/resources/profiles/test.properties (line 12)`
- `zheng-pay/zheng-pay-dao/src/main/resources/generator.properties (line 4)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/jdbc.properties (line 4)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/jdbc.properties (line 8)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/dev.properties (line 8)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/prod.properties (line 8)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/test.properties (line 8)`
- `zheng-pay/zheng-pay-rpc-service/src/main/resources/profiles/test.properties (line 12)`
- `zheng-ucenter/zheng-ucenter-dao/src/main/resources/generator.properties (line 4)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/jdbc.properties (line 4)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/jdbc.properties (line 8)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/dev.properties (line 8)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/prod.properties (line 8)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/test.properties (line 8)`
- `zheng-ucenter/zheng-ucenter-rpc-service/src/main/resources/profiles/test.properties (line 12)`
- `zheng-upms/zheng-upms-dao/src/main/resources/generator.properties (line 4)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/jdbc.properties (line 4)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/jdbc.properties (line 8)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/dev.properties (line 8)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/prod.properties (line 8)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/test.properties (line 8)`
- `zheng-upms/zheng-upms-rpc-service/src/main/resources/profiles/test.properties (line 12)`
- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-dao/src/main/resources/jdbc.properties (line 4)`
- `zheng-wechat/zheng-wechat-mp/zheng-wechat-mp-dao/src/main/resources/jdbc.properties (line 8)`

</details>

<details id="CRA_Hard-coded_password_in_Java_source_code">
<summary><b>CRA: Hard-coded password in Java source code</b> — affected files</summary>

- `zheng-ucenter/zheng-ucenter-dao/src/main/java/com/zheng/ucenter/dao/model/UcenterUserExample.java (line 182)`
- `zheng-upms/zheng-upms-dao/src/main/java/com/zheng/upms/dao/model/UpmsUserExample.java (line 251)`
- `zheng-upms/zheng-upms-rpc-service/src/test/java/com/zheng/upms/rpc/service/UpmsServiceTest.java (line 49)`

</details>

<details id="CRA_Use_of_insecure_random_number_generator_java_util_Random">
<summary><b>CRA: Use of insecure random number generator java.util.Random</b> — affected files</summary>

- `zheng-common/src/main/java/com/zheng/common/util/CaptchaUtil.java (line 27)`
- `zheng-common/src/main/java/com/zheng/common/util/CaptchaUtil.java (line 139)`

</details>

<details id="CRA_Default_or_well-known_password_detected">
<summary><b>CRA: Default or well-known password detected</b> — affected files</summary>

- `zheng-ucenter/zheng-ucenter-dao/src/main/java/com/zheng/ucenter/dao/model/UcenterUser.java (line 92)`
- `zheng-upms/zheng-upms-dao/src/main/java/com/zheng/upms/dao/model/UpmsUser.java (line 106)`

</details>

<details id="Hardcoded_IP_Address">
<summary><b>Hardcoded IP Address</b> — affected files</summary>

- `zheng-cms/zheng-cms-web/src/main/java/com/zheng/cms/web/rocketmq/Consumer.java (line 21)`
- `zheng-cms/zheng-cms-web/src/main/java/com/zheng/cms/web/rocketmq/Producer.java (line 14)`

</details>

<details id="CRA_Use_of_weak_hash_algorithm_MD5">
<summary><b>CRA: Use of weak hash algorithm MD5</b> — affected files</summary>

- `zheng-common/src/main/java/com/zheng/common/util/MD5Util.java (line 20)`

</details>

<details id="Local_HTTP_Calls">
<summary><b>Local HTTP Calls</b> — affected files</summary>

- `zheng-message/zheng-message-sdk/src/main/java/com/zheng/message/sdk/MessageHelper.java (line 58)`

</details>

<details id="ActiveMQ_found">
<summary><b>ActiveMQ found</b> — affected files</summary>

- `project-tools/activemq.bat.lnk`
- `zheng-api/zheng-api-server/src/main/resources/applicationContext-activemq.xml`
- `zheng-cms/zheng-cms-admin/src/main/resources/applicationContext-activemq.xml`
- `zheng-cms/zheng-cms-job/src/main/resources/applicationContext-activemq.xml`
- `zheng-cms/zheng-cms-web/src/main/resources/applicationContext-activemq.xml`

</details>

<details id="CRA_Use_of_Math_random_which_is_not_cryptographically_secure">
<summary><b>CRA: Use of Math.random() which is not cryptographically secure</b> — affected files</summary>

- `zheng-common/src/main/java/com/zheng/common/util/CaptchaUtil.java (line 115)`

</details>

<details id="Avoid_using_hardcoded_URLs_HTTP_protocol_in_source_code">
<summary><b>Avoid using hardcoded URLs (HTTP protocol) in source code</b> — affected files</summary>

- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/dev.properties (line 16)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/prod.properties (line 16)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 13)`
- `zheng-oss/zheng-oss-web/src/main/resources/profiles/test.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 5)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/dev.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 5)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/prod.properties (line 16)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 5)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 12)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 13)`
- `zheng-pay/zheng-pay-web/src/main/resources/profiles/test.properties (line 16)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-ucenter/zheng-ucenter-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/dev.properties (line 36)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/prod.properties (line 36)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 17)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 27)`
- `zheng-upms/zheng-upms-server/src/main/resources/profiles/test.properties (line 36)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-cms/zheng-cms-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/dev.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/dev.properties (line 39)`
- `zheng-demo/zheng-demo-web/src/main/java/com/zheng/demo/web/controller/IndexController.java (line 45)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/dev.properties (line 18)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/prod.properties (line 18)`
- `zheng-api/zheng-api-server/src/main/resources/profiles/test.properties (line 18)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/dev.properties (line 9)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/prod.properties (line 9)`
- `zheng-message/zheng-message-sdk/src/main/java/com/zheng/message/sdk/MessageHelper.java (line 58)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/prod.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/prod.properties (line 39)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/dev.properties (line 3)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/prod.properties (line 3)`
- `zheng-message/zheng-message-server/src/main/resources/profiles/test.properties (line 3)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/dev.properties (line 22)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/prod.properties (line 22)`
- `zheng-oss/zheng-oss-admin/src/main/resources/profiles/test.properties (line 22)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/test.properties (line 27)`
- `zheng-cms/zheng-cms-admin/src/main/resources/profiles/test.properties (line 39)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/test.properties (line 3)`
- `zheng-demo/zheng-demo-web/src/main/resources/profiles/test.properties (line 9)`

</details>

<details id="Localhost_Usage">
<summary><b>Localhost Usage</b> — affected files</summary>

- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/AckChatLauncher.java (line 16)`
- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/BinaryEventLauncher.java (line 17)`
- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/ChatLauncher.java (line 11)`
- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/EventChatLauncher.java (line 14)`
- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/NamespaceChatLauncher.java (line 11)`
- `zheng-message/zheng-message-server/src/main/java/com/zheng/message/server/SslChatLauncher.java (line 16)`
- `zheng-cms/zheng-cms-web/src/main/java/com/zheng/cms/web/rocketmq/Consumer.java (line 21)`
- `zheng-cms/zheng-cms-web/src/main/java/com/zheng/cms/web/rocketmq/Producer.java (line 14)`

</details>

## Upgrade Issues

| Issue Name | Criticality | Story Points | Occurrences |
|------------|-------------|--------------|-------------|
| Java Version Has Reached the End of Support | Mandatory | 8 | [42](#Java_Version_Has_Reached_the_End_of_Support) |

### Issue Details

<details id="Java_Version_Has_Reached_the_End_of_Support">
<summary><b>Java Version Has Reached the End of Support</b> — affected files</summary>

- `pom.xml (line 16)`
- `pom.xml (line 17)`
- `zheng-admin/pom.xml (line 16)`
- `zheng-admin/pom.xml (line 17)`
- `zheng-api/pom.xml (line 22)`
- `zheng-api/pom.xml (line 23)`
- `zheng-api/zheng-api-rpc-service/pom.xml (line 107)`
- `zheng-api/zheng-api-rpc-service/pom.xml (line 108)`
- `zheng-cms/pom.xml (line 16)`
- `zheng-cms/pom.xml (line 17)`
- `zheng-cms/zheng-cms-rpc-service/pom.xml (line 107)`
- `zheng-cms/zheng-cms-rpc-service/pom.xml (line 108)`
- `zheng-common/pom.xml (line 16)`
- `zheng-common/pom.xml (line 17)`
- `zheng-demo/pom.xml (line 16)`
- `zheng-demo/pom.xml (line 17)`
- `zheng-demo/zheng-demo-rpc-service/pom.xml (line 68)`
- `zheng-demo/zheng-demo-rpc-service/pom.xml (line 69)`
- `zheng-message/pom.xml (line 16)`
- `zheng-message/pom.xml (line 17)`
- `zheng-oss/pom.xml (line 16)`
- `zheng-oss/pom.xml (line 17)`
- `zheng-pay/pom.xml (line 16)`
- `zheng-pay/pom.xml (line 17)`
- `zheng-pay/zheng-pay-rpc-service/pom.xml (line 107)`
- `zheng-pay/zheng-pay-rpc-service/pom.xml (line 108)`
- `zheng-shop/pom.xml (line 16)`
- `zheng-shop/pom.xml (line 17)`
- `zheng-ucenter/pom.xml (line 16)`
- `zheng-ucenter/pom.xml (line 17)`
- `zheng-ucenter/zheng-ucenter-rpc-service/pom.xml (line 107)`
- `zheng-ucenter/zheng-ucenter-rpc-service/pom.xml (line 108)`
- `zheng-upms/pom.xml (line 16)`
- `zheng-upms/pom.xml (line 17)`
- `zheng-upms/zheng-upms-rpc-service/pom.xml (line 107)`
- `zheng-upms/zheng-upms-rpc-service/pom.xml (line 108)`
- `zheng-wechat/pom.xml (line 16)`
- `zheng-wechat/pom.xml (line 17)`
- `zheng-wechat/zheng-wechat-app/pom.xml (line 20)`
- `zheng-wechat/zheng-wechat-app/pom.xml (line 21)`
- `zheng-wechat/zheng-wechat-mp/pom.xml (line 20)`
- `zheng-wechat/zheng-wechat-mp/pom.xml (line 21)`

</details>

---

## Codebase Insights

> **Note:** These documents are generated by AI and may contain inaccuracies or incomplete information. Please review carefully.

1. **[Architecture Diagram](facts/architecture-diagram.md)** — Understand the big picture: system layers and component relationships
2. **[Dependency Map](facts/dependency-map.md)** — Know what the project depends on and where the risks are
3. **[API & Service Contracts](facts/api-service-contracts.md)** — See how services communicate and what contracts they expose
4. **[Data Architecture](facts/data-architecture.md)** — Explore data models, storage, and data flow patterns
5. **[Configuration Inventory](facts/configuration-inventory.md)** — Review how the application is configured across environments
6. **[Business Workflows](facts/business-workflows.md)** — Trace end-to-end business processes and domain logic

[Share feedback](https://aka.ms/ghcp-appmod/feedback)
