# Creating a ROS Package
In this part of the tutorial, you will learn how to create a ROS package.
>**Note:** Make sure you have completed the [Installing and Configuring your ROS Environment]() section.

## Creating a Catkin Package
A ROS package is (under the hood) a [catkin]() package.

For a package to be considered a catkin package it must meet a few requirements:

- The package must contain a catkin complaint `package.xml` file, also called the **package manifest**.

- The package must contain a `CMakeLists.txt` file which uses catkin.

- The package must be contained within its own seperate folder, i.e., there can be no nesting of packages, or multiple packages sharing the same directory.

An empty package would have the following structure
```
my_package/
  CMakeLists.txt
  package.xml
```
To create a new catkin package, first navigate to the source folder of the catkin workspace you wish to use
```
cd ~/<workspace_name>/src
```
Now to create the package, run
```
catkin_create_pkg <package_name> [dependency1] [dependency2]
```
Your package may or may not have some dependencies - these arguments are optional.

For the sake of this tutorial, we will create a package called "tutorial" that depends on the [roscpp](), [rospy](), and [std_msgs]() packages
```
catkin_create_pkg tutorial roscpp rospy std_msgs
```
We can now build the packages in the workspace by running
```
catkin_make
```