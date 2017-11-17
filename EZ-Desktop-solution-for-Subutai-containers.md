### Requirements

Subutai users can have desktop applications running on Subutai containers. For this users, we need to implement the easy desktop feature. EZ-Desktop is a remote desktop solution provided by Subutai Tray, where users can easily get access into the graphical user interface of desktop applications running on Subutai containers.

***

### System design

* If a Desktop application is running on Subutai container, Subutai Console should inform Subutai Hub and provide information about which desktop is running and version, etc. 
* After receiving desktop info from Subutai Console, Subutai Hub should define do we support this desktop type on EZ-Desktop and inform Subutai Tray. 
* Subutai Tray will provide access to the container.  

**Functionalities:**
* EZ-Desktop button for Subutai Tray
* EZ-Desktop button for Subutai Console (via Tray)
* EZ-Desktop button for Subutai Hub (via Tray)


### How EZ-Desktop works in Subutai Console

* 
*

***

### How EZ-Desktop works in Subutai Hub

Useful links (tempo.): https://wiki.x2go.org/doku.php/wiki:advanced:x2goplugin (Browser plugin)
*
*

***

### How EZ-Desktop works in Subutai Tray

*
*