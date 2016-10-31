### Modify a simple publisher

1. Check the tutorial on ROS publishers here:

	```(Writing a simple publisher)[http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber(c%2B%2B)]```

1. Goto the the environment that you created:

	```cd ~/icrai_ws```

1. Open the file:

	```src/workshop/src/talker.cpp```

1. Modify the node to send arbitrary messages and compile

	```catkin_make```  

1. Once working, set the <i>ROS_MASTER_URI</i> so that your publisher sends messages to another PC and send the messages:

	```export ROS_MASTER_URI xx.xx.xx.xx```  
	```rosrun tutorial tutorial_talker xxx```  
