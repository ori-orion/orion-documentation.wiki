## Note, this is in development and not yet ready for use!!!

## Please follow https://github.com/ori-orion/orion-documentation/wiki/Installing-ORIon-Packages-Locally first. (There are a couple of duplicates here! MongoDB being one example.)

# Packages that need building in isolation:

## MongoDB

```
cd ~/orion_ws/src 
git clone https://github.com/strands-project/mongodb_store.git
catkin build mongodb_store
```

## Strands Navigation
```
cd ~/orion_ws/src
git clone https://github.com/strands-project/strands_apps.git
catkin build strands_navigation
```

## moveit visual tools

```
sudo apt-get install ros-noetic-moveit-visual-tools
```

## Rosparam Shortcuts
```
sudo apt-get install ros-noetic-rosparam-shortcuts
```

## smach
```
sudo apt install ros-noetic-smach
sudo apt install ros-noetic-smach-ros
```

## move base msgs
```
sudo apt install ros-noetic-move-base-msgs
```

## ros pcl
```
sudo apt install ros-noetic-pcl-conversions
sudo apt install ros-noetic-pcl-ros
```

Note: For anyone using the anymal system, you will have an additional couple of sources for apt. This allows for a different (and incorrect) download of pcl. If you are using the anymal system, you will want to do `sudo apt-get install libpcl-dev=1.10.0+dfsg-5ubuntu1` before you do the above commands. If you get an error here, you may need to temporarily remove the anymal source from apt.

## numpy
```
sudo apt-get install python-numpy
```

## libatlas
```
sudo apt-get install libatlas-base-dev
```

# Installing gpd

``` 
git clone https://github.com/ori-orion/gpd.git
cd gpg
mkdir build && cd build
cmake ..
make
sudo make install
```

# nltk (for natural language processing)
```
pip install nltk
```

# Debugging log. (Might be useful for someone!)
## Getting gpd working. (Steps taken; this is not working yet!)
This is done with reference to https://github.com/ori-orion/orion-documentation/wiki/Manipulation-Setup. 

---
I cloned caffe from https://github.com/BVLC/caffe.git and then,
```
cd caffe
mkdir build
cd build
cmake -DCPU_ONLY=ON ..
```
This has generated 
```
ImportError: No module named numpy
-- Could NOT find NumPy (missing: NUMPY_INCLUDE_DIR NUMPY_VERSION) (Required is at least version "1.7.1")
``` 
and
```
CMake Error at CMakeLists.txt:107 (add_dependencies):
  The dependency target "pycaffe" of target "pytest" does not exist.
```
To fix this, run `sudo apt-get install python-numpy`. (I already had numpy installed but doing this worked so I'm going to roll with it.)

I then carried out the changes to Make.config laid out in https://gist.github.com/nikitametha/c54e1abecff7ab53896270509da80215.
Then `make -j4` produces the following set of errors:

---

This produced the following error:
```
CXX src/caffe/layers/cudnn_conv_layer.cpp
src/caffe/layers/window_data_layer.cpp:2:10: fatal error: opencv2/highgui/highgui_c.h: No such file or directory
    2 | #include <opencv2/highgui/highgui_c.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

This can be solved by changing line ~97 in Caffe/Makefile.config from
```
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include	/usr/include/hdf5/serial
``` 
to
```
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include	/usr/include/hdf5/serial	/usr/include/opencv4
```

This then produced the error 
```
src/caffe/layers/window_data_layer.cpp: In member function ‘virtual void caffe::WindowDataLayer<Dtype>::load_batch(caffe::Batch<Dtype>*)’:
src/caffe/layers/window_data_layer.cpp:293:42: error: ‘CV_LOAD_IMAGE_COLOR’ was not declared in this scope
  293 |         cv_img = cv::imread(image.first, CV_LOAD_IMAGE_COLOR);
      |                                          ^~~~~~~~~~~~~~~~~~~
```
Referencing https://stackoverflow.com/questions/24439548/opencv-tutorial-load-and-display-an-image-codeblocks-fedora20, we want to change CV_LOAD_IMAGE_COLOR in the file and line indicated to cv::IMREAD_COLOR.
This error also applies within src/caffe/util/io.cpp. 
In lines 77 and 182, change `CV_LOAD_IMAGE_COLOR` to `cv::IMREAD_COLOR` and in lines 78 and 183 change `CV_LOAD_IMAGE_COLOR` to `cv::IMREAD_GRAYSCALE`.

This produces the error
```
CXX examples/cpp_classification/classification.cpp
AR -o .build_release/lib/libcaffe.a
LD -o .build_release/lib/libcaffe.so.1.0.0
/usr/bin/ld: cannot find -lcblas
/usr/bin/ld: cannot find -latlas
collect2: error: ld returned 1 exit status
make: *** [Makefile:583: .build_release/lib/libcaffe.so.1.0.0] Error 1
```
To solve this, do
```
sudo apt-get install libatlas-base-dev
```

Now `make -j4` produces
```
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_InternFromString'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `_Py_Dealloc'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyModule_Create2'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyType_GetFlags'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `_Py_fopen'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_FromString'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyBytes_AsString'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyBytes_Size'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_AsWideChar'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_FromEncodedObject'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_AsUTF8'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_AsUTF8String'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_FromFormat'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `_Py_tracemalloc_config'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `PyUnicode_FromStringAndSize'
/usr/bin/ld: /usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0: undefined reference to `_PyTraceMalloc_NewReference'
```
(several times over). I think this is a python2/3 issue. https://stackoverflow.com/questions/25188861/libboost-python3-so-1-56-0-undefined-symbol-pyclass-type might help solve this but I'm currently not sure.

I've found the phrase `/usr/lib/x86_64-linux-gnu/libboost_python38.so.1.71.0` within build/CmakeCache.txt but I think that's a computer generated file, and therefore a symptom rather than a cause. (Changing it to `/usr/lib/x86_64-linux-gnu/libboost_python2.so.1.71.0` caused more errors and the error above stayed as `...libboost_python38...`.)

There is a tag to change to python3 within caffe/Makefile.config (line ~80), you can uncomment the
```
PYTHON_LIBRARIES := boost_python3 python3.5m
PYTHON_INCLUDE := /usr/include/python3.5m \
                /usr/lib/python3.5/dist-packages/numpy/core/include
```
This made no difference to the build errors I recieved but I thought it worth a shot.

---

### We now need to install gpg.
``` 
git clone https://github.com/atenpas/gpg.git
cd gpg
mkdir build && cd build
cmake ..
make
```
This produces the following error:
```
[  3%] Building CXX object CMakeFiles/gpg_local_frame.dir/src/gpg/local_frame.cpp.o
In file included from /home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp:1:
/home/matthewmunks/orion_ws/src/gpg/include/gpg/local_frame.h:39:10: fatal error: pcl/visualization/pcl_visualizer.h: No such file or directory
   39 | #include <pcl/visualization/pcl_visualizer.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
make[2]: *** [CMakeFiles/gpg_local_frame.dir/build.make:63: CMakeFiles/gpg_local_frame.dir/src/gpg/local_frame.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:365: CMakeFiles/gpg_local_frame.dir/all] Error 2
make: *** [Makefile:130: all] Error 2

```
The strange thing is that all of the pcl directories seem to exist **except** visualization (in my file system anyway).

UPDATE: `sudo apt install libpcl-dev` is the command to install the pcl libraries but that doesn't seem to come with the visualisation kit. https://packages.ubuntu.com/hirsute/libpcl-visualization1.11 exists but I can't seem to download it using any of 
```
sudo apt install libpcl-visualization1.11
sudo apt install libpcl-visualization
sudo apt install libpcl-vis
```
May need to build from source.

### Instructions on how to build pcl from source: 

 - I think this may be the cause of a bug further down the line. Use `sudo apt-get install pcl-tools` instead.

```
git clone https://github.com/PointCloudLibrary/pcl.git
cd pcl
mkdir build && cd build
cmake ..
make -j2
sudo make -j2 install
```

Note that `make -j2` takes a while to complete.

This gets rid of the visualisation error above. However, you now get...
```
[  3%] Building CXX object CMakeFiles/gpg_local_frame.dir/src/gpg/local_frame.cpp.o
/home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp: In member function ‘void LocalFrame::plotAxes(void*, int) const’:
/home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp:58:78: error: ‘lexical_cast’ is not a member of ‘boost’
   58 |   viewer->addLine<pcl::PointXYZ>(p, q, 0, 0, 255, "curvature_axis_" + boost::lexical_cast<std::string>(id));
      |                                                                              ^~~~~~~~~~~~
/home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp:58:102: error: expected primary-expression before ‘>’ token
   58 |   viewer->addLine<pcl::PointXYZ>(p, q, 0, 0, 255, "curvature_axis_" + boost::lexical_cast<std::string>(id));
      |                                                                                                      ^
/home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp:59:75: error: ‘lexical_cast’ is not a member of ‘boost’
   59 |   viewer->addLine<pcl::PointXYZ>(p, r, 255, 0, 0, "normal_axis_" + boost::lexical_cast<std::string>(id));
      |                                                                           ^~~~~~~~~~~~
/home/matthewmunks/orion_ws/src/gpg/src/gpg/local_frame.cpp:59:99: error: expected primary-expression before ‘>’ token
   59 |   viewer->addLine<pcl::PointXYZ>(p, r, 255, 0, 0, "normal_axis_" + boost::lexical_cast<std::string>(id));
      |                                                                                                   ^
make[2]: *** [CMakeFiles/gpg_local_frame.dir/build.make:63: CMakeFiles/gpg_local_frame.dir/src/gpg/local_frame.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:365: CMakeFiles/gpg_local_frame.dir/all] Error 2
make: *** [Makefile:130: all] Error 2
```
upon running `make` from `gpg/build`.

To fix this, add `#include <boost/lexical_cast.hpp>` to the include statements of `gpg/include/gpg/local_frame.h`. This gets you past 3% of the build but you now get a whole host of errors at 53% (again, these are code errors).

These errors are overcome by adding 
```
#include <set>
#include <boost/lexical_cast.hpp>
```
to the include statements of gpg/include/gpg/cloud_camera.h. This gets you to 60% completion:
```
[ 60%] Building CXX object CMakeFiles/gpg_plot.dir/src/gpg/plot.cpp.o
/home/matthewmunks/orion_ws/src/gpg/src/gpg/plot.cpp: In member function ‘void Plot::runViewer(boost::shared_ptr<pcl::visualization::PCLVisualizer>&) const’:
/home/matthewmunks/orion_ws/src/gpg/src/gpg/plot.cpp:453:12: error: ‘boost::this_thread’ has not been declared
  453 |     boost::this_thread::sleep(boost::posix_time::microseconds(100000));
      |            ^~~~~~~~~~~
make[2]: *** [CMakeFiles/gpg_plot.dir/build.make:63: CMakeFiles/gpg_plot.dir/src/gpg/plot.cpp.o] Error 1
make[1]: *** [CMakeFiles/Makefile2:311: CMakeFiles/gpg_plot.dir/all] Error 2
make: *** [Makefile:130: all] Error 2
```
This can be remedied by adding `#include <boost/thread/thread.hpp>` to the include paths of gpg/include/gpg/plot.h`.

This produces the following error:
```
[100%] Linking CXX executable generate_candidates
/usr/bin/ld: libgrasp_candidates_generator.so: undefined reference to `boost::this_thread::interruption_point()'
/usr/bin/ld: libgrasp_candidates_generator.so: undefined reference to `boost::detail::get_current_thread_data()'
collect2: error: ld returned 1 exit status
make[2]: *** [CMakeFiles/gpg_generate_candidates.dir/build.make:186: generate_candidates] Error 1
make[1]: *** [CMakeFiles/Makefile2:114: CMakeFiles/gpg_generate_candidates.dir/all] Error 2
make: *** [Makefile:130: all] Error 2
```
There was an earlier error as well:
```
-- The imported target "vtkParseOGLExt" references the file
   "/usr/bin/vtkParseOGLExt-7.1"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-7.1/VTKTargets.cmake"
but not all the files it references.

-- The imported target "vtkRenderingPythonTkWidgets" references the file
   "/usr/lib/x86_64-linux-gnu/libvtkRenderingPythonTkWidgets.so"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-7.1/VTKTargets.cmake"
but not all the files it references.

-- The imported target "vtk" references the file
   "/usr/bin/vtk"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-7.1/VTKTargets.cmake"
but not all the files it references.

-- The imported target "pvtk" references the file
   "/usr/bin/pvtk"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-7.1/VTKTargets.cmake"
but not all the files it references.
```

# Downloading openni2_camera

The location of openni2 has been hardcoded into the system. This produces a bug. To fix this (assuming you've installed openni2 using `sudo apt-get install openni2-utils`), you need to go into `openni2_camera/openni2_camera/Findopenni2.cmake` and change the hint for find_path from `/home/markfinean/Installs/OpenNI2/Include` to `/usr/include/openni2`. The hint for find_library is redundant and can be removed.

N.B. `openni2_camera/Findopenni2.cmake` and `openni2_camera/openni2_camera/Findopenni2.cmake` both exist. You want to edit the latter. The former appears to be redundant.

# Getting started with tmux

The first thing to note is that tmux uses shortcuts. Press CTRL+b, release and then press the shortcut key. For instance, to go to a new page, do [CTRL+b] and then press n. 

tmux is a terminal multiplexer which allows you to have multiple terminals in one screen where they're arranged quite nicely.

## A slightly longer list of shortcuts:

```
    CTRL+b c  Create window
    CTRL+b w  List windows
    CTRL+b n  Next window
    CTRL+b p  Previous window
    CTRL+b f  Find window
    CTRL+b ,  Name window
    CTRL+b &  Kill window
    
    CTRL+b %  Vertical split
    CTRL+b "  Horizontal split

    CTRL+b o  Swap panes
    CTRL+b q  Show pane numbers
    CTRL+b x  kill pane
    CTRL+b +  Break pane into window
    CTRL+b -  Restore pane from window
    CTRL+b    [Space] - Toggle between layouts.

See https://gist.github.com/MohamedAlaa/2961058 for the full cheat sheet.
```
