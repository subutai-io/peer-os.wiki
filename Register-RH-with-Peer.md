Peers with management installed can have Resource Hosts (RH) join the peer by being register. Conversely, they can leave by being unregistered. We explain how to automate this process.

REST API
--------

The Subutai Management Console exposes REST APIs that can be used to achieve automated addition and deletion of a RH. Here's the list of REST API's we will use:

* `GET https://$ip:8443/rest/v1/registration/requests` - lists the UUIDs of RHs on discovered via SSDP on the LAN
* `POST https://$ip:8443/rest/v1/registration/requests/{id}/approve` - approves the registration of a RH to join the peer using the UUID (PGP fingerprint) of the RH
* `POST https://ip:8443//rest/v1/registration/requests/{id}/remove` - removes the registration, unregisters, a RH to leave the peer using the UUID (PGP fingerprint) of the RH

Automating
----------

To automate this process you need to get the PGP fingerprint of the RH. At the present moment, there seems to be no way other than SSH'ing into the RH to extract this information. For the time being we'll work around the lack of a REST API for this on the RH but I filed this issue:

https://github.com/subutai-io/agent/issues/215

Presume we extract the UUID which is the PGP fingerprint for now.

<!--
PARENT_PATH: /Automation
ORIGIN: github
-->

