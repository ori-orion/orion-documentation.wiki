
# Manipulation bringup

These instructions were collated while reinstalling ORION components after the HSR was upgraded to ROS Melodic.

## Requirements Installation

### Assorted Package Installation

``` sudo apt install libopencv-dev python-opencv ```

``` sudo apt install libopenblas-dev ```

``` sudo apt install libboost-all-dev ```

``` sudo apt install protobuf-compiler libprotobuf-dev libprotoc-dev ```

``` sudo apt-get install libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev ```

``` sudo apt-get install the python-dev ```

``` sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev ```

```sudo apt-get install ros-noetic-octomap ros-noetic-octomap-mapping ros-noetic-octomap-msgs ros-noetic-octomap-ros ros-noetic-octomap-rviz-plugins ros-noetic-octomap-server```

``` sudo pip install protobuf ```

### Caffe Installation

Caffe is currently installed in 
``` /home/administrator/install/caffe/ ```

**Installation process:**

Currently we use CPU-only Caffe as we don't have access to the GPU on the HSR.

Clone Caffe from https://github.com/BVLC/caffe.git

Build with cmake, with CPU only support:

``` cd caffe ```

``` mkdir build ```

``` cd build ```

``` cmake -DCPU_ONLY=ON .. ```

``` make -j4 ```

``` make install ```

This will create an install directory at ```caffe/build/install```.

Caffe is currently installed at:

``` /install/caffe/build/install/include/caffe/ ```

Make one change to ensure Caffe header files never attempt to import CUDA:

In ```caffe/build/install/include/caffe/util/device_alternate.hpp```, add a line ```#define CPU_ONLY 1``` above the line ```#ifdef CPU_ONLY  // CPU-only Caffe.```

### GPG installation 

Install GPG using the standard instructions at https://github.com/atenpas/gpg#install

### GPD installation

GPD is built with Catkin - our forked version is at https://github.com/ori-orion/gpd/, so include that in the Catkin workspace.

Note that if the Caffe installation location is changed, the FindCaffe cmake module needs to be updated:
- The HINTS path under ``` find_path(Caffe_INCLUDE_DIR ... ``` needs to be updated to point to Caffe build/install/include
- The HINTS path under ``` find_library(Caffe_LIBS ... ``` needs to be updated to point to Caffe build/install/lib

# Further Reading
More information is available at the orion_manipulation repo [readme file](https://github.com/ori-orion/orion_manipulation).