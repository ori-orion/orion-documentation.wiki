This page will detail how to connect to the HSR for the purpose of remote ROS communications.

1. Connect your laptop to the same network as the HSR.
2. Open `/etc/hosts` on your laptop and add the line `<ip_addr> hsrb`. In the George building `<ip_addr>` is `192.168.94.121`.
3. Edit your `~/.bashrc` to add the line `alias hsrb_mode='export ROS_MASTER_URI=http://hsrb:11311 export PS1="\[\033[41;1;37m\]<hsrb>\[\033[0m\]\w$ "'`.
4. Connect to the robot with `hsrb_mode`.
5. You can test this by running the following (the robot should say hello): `rostopic pub /talk_request tmc_msgs/Voice "interrupting: false 
queueing: false
language: 1
sentence: 'Hello' "`

More in-depth networking setups are discussed in the [[Using the Alienware with a wired connection while still enabling internet access]] page.

## Configuring SSH keys
You may need to set up SSH keys if you want to remotely launch ROS scripts from your remote computer. If you are SSH'ing into the HSR and launching from there, you most likely can skip this.

By doing this, you are storing the hsr's ssh key in your remote computer so that your remote computer can create SSH connections without prompting you for the password.

On the remote computer, add ssh keys for the hsr you want to use

```ssh-copy-id -o HostKeyAlgorithms='ssh-rsa' administrator@hsrb```

If it is the first time you have added a key, use the -i option or you will get an error about no identities found

```ssh-copy-id -i -o HostKeyAlgorithms='ssh-rsa' administrator@hsrb```

If you make a mistake or the IP address has changed, you can remove the entries and re-add them

```
ssh-keygen -f "/home/<user>/.ssh/known_hosts" -R 192.168.x.x
ssh-keygen -f "/home/<user>/.ssh/known_hosts" -R hsrb
```

And then re-run the ssh-copy command above.

## Configuring the remote computer firewall
If you have your firewall to block all incoming connections on default, which is required for ORI-managed laptops, then you will need to create additional rules to allow connections either for SSH, ROS Master communication, and/or general ROS publisher/subscriber communications. Be aware that changing firewall settings can weaken security, so be careful here.

This is required if you have the problem where the hsr cannot subscribe to topics that are published from the remote computer.

More info:
* [ORI Secure Your Machine Wiki page](https://wiki.oxfordrobots.com/display/infonewmem/Secure+Your+Machine#SecureYourMachine-Ubuntu.1)
* [ROS Network Security Wiki Page](https://wiki.ros.org/Security)

To enable ssh on the ori-wlan network

```  sudo ufw allow from 192.168.94.0/22 to any port 22 proto tcp comment 'ssh for ori-wlan' ```

To enable traffic from the ROS master running on any IP in the ori-wlan network, to the ros master default port (11311)

``` sudo ufw allow from 192.168.94.0/22 to any port 11311 proto tcp comment 'ros master traffic for ori-wlan' ```

To enable traffic from the hsr on all ports (required for general ROS publisher/subscriber comms)

``` sudo ufw allow from 192.168.94.121 comment 'open all ports for hsrb' ```

Check your updated firewall rules

``` sudo ufw status verbose ```

Ricardo's output looks like this:

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    129.67.92.0/22             # ssh for robots domain
22/tcp                     ALLOW IN    129.67.116.0/22            # ssh for vpn
22/tcp                     ALLOW IN    192.168.92.0/22            # ssh for ori-wlan
11311/tcp                  ALLOW IN    192.168.92.0/22            # ros master traffic for ori-wlan
Anywhere                   ALLOW IN    192.168.94.121             # open all ports for hsrb
```

