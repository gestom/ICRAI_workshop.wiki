### Use a publisher to tell the robot how to move:

1. Run a <i>gazebo</i> simulator, wait until the model of the apartment and the robot appears:

 <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. Open the file:

 <b>src/workshop/command.cpp</b>

1. Find out which data type needs to be published over the topic named: 

 <b>/cmd_vel_mux/input/navi</b>

1. Fill that structure by the parameters from the command line, make sure that it is published a given number of seconds and compile your code:

 <b>catkin_make</b>

1. Once working, try to move the robot around:

 <b>rosrun tutorial tutorial_command [Forward_Velocity] [Turning_velocity] [Time]</b>
