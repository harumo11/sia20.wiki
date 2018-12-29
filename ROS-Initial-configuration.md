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