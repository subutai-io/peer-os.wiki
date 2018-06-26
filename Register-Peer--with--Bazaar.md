Peers that you create manually or through the Subutai Control Center can be shared or made available to other users by registering them with Bazaar.

Prior to registering, you must have created and set up a Subutai Bazaar account.

To register your peer, use:  
   ```
   POST /rest/v1/hub/register
   ```
Include the following form attributes:  
   - ``email`` - Email address used for the Bazaar account
   - ``password`` - Bazaar account password
   - ``peerName`` - Unique name given to the peer
   - ```peerScope``` - Scope of peer use or exposure, either ```Private``` or ```Public```

<!-- Updated 6/26/2018
From @Dilshat on Slack:

> To register peer with Bazaar POST .../rest/v1/hub/register the following form attributes
email, password, peerName,  peerScope
-->
<!--
PARENT_PATH: /Automation
ORIGIN: github
-->

