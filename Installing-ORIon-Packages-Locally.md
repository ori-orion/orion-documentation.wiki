**This is mostly complete, but there may be some minor recent changes.**

This will allow you to run the ori-orion code on your computer.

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

## (*Optional) Using Virtualenv with ROS
When using python packages, it is best practice to install these in a virtual environment rather than directly installing it onto your system python. This is because different software could be depend on different versions of the same package, so managing dependencies can become a headache if you do not isolate these dependencies from one another. 

Typically, `conda` is the go-to solution. However, many of the ROS-related python packages are installed via `apt`, and using `conda` alongside these system-wide installed packages proved to be difficult. 

We could use `virtualenvwrapper` (a wrapper around `virtualenv` which allows us to use shortcut commands) to create a virtual environment with the option `--system-site-packages` which will allow the virtual environment to still access system-wide packages.

```
pip install virtualenvwrapper
```

Then, open `~/.bashrc` with your favourite editor and write

```
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/devel
export VIRTUALENVWRAPPER_PYTHON='/usr/bin/python3'
source ~/.local/bin/virtualenvwrapper.sh
```

Close this, source the file by `source ~/.bashrc` and create the venv with the following:
```
mkvirtualenv robocup --system-site-packages
```
Now, whenever you want to use the virtualenv, `workon robocup` will open the venv and `deactivate` will close the venv. 

# Prerequisites
This guide assumes you have completed the instructions here: [Installing HSR Packages Locally](Installing-HSR-Packages-and-Simulator-Locally).

Other software dependencies
For STRANDS
```
sudo apt-get install python3-pymongo mongodb mongodb-dev
```
**TMUX**
```
sudo apt-get install tmux
```
**openni2 library required by openni2-camera package**
```
sudo apt-get install openni2-utils
```
**Speech Recognition dependencies**
```
pip install nltk
pip install SpeechRecognition
pip install python-Levenshtein
sudo apt install portaudio19-dev python3-pyaudio
pip install logmmse
sudo apt-get install python3-sphinx
```

**Semantic mapping dependencies**
```
pip install shapely
pip install ontospy
```

**Manipulation dependencies**
```
pip install imutils
```

## Pytorch
Our perception pipeline uses Pytorch to detect and classify objects.
Follow the instructions on the [Pytorch website](https://pytorch.org/) to install the current stable version **using pip**. The command should look something like
```
pip3 install torch torchvision torchaudio
```

## Caffe
Caffe is a dependency of gpd. Ori-orion has its own version with a few fixes to meet more modern dependencies (eg OpenCV)

* Install dependencies via apt
  * need to allow from source: use `software-properties-gtk` and tick 'source code'
  * `sudo apt build-dep caffe-cpu `
* install atlas
	*  `sudo apt install libatlas-base-dev`
* make caffe and install it into the standard `/usr/` directory so catkin can find it when building gdp
  * from the `orion_ws/src` directory, run
```
git clone git@github.com:ori-orion/caffe.git
cd caffe
mkdir build
cd build
cmake -DCPU_ONLY=ON -DCMAKE_INSTALL_PREFIX=/usr ..
make -j4
sudo make install
```

Note: caffe installs a symlink to the actual library. If this symlink breaks, you can recreate it by making caffe and installing it again.

## gpg
gpg is another dependency of gpd.

First, install the ROS pcl-conversions package:
```
sudo apt install ros-noetic-pcl-conversions
```

Then, install the pcl-dev library:
```
sudo apt install libpcl-dev
```

Finally: clone, build, and install the custom ori-orion version.
```
cd orion_ws/src
git clone git@github.com:ori-orion/gpg.git
cd gpg
mkdir build && cd build
cmake ..
make
sudo make install
```

## strands_apps
strands_apps is a dependency of emergency_behaviours.
From orion_ws/src/
```
git clone git@github.com:strands-project/strands_apps.git
```
Then build with the rest of the orion_ws, later.

## fremen_server
fremen_server is a dependency of strands_navigation_priv.
From orion_ws/src/
```
git clone git@github.com:strands-project/fremen.git
```
Then build with the rest of the orion_ws, later.

# Downloading the packages
TODO - replace with script to automate

Note that `tmc_darknet`, `hsrb_tk1_tutorials`, `tmc_darknet_ros`, `orion_object_recognition`, `orion_behaviours` and `moveit_grasps` are denoted as [Depreciated] in the repository. These can therefore probably be ignored. If you already have these packages downloaded, use 
```
catkin config --blacklist tmc_darknet hsrb_tk1_tutorials hsrb_darknet_tutorials tmc_darknet_ros tmc_vision_msgs tmc_yolo2_ros orion_object_recognition moveit_grasps bring_me_object memorize tidy_up wrs_behaviours
```
to stop them from being built by catkin.

The following are the packages you need to install:
```
git clone git@github.com:ori-orion/orion_hsr.git
git clone git@github.com:ori-orion/orion_speech_recognition.git
git clone git@github.com:ori-orion/orion_manipulation.git
git clone git@github.com:ori-orion/orion_semantic_map.git
git clone git@github.com:ori-orion/strands_navigation_priv.git
git clone git@github.com:ori-orion/orion_tdp.git
git clone git@github.com:ori-orion/orion_hsrb_manual.git
git clone git@github.com:ori-orion/orion_recognition.git
git clone git@github.com:ori-orion/orion_task_level_planning.git
git clone git@github.com:ori-orion/orion_actions.git
git clone git@github.com:ori-orion/openni2_camera.git
git clone git@github.com:ori-orion/rgbd_launch.git
git clone git@github.com:ori-orion/gpd.git
git clone git@github.com:ori-orion/strands_executive.git
git clone git@github.com:ori-orion/orion_apps.git
git clone git@github.com:ori-orion/orion_docker.git
git clone git@github.com:ori-orion/orion-documentation.git
git clone git@github.com:ori-orion/mongodb_store.git
git clone git@github.com:ori-orion/orion_simulation.git
```

There are also a number of branches which have a `noetic` branch. If you are using Python3 and Noetic then you'll need to checkout to `noetic` on the following branches:
```
orion_recognition, orion_apps, orion_manipulation, mongodb_store, orion_task_level_planning, orion_hsr, strands_navigation_priv, orion_semantic_map
```
To speed up the process, run the sequence of commands below from the `orion_ws/src` folder:
```
cd orion_recognition && git checkout noetic && cd ..
cd orion_apps && git checkout noetic && cd ..
cd orion_manipulation && git checkout noetic && cd ..
cd mongodb_store && git checkout noetic && cd ..
cd orion_task_level_planning && git checkout noetic && cd ..
cd orion_hsr && git checkout noetic && cd ..
cd strands_navigation_priv && git checkout noetic && cd ..
cd orion_semantic_map && git checkout noetic && cd ..
```

Depreciated packages (DO NOT INSTALL)(This list will be removed from this guide soon)
```
git clone git@github.com:ori-orion/orion_object_recognition.git
git clone git@github.com:ori-orion/orion_behaviours.git
git clone git@github.com:ori-orion/tmc_darknet.git
git clone git@github.com:ori-orion/hsrb_tk1_tutorials.git
git clone git@github.com:ori-orion/moveit_grasps.git
```

Note the following have been omitted:
* ori-orion/strands_navigation (possible duplicate package, see [here](https://github.com/orgs/ori-orion/projects/1#card-68519765))
* ori-orion/hsrb_samples (build issue, see [here](https://github.com/ori-orion/hsrb_samples/issues/1#issue-993342573))
* ori-orion/tmc_darknet_ros (our version is deprecated, so just use the one provided in the Toyota ROS Noetic install. See this [Project Card](https://github.com/orgs/ori-orion/projects/1#card-75356629)). The three packages are also blacklisted in catkin config.

Make sure rosdep is installed. This step is included here because if rosdep is not installed, apt will suggest the wrong package to install (`python3-rosdep2`).
```
sudo apt install python3-rosdep
```

Install software dependencies of the source packages by using rosdep from the `orion_ws` base directory:
```
rosdep install --from-paths src --ignore-src -r -y
```

Check your outstanding dependencies:
```
rosdep check --from-paths src --ignore-src -r -y
```

# Building
From the `orion_ws` base folder, run the following (common errors are listed below):
```
catkin build
```
## Error: python3-catkin-tools package not found
If you dont have python3-catkin-tooks installed yet, you can do by running:
```
sudo apt install python3-catkin-tools python3-osrf-pycommon
```

# A few more workspace set-up tasks
## Speech recognition tmp folder
The speech server saves .wav files to a temporary folder named `tmp`. You need to create one because it won't make one itself, and it will crash if the folder is absent.

From the `orion_ws` root folder:
```
mkdir src/orion_speech_recognition/orion_asr/src/tmp
```

## Install nltk resources
The speech recognition package requires some additional nltk resources to be downloaded onto your computer. Run the script below to download and install them. Note that you only need to do this once. Also note that this script is currently only available on the `noetic` branch until merged into `master`.
```
python3 src/orion_speech_recognition/orion_asr/scripts/download_nltk_resources.py
```

# Setup your environment

```
# do this once, when you first set up your environment
cd ~/orion_ws
mkdir db

# do this every time you launch a new roscore - the ros param server clears everything on roscore shutdown
rosparam set mongodb_port 62345
rosparam set mongodb_host <host_name_of_pc_running_mongodb_server>  # note that if using multiple machines, 'localhost' is no good

rosrun mongodb_store mongodb_server.py
```

# Running
First you want to run 
```
roslaunch hsrb_gazebo_launch hsrb_megaweb2015_world.launch 
```
to start the simulation.

Then run 
```
sim_mode
rosrun orion_hsr_bringup open_day_start.tmux
```
This will start the tmux (terminal multiplexer). Note that `sim_mode` should put you into a different terminal with `<local>` at the root.
From the same terminal, run [ctrl+b], 4 (to go to window 4 in the terminal) and then press enter. (It should have `rosrun state_machines open_day_demo.py` already loaded). This will run the open day demo.