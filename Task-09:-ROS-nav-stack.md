###Familiarise yourself with the ROS navigation stack

1. Re-launch simulation:
    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf```

1. Launch the navigation stack:
    ```roslaunch tutorial navigation.launch map_file:=$(rospack find tutorial)/maps/cropped.yaml```

1. Launch RVIZ visualisation tool:
    ```rosrun rviz rviz ```

1. Find out the structure of the move_base action and adjust your patrolling action client to use ROS <i>move_base</i> instead of the previously implemented <i>moveto</i> server.

1. Let the robot patrol for a while.
