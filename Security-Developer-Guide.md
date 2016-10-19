### Introduction

### Security Modules (Bundles)

No |OSGI Module|Description
---|-----------|-----------
1  | identity-manager| Manages authentication and authorization, sessions and RBAC. Main Module that controls overall system identity and access permissions.
2  | channel-manager| Controls HTTP/HTTS tunnels. Intercepts all incoming and outgoing requests, applies encryption, authorizes Web Tokens. 
3  | security-Manager| Contains services and tools for message encryption/decryption, PGPKey management 
4  | object-relation-manager| Manages relations between objects. (Object oriented Security)
5  | key-server| PGP KeyServer. Stores and manages PGP Public keys. Server is not public and available only for authorized access. 

### Authentication and Authorization (RBAC)

SS uses JAAS Module for authentication and authorization.
Identity manager module overrides Apache Karaf's default JAAS module, by implementing custom.
Meaning, Karaf-Console and SS-Console use same identity management (users, roles).
To override default Karaf JAAS module, OSGI-bundle configuration file should contain custom JAAS settings (OSGI.blueprint/context.xml)

_OSGI config for JAAS:_

![JAAS config](https://cloud.githubusercontent.com/assets/11713346/19511666/fe936a6c-9609-11e6-834c-5fd2cc7ac004.png)

Every service in the bundle assigned intercept (hook)
routines that controls access to the service. 

### API
No | API| Description
### Entity Relationship Diagramm (ERD)

ERD


