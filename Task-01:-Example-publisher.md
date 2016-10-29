### Modify a publisher

Check the tutorial on ROS publishers here:
	(Writing a simple publisher)[http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber(c%2B%2B)]
    ``` ```
    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf ```


Open the file Compile an example publisher (talker.cpp) and customize it to send
arbitrary messages. At this point, I will run a subscriber on the
presentation machine and the participants will be able to send messages
there.
