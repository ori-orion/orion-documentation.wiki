**IN-PROGRESS**

This will allow you to run the ori-orion code on your computer.

This guide assumes you have completed the instructions here: [Installing HSR Packages Locally](Installing-HSR-Packages-Locally).

# Preparing your workspace
First, you will create a catkin workspace for the orion packages. It is suggested you do this from your home directory:
```
cd ~
mkdir orion_ws
cd orion_ws
```
Make a `src` folder to contain the source files for the packages:
```
mkdir src
```
# Downloading the packages
```
git clone git@github.com:ori-orion/orion_task_level_planning.git
```

# Building
From the `orion_ws` base folder, run:
```
catkin build
```
## python3-catkin-tools package not found error
If you dont have python3-catkin-tooks installed yet, you can do by running:
```
sudo apt install python3-catkin-tools python3-osrf-pycommon
```