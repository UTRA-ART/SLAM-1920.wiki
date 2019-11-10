## Creating the goal-setting package
__Written by:__ [Federico Pizarro Bejarano](https://github.com/Federico-PizarroBejarano)

To create the package that will allow us to programmatically send goals to the /move_base/goal topic rather than clicking on rviz, we will follow the instructions on [creating a python package here](https://github.com/UTRA-ART/SLAM/wiki/Creating-a-ROS-Package-that-uses-Python-Scripts) and then fill it with the code from [HotBlack Robotics](https://hotblackrobotics.github.io/en/blog/2018/01/29/action-client-py/). 

Firstly create the basic structure of the package with using:

```shell
$ catkin_create_package nav_goal rospy actionlib move_base_msgs
$ cd nav_goal    # new catkin package, in the workspace
$ mkdir bin
$ mkdir src
$ mkdir src/nav_goal #this will be our python package
$ touch src/nav_goal/__init__.py
```

Then create a file in the `nav_goal/src/nav_goal` python package called `movebase_client.py` which contains the function declaration from [HotBlack Robotics](https://hotblackrobotics.github.io/en/blog/2018/01/29/action-client-py/), except the `frame_id` should be `base_link` as we are not yet using the map. 

Then make an executable file called `movebase_client` following the instructions of the rospy tutorials and with the main modified from the HotBlack tutorial. 

This should be enough to have a working package that send a hard-coded goal to the move_base! Remember to modify the CMakeLists.txt to have all the dependencies and the new executable `movebase_client`.

Build and source the package as usual, and start up gazebo, rviz, and the navigation stack. Then, in a separate terminal, run the following from your workspace:

```shell
rosrun nav_goal movebase_client
```

## Extending it to pass a user-defined goal dynamically
Instead of hard-coding a goal, modify the the `movebase_client.py` to take in three variables, `x`, `y`, and `yaw`. Set `goal.target_pose.pose.position.x` and `goal.target_pose.pose.position.y` to `x` and `y` respectively, and then convert `yaw` to a quaternion using the inbuilt method in the `tf` package and set the quaternions to the returned value. 

In the executable you will need to `import sys` and use the `sys.argv` array to pass in the variables to the function. Make sure that the user has passed in the correct number of variables and set them to floats. 

That is enough to allow the user to pass in their own desired position and orientation! The new command to run this will be:

```shell
rosrun nav_goal movebase_client X_VALUE Y_VALUE YAW_VALUE
```

Remember to include all three values, and that each value must be an integer or float.