### Create another action server that looks for an object in the robots vicinity:
   
1. open the file:

	<b>src/workshop/src/spot_server.cpp</b>

1. once compiled, run both nodes:

	<b>rosrun tutorial tutorial_spot_server</b>

1. run a graphical action client:

	<b>rosrun actionlib axclient.py /search</b>

1. and test your server by commanding it from the graphical client.

1. additionally, run the node and client from the previous task and use these to move the robot around and search of a specific object
