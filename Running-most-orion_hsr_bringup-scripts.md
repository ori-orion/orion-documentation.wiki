This is a general guide to running ORIon programmes on the HSR.
Most start up scripts are tmux files that are run on either the Alienware or the HSR itself.

Files to run on the Alienware:
 - rosrun orion_hsr_bringup start_som_and_vision.tmux
    - This runs the memory and vision systems and is required if you are to do anything that might use perception.

Files to run on the HSR:
 - rosrun orion_hsr_bringup [script of interest].tmux
    - Most of the state machines, along with all their dependencies, can then be run through this command. 

