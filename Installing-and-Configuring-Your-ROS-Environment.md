# Installing and Configuring Your ROS Environment

In this part of the tutorial, you will learn how to install ROS and configure the ROS environment for development.

## Installing ROS

### Choosing a ROS Distribution
There are typically multiple distributions of ROS supported at any one time. You can check out the currently supported distributions on the [ROS Distributions](http://wiki.ros.org/Distributions) page.

Once you have selected your distribution, you will need to install it.

### Setting Up Your Ubuntu Environment
First, make sure that your Ubuntu configuration is set to allow access to the "restricted", "universe", and "multiverse" repositories. You can follow the [Ubuntu Repositories Guide](https://help.ubuntu.com/community/Repositories/Ubuntu) for instructions on how to do this.

Next, configure your `sources.list` file to accept software from packages.ros.org. You can do this manually, or by running
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
Now, setup your keys using
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

Finally, update your apt package index by running
```
sudo apt-get update
```

### Installing ROS Packages
Code in ROS is organized into so-called **packages**. Packages can contain libraries, executables, scripts, or other artifacts.

The ROS community has developed many useful packages already. You can find available packages using
```
apt-cache search ros-<distribution>
```
You can then install a package using
```
sudo apt-get install ros-<distribution>-<package>
```
> **Note:** To start, we recommend you install the default set of packages for your distribution using
> ```
>apt-cache search ros-<distribution>-full-desktop
>```
>For the remainder of these tutorials, we will assume you have all the packages from this set. If you do not do this, you may have to manually install some packages later.

### Setting Up Your ROS Environment
Next, you will need to set up the shell to access these ROS packages. To do this, run
```
source /opt/ros/<distribution>/setup.bash
```

> **Note:** This is referred to as *sourcing your environment*. You will have to source your environment for each new shell you open unless you add the above command to your `.bashrc` file.
>
>You can do this manually, or by running
>```
>echo "source /opt/ros/<distribution>/setup.bash" >> ~/.bashrc
>source ~/.bashrc
>```

You can verify that your environment variables have been set up correctly by running
```
printenv | grep ROS
```

## Creating a ROS Workspace
ROS uses the [catkin]() build system. This means that a ROS workspace is (under the hood) a catkin workspace.

### Creating a Catkin Workspace
A catkin workspace is a folder where you install, modify, and build catkin packages.

To create a caktin workspace run
```
mkdir -p ~/<workspace_name>/src
cd ~/<workspace_name>/
catkin_make
```

### Building the Catkin Workspace
We can now build any packages in the workspace by running
```
cd ~/<workspace_name>
catkin_make
```
>**Note**: At this point, you probably will not have any packages within your workspace.

You should notice a directory called `devel` within your workspace. This directory will have a similar structure to your `src` directory and will contain a setup file which you must source using
```
source ~/catkin_ws/devel/setup.bash
```

### Using [rosbash](http://wiki.ros.org/rosbash)
Typically, your ROS code will be spread across multiple packages.

Navigating with command-line tools such as `ls` and `cd` can be very tedious which is why ROS provides tools to help you.

Most of these tools are contained within the [rosbash](http://wiki.ros.org/rosbash) package suite, which comes pre-installed with the default package set.

## Next Steps
Now that you have installed and configured your ROS environment, you can try [Creating and Building a ROS Package](https://github.com/UTRA-ART/SLAM/wiki/Creating-and-Building-ROS-Package).