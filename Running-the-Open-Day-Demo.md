# Running the Open Day Demo

## Note
**Keep the HSR and Alienware on charge** whenever you can, but don't let it be on charge when you're running the
demo.

## Setting up objects
* Potted plant should be fairly central in the robot's field of view.
* Bottle should have upper AR marker visible (`ar_marker/151`).

## Check HSR & Laptop Configurations
### HSR
1. Check the `/etc/opt/tmc/robot/docker.hsrb.user` symlink points to `docker.hsrb.user.original`
```
cd /etc/opt/tmc/robot
ls -l
```
The output should show that the `docker.hsrb.user` symlink points to `docker.hsrb.user.original` and NOT `docker.hsrb.user.engineering`.
If this is not the case, update the symlink (from the `/etc/opt/tmc/robot/` dir):
```
sudo ln -sfn docker.hsrb.user.original docker.hsrb.user
```
Use `ls -l` to confirm the symlink is now set correctly.

**Finally, you must restart the HSR for this change to come into effect!**

### Laptop
1. Check that the time matches the time of the HSR, otherwise this will cause errors in multi-master ROS

## Steps to run the demo
1. Start up the vision system on the Alienware: [[Running the object detector on the Alienware]]
1. On the laptop (not the Alienware if it is mounted to the HSR), open a terminal and type `hsrb_mode`.
2. Then type: ```rviz -d `rospack find hsrb_common_launch`/config/hsrb_display_full_hsrb.rviz```
3. Set the initial pose (two options):
    1. In RViz, click the 2d initial pose button on the top of the screen and click on the true location of
the robot and move the arrow to give it an orientation. Note that if you need to stop the robot with
the emergency stop, you will need to re-localise! 
    2. Run `rosrun orion_hsr_bringup set_hsr_initial_pose.py`. Either run as is to use the pose hard coded in the script or run `rosrun orion_hsr_bringup set_hsr_initial_pose.py px py pz ox oy oz ow` to run it with a bespoke pose. Note that if you need to stop the robot with
the emergency stop, you will need to re-localise! 
4. In a new window, type `ssh administrator@hsrb` (password is `password`).
5. Now run `rosrun orion_hsr_bringup open_day_start.tmux`. If you need to stop the tmux session at any point, call `tmux kill-server`.
> To run this in simulation, run `rosrun orion_hsr_bringup open_day_start.tmux 1` instead.
6. Run `tmux a` and scroll through windows `0`-`4` to check there aren't any errors being thrown.
9. When ready to run the demo, in window `5` run `rosrun state_machines open_day_demo.py`. This will start the demo.
10. If everything is successful, to run again, you will only need to rerun the `open_day_demo.py` script in
window `5`!
11. `CTRL+b`, then `d` detaches from the current TMUX session.

## SMACH State Machine Visualisation
**NEW IN `noetic` BRANCH!**

You can visualise the state of the SMACH state machine, once launched in the steps above, using the `smach_viewer` node from the `smach_viewer` ROS package (see [here](http://wiki.ros.org/smach_viewer)). This allows you to also inspect any custom state variables in the `user_data` dictionary used by each state.
```
rosrun smach_viewer smach_viewer.py
```

## Keeping an eye on power levels
Subscribe to `/laptop_battery_check` to keep an eye on the Alienware's quickly depleting power levels.