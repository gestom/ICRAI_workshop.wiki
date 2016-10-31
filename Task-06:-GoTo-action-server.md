### Create an action server that moves the robot to a given position:
   
1. make sure your simulator is running, or re-run it by:
    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf```

1. check out the ros materials on action servers:
	```TODO```

1. open the file:
	```src/workshop/src/move_server.cpp```

1. find out format of the <i>moveto</i> goal: 
	```ls src/workshop/action```

1. modify the execute callback so that the node is activated when action received, compile and run

1. once compiled, run as:
	```rosrun tutorial tutorial_move_server```  

1. run a graphical action client:
	```rosrun actionlib axclient.py /moveto```  

1. and test your server by driving the robot around using the graphical client.
