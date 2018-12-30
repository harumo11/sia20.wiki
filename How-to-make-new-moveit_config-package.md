# How to make new moveit_config package

When you add new end-effector to sia20, you need to make new moveit_config package using 
moveit setup assistant package.

This page show the steps to make new moveit-config package.


## 1. setting up ros control side
you have to write configuration file for **ros control**. 
Refer sia20_control/config/control.yaml

**Note** 
    sia20 arm's joint controller type must be set `xxx_controllers/JointTrajectoryController`,
    if you will use moveit.


## 2. ```roslaunch moveit_setup_assistant setup_assistant```


## 3. setting up moveit_config side
### 1. controllers.yaml
Make controllers.yaml in sia20/your_new_moveit_config_pkg/config/controllers.yaml
and write controllers.yaml refering sia20_moveit_config/config/controllers.yaml.

## 4. setting up `robot_moveit_controller_manager.launch.xml`
Take a look `your_robot_moveit_config/launch/robot_name_moveit_controller_manager.launch.xml`.
It has few content, so you have to add some line in order to move your robot with moveit.
Refer sia20_moveit_config/launch/sia20_moveit_controller_manager.launch.xml.

## 5. writing new launch file to launch gazebo and rviz
Now you can use moveit with your robot.
For convinient, let's make new launch package which launch `gazebo`, `rviz` and moveit at once.
To archive that purpose, we make your_robot_moveit.launch includes some launch files as below.
```
your_robot_moveit.launch
    |
    |-- <include> your_robot_description.launch
    |
    |-- <include> gazebo.launch
    |
    |-- <include> your_robot_control.launch
    |
    |-- <include> planning_context.launch
    |
    |-- <include >move_group.launch
    |
    |-- <include> moveit_rviz.launch
```

## 6. launch!
```
roslaunch your_new_pkg your_robot_moveit.launch
```

**Note** 
When you run roslaunch with your_robot_moveit.launch, `TAB completion` dosen't work.
To solve the problem, run `catkin build` and run new terminal and then try to run roslaunch.