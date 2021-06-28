See here: https://tipsonubuntu.com/2018/04/28/change-lid-close-action-ubuntu-18-04-lts/

* Open `/etc/systemd/logind.conf`.
* Uncomment `HandleLidSwitch` and `HandleLidSwitch.conf` and set their options to `ignore`.
* Save the file.
* Either reboot the computer or run `systemctl restart systemd-logind.service`