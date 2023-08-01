This is a general guide to running ORIon programmes on the HSR.
Most start up scripts are tmux files that are run on either the Alienware or the HSR itself.

Files to run on the Alienware:
 - rosrun orion_hsr_bringup start_som_and_vision.tmux
    - This runs the memory and vision systems and is required if you are to do anything that might use perception.

Files to run on the HSR:
 - rosrun orion_hsr_bringup [script of interest].tmux
    - Most of the state machines, along with all their dependencies, can then be run through this command. 





## Running the open day demo

On the HSR:
```
rosrun orion_hsr_bringup bring_me_demo.tmux
```
On the Alienware:
```
rosrun orion_hsr_bringup som_vision_modular.tmux
```
Notes:
 - `rosrun orion_hsr_bringup open_day_start.tmux` uses hard coded poses, and thus requires the surroundings to be mapped and the robot localised before running. The one given here uses local navigation only which makes it a lot more robust.
 - This is not a modular bringup as yet. Also, more stuff is running on the robot than is potentially wanted.
 - To stop navigating, set `execute_navigation_commands : False`

## Running put away the groceries

On the HSR:
```
rosrun orion_hsr_bringup manipulation_modular_bringup.tmux
```
On the Alienware:
```
rosrun orion_hsr_bringup put_away_the_groceries_alienware.tmux
```
Notes:
 - These are all modular.
 - To stop navigating, set `execute_navigation_commands : False`


