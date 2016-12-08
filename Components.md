* **SubOS** - we use [subOS](https://github.com/subutai-io/subos) as operating system for resource host servers. It provides necessary services for SS Console operation such as template repository ([gorjun](https://github.com/subutai-io/gorjun)), ss agent, p2p daemon etc
* **Karaf** - Subutai Console application is based on [Karaf](http://karaf.apache.org/) OSGi framework
* **LXC** - we use [Linux containers](https://linuxcontainers.org/lxc/introduction/) as basic building blocks for SS environments 
* **P2P** - For intra-environment connectivity between containers we use our home-grown [P2P Cloud](https://github.com/subutai-io/p2p)
* **Tray** - Tray is a convenient desktop application for working with Hub and SS. See [Tray](https://github.com/subutai-io/tray)
* **E2E plugin** - is a browser [plugin](https://github.com/subutai-io/browsers) for making PGP based authentication and encryption to work with SS very easy
* **Hub** - is a central place where users can buy, sell or utilize peers. Visit [Hub](https://hub.subut.ai)