### Introduction

SS-Console is an OSGI based application, developed using Apache-Felix framework and deployed 
into Apache-Karaf runtime.

(More details in [General Security Architecture](https://github.com/subutai-io/base/wiki/General-Security-Architecture)). 

---

### Security Modules (Bundles)

No |OSGI Module|Description
---|-----------|-----------
1  | [identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager)| Manages authentication and authorization, sessions and RBAC. Main Module that controls overall system identity and access permissions.
2  | [channel-manager](https://github.com/subutai-io/base/tree/master/management/server/core/channel-manager)| Controls HTTP/HTTS tunnels. Intercepts all incoming and outgoing requests, applies encryption, authorizes Web Tokens. 
3  | [security-Manager](https://github.com/subutai-io/base/tree/master/management/server/core/security-manager)| Contains services and tools for message encryption/decryption, PGPKey,x509 Certs management. Stores PGP private keys. 
4  | [object-relation-manager](https://github.com/subutai-io/base/tree/master/management/server/core/object-relation-manager)| Manages relations between objects. (Object oriented Security)
5  | [key-server](https://github.com/subutai-io/base/tree/master/management/server/core/key-server)| PGP KeyServer. Stores and manages PGP Public keys. Server is not public and available only for authorized access. 
---
### Authentication and Authorization (RBAC)
* &nbsp;&nbsp;<u>**Overview**</u>

[Channel-manager](https://github.com/subutai-io/base/tree/master/management/server/core/channel-manager) and [Identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager) are the main bundles that manage authentication and authorization.
SS uses **JAAS** as LoginModule for the system (including Karaf-Console).
Channel-Manager ([AccessControlInterceptor](https://github.com/subutai-io/base/blob/master/management/server/core/channel-manager/channel-manager-impl/src/main/java/io/subutai/core/channel/impl/interceptor/AccessControlInterceptor.java)) intercepts (catch) all incoming HTTP/HTTS requests, applies authn&authz and propagates it downstream (next services). 

_Overall SS Authn&Authz diagramm:_

![JAAS](https://cloud.githubusercontent.com/assets/11713346/19546251/ec0efcfc-96af-11e6-8c15-69c44f105c15.jpg)

* &nbsp;&nbsp;<u>**JAAS LoginModule**</u>

[Identity-manager](https://github.com/subutai-io/base/tree/master/management/server/core/identity-manager) bundle overrides Apache Karaf's default JAAS module, by implementing custom.
That is, Karaf-Console and SS-Console use same identity management (users, roles).
To override default Karaf JAAS module, OSGI-bundle [configuration file](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml) should add custom JAAS settings.
[`SystemLoginModule`](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/java/io/subutai/core/identity/impl/jaas/SystemLoginModule.java) class overrides Karaf's login module.

[_OSGI config for JAAS:_](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml)

![JAAS config](https://cloud.githubusercontent.com/assets/11713346/19513150/be6183fa-9610-11e6-9eb6-d2f92b8a9f18.png)

Every service in the bundle assigned intercept (hook)
routines that controls access to the service. 

* &nbsp;&nbsp;<u>**Authentication**</u>

_Identity entities:_

No |Field|Description|Details
---|-----|-----------|-------  
1 |userName| Username
2 |password| Password. Salted hash of the password.|
3 |salt| Salt used for password hash|
3 |securityKeyId| ID of the securityKey of the user.| 
3 |trustLevel| The trust level of the user|
3 |authId| Authentication ID used to authenticate user with PGPKeys 

_Identity entities:_

No | Entity| Description 
---|-------|------------
1  | users| All system users (logins)
2  | roles|
3  | permissions| 

---
### API
No | API| Description

---
### Entity Relationship Diagramm (ERD)

ERD


