Peers with management installed can have Resource Hosts (RH) join the peer by being register. Conversely, they can leave by being unregistered. We explain how to automate this process.

REST API
--------

The Subutai Management Console exposes REST APIs that can be used to achieve automated addition and deletion of a RH. Here's the list of REST API's we will use:

* `GET https://$ip:8443/rest/v1/registration/requests` - lists the IDs (PGP fingerprints) of RHs on discovered via SSDP on the LAN
* `POST https://$ip:8443/rest/v1/registration/requests/{id}/approve` - approves the registration of a RH to join the peer using the ID (PGP fingerprint) of the RH
* `POST https://ip:8443//rest/v1/registration/requests/{id}/remove` - removes the registration, unregisters, a RH to leave the peer using the ID (PGP fingerprint) of the RH

Automating
----------

To automate this process you need to get the PGP fingerprint of the RH. The RH fingerprint can be extracted from the responses returned by `GET https://$ip:8443/rest/v1/registration/requests` or by executing the following command on RH: `subutai info id`

<!--
PARENT_PATH: /Automation
ORIGIN: github
-->

