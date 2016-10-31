### Use a publisher and two subscribers search for an object of a specific color in the robot vicinity:

1. Make sure your simulator is running, or re-run it by:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. Open the file and check how an image bitmap is represented in ROS:

	<b>src/workshop/spot.cpp</b>

1. Modify the program so that robot turns until it completes 360 degrees or spots an object with a given color: 

	<b>rosrun tutorial tutorial_spot</b>
