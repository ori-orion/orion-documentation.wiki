**IN-PROGRESS**

This will allow you to run the ori-orion code on your computer.

# Prerequisistes
This guide assumes you have completed the instructions here: [Installing HSR Packages Locally](Installing-HSR-Packages-Locally).

Other software dependencies
```
sudo apt-get install python3-pymongo mongodb  #maybe?
python3 -m pip install pymongo #I don't think this worked?
```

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
git clone git@github.com:ori-orion/orion_actions.git
git clone git@github.com:ori-orion/orion_apps.git
git clone git@github.com:ori-orion/strands_navigation.git
```

Maybe need the mongodb_store repo
```
git clone https://github.com/strands-project/mongodb_store.git
```

# Building
From the `orion_ws` base folder, run the following (common errors are listed below):
```
catkin build
```
## python3-catkin-tools package not found error
If you dont have python3-catkin-tooks installed yet, you can do by running:
```
sudo apt install python3-catkin-tools python3-osrf-pycommon
```

# Running
```
rosrun state_machines open_day_demo.py
```