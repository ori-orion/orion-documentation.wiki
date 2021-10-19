This page contains useful links and resources for new-starters to learn the software tools commonly used in Team ORIon.

**PAGE UNDER CONSTRUCTION**

### Contents
1) [ROS](#ROS)
2) [Python](#Python)
3) [Linux](Linux)

# ROS
The Robot Operating System (ROS) is a framework that makes robotics software development easier. It provides a large set of useful tools, libraries, and conventions to allow you to create modular, flexible, and interoperable robotics software. ROS provides a flexible abstraction layer to write code that works across a range of robot hardware and computation devices.

A key part of this is the UDP/TCP communication layer provided by ROS, which allows flexible and modular communication of data between executables ('nodes' in ROS terminology), through ROS topics (asynchronous and anonymous many-to-many publisher/subscriber model), ROS services (synchronous many clients to one server model), and ROS actions (non-instantaneous client service calls with ongoing feedback & result from the server). Additionally, ROS supports IP-based network communication, and thus nodes running on one computer can communicate with other nodes running on another computer. The "ROS master" handles all of communications functionality under the hood.

ROS is **not** an operating system in the traditional sense (i.e., Windows, Mac, Linux)

ROS is used extensively in the Team ORIon codebase to interface between the different sub-system software and robot hardware (e.g., sensor drivers). The ROS Python client library is primarily used in ORIon (but there are client libraries for other programming languages, such as C++ and Java).

#### Suggested Reading
* [About ROS](http://www.ros.org/about-ros)
* [Getting Started](http://wiki.ros.org/ROS/StartGuide)
  * [Introduction](http://wiki.ros.org/ROS/Introduction) 
  * [Concepts](http://wiki.ros.org/ROS/Concepts)
  * [Higher-Level Concepts](http://wiki.ros.org/ROS/Higher-Level%20Concepts)
  * [Client Libraries](http://wiki.ros.org/Client%20Libraries)

#### Next Steps
* [Install ROS on Ubuntu](http://wiki.ros.org/noetic/Installation/Ubuntu) (please install ROS "Noetic" - it is the current long-term-support ROS distribution)
* Complete the Beginner [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)

# Python

# Linux