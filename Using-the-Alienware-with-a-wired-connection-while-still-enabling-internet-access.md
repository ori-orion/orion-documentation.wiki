# Using the Alienware with a wired connection while still enabling internet access
Often we want to run object detection on an external laptop such as the Alienware and have this laptop communicate with the HSR. The simplest way of doing this is have everything running over a wireless connection. But off-site, wireless networks are temperamental at best. This page demonstrates how to wire a laptop to the HSR for remote ROS, while still keeping the HSR's internet connection active for functionality such as speech recognition.

This guide will refer to 3 machines:
* **The HSR**
* **The wired machine** (e.g. the Alienware)
* **The wireless machine** (an optional machine such as a laptop, which is connected to remote ROS to use `rqt_image_view` for example).

## On the HSR
1. Ensure the HSR has wireless enabled and is connected to the internet. 
    1. Enable wireless with `sudo enable_wireless`. Reboot **the HSR's** computer after this.
    2. Connect to wireless networks using `wpa_gui`. If you can ping google, this step is complete.
2. Ensure that the ip and host of the **wired machine** are stored in `/etc/hosts`, e.g. `192.168.94.49 ori-Alienware-17-R5`.
3. Add an ARP entry so communication works between the **wired machine** and **the HSR**.
   1. Go to `/etc/network/if-up.d`.
   2. Add a line in the script that looks like: `arp -i enp4s0 -s <wired_machine_hostname> <wired_machine_mac_address>`. Reboot **the HSR's** computer after doing this.

## On the wired machine
1. Turn off any wireless connection to ensure we are working via ethernet.
2. Make sure that the HSR is in `etc/hosts` as `hsrb`.
3. Provide a static ip address for **the wired machine**, ensuring this address is on the same subnet as the HSR.
    1. Add the following to `/etc/network/interfaces`: 
    ```auto <nw interface>
   iface <nw interface> inet static
   address <ip address, e.g. 192.168.94.49>
   netmask 255.255.255.0```
4. Restart **the wired machine**.

## On the wireless machine
1. Ensure both **the HSR** (as `hsrb`) and **the wired machine** (as its hostname) are in the `/etc/hosts` file of **the wireless machine**.


