# control_crash_course

Aalmost finished course
then we make new package robot_bring_up
cleaned for only files we actually need including CMakeLists
then we add robot controllers manager yaml file and wrote all controllers there
there is a link where to get parameters from

And then we launch terminals to see everything working
we do it in rviz only actually, not Gazebo

first:

```bash
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro /home/axel/control-crash-course/control_crash_course/src/my_robot_description/urdf/my_robot.urdf.xacro)"
```

to initialize state publisher

```bash
ros2 run controller_manager ros2_control_node --ros-args --params-file /home/axel/control-crash-course/control_crash_course/src/my_robot_bringup/config/my_robot_controllers.yaml
```

to run controller maager and see logs

```bash
ros2 run controller_manager spawner joint_state_broadcaster

ros2 run controller_manager spawner diff_drive_controller
```
to run controllers as the nodes

```bash
ros2 run rviz2 rviz2 -d /home/axel/control-crash-course/control_crash_course/src/my_robot_description/rviz/urdf_config.rviz
```

rviz for viz

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/diff_drive_controller/cmd_vel -p stamped:=true
```

to move robot with keybord, changed default topic to provided by controller and stamped is because it needs header with time 