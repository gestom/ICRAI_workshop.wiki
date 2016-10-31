###Familiarise yourself with the ROS navigation stack

1. Re-launch simulation:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. Launch the navigation stack:

    <b>roslaunch tutorial navigation.launch map_file:=$(rospack find tutorial)/maps/cropped.yaml</b>

1. Launch RVIZ visualisation tool:

    <b>rosrun rviz rviz </b>

1. Find out the structure of the move_base action and adjust your patrolling action client to use ROS <i>move_base</i> instead of the previously implemented <i>moveto</i> server.

1. Let the robot patrol for a while.
