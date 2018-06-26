### Subutai is:
* Data center management;
* Container cloud orchestration;
* Resource sharing and monetization;
* and, more...

The first thing to do is install PeerOS on each of your bare metal Debian servers or _resource hosts_. Then, you need to install the Subutai Console on one of them, to serve as the _management host_. The Subutai Console, also known as _management console_, allows you to manage your distributed, containerized cloud environments. Through the Console, you can register the other servers and create container clouds, also called _environments_. Containers within an environment are connected to one another via an overlay [P2P](https://github.com/subutai-io/p2p) network. Our [Control Center](https://github.com/subutai-io/control-center) application provides you with an easy SSH access to the internals of your environment. Moreover, you can peer your Subutai instance with a remote one, enabling you to use its resources or share your resources with it. Finally, if you want to, you can sell or rent your resources, or pay to use someone else’s resources via [Subutai Bazaar](https://bazaar.subutai.io/), our central site or marketplace.   

[Start now](https://docs.subutai.io/Products/PeerOS/02_Install_PeerOS.html) or learn more about [getting started](https://subutai.io/getting-started.html).

<!-- Updated 6/26/2018
Subutai Console allows you to manage your own containerized data center easily.
All you need to do is to install PeerOS on each of your bare metal Debian servers, and then to install Subutai Console (**management container**) on one of them.
Then you need to approve registration requests from all the rest servers in Management Console UI.
After this, you can create container clouds (**Subutai environments**) across your servers via Subutai Console.
Containers within an environment get connected to each other via an overlay [p2p](https://github.com/subutai-io/p2p) network.
Our [Control Center app](https://github.com/subutai-io/control-center) provides you with an easy SSH access to the internals of your environment.
Moreover, you can peer your Subutai with another remote Subutai and use its resources or share yours with it.
And, finally, the yummiest in the end, you can sell your data center resources and buy someone's resources ( or share resources on a free basis ) via our [Subutai Bazaar](https://bazaar.subutai.io/).
-->

<!--
PARENT_PATH: /User Guides
ORIGIN: github
-->
