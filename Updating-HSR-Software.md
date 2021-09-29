Toyota provide update specific information how to do this on hsr.io whenever an update is made available. 

However, here is a general guide.

These are the steps taken to update the HSR:

## Advance Preparations
Please prepare an environment which can see the internet from the HSR. For example, enter the following command, and if no errors are returned, then there is no problem: `ping toyota.com`.


## Work Procedure for the robot
### Tool Update
* Please log into the robot using the `administrator` user – this user has `sudo` privileges. When logging into the robot from a remote PC, please execute the following command: `ssh administrator@hsrb`.
* If you are working on the head display, then please open a terminal (Ctrl+Alt+T) and execute the following command: `su`.
* Check the version of the update tool (**TODO: Not sure what this command is**).
* If this version is not the latest, run: `hsrb_command upgrade`. Check a success message is displayed upon completion.



### Update of Configuration File and Released Software
* Before release update script execution, please execute `apt-get update` and verify that an error is not output. If an error appears, then please fix the apt-line found in `/etc/apt/`.
* Execute the release update script. Please input the following command: `hsrb_command update_release <version>`. 
* Note: It asks for a password. Please enter the administrator user’s password.
* After entry, the software update will be carried out. Because it takes some time, please wait. Check a success message is displayed upon completion.
* Reboot the robot.


## Work Procedure for the client PC
* Update the client PC’s software. Please enter the following commands: `sudo apt-get update; sudo apt-get upgrade --only-upgrade ros-<version>-*`.