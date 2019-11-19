# AMCL against a static map
__Written by:__ [Michael Ruan](https://github.com/1999michael)  

Our aim is to be able to localize our robot using AMCL with against a static map (here we use the husky playpen).

---
## How to generate a static map
To generate a static map refer to ___ (SLAM issue #20 corresponding wiki page).

## Static map node implementation

In move_base.launch, we first reference a static map, and launch a node that will give the static map to RVIZ via the /map_server node. This is done with the code below (ommited "<", "\>").
<pre>
arg name="map_file" default="$(find nav_husky_gazebo)/maps/playpen_map.yaml"
node name="map_server" pkg="map_server" type="map_server" args="$(arg map_file)"
</pre>
The first line will reference the playpen_map.yaml file that will reference the playpen_map.pgm occupancy grid. The second line will publish a node under the name map_server with the playpen_map occupancy grid.

To reference a different map, we would change the first line's relative file location to a map of our choice.

---
## What is AMCL?

Short for Adaptive Monte Carlo Localization, AMCL aims to localize the robot using laser scan data, or some form of depth data, in addition to odometry information to estimate where the robot is with respect to some map--the map frame. With AMCL, and essentially any localization method, the more a robot explores a map, the more certain the robot is of its pose in the map. 

Below is a block diagram depicting how the transform frames would connect with AMCL and without AMCL (i.e. only odometry).
![](http://wiki.ros.org/amcl?action=AttachFile&do=get&target=amcl_localization.png)

For more information about AMCL ROS implementation, checkout http://wiki.ros.org/amcl  
For more information about AMCL from a theoretical standpoint, checkout https://en.wikipedia.org/wiki/Monte_Carlo_localization

## How to run AMCL against a static map with move_base
```
# [Terminal 1] Start up the Robot in simulation
$ roslaunch husky_gazebo husky_playpen.launch

# [Terminal 2] Start rviz
$ roslaunch husky_viz view_robot.launch
# In rviz, tick the "Navigation" tick box

# [Terminal 3] Start up the Navigation Stack and AMCL localization
# NOTE: make sure you build the package first!
$ roslaunch nav_husky_gazebo/launch/move_base_amcl.launch
```

## Using 2D pose estimate

This is used to set the pose of the robot in the map frame at any time, but is helpful for the robot's localization to converge quicker if you set the initial robot pose close to where the robot actually is. To do this, we do the following:
1. change odom to map in rviz in "global options"-->"fixed frames"
2. click the 2D pose that you wish for the robot to have. The robot will move to that pose with respect to the fixed map frame.
note: your pose estimate should be close to the robot's actual pose, else this may mess up navigation.