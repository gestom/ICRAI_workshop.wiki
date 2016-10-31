### Use a publisher and a subscriber to turn the robot by 360 degrees :

1. make sure your simulator is running, or re-run it by:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>


1. check out the ros materials on subscribers:

	<b>(writing a simple publisher/subscriber)[http://wiki.ros.org/ros/tutorials/writingpublishersubscriber(c%2b%2b)]</b>

1. find out which topic you need to subscribe in order to read robot odometry: 

	<b>rostopic list|grep odom</b>

1. find what is the data structure that you recieve over the odometry topic and open the file:

	<b>src/workshop/src/turn.cpp</b>

1. make the robot read its initial position and then turn until its odometry indicates that it has performed a full turn and compile: 

	<b>catkin_make</b>

1. once working, run simply as:

	<b>rosrun tutorial tutorial_turn</b>
