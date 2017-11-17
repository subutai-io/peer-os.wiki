> This page is based on issue [#1878](https://github.com/subutai-io/base/issues/1878), which is oriented to provide Remote Desktop Control for Subutai users

Discussion issue: https://github.com/subutai-io/base/issues/2124

Research: https://en.wikipedia.org/wiki/Comparison_of_remote_desktop_software 

**1. X2Go** ( [website](http://x2go.org) ) 

Test result: 
1) Worked on the physical machine, where Ubuntu 16 and Mate desktop installed.
2) ERROR thrown when X2Go server was installed inside LXC container with Ubuntu 16 and Mate desktop: **_Connection failed. mesg: ttyname failed: Inappropriate ioctl for device _**. The problem is related to **root** user, with other users it works! 
- Open source
- Uses NX technology
- Server is light and works only on Linux hosts
- Client fully works on Linux, OS X, and on Windows

**2. Guacamole** 
- Open source
- Weights more (more dependencies)
- HTML5 Client (via browser)

**3. Xpra**
- Open source
- Client and Server works on Linux, OS X, and Windows
- Very bad documentation

**4. Xrdp**


## Functional design of EZ-Desktop with X2Go 
**Requirements **
Subutai users can have desktop applications running on Subutai containers. For this users, we need to implement the easy desktop feature. EZ-Desktop is a remote desktop solution provided by Subutai Tray, where users can easly get access into the graphical user interface of desktop applications running on Subutai containers. 

