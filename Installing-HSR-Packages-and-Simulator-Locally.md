# Installing HSR Packages and Simulator Locally
This will allow you to run the HSR simulation, as well as run remote ROS with the HSR.

1. Install ROS – currently `ros-noetic-desktop-full` - see https://wiki.ros.org/noetic/Installation/Ubuntu
  * Then install the `actionlib-tools` package: 
> ```
> sudo apt install ros-noetic-actionlib-tools
> ```
2. Add sources and install Toyota packages, following the list of commands below:
    * ```sudo sh -c 'echo "deb https://hsr-user:jD3k4G2e@packages.hsr.io/ros/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/tmc.list'```
    * ```sudo sh -c 'echo "deb https://hsr-user:jD3k4G2e@packages.hsr.io/tmc/ubuntu `lsb_release -cs` multiverse main" >> /etc/apt/sources.list.d/tmc.list'```
    * ```sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'```
    * ```wget https://hsr-user:jD3k4G2e@packages.hsr.io/tmc.key -O - | sudo apt-key add -```
    * ```wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -```
    * ```sudo apt-get update```
    * ```sudo apt-get install ros-noetic-tmc-desktop-full```  (this is the HSR ROS packages from Toyota Motor Corporation).

If the final command fails, or the apt update command fails due to a tmc along the lines of:
```
Err:11 https://packages.hsr.io/tmc/ubuntu focal/main i386 Packages
  File has unexpected size (520 != 747). Mirror sync in progress? [IP: 104.103.249.200 443]
  Hashes of expected file:
   - Filesize:747 [weak]
   - SHA512:cdfd4b83b948353082a4a79d29a187b85d51e4b4e0f0e0bf19943f6baa9cc366c3170a86c19ce972dedc9aed858dce03a75cd686e4f140a40bf6b242a0841796
   - SHA256:4f018372fd89f0a969e1d97f8f033de195f6b5d63d52728768a6e061db22441c
   - SHA1:e11e4e53cda732536243c7172c463a3e815caeb6 [weak]
   - MD5Sum:ceffe82afbcad6724066e0a07022e54a [weak]
  Release file created at: Mon, 22 Nov 2021 04:59:38 +0000
Fetched 16.0 kB in 5s (3,343 B/s)
Reading package lists... Done
E: Failed to fetch https://packages.hsr.io/tmc/ubuntu/dists/focal/main/binary-i386/Packages.bz2  File has unexpected size (520 != 747). Mirror sync in progress? [IP: 104.103.249.200 443]
```
then you need to apply the fix (from [here](https://qa.hsr.io/en/question/2598/apt-update-fails/)):

> Into the file /etc/apt/sources.list.d/tmc.list, please put the following text:
>
> ```
> deb [arch=amd64] https://hsr-user:jD3k4G2e@packages.hsr.io/ros/ubuntu focal main
> deb [arch=amd64] https://hsr-user:jD3k4G2e@packages.hsr.io/tmc/ubuntu focal main multiverse
> ```
>
> The file should only contain the above text.
>
> Then rerun the following:
>
> ```
> sudo apt update
> ```

3. Add the lines below to your `~/.bashrc` file (use `sudo subl ~/.bashrc` or another text editor eg nano, vi, vim). Note that where this example has `eno1`, you will need to find the appropriate network interface for your device. You can use `netstat -i`  to list the network interfaces.

```
# please set network-interface
network_if=eno1
 
if [ -e /opt/ros/noetic/setup.bash ] ; then
    source /opt/ros/noetic/setup.bash
else
    echo "ROS packages are not installed."
fi
 
export TARGET_IP=$(LANG=C /sbin/ifconfig $network_if | grep -Eo 'inet (addr:)?([0-9]*\.){3}[0-9]*' | grep -Eo '([0-9]*\.){3}[0-9]*')
if [ -z "$TARGET_IP" ] ; then
    echo "ROS_IP is not set."
else
    export ROS_IP=$TARGET_IP
fi
 
export ROS_HOME=~/.ros
alias sim_mode='export ROS_MASTER_URI=http://localhost:11311 export PS1="\[\033[44;1;37m\]<local>\[\033[0m\]\w$ "'
alias hsrb_mode='export ROS_MASTER_URI=http://hsrb:11311 export PS1="\[\033[41;1;37m\]<hsrb>\[\033[0m\]\w$ "'
```
4. Add the alias `hsrb` to the `/etc/hosts` file. You may need to add your machine to the HSR's hosts file too. The HSR's IP address in the ORI should be `192.168.94.121` but this may change. Check on the HSR to be sure. An example hosts file is shown below:
```
127.0.0.1	localhost
127.0.1.1	ori-Alienware-m17-R3

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters


192.168.94.121	hsrb
```
5. Launch an existing world to test that everything is working, e.g. 
```
roslaunch hsrb_gazebo_launch hsrb_megaweb2015_world.launch
```
Note that you need to click play on the Gazebo user-interface for the simulation to un-pause.

## Next Steps
Congratulations - you can now run the baseline HSR software and simulator!

If you also want to run the ORIon custom code, you next need to complete the [installing ORIon packages locally guide](https://github.com/ori-orion/orion-documentation/wiki/Installing-ORIon-Packages-Locally).

If you want to connect to the HSR, see the [Connecting to the HSR for Remote ROS page](https://github.com/ori-orion/orion-documentation/wiki/Connecting-to-the-HSR-for-Remote-ROS)