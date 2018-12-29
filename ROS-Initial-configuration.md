# ROS Initial configuration

This page introduces some configuration which you should set after ROS installation.

This page is supposed to use when you **re-install** ros. 
So, ROS installation sequences are neglected in this page.

## 1. Initialize of **rodep**

```
sudo rosdep init
rodep update
```
If you get following error messages
```
ERROR: default sources list file already exists:
	/etc/ros/rosdep/sources.list.d/20-default.list
Please delete if you wish to re-initialize
```
type following command
```
sudo rm  /etc/ros/rosdep/sources.list.d/20-default.list 
```

## 2. Bashrc
** Once you installed ROS, you can skip this chapter**
Type following command.
```
echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 3. rosinstall
```
sudo apt-get install python-rosinstall
```

## 4. catkin build
```
sudo apt install python-catkin-tools
```

## 5. catkin_ws
### rosdep
rosdep automatically installs the dependency(library or packages) of a package.
#### Usage
```
cd catkin_ws/src/
rosdep install package_name
```
For example(Trying to install moveit_visual_tools)
```
cd catkin_ws/src/
rosdep install moveit_visual_tools
```
**Note**
Please specify not directory, but package!!
I strongly recommend that you don't use **tab completion** this time.

For example
**Correct**
```
rosdep install moveit_visual_tools
```
**NG**
```
rosdep install moveit_visual_tools/
rosdep install src/moveit_visual_tools/
```
If you specify directory, you get following error
```
ERROR: Rosdep cannot find all required resources to answer your query
Missing resource sia20
ROS path [0]=/opt/ros/melodic/share/ros
ROS path [1]=/home/robot/catkin_ws/src/franka_description
ROS path [2]=/home/robot/catkin_ws/src/gazebo_ros_demos/custom_plugin_tutorial
ROS path [3]=/home/robot/catkin_ws/src/industrial_core/industrial_core
ROS path [4]=/home/robot/catkin_ws/src/industrial_core/industrial_deprecated
.
.
.
```