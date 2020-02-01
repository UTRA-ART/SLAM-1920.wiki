# Understanding ROS Architecture
In this part of the tutorial, you will understand how the ROS architecture works.
>**Note:** Make sure you have completed the [Creating a ROS Package](https://github.com/UTRA-ART/SLAM/wiki/Creating-and-Building-ROS-Package) section.

For this part of the tutorial, we will be using a lightweight robot simulator called "TurtleBot". To install it, run
```
sudo apt-get install ros-<distribution>-ros-tutorials
```
## Nodes

A **node** is essentially an executable file within a ROS package.

### Client Libraries
Each node uses a **ROS client library** to communicate with other nodes.

These client libraries allow for nodes to be written in different languages. ROS currently supports

- Python (via [rospy](http://wiki.ros.org/rospy))
- C++ (via [roscpp](http://wiki.ros.org/roscpp))

### Node Types
Nodes can be of one of the following two types:

- **Publisher/Subscriber Nodes**: These nodes write data (publish) or read data (subscribe) to a specific channel (called a topic). To learn more see [Understanding ROS Topics](https://github.com/UTRA-ART/SLAM/wiki/Understanding-ROS-Topics).

- **Service Nodes**: These nodes provide a  service to other nodes using requests/responses. To learn more see [Understanding ROS Requests/Responses]().

## The [roscore](http://wiki.ros.org/roscore) Node
The `roscore` node is a special node responsible for managing other nodes. This is always the first node you should run, which you can do using
```
roscore
```
### Using [rosnode](http://wiki.ros.org/rosnode)
The `rosnode` tool can be used to display information about the ROS nodes.

We can see which nodes are currently running using
```
rosnode list
```

>**Note**: Assuming you haven't run any other nodes, you should see that just [rosout]() is running. This node is always running as it collects and logs nodes' debugging output.

We can get specific information about a node by using
```
rosnode info <node_name>
```

### Using [rosrun](http://wiki.ros.org/rosbash#rosrun)
The `rosrun` tool can be used to run a node within a package (without having to know the package path).

To do so, use
```
rosrun <package_name> <node_name>
```

## Next Steps
At this point, you should have a basic idea of the ROS architecture and should be ready to continue with SLAM. However, we barely scratched the surface of everything ROS has to offer. We have provided some additional resources below if you wish to learn more.

### Additional Resources
If you are looking to learn ROS in-depth from scratch, we suggest reading  [A Gentle Introduction to ROS](https://www.cse.sc.edu/~jokane/agitr/) by Jason M. O'Kane.

For additional ROS documentation, check out of the [official ROS Wiki](http://wiki.ros.org/Documentation).