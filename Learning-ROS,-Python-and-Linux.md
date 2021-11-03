This page contains useful links and resources for new-starters to learn the software tools commonly used in Team ORIon.

This is the suggested order of learning
1) Linux
2) Docker \* 
3) ROS
4) Git \**
5) Python \***

\* You only need to learn Docker if you are running the software in a Docker image. You can skip this if you are running the software on a operative system natively on your computer.

\** At this point, you will be able to install the ORIon codebase and run the HSR in the Gazebo simulator (see [here](https://github.com/ori-orion/orion-documentation/wiki/Installing-HSR-Packages-and-Simulator-Locally) and [here](https://github.com/ori-orion/orion-documentation/wiki/Installing-ORIon-Packages-Locally))

\*** After this, you are able to contribute to the ORIon codebase - congratulations!

### Contents
1) [ROS](#ROS)
2) [Python](#Python)
3) [Linux](#Linux)
4) [Docker](#Docker)
5) [Git](#Git)

# ROS
The Robot Operating System (ROS) is a framework that makes robotics software development easier. It provides a large set of useful tools, libraries, and conventions to allow you to create modular, flexible, and interoperable robotics software. ROS provides a flexible abstraction layer to write code that works across a range of robot hardware and computation devices.

A key part of this is the UDP/TCP communication layer provided by ROS, which allows flexible and modular communication of data between executables ('nodes' in ROS terminology), through ROS topics (asynchronous and anonymous many-to-many publisher/subscriber model), ROS services (synchronous many clients to one server model), and ROS actions (non-instantaneous client service calls with ongoing feedback & result from the server). Additionally, ROS supports IP-based network communication, and thus nodes running on one computer can communicate with other nodes running on another computer. The "ROS master" handles all of communications functionality under the hood.

ROS is **not** an operating system in the traditional sense (i.e., Windows, Mac, Linux)

ROS is used extensively in the Team ORIon codebase to interface between the different sub-system software and robot hardware (e.g., sensor drivers). The ROS Python client library is primarily used in ORIon (but there are client libraries for other programming languages, such as C++ and Java).

#### Recommended Reading
* [About ROS](http://www.ros.org/about-ros)
* [Getting Started](http://wiki.ros.org/ROS/StartGuide)
  * [Introduction](http://wiki.ros.org/ROS/Introduction) 
  * [Concepts](http://wiki.ros.org/ROS/Concepts)
  * [Higher-Level Concepts](http://wiki.ros.org/ROS/Higher-Level%20Concepts)
  * [Client Libraries](http://wiki.ros.org/Client%20Libraries)

#### Next Steps
* [Install ROS on Ubuntu](http://wiki.ros.org/noetic/Installation/Ubuntu) (please install ROS "Noetic" - it is the current long-term-support ROS distribution)
* Complete the Beginner [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)

#### Other Good Resources
* [TU Delft ROS Online Course](https://ocw.tudelft.nl/courses/hello-real-world-ros-robot-operating-system/)

# Python
Python is a popular programming language. It was created by Guido van Rossum, and released in 1991.

It is used for:
* web development (server-side),
* software development,
* mathematics,
* system scripting.

[This page](https://www.w3schools.com/python/python_intro.asp) gives a very good high-level introduction on the Python programming language.

Since the majority of the ORIon codebase is written in Python, it is important to have an intermediate knowledge of Python and object-oriented programming (OOP) in Python.

#### Recommended Reading/Tutorials
* [Official Python Website - About Page](https://www.python.org/about/)
* [Python Tutorial for Beginners](https://python.land/python-tutorial)
* [Python Object Oriented Programming LinkedIn Learning Course](https://www.linkedin.com/learning/python-object-oriented-programming/python-object-oriented-programming) (Requires Oxford SSO LinkedIn Learning account)
* [Python Programming Style Guide](https://www.python.org/dev/peps/pep-0008/)
* [Python Unit Testing](https://python-packaging.readthedocs.io/en/latest/testing.html)
* [Python Logging System](https://www.python.org/dev/peps/pep-0282/)

# Linux
Linux is a version of the UNIX operating system. [Ubuntu](https://ubuntu.com/about) is an easy-to-use Linux Desktop; it is the most common flavour of Linux Desktop.

Since Linux is the only operating system officially supported by ROS, the ORIon codebase only works on devices running a Linux operating system (either natively, or possibly within a Docker container in the future!).

Linux, and by extension ROS, is largely command-line driven. There are GUIs for standard commercial software programs (e.g., Google Chrome, Spotify, Slack), however open-source software projects such as ROS  predominantly use command-line interfaces. It is **highly recommended** that you become familiar with the Linux command-line and common commands (e.g., `cd`, `ls`).

#### Recommended Reading
* [UNIX Introduction and Tutorials For Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/)

# Docker
[Docker](https://www.docker.com/) is a lightweight containerisation platform, and the most popular of its kind.

As different ORIon members may run different OSes (e.g. Ubuntu 18.04/20.04, MacOS, Windows), we use Docker to provide a standardised container for the HSR simulation (and for the real robot in the future) that runs Ubuntu 20.04.

#### Recommend Reading/Tutorials
* [Installing Docker](https://docs.docker.com/get-docker/)
* [Getting Started with Docker](https://docs.docker.com/get-started/)

# Git
Git is a widely used version control system, which we use to store/work with all ORIon code. 

#### Recommended Reading/Tutorials
* [Git Tutorial](https://learngitbranching.js.org/)