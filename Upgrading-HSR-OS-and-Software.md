# Purpose
The purpose of this page is to explain the steps needed to upgrade the HSR's operating system and Toyota-supplied software. This is different to updating between Toyota's HSR software releases -- this process will completely wipe the HSR's harddrive, and if not done correctly has the potential to corrupt the harddrive. Please read the instructions and tread carefully. Note that the ORI engineering team and Tom Dobra may be of assistance during this process.

# Back Up The Current Image
It's best practice to back up the current state of the HSR's HDD to an image, before attempting the upgrade. This way, you have something to roll back to if the upgrade goes awry. Simply follow the instructions on the ORI Wiki for using Clonezilla to back up platform harddrives, located [here](https://wiki.oxfordrobots.com/display/howto/How+To+Backup+a+Platform). Cloneezilla allows you to upload the image directly to the ORI (computer) Image Network share drive (required network connection from HSR to ORI network), or you can save the image to an external hard drive and then manually upload it to the image share drive. Either way, you should upload the image to the ORI image share drive. See the [ORI Wiki page on the ORI Image Repo](https://wiki.oxfordrobots.com/pages/viewpage.action?spaceKey=howto&title=Image+Repo).

# Write the new Image
TODO - follow this guide: https://docs.hsr.io/hsrb_user_manual_en/howto/clean_install.html

* See: https://github.com/ori-orion/orion-documentation/wiki/HSRB-%2372-Hardware-and-Software-Version-History