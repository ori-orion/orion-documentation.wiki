# Running the Open Day Demo

## Note
Keep the HSR on charge whenever you can, but don't let it be on charge when you're running the
demo.

## Steps to run the demo
1. Start up the vision system on the Alienware: [[Running the object detector on the Alienware]]
1. On the laptop, open a terminal and type `hsrb_mode`.
2. Then type: ```rviz -d `rospack find hsrb_common_launch`/config/hsrb_display_full_hsrb.rviz```
3. In RViz, click the 2d initial pose button on the top of the screen and click on the true location of
the robot and move the arrow to give it an orientation. Note that if you need to stop the robot with
the emergency stop, you will need to re-localise! 
4. In a new window, type `ssh administrator@hsrb` (password is `password`).
5. Now run `rosrun orion_hsr_bringup open_day_start.tmux`. If you need to stop the tmux session at any point, call `tmux kill-server`.
6. On window `0` (the one you start at) run the top two things (semantic map and mongo).
7. Now go to window `2` (titled manipulation, it has 8 panes), run all of them (I start top left -> bottom
right) except for the bottom left pane.
8. In window `4` run the speech server.
9. In window `5` run `rosrun state_machines open_day_demo.py`. This will start the demo.
10. If everything is successful, to run again, you will only need to rerun the `open_day_demo.py` script in
window `5`!