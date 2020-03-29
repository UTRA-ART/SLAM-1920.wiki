**Written by:** [Trudie Cheung](https://github.com/tcheung99) 

_This package provides the structures for us to write IGVC GPS waypoints into a local json file, and then call a service node within the package to provide the GPS coordinate to us._

## Editing the local file 
To edit the waypoints in the json file, navigate to `~/slam-ws/load_waypoints/scripts/waypoints.json`. The file is organised such that each coordinate is a json object with an id, first and second coordinate, and a description. 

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

