###  Create a patrolling robot 

1. Create an action client that calls the two action servers that you implemented previously 

1. make sure your simulator is running, or re-run it by:

    <b>roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf</b>

1. open the file:

    <b>src/workshop/src/robot_search.cpp</b>

1. extend the implementation so that it uses the coordinates provided in the x,y,s arrays to visit several locations in the apartment and performs the search. 

1. to test, run the two action servers from the previous steps and then call 

   <b>rosrun tutorial tutorial_robot_search</b>

1. make the robot repeat its patrol indefinitely 
