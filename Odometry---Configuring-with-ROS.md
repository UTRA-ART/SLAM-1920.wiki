# Odometry Data in ROS #
Odometry data is published to ROS generally on the `odom` topic. An [Odometry message](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html) (`/nav_msgs/odometry`) is structured as follows:
```
# This represents an estimate of a position and velocity in free space.  
# The pose in this message should be specified in the coordinate frame given by header.frame_id.
# The twist in this message should be specified in the coordinate frame given by the child_frame_id
Header header
string child_frame_id
geometry_msgs/PoseWithCovariance pose
geometry_msgs/TwistWithCovariance twist
```
- Where [`header`](http://docs.ros.org/melodic/api/std_msgs/html/msg/Header.html) specifies a sequence ID (for ordering messages), a timestamp (for synchronizing messages), and a frame_id (coordinate frame the pose is given in).
- Where `child_frame_id` specifies the coordinate frame that twist is given in.
- Where [`PoseWithCovariance`](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/PoseWithCovariance.html) indicates the currently estimated position and orientation (aka pose) of the robot based off the odometry sensor. It also has an extra covariance property that indicates the uncertainty of the given pose value.
- Where [`TwistWithCovariance`](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/TwistWithCovariance.html) indicates the currently estimated linear and angular velocity (aka twist) of the robot based off the odometry sensor. It also has an extra covariance property that indicates the uncertainty of the given twist value.

# Connecting Odometry Sensors to ROS #
[to be completed on a per sensor basis]
### Encoders ###
- Rosserial

### IMU ###
- Wii Motion Plus
- Microstrain 3dm-gx1

### GPS ###
- How to use as an Odometer? Can we use it for position correction?

### Visual Odometry ###
- RTAB Map has nodes that computes odometry data using Stereo/RGBD cameras [Explain that here]

# Fusing Odometry Sensor Data #
Given that we have multiple sensors that provide us Odometry data, we would like to leverage them all to give us more accurate localization and movement readings. The [`robot_localization`](http://wiki.ros.org/robot_localization) ROS package combines Odometry data to do just that ...

[at this point explain more in detail how this package would work. Robot_pose_ekf seems to be an earlier odom combiner package but has much less functionality then robot_localization]