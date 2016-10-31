### Create another action server that looks for an object in the robots vicinity:
   
1. open the file:
	```src/workshop/src/spot_server.cpp```

1. once compiled, run both nodes:
	```rosrun tutorial tutorial_spot_server```  

1. run a graphical action client:
	```rosrun actionlib axclient.py /search```  

1. and test your server by commanding it from the graphical client.

1. additionally, run the node and client from the previous task and use these to move the robot around and search of a specific object
