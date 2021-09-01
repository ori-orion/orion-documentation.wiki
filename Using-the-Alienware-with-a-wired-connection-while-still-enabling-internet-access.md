# Using the Alienware with a wired connection while still enabling internet access
Often we want to run object detection on an external laptop such as the Alienware and have this laptop communicate with the HSR. The simplest way of doing this is have everything running over a wireless connection. But off-site, wireless networks are temperamental at best. This page demonstrates how to wire a laptop to the HSR for remote ROS, while still keeping the HSR's internet connection active for functionality such as speech recognition.

This guide will refer to 3 machines:
* **The HSR**
* **The wired machine** (e.g. the Alienware)
* **The wireless machine** (an optional machine such as a laptop, which is connected to remote ROS to use `rqt_image_view` for example).

## A note on changing networks
Whenever we take **the HSR** somewhere new, we will have to connect it to a new wireless network. This will change the IP address. Therefore, each time we connect **the HSR** to a new network, you may need to go back and adjust some of the setup described below. In particular, if we don't have control over the network, the DHCP lease time may mean the IP address changes when the HSR is rebooted. Keep a note of the current IP address and check it is the same when **the HSR** is rebooted. If not, change IP addresses in the places they are used below.

### Setting the HSR to have a static IP
When changing networks, it is therefore useful to set the HSR to a static IP, if possible.
To do this, you will need to make the following changes in `/etc/network/interfaces`:
* Comment out the line `iface wlp3s0 inet dhcp`.
* Replace this with the line `iface wlp3s0 inet static`.
* Then add the following lines underneath:
    ```
    address ***.***.***.***
    gateway ***.***.***.***
    netmask ***.***.***.***
    dns-nameservers ***.***.***.***, ***.***.***.***
    ```

After making these changes reboot the HSR.

In the past, setting the static IP this way has caused issues resolving domain names. To fix this, go to `/etc/resolv/resolvconf/resolv.conf.d/head` and add the line `nameserver 8.8.8.8`. This will set the nameserver to Google's nameserver. Reboot the HSR after doing this.

If you need to connect to a hidden network, see the solution in [this forum post](https://unix.stackexchange.com/questions/333367/what-is-the-wpa-supplicant-configuration-file-for-a-hidden-network-without-passw).

## On the HSR
1. Ensure **the HSR** has wireless enabled and is connected to the internet. 
    1. Enable wireless with `sudo enable_wireless`. Reboot **the HSR's** computer after this.
    2. Connect to wireless networks using `wpa_gui`. If you can ping google, this step is complete.
2. Ensure the firewall is disabled: `sudo ufw disable`.
3. Ensure that the ip and host of the **wired machine** are stored in `/etc/hosts`, e.g. `192.168.94.49 ori-Alienware-17-R5`.
4. Add an ARP entry so communication works between the **wired machine** and **the HSR**.
   1. Go to `/etc/network/if-up.d/add-static-arp`.
   2. Add a line in the script that looks like: `arp -i enp4s0 -s <wired_machine_hostname> <wired_machine_mac_address>`. Reboot **the HSR's** computer after doing this.
   3. Should the `add-static-arp` script not exist, create it with the first line `#!/bin/sh` and make it executable: `sudo chmod +x add-static-arp`.

## On the wired machine
1. Turn off any wireless connection to ensure we are working via ethernet.
2. Ensure the firewall is disabled: `sudo ufw disable`.
3. Make sure that the HSR is in `/etc/hosts` as `hsrb`.
4. Provide a static ip address for **the wired machine**, ensuring this address is on the same subnet as the HSR.
    1. Add the following to `/etc/network/interfaces` (**NOTE: It may be preferable to do this via network manager instead: `nm-connection-editor`**): 
    ```auto <nw interface>
   iface <nw interface> inet static
   address <ip address, e.g. 192.168.94.49>
   netmask 255.255.255.0
5. Restart **the wired machine**.

## On the wireless machine
1. Ensure both **the HSR** (as `hsrb`) and **the wired machine** (as its hostname) are in the `/etc/hosts` file of **the wireless machine**.
2. Ensure the firewall is disabled: `sudo ufw disable`.


