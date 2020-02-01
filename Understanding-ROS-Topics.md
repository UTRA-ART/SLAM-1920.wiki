# Understanding ROS Topics
In this part of the tutorial, you will understand how publisher/subscriber nodes use topics to communicate.
>**Note:** Make sure you have completed the [Understanding ROS Architecture]() section.

For this part of the tutorial, we will be using "TurtleBot".

## Publishers and Subscribes
A **publisher** is any node that publishes (i.e., writes) messages to a topic. A **subscriber** is any node that subscribes to (i.e., reads) messages from a topic.

### Topics
You should think of a topic as kind of like a public channel for communication about a literal topic. 

The [rostopic]() tool has several useful commands that can be used with topics.

For example, we can view the messages going through a particular topic by running the `echo` command:
```
rostopic echo <topic>
```
> In a new terminal, try looking at the command velocity data published by the `turtle_teleop_key` node using
>```
>rostopic echo /turtle1/cmd_vel
>```
>You probably will not see anything happen because no messages are being published on the topic. We can make turtle_teleop_key publish messages by pressing the arrow keys within the terminal running `trutle_teleop_key`.

### Messages
Each topic is associated with a particular type of message, whose structure is defined in a `.msg` file, associated with the topic.

To see the message type associated with a topic, we can use
```
rostopic type <topic>
```

> In a new terminal, try looking at the message type of the `turtle_teleop_key` node by using
>```
>rostopic type /turtle1/cmd_vel
>```
>You should see that the message type is `geometry_msgs/Twist`.

We can use the [ros_msg]() tool to see more details about a message type by running
```
ros_msg show <message_type>
```
>In a new terminal, try looking at the details of the `geometry_msgs/Twist` message type by running
>```
>rosmsg show geometry_msgs/Twist
>```