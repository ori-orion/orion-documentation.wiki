# Overview
This guide is to run the ORIon Open Day Demo on the HSR in the Gazebo simulation environment.

# Prerequisites
This guide assumes you have completed the following
* [Installing HSR Packages and Simulator Locally](Installing-HSR-Packages-and-Simulator-Locally)
* [Installing ORIon Packages Locally](Installing-ORIon-Packages-Locally)

# The Open Day Demo
The Open Day Demo demonstrates all of the sub-team capabilities working together.

The task is for the robot to fetch the object requested by the human operator. The sequence is as follows:
1. Navigate to human operator
1. Ask the operator's name
1. Listen for the name and say it back to the operator
1. Ask the operator which object they want
1. Listen for the object and say it back
1. Navigate to the object location 
1. Use object classification and depth camera sensor data to detect the object and estimate its position 
1. Compute a trajectory for the gripper to pick up the object 
1. Pick up the object 
1. Navigate back to operator 
1. Ask operator when they are ready to receive the object 
1. Give the object to the operator 

The automated behaviour sequence is coordinated by the task-level planning state machine.

# Launch Process
## Start roscore in a terminal
```
roscore
```

## Launch the Gazebo sim world and insert objects
Launch the HSR Gazebo world
```
roslaunch hsrb_gazebo_launch hsrb_megaweb2015_world.launch
```

Once Gazebo launches, click the play button to start un-pause the simulation.

Then, insert a bottle into the environment:
```
roslaunch orion_simulation spawn_sim_objects.launch
```
Note that the `orion_simulation` package is relatively new. See the [repo package](https://github.com/ori-orion/orion_simulation). If you do not yet have the package, clone the containing repo to your local catkin workspace, build, and source the workspace again.

The demo makes more sense when a human operator is inserted into the sim world. One option is to use the `femalevisitor` model from the `https://fuel.ignitionrobotics.org` model repo, which is provided automatically through the default Gazebo install. However, since the model is not from a catkin package, it cannot be launched through a roslaunch script. Instead, it needs to be manually inserted using the gazebo user interface. 

A suggested pose for the `femalevisitor` model is:
```
x = -0.633
y = -5.171
z =  0.335
roll = 0.00
pitch = 0.00
yaw = -0.8746
```

## Launch ORIon Perception/Vision Software
See the [Running the Object Detector Wiki Page](https://github.com/ori-orion/orion-documentation/wiki/Running-the-object-detector-on-the-Alienware).

Basically, you just need to run the following:
```
rosrun orion_recognition start_vision.tmux
```

After a brief delay, you should see images from the RGB-D camera, with the detected object bounding boxes.

TODO - there are some workspace sourcing commands in the `start_vision.tmux` script that need to be updated to work with the local computer rather than on the Alienware and/or HSR robot.

## Launch the Open Day Demo 
### Setting parameters
Currently, the configuration of the open day demo is done entirely through hard-coded values in the [open_day_demo.py](https://github.com/ori-orion/orion_task_level_planning/blob/master/state_machines/src/open_day_demo.py) script. This includes parameters such as where the HSR should go to converse with the human operator and where it should go to approach the object to be picked up.

**These hard-coded parameters need to be changed to work in the sim environment.**

Suggested parameters to pick up the bottle on the shelf and bring it to the `femalevisitor` model:
```
operator_pose = Pose()
        operator_pose.position.x = 1.57894771198
        operator_pose.position.y = 0.59994803628
        operator_pose.position.z = 0.0
        operator_pose.orientation.x = 0.0
        operator_pose.orientation.y = 0.0
        operator_pose.orientation.z = -0.362624641735
        operator_pose.orientation.w = 0.931935281662

...

 pickup_pose = Pose()
        pickup_pose.position.x = 0.3658342990486481
        pickup_pose.position.y = -0.06016475683461975
        pickup_pose.position.z = 0.0
        pickup_pose.orientation.x = 0.0
        pickup_pose.orientation.y = 0.0
        pickup_pose.orientation.z = -0.7326521384896353
        pickup_pose.orientation.w =  0.6806032941196833
```

TODO - The open day script needs to be changed to work with input arguments/ROS parameters, instead of hard-coded values.

### Launch
Follow the instructions at the [Running the Open Day Demo Wiki page](https://github.com/ori-orion/orion-documentation/wiki/Running-the-Open-Day-Demo) to launch the open day demo, as well as ORIon Manipulation/Speech/Task-Level-Planning software.

### Run-time
You will need to provide the voice commands to the HSR in simulation. Keep an eye on the speech TMUX pane for these prompts - there is no robot text-to-speech capability in simulation.

Only the "bottle" object is supported in this simulation. See the top of the open_day_demo.py script to see which operator names are supported.