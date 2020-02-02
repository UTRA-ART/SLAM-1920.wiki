# Publisher/Subscriber Example
In this part of the tutorial, we provide a step-by-step walkthrough on creating a publisher and a subscriber.

>**Note:** Make sure you have completed the [Understanding Publisher/Subscriber Nodes](https://github.com/UTRA-ART/SLAM/wiki/Understanding-Publisher-Subscriber-Nodes) section.

## Setup
If you haven't already, you will need to [create a ROS workspace](https://github.com/UTRA-ART/SLAM/wiki/Installing-and-Configuring-Your-ROS-Environment#creating-a-ros-workspace) to work in. You will also need to [create a ROS package](https://github.com/UTRA-ART/SLAM/wiki/Creating-and-Building-ROS-Package#creating-a-catkin-package) within that workspace.
>**Note**: For this tutorial, we will assume your package is named `tutorial`.

Create a folder within the `src` directory of your package, called `scripts`. This is where we will store the scripts that define our nodes.
>**Note**: We don't necessarily have to call the directory `scripts`. In fact, you don't even need to store the nodes in a separate directory. However, this is considered good practice.

## Creating a Publisher
Within the scripts folder, create a file called `publisher_example.py` with the following contents
```
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def publisher_example():
    rospy.init_node('publisher_example')
    pub = rospy.Publisher('chatter', String)
    rate = rospy.Rate(10)

    while not rospy.is_shutdown():
        message = "Hello %s" % rospy.get_time()
        pub.publish(message)
        rospy.loginfo(rospy.get_caller_id() + " " + "I said %s" % message)
        rate.sleep()

if __name__ == '__main__':
    try:
        publisher_example()
    except rospy.ROSInterruptException:
        pass
```

The above script essentially creates a node called `publisher_example` which publishes a message to a topic called `chatter` at 10 Hz.
>**Note:** If any part(s) of the above code is/are confusing, make sure you [understand how publisher/subscriber nodes work](https://github.com/UTRA-ART/SLAM/wiki/Understanding-Publisher-Subscriber-Nodes).

Once you have created the script, you will need to make it an executable. To do so, within the `scripts` directory, run
```
chmod +x publisher_example.py
```

## Creating a Subscriber
Within the scripts folder, create a file called `subscriber_example.py` with the following contents
```
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def callback_fnc(data):
  rospy.loginfo(rospy.get_caller_id() + " " + "I heard %s", data.data)

def subscriber_example():
    rospy.init_node('subscriber_example')
    sub = rospy.Subscriber('chatter', String, callback_fnc)
    
    rospy.spin() #listen for data.

if __name__ == '__main__':
    try:
        subscriber_example()
    except rospy.ROSInterruptException:
        pass
```

The above script essentially creates a node called `subscriber_example` which subscribes to messages from a topic called `chatter` and acknowledges these messages on the console.
>**Note:** If any part(s) of the above code is/are confusing, make sure you [understand how publisher/subscriber nodes work](https://github.com/UTRA-ART/SLAM/wiki/Understanding-Publisher-Subscriber-Nodes).

Once you have created the script, you will need to make it an executable. To do so, within the `scripts` directory, run
```
chmod +x subscriber_example.py
```

## Running the Nodes

Now that you have created the publisher and subscriber, you should rebuild and source the package
```
cd ../../
catkin_make
source ./devel/setup.bash
```

Now, open 3 new terminals and do the following:

1. In the first terminal, run `roscore` using

        roscore


2. In the second terminal, run the publisher we created using

        rosrun tutorial publisher_example.py

    You should see logs similar to

        [INFO] [1580610805.295515]: /publisher_example I said Hello 1580610805.3

3. In the third terminal, run the subscriber we created using

        rosrun tutorial subscriber_example.py

    You should see logs similar to

        [INFO] [1580610805.695598]: /subscriber_example I heard Hello 1580610805.3

---
For your convenience, we have provided the entire workspace for this example within the [tutorial branch](https://github.com/UTRA-ART/SLAM/tree/tutorial).