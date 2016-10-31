### Create a basic position controller by calculating published command values from the subscribed odometry:

1. Make sure your simulator is running, or re-run it by:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. Recall how coordinate transforms work in 2D. 

1. Find what is the data structure that you recieve over the odometry topic and open the file:

	<b>src/workshop/turn.cpp</b>

1. Read the target position from the command line parameters and transform it to the robot coordinates:

	<b>subtract the current robot position from the target one </b>

	<b>rotate the result to reflect the robot yaw</b>

1. Calculate desired robot forward and angular velocity: 

	<b>forward speed proportional to target X coord</b>

	<b>turning speed proportional to target Y coord</b>

1. Once done, compile and test if your robot moves to the desired positions: 

	<b>rosrun tutorial tutorial_move [X] [Y]</b>
