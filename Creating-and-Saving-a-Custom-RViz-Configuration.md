**Written by:** [Trudie Cheung](https://github.com/tcheung99) 

(INCOMPLETE)

_This allows us to customize and save an RViz configuration such that it is loaded automatically upon launch (removing the need to manually add desired topics every time)._

The easiest way to approach this is to use the RViz GUI (though it can be be done through code as well). 

Start by launching RViz with the following commands:

```shell
$ roslaunch caffeine caffeine_gazebo.launch
$ roslaunch caffeine caffeine_rviz.launch
$ roslaunch gmap gmapping_navigation.launch robot_model:=caffeine
```
Make the changes that you would like to the RViz configuration. 
Once you are ready, go to File --> Save Config As with the name with the .rviz extension. (For example, we used rviz_custom.rviz). Save the file within the caffeine package, within the rviz folder. 

If you have created a new configuration file, you must also modify the caffeine_rviz.launch file to reflect the change. 

`
<node name="rviz" pkg="rviz" type="rviz" args="-d $(find caffeine)/rviz/rviz_custom.rviz" output="screen"/>
`

If you have modified anything within the RViz configuration when you are using it, you will be asked whether or not you want to the save the configuration before exiting. If you would like to keep the changes you have made, clicking save will override the exiting rviz configuration and save the changes. If you do not wish to keep the changes, choose close without saving.
