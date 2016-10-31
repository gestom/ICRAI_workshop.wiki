### Create an action server that moves the robot to a given position:
   
1. make sure your simulator is running, or re-run it by:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. check out the ROS materials on action servers.

1. open the file:

	<b>src/workshop/src/move_server.cpp</b>

1. find out format of the <i>moveto</i> goal: 

	<b>ls src/workshop/action</b>

1. modify the execute callback so that the node is activated when action received, compile and run

1. once compiled, run as:

	<b>rosrun tutorial tutorial_move_server</b>

1. run a graphical action client:

	<b>rosrun actionlib axclient.py /moveto</b>

1. and test your server by driving the robot around using the graphical client.
