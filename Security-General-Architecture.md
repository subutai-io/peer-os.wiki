### Introduction
SS Console Security is based on an Object Oriented Security Model. 

### Architecture
The whole system is comprised of object entities owned by Users. Entities can have child elements and PGP Key Pairs.
All entities are identified by PGP Key Pairs and entities have TRUST relations (between owners and child elements) using PGP Key signed relation documents. ROOT entities are Users.

_**The diagram below shows the high level (general) architecture of the SS Console:**_

![Architecture](https://cloud.githubusercontent.com/assets/11713346/19467197/aeebf7e6-9531-11e6-977d-1d56ec9ac2df.png)


Diagram shows that all the services are not dependent on any client and services can call another service to handle some user operations. So, How we secure the system and when Object-Oriented-Security comes in?!
 
SS Security , has three actors:

1. User
1. Role-Manager
1. Relation-Manager

User requests SERVICEs and Role-Manager controls the REQUEST(Controls which Service can be accessed by the User) and Relation-Manager controls OBJECTS and relations (Controls which Objects are accessible for the User).

_**Below diagram shows overall security arch. :**_


![](https://cloud.githubusercontent.com/assets/11713346/19467584/be43f7a0-9533-11e6-96c0-8e15afcec12e.png)

Currently SS Security arch. contains following objects:
1. User
1. Peer
1. Environment
1. Container-Host
1. Resource-Host
1. Repository (Kurjun)
1. Template

Every user has (internal) UserDelegate object that delegates all the responsibilities of the User inside the SS system. All the object relations and ownership is handled by UserDelegate.     
UserDelegate is only used inside the system. it's a hidden object and doesn't appear for external services. All external relationship is done via User and any relationship can be verified by the Users KeyPair.
For example, Relationship  between User and Environment , for external services can be verified by the User security keys.
Every trust verification step goes through , **User  <--->  UserDelelgate <----> Object.**
