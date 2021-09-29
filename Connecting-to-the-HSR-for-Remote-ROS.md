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