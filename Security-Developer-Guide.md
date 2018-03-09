### Table of Contents

1. [Introduction](#introduction)
1. [Security Modules (Bundles)](#security-modules)
1. [Entity Relationship Diagramm (ERD)](#entity-rd)
1. [Authentication and Authorization (RBAC)](#role-based-ac)
 1. [Overview](#rbac-overview)
 1. [JAAS LoginModule](#rbac-jaas)
 1. [Authentication](#rbac-authn)
 1. [Authorization](#rbac-authz)
1. [REST API](#rest-api)

---

### 1. Introduction <a name="introduction"></a>

The SS-Console is an OSGI based application developed using the Apache-Felix framework and deployed 
into the Apache-Karaf runtime. SSL/TLS and PGP encryption is used to secure HTTP tunnels and data exchange.

_Component and features details:_

No |Component|Version|Details
| --- | --------- | ------- | ------- |
|1    |Felix|4.2.1|OSGI Framework|
|2    |Karaf|3.0.5|OSGI Runtime  |
|3    |Jetty|8.1.x|Web-Server    |
|4    |Derby|10.12.1.1|Database  |
|5    |OpenJPA|2.3.0| JPA 2.0    |
|6    |BouncyCastle|1.52|Cryptography Library|  

(More details in [General Security Architecture](https://github.com/subutai-io/base/wiki/General-Security-Architecture)). 

---

### 2. Security Modules (Bundles)<a name="security-modules"></a> 

| No |OSGI Module|Description|
| --- | ----------- | ----------- |
|1  | [identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager)| Manages authentication and authorization, sessions and RBAC. Main Module that controls overall system identity and access permissions.|
| 2  | [channel-manager](https://github.com/subutai-io/base/tree/master/management/server/core/channel-manager)| Controls HTTP/HTTS tunnels. Intercepts all incoming and outgoing requests, applies encryption, authorizes Web Tokens.| 
| 3  | [security-Manager](https://github.com/subutai-io/base/tree/master/management/server/core/security-manager)| Contains services and tools for message encryption/decryption, PGPKey,x509 Certs management. Stores PGP private keys. |
| 4  | [object-relation-manager](https://github.com/subutai-io/base/tree/master/management/server/core/object-relation-manager)| Manages relations between objects. (Object oriented Security)|
| 5  | [key-server](https://github.com/subutai-io/base/tree/master/management/server/core/key-server)| PGP KeyServer. Stores and manages PGP Public keys. Server is not public and available only for authorized access. |
---

### 3. Entity Relationship Diagramm (ERD)<a name="entity-rd"></a>

![eRD](https://cloud.githubusercontent.com/assets/11713346/19588473/c494aef0-9787-11e6-86e7-534398450449.jpg)
---
### 4. Authentication and Authorization (RBAC) <a name="role-based-ac"></a>
* &nbsp;&nbsp;<u>**4.1 Overview**</u> <a name="rbac-overview"></a>

[Channel-manager](https://github.com/subutai-io/base/tree/master/management/server/core/channel-manager) and [Identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager) are the main bundles that manage authentication and authorization.
SS uses **JAAS** as LoginModule for the system (including Karaf-Console).
[Channel-Manager](https://github.com/subutai-io/base/tree/master/management/server/core/channel-manager) ([AccessControlInterceptor](https://github.com/subutai-io/base/blob/master/management/server/core/channel-manager/channel-manager-impl/src/main/java/io/subutai/core/channel/impl/interceptor/AccessControlInterceptor.java)) intercepts (catch) all incoming HTTP/HTTS requests, applies authn&authz and propagates it downstream (next services). 

_Overall SS Authn&Authz diagramm:_

![JAAS](https://cloud.githubusercontent.com/assets/11713346/19546251/ec0efcfc-96af-11e6-8c15-69c44f105c15.jpg)

* &nbsp;&nbsp;<u>**4.2 JAAS LoginModule**</u> <a name="rbac-jaas"></a>

[Identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager) bundle overrides Apache Karaf's default JAAS module: implements a custom JAAS module. This makes it so the Karaf-Console and the SS-Console use the same identity management (users, roles) configuration.

(AOK: sentence below does not make sense)
To override the default Karaf JAAS module, OSGI-bundle [configuration file](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml) should add custom JAAS settings.
[`SystemLoginModule`](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/java/io/subutai/core/identity/impl/jaas/SystemLoginModule.java) class overrides Karaf's login module.

[_OSGI config for JAAS:_](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml)

![JAAS config](https://cloud.githubusercontent.com/assets/11713346/19513150/be6183fa-9610-11e6-9eb6-d2f92b8a9f18.png)

* &nbsp;&nbsp;<u>**4.3 Authentication**</u><a name="rbac-authn"></a>

Service consumer or user can be authenticated in three ways:

1. Username & Password
2. JWToken
3. PGPKey

The AuthID field (in a UserEntity) is used for PGP authentication. All authentication items have valid date. (AOK: meaning they can expire?)

_Authentication entities:_

_[a.UserEntity](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/java/io/subutai/core/identity/impl/model/UserEntity.java):_

| No |Field|Description|Details|
| ---|-----|-----------|------- | 
| 1 |userName| Username | ... |
| 2 |password| Password. Salted hash of the password. | ... |
| 3 |salt| Salt used for password hash | ...
| 4 |securityKeyId| ID of the securityKey of the user.| ... |
| 5 |trustLevel| The trust level of the user | ... |
| 6 |authId| Authentication ID used to authenticate user with PGPKeys | ... |
| 7 |...   | ... | ... |

_[b.UserTokenEntity](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/java/io/subutai/core/identity/impl/model/UserTokenEntity.java):_

| No |Field|Description|Details |
| ---|-----|-----------|------- | 
| 1 |tokenId| ID of the Token |
| 2 |secret| Secret key for HMAC|
| 3 |type| Token type| Values: System, Regular|
| 4 |...   | ... | ... |

* &nbsp;&nbsp;<u>**Authorization**</u><a name="rbac-authz"></a>

All HTTP requests are intercepted by "Channel-Manager", authenticated by JAAS LoginModule and propagated further. All services are annotated with below permissions:
Example, Identity-Manager|Write, allows only for users who have , Identity-Management write permission.
_Service annotation:_
![Secure Service](https://cloud.githubusercontent.com/assets/11713346/19597277/73656190-97b5-11e6-8aab-6b8f40d97eb5.png)


| No |Permission|Description|Details |
| --- | ----- | ----------- | ------- |
| 1 |Identity-Management| User/Role managemnt|
| 2 |Peer-Management| Peer relation permissions|
| 3 |Environment-Management| Environment management (all LXC container related permissions)|
| 4 |Resource-Management| Resource host management|
| 5 |Template-Management| Kurjun (GORJUN) permissions, that allows template management.|
| 6 |Karaf-Server-Administration| Karaf Server administration/manager|
| 7 |System-Management| Overal SS and Karaf settings|

<!--
PARENT_PATH: /Developer Guides
ORIGIN: github
-->
