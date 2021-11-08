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

    Automated behaviour sequence is coordinated by the task-level planning state machine 

# Launch Process