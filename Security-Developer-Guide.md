### Introduction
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
**a. JAAS LoginModule**

SS uses **JAAS** Module for authentication and authorization.
Identity manager module overrides Apache Karaf's default JAAS module, by implementing custom.
Meaning, Karaf-Console and SS-Console use same identity management (users, roles).
To override default Karaf JAAS module, OSGI-bundle [configuration file](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml) should add custom JAAS settings.
[`SystemLoginModule`](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/java/io/subutai/core/identity/impl/jaas/SystemLoginModule.java) class overrides Karaf's login module.

[_OSGI config for JAAS:_](https://github.com/subutai-io/base/blob/master/management/server/core/identity-manager/identity-manager-impl/src/main/resources/OSGI-INF/blueprint/context.xml)

![JAAS config](https://cloud.githubusercontent.com/assets/11713346/19513150/be6183fa-9610-11e6-9eb6-d2f92b8a9f18.png)

Every service in the bundle assigned intercept (hook)
routines that controls access to the service. 

**b. RBAC**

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


