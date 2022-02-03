# Purpose
The purpose of this page is to explain the steps needed to upgrade the HSR's operating system and Toyota-supplied software. 

> :warning: This is different to updating between Toyota's HSR software releases -- this process will completely wipe the HSR's harddrive, and if not done correctly has the potential to corrupt the harddrive.
> 
> **Please read the instructions and tread carefully.**

Note that the ORI engineering team and Tom Dobra may be of assistance during this process.

# Back Up The Current Image :floppy_disk: 
It's best practice to back up the current state of the HSR's HDD to an image, before attempting the upgrade. This way, you have something to roll back to if the upgrade goes awry. 

Simply follow the instructions on the ORI Wiki for using Clonezilla to back up platform harddrives, located [here](https://wiki.oxfordrobots.com/display/howto/How+To+Backup+a+Platform). Clonezilla allows you to upload the image directly to the ORI (computer) Image Network share drive (required network connection from HSR to ORI network), or you can save the image to an external hard drive and then manually upload it to the image share drive. Either way, you should upload the image to the ORI image share drive. See the [ORI Wiki page on the ORI Image Repo](https://wiki.oxfordrobots.com/pages/viewpage.action?spaceKey=howto&title=Image+Repo).

# Write the new Image :pencil2:
After you have backed up the HSR CPU image, you can now write the new HSR image. To do this, simply follow the [Toyota Clean Install Guide](https://docs.hsr.io/hsrb_user_manual_en/howto/clean_install.html). There are a few preparation steps, including creating an install media USB disk. **It's highly recommended that you familiarise yourself with the entire process before starting.**

Also, you need to know the HSR's model specs in order to download the correct HSR image. There are general instructions for how to do this in the guide linked above. For our HSR (unit #72), the specs have been recorded and can be found [here](https://github.com/ori-orion/orion-documentation/wiki/HSRB-%2372-Hardware-and-Software-Version-History).

Be sure to run the HSR diagnostics via the web-based diagnostics tool (this is explained in the Toyota install guide)

After completing this step, the HSR will now have a completely fresh install of the OS (eg Ubuntu 20.04) along with the base HSR software (including ROS), and thus the HSR is now able to complete its start-up procedure.

From a systems integration perspective, it is important to note that the base HSR ROS functionality (incl. run-time components such as roscore) is contained and executed within a Docker container (which was included in the HSR image). This means that, immediately after installing the HSR image, there is no ROS installation accessible from any of the HSR users (i.e., the HSR user profile environments are different to the Docker container environment). To allow us to install ORIon packages, and other helpful ROS tools (e.g., command-line tools such as `rostopic`), we now need to set up the HSR's development environment as described in the next section.

# Set Up Development Environment on HSR (Install ROS Noetic, Toyota Packages, ORIon Packages) :wrench:
In this step, we will set up the HSR's development environment so that we can install/build and use ROS Noetic, the Toyota packages, and the ORIon packages in the environment of the HSR's `administrator` user.

Sub-steps:
* [Installing HSR Packages and Simulator Locally](https://github.com/ori-orion/orion-documentation/wiki/Installing-HSR-Packages-and-Simulator-Locally) (includes ROS installation)
* [Installing ORIon Packages Locally](https://github.com/ori-orion/orion-documentation/wiki/Installing-ORIon-Packages-Locally)
* Configure PS3 DualShock3 Controller button mappings (see below)

## Configure PS3 DualShock3 Controller button mappings
TODO - add this step. See https://qa.hsr.io/en/question/2156/the-dualshock3-button-layout-on-the-development-pc-ubuntu-1804-differs-from-ubuntu-1604/

## Set/Update the time on the HSR
Because ROS messages and TFs are time-sensitive, the times on all connected computers need to agree. Thus, we need to set the time on the HSR after installing the new OS.

TODO - add command

## Conclusion
After completing these steps, the environment should be installed and configured and ready to use.

# Test, Test, Test :hammer:
Again, it is highly recommended that you verify correct functionality of all system components and robot behaviours after completing the install.