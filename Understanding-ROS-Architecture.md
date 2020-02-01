# Understanding ROS Architecture
In this part of the tutorial, you will understand how the ROS architecture works.
>**Note:** Make sure you have completed the [Creating a ROS Package]() section.

For this part of the tutorial, we will be using a lightweight robot simulator called "TurtleBot". To install it, run
```
sudo apt-get install ros-<distribution>-ros-tutorials
```
## Nodes

A **node** is essentially an executable file within a ROS package.

### Client Libraries
Each node uses a **ROS client libary** to communicate with other nodes.

These client libraries allow for nodes to be written in different languages. ROS currently supports

- Python (via [rospy]())
- C++ (via [roscpp]())

### Node Types
Nodes can be of one of the following two types:

- **Publisher/Subscriber Nodes**: These nodes write data (publish) or read data (subscribe) to a specific channel (called a topic). To learn more see [Understanding ROS Topics]().

- **Service Nodes**: These nodes provide a  service to other nodes using requests/responses. To learn more see [Understanding ROS Requests/Responses]().

## The `roscore` Node
The `roscore` node is a special node responsible for managing other nodes. This is always the first node you should run, which you can do using
```
roscore
```
You should see something similar to this
```
... logging to ~/.ros/log/9cf88ce4-b14d-11df-8a75-00251148e8cf/roslaunch-machine_name-13039.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://machine_name:33919/
ros_comm version 1.4.7

SUMMARY
======

PARAMETERS
 * /rosversion
 * /rosdistro

NODES

auto-starting new master
process[master]: started with pid [13054]
ROS_MASTER_URI=http://machine_name:11311/

setting /run_id to 9cf88ce4-b14d-11df-8a75-00251148e8cf
process[rosout-1]: started with pid [13067]
started core service [/rosout]
```
### Using `rosnode`
The [rosnode]() tool can be used to display information about the ROS nodes that are currently running.

Open up a new terminal.
>**Node**: When opening a new terminal your environment is reset and your ~/.bashrc file is sourced. If you have trouble running commands like `rosnode` then you might need to add some environment setup files to your `~/.bashrc` or manually re-source them.