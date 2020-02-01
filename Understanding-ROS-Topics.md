# Understanding ROS Topics
In this part of the tutorial, you will understand how publisher/subscriber nodes use topics to communicate.
>**Note:** Make sure you have completed the [Understanding ROS Architecture]() section.

## Publishers and Subscribes
A **publisher** is any node that publishes (i.e., writes) messages to a topic. A **subscriber** is any node that subscribes to (i.e., reads) messages from a topic.

### Topics and Messages
You should think of a topic as kind of like a public channel for communication about a literal topic. Each topic is associated with a particular type of message, whose structure is defined in a `.msg` file, associated with the topic.

#### Using [rostopic]()
The `rostopic` tool has several useful commands for working with topics.

We can view the messages going through a particular topic by running the `echo` command:
```
rostopic echo <topic>
```

We can view the message type associated with a topic using the `type` command
```
rostopic type <topic>
```

#### Using [rosmsg]()
The `rosmsg` tool has several useful commands for working with messages.

We can view more details about a particular message type using the `show` command
```
ros_msg show <message_type>
```