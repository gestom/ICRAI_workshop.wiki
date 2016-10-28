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

    ```roslaunch tutorial navigation.launch map_file:=$(rospack find tutorial)/maps/cropped.yaml```

  1. Launch RVIZ:

    ``` rosrun rviz rviz ```



## 4. Setup topological navigation

  1. Create and Run Mongodb:
    1. Create a directory for your database to be stored e.g.:
      * ```mkdir ~/icrai_mongo```
    1. Launch MongoDB giving it the absolute path to the directory you just created e.g.:
      * ```roslaunch mongodb_store mongodb_store.launch db_path:=/home/<your_user_name>/icrai_mongo```
      * *NOTE*: Don't forget to replace <your_user_name> with your actual user name.

  1. Load topological map on the mongoDB:
    * Whilst MongoDB is running (see previous step) run:

      ```rosrun topological_utils load_yaml_map.py $(rospack find tutorial)/maps/icrai_top.tpl```

    * *NOTE*: Don't do this more than once, if you need to reinsert the original map, delete the map from the db and repeat instruction on previous bulletpoint. To delete the map from the mongoDB run:

      ```rosrun topological_utils rm_map_from_db.py icrai```

## 5. Navigate using Topological Navigation:

  1. Launch Topological Navigation:
    * ```roslaunch tutorial topological_navigation.launch```
  1. Using Rviz:
    1. In Rviz add an **interactive marker** display on the left menu.
    1. On the drop-down menu of this display choose `/go_to_node/update`
    1. Press the green markers of where you want to navigate to.
    1. *NOTE*: for visualising the topological map you can add a *marker array* display and select `topological_map_markers` on the `marker topic` field.

  1. From the command line:
    ```rosrun topological_navigation nav_client.py <your waypoint>```
