Note: This content was migrated from https://wiki.oxfordrobots.com/pages/viewpage.action?spaceKey=ROBOCUP&title=Toyota+HSRobot.

**This still needs to be reviewed for accuracy/timeliness.**

# Nvidia TK1

The TK1 is on a local wired network inside the HSR. The HSR's IP is 192.168.1.1 and the TK1 is 192.168.1.2

User: ubuntu

Password: ubuntu

SSH into the HSR and then SSH into the TK1.

The TK1 can take a couple of minutes to boot. I think it's waiting for DHCP which never succeeds.

For getting internet on it consider plugging a usb ethernet adapter into the TK1's USB port.

The MAC address of the TK1 is 00:04:4b:70:83:63