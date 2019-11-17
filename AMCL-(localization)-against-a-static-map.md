# AMCL against a static map
__Written by:__ [Michael Ruan](https://github.com/1999michael)  

Dependencies: ROS husky_navigation  
Our aim is to be able to localize our robot using AMCL with against a static map (here we use the husky playpen).

---
## How to generate a static map
To generate a static map refer to ___ (SLAM issue #20 corresponding wiki page)

## Static map node implementation

In move_base.launch, we first reference a static map, and launch a node that will give the static map to RVIZ via the /map_server node. This is done with the code below (ommited "<", "\>").
<pre>
arg name="map_file" default="$(find husky_navigation)/maps/playpen_map.yaml"
node name="map_server" pkg="map_server" type="map_server" args="$(arg map_file)"
</pre>
The first line will reference the husky_navigation playpen_map.yaml file that will reference the playpen_map.pgm file (the occupancy image file). The second line will publish a node under the name map_server with the playpen_map occupancy grid.

To reference a different map, we would change the first line to reference a different static map of our choice.

---
## What is AMCL?

Short for Adaptive Monte Carlo Localization, AMCL aims to localize the robot using laser scan data, or some form of depth data, in addition to odometry information to estimate where the robot is with respect to some map--the map frame. With AMCL, and essentially any localization method, the more a robot explores a map, the more certain the robot is of its pose in the map. 

Below is a block diagram depicting how the transform frames would connect with AMCL and without AMCL (i.e. only odometry).
![](http://wiki.ros.org/amcl?action=AttachFile&do=get&target=amcl_localization.png)

For more information about AMCL ROS implementation, checkout http://wiki.ros.org/amcl  
For more information about AMCL from a theoretical standpoint, checkout https://en.wikipedia.org/wiki/Monte_Carlo_localization

## Implementation

To launch the AMCL localization node in move_base.launch, we run:
<pre>
include file="$(find husky_navigation)/launch/amcl.launch"
</pre>

which references the husky_navigation AMCL.

Additionally, we can choose for the global costmap to have its global frame to be either the map or the odom frame. With a static map present, map should be used. To toggle between the two, we zoom into the move_base.launch file and change the value from "map" to "odom" as one sees fit.
<pre>
param name="global_frame" type="string" value="map"
</pre>
