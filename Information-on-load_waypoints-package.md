**Written by:** [Trudie Cheung](https://github.com/tcheung99) 

_This package provides the structures for us to write IGVC GPS waypoints into a local json file, and then call a service node within the package to provide the GPS coordinate to us._

## Editing the local file 
To edit the waypoints in the json file, navigate to `~/slam-ws/load_waypoints/scripts/waypoints.json`. The file is organised such that each coordinate is a json object with the following keys:
1. id [int]: number to identify waypoint number; this is between 0-3 (inclusive) representing each of the four given waypoints  
2. coordinate 1 [int]: first point in GPS coordinate  
3. coordinate 2 [int]: second point in GPS coordinate 
3. description [str]: information on the waypoint

## Writing a Client Node to Access the Server 
To easily test and access the server, first create a new python file in the folder `~/slam-ws/load_waypoints/scripts` called `load_waypoints_client.py`. Copy the following code block into the python file.

```
#!/usr/bin/env python

import sys
import rospy, os, json 
from load_waypoints.srv import *

def load_waypoint_client(x):
    rospy.wait_for_service('load_waypoint')
    try:
        # Create handle for calling the service 
        load_waypoint = rospy.ServiceProxy('load_waypoint', WaypointRequest)

        # This generates the LoadWaypointRequest object, and returns a LoadWaypointResponse object 
        resp = load_waypoint(x)
        return resp

    except rospy.ServiceException as e:
        rospy.loginfo("Service call failed: %s"%(e))

def usage():
    return "%s [x]"%sys.argv[0]

if __name__ == "__main__":
    if len(sys.argv) == 2:
        x = int(sys.argv[1])
    else: # Incorrect user input 
        rospy.loginfo(usage())
        sys.exit(1)

    rospy.loginfo("Requesting waypoint #%s"%(x))
    rospy.loginfo("Waypoint #%s is %s"%(x, load_waypoint_client(x)))
```

Don't forget to make the script executable with 
`chmod +x src/load_waypoints/scripts/load_waypoints_client.py` and to run `catkin_make` and `source devel/setup.bash` after you have created the python file.  

***

## Running the Service and Client 
Run the following in **separate** terminal windows. 

1. `roscore` 
2. `rosrun load_waypoints load_waypoints_server.py _arg_name:=$(rospack find load_waypoints)`
3. `rosrun load_waypoints load_waypoints_client.py x`

Notes:
* The `_ arg_name:==` in 2. allows the service node to find the absolute path to the local json file. 

* In 3., replace 'x' with the waypoint number you wish to retrieve (indexing from 0). For example, a valid command is `rosrun load_waypoints load_waypoints_client.py 0`.

* The service node continues to run until the node is killed; the client node will exit once its request has completed.

