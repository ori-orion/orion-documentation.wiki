
HSR WiFi interface:
MAC: f0:42:1c:c1:3a:e5
Address on ori-wlan: 192.168.94.121

## Problem: HSR is connected to ori-wlan network but does not have internet access
### Possible Cause: DNS Server Configuration
A possible cause is that the dns server is not configured correctly, and thus the HSR cannot connect to the internet. The `/etc/resolve.config` should have the dns server listed as `8.8.8.8`. Use `resolvectl status` to see details about the uplink DNS servers currently in use.

This is what the `/etc/resolve.config` file should look like:
```
nameserver 8.8.8.8
nameserver 4.4.4.4
nameserver 127.0.0.53
search robots.ox.ac.uk
```
Currently (as of 26/04/2022), the file is overridden at boot and set incorrectly, so you need to recover it every time it boots until we find a permanent fix. We have a backup file located at `/etc/resolve.config.backup`. Copy it to the actual file path to replace the one set at boot time:
```
sudo cp /etc/resolve.config.backup /etc/resolve.config
```

See also the note in the [Using the Alienware with a wired connection while still enabling internet access](https://github.com/ori-orion/orion-documentation/wiki/Using-the-Alienware-with-a-wired-connection-while-still-enabling-internet-access#setting-the-hsr-to-have-a-static-ip) guide.