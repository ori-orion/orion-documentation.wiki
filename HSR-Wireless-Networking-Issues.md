## Problem: HSR is connected to ori-wlan network but does not have internet access
### Possible Cause: DNS Server Configuration
A possible cause is that the dns server is not configured correctly, and thus the HSR cannot connect to the internet. The `/etc/resolve.config' should have the dns server listed as `8.8.8.8'. Use `resolvectl status` to see details about the uplink DNS servers currently in use.

See also the note in the [Using the Alienware with a wired connection while still enabling internet access](https://github.com/ori-orion/orion-documentation/wiki/Using-the-Alienware-with-a-wired-connection-while-still-enabling-internet-access#setting-the-hsr-to-have-a-static-ip) guide.