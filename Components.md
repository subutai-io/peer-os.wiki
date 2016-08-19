* **SubOS** - we use [subOS](https://github.com/subutai-io/subos) as operating system for resource host servers. It provides necessary services for SS Console operation such as template FS, agent daemon, p2p daemon etc
* **Karaf** - Subutai Console application is based on [Karaf](http://karaf.apache.org/) OSGi framework
* **LXC** - we use [Linux containers](https://linuxcontainers.org/lxc/introduction/) as basic building blocks for SS environments 
* **P2P** - For intra-environment connectivity between containers we use our home-grown [P2P Cloud](https://github.com/subutai-io/p2p)