# RTAB-Map: Real-Time Appearance-Based Mapping
_By: Michael Ruan_

## rtabmap_ros
rtabmap_ros is a ROS wrapper that allowing for RGB-D SLAM capabilities in ROS. The package can also generate a 3D point cloud for mapping, and a 2D occupancy grid for navigation.

## rtabmap_ros installation on computer
* Kinetic Download
    ```
    $ sudo apt-get install ros-kinetic-rtabmap-ros
    ```
When launching `rtabmap_ros`'s nodes, if you have the error `error while loading shared libraries...`, add the next line at the end of your `~/.bashrc` to fix it:
    
```bash
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/ros/melodic/lib/x86_64-linux-gnu
```

## rtabmap_ros installation for jetson
https://github.com/introlab/rtabmap_ros#installation

## Robot Setup
http://wiki.ros.org/rtabmap_ros/Tutorials/SetupOnYourRobot
Input Sensor Data: Stereo Camera, Odometry, Laser Scan, IMU
Output Data: Occupancy Grid (with loop closure detection)

Stereo Camera
* Model: _____
* Nodes: _____
* Dependencies: viso2_ros, stereo_image_proc

Laser Scan
* Model: Hokuyo Node
* Nodes: hokuyo_node

IMU
* Model: _____
* Nodes: xyzrpy? quaternion?

Odometry
* Model: Encoder
* Nodes: nav_msgs/odom

Required Transforms
* /odom
* /base_link
* /map
* /camera_link

## Workflow
Block diagram showing how data flows from input sensors to rtabmap and rviz (rviz to move_base may or may not be included)

## Mapping
output file: database file (.db)

### Occupancy Grid
Grid/FromDepth: If true, occupancy grid generated from stereo camera, else occupancy grid generated from laser scans.


## Map post-processing
Given an unprocessed map, the aim of post-processing is to perform loop closure detection, neighbor link refinement, and global link refinement, to create a more accurate occupancy grid

## Localization (against static map)


## Concerns
1. Can stereo move well in both horizontal (yaw) and vertical (moving up/down a ramp) direction?
2. How to perform post processing to produce a good occupancy grid
  * Identifying optimization methods and tuning parameters (GTSAM, G2O, Sparse Bundle Adjustment--SBA, etc.)
  * Identifying stereo parameters to tune (confidence, max range, calibration parameters, etc.)
3. Do ramps affect occupancy grid generation?



