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
Next, you will need to setup the shell to access these ROS packages. To do this, run
```
source /opt/ros/<distribution>/setup.bash
```

> **Note:** This is referred to as *sourcing your environment*. You will have to source your environment for each new shell you open, unless you add the above command to your `.bashrc` file.
>
>You can do this manually, or by running
>```
>echo "source /opt/ros/<distribution>/setup.bash" >> ~/.bashrc
>source ~/.bashrc
>```

You can verify that your environment variables have been setup correctly by running
```
printenv | grep ROS
```

## Creating a Catkin Workspace
ROS uses the [catkin]() build system. This means that a ROS workspace is (under the hood) a catkin workspace.

### Creating a Catkin Workspace
A catkin workspace is a folder where you install, modify, and build catkin packages.

To create a caktin workspace run
```
mkdir -p ~/<workspace_name>/src
cd ~/<workspace_name>/
catkin_make
```

### Navigating the Workspace
Typically, your ROS code will be spread across multiple packages.

Navigating with command-line tools such as `ls` and `cd` can be very tedious which is why ROS provides tools to help you.

Most of these tools are contained within the [rosbash](http://wiki.ros.org/rosbash) package suite, which comes pre-installed with the default package set.

We will go over a small subset of these tools for the purpose of these tutorials. Howev
#### Using `rospack`
The [rospack](http://wiki.ros.org/rospack) tool allows you to get information about packages. 

For example, to find the location of a ROS package, you can use
```
rospack find <package_name>
```
#### Using `roscd`
Another tool is called `roscd`, which allows you to change directories directly to a ROS package using
```
roscd <location_name</sub_dir>>