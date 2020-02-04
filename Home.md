Welcome to the SLAM wiki.
>The information here is intended to help you get started with our project(s). More in-depth documentation can be found at [utra-art.github.io/SLAM/](https://utra-art.github.io/SLAM/).

## Getting Started with ROS
Our robot code is developed using the Robot Operating System (ROS). if you are unfamiliar with ROS and/or require help setting it up, we have some tutorials below:

> **Disclaimer**: These tutorials heavily borrow from the [official ROS Wiki](http://wiki.ros.org/).

1. [Setting Up Your Operating System](https://github.com/UTRA-ART/SLAM/wiki/Setting-Up-Your-Operating-System):  
How to dual-boot Ubuntu with Windows or macOS.

2.  [Installing and Configuring Your ROS Environment](https://github.com/UTRA-ART/SLAM/wiki/Installing-and-Configuring-Your-ROS-Environment):  
How to install ROS and configure the ROS environment for development.

3. [Creating and Building a ROS Package](https://github.com/UTRA-ART/SLAM/wiki/Creating-and-Building-ROS-Package):  
How to create a ROS package using `catkin_create_pkg` and build it using `catkin_make`.

4. [Understanding ROS Architecture](https://github.com/UTRA-ART/SLAM/wiki/Understanding-ROS-Architecture):  
How the ROS architecture works.

## Getting Started with SLAM and Navigation
Our sub-team actually handles two logistical components of our robot(s): SLAM, and Navigation

* Simulatenous Localization and Mapping (SLAM) refers to constructing or updating a map of an unknown environment while simultaneously keeping track of the robot's location within it.

* Navigation refers to planning a path to take to reach a destination, given a map, and the robot's current location.

If you are unfamiliar with SLAM and/or navigation, we have some notes that go into the topics a bit deeper:

1. [What is SLAM?](https://github.com/UTRA-ART/SLAM/wiki/Understanding-Probabilistic-Robotics):  
An overview of the SLAM problem.

2. [What is Navigation?]()  
An overview of the navigation problem.

>**Note:** If you are interested in learning SLAM and/or navigation theory on a deeper level, we have compiled some notes on the topics which you can find [here](https://chandra-gummaluru.github.io/). However, this knowledge is *not* required to continue.

## SLAM and Navigation on ROS
### General ROS and Technical Help
* [What is Odometry?](https://github.com/UTRA-ART/SLAM/wiki/Odometry---General-Information):  
An overview of the odometry process.
* [Odometry in ROS](https://github.com/UTRA-ART/SLAM/wiki/Odometry---Configuring-with-ROS):  
How to perform odometry in ROS.


#### On Simulation
Tutorials specific to simulation can be found below:

* [Modelling the Robot](https://github.com/UTRA-ART/SLAM/wiki/Model-the-Robot):  
A basic overview of how to model a robot for simulation.

#### On Robot
Tutorials specific to the actual robot can be found below:

### Using our Packages
There are several pre-existing SLAM and navigation ROS packages, thus we cannot provide a generic overview here. However, we have provided details on the packages we use below:

* Navigation is done using the [navigation](http://wiki.ros.org/navigation) package (see [using navigation]())
* SLAM is done using the [rtabmap_ros]() package (see [using rtabmap](http://wiki.ros.org/rtabmap_ros))



## Additional Resources
* [Husky Navigation Stack](https://github.com/UTRA-ART/SLAM/wiki/Creating-a-Package-for-using-the-Navigation-Stack)
* [Sending Goals to move_base](https://github.com/UTRA-ART/SLAM/wiki/Programmatically-Sending-Goals-to-move_base)
* [AMCL against a static map](https://github.com/UTRA-ART/SLAM/wiki/AMCL-(localization)-against-a-static-map)
* [Information about caffeine_description](https://github.com/UTRA-ART/SLAM/wiki/Information-on-the-caffeine_description-package)
* [sensor-drivers-list](https://github.com/UTRA-ART/SLAM/wiki/sensor-drivers-list)