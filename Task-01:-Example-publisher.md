### Modify a simple publisher

1. Check the tutorial on ROS publishers here:

	[Writing a simple publisher](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber(c%2B%2B))


1. Goto the the environment that you created:

	<b>cd ~/icrai_ws</b>


1. Open the file:

	<b>src/workshop/src/talker.cpp</b>


1. Modify the node to send arbitrary messages and compile

	<b>catkin_make</b>


1. Once working, set the <i>ROS_MASTER_URI</i> so that your publisher sends messages to another PC and send the messages:

	<b>export ROS_MASTER_URI xx.xx.xx.xx</b>

	<b>rosrun tutorial tutorial_talker xxx</b>
