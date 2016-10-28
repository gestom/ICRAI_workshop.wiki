Welcome to the ICRAI_workshop wiki!

## 1. Installing ROS and STRANDS packages

1. Enable the LCAS package repositories:
  1. Add the LCAS public key to verify packages: 

     ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
  1. Add the LCAS repository: 

     ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release```
  1. update your index: 

     ```sudo apt-get update```
  1. Install the following packages: 

     * ```sudo apt-get install ros-indigo-turtlebot-gazebo```


     * ```sudo apt-get install ros-indigo-strands-desktop```

## 2. Set-Up catkin workspace

  1. Create workspace directory:

     ```mkdir -p ~/icrai_ws/src```

  1. Move into it and init workspace:

     * ```cd ~/icrai_ws/src```
     * ```catkin_init_workspace```

  1. Clone working repository:

    * ```cd ~/icrai_ws/src```
    * ```git clone https://github.com/gestom/ICRAI_workshop.git```

  1. Compile your workspace:

     * ```cd ~/icrai_ws```
     * ```catkin_make```

  1. Add your workspace to your `bashrc` file:

    * Open `bashrc` file with an editor e.g. gedit:
      * ```gedit ~/.bashrc```
    * Add the following lines at the end of it:
      * ```
           source /opt/ros/indigo/setup.bash

           source ~/icrai_ws/devel/setup.bash
        ```

## 3. Launch Simulation

  1. To launch simulation run:

    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf ```

  1. Launch 2D Navigation stack:

    ``` roslaunch tutorial navigation.launch map_file:=$(rospack find tutorial)/maps/cropped.yaml ```

  1. Launch RVIZ:

    ``` rosrun rviz rviz ```



## 2. Create 2D Map

  1. run gmapping after all steps in 2:

    ``` rosrun gmapping slam_gmapping ```


## 2. Navigate using Move_base:

  1. simple version:

    ``` roslaunch turtlebot_navigation amcl_demo.launch map_file:=/my_2dmap.yaml ```

  1. check link:
    ``` http://wiki.ros.org/turtlebot_navigation/Tutorials/Autonomously%20navigate%20in%20a%20known%20map ```

## 2. Create Topological Map

TOM check this also needs to be running https://github.com/LCAS/Rusty/blob/indigo-devel/rusty_simulation/scripts/robot_pose_publisher.py

  1. Launch MongoDB:

    ``` roslaunch mongodb_store mongodb_store.launch db_path:=/path/to/mongodb ```

  1. Launch Topological Navigation:

    ``` roslaunch topological_navigation topological_navigation_empty_map.launch map:=Name_of_your_map ```

  1. Launch RVIz:

  1. Add Interactive markers to edit your map


