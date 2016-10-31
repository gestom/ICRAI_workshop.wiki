## STRANDS topological navigation 

1. Re-launch simulation:
    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find tutorial)/worlds/apartment.sdf```

1. Re-launch the navigation stack:
    ```roslaunch tutorial navigation.launch map_file:=$(rospack find tutorial)/maps/cropped.yaml```

1. Launch RVIZ visualisation tool:
    ```rosrun rviz rviz ```

1. Create and Run Mongodb, which stores the topological map:
    1. Create a directory for your database to be stored e.g.:
      * ```mkdir ~/icrai_mongo```

    1. Launch MongoDB giving it the absolute path to the directory you just created e.g.:

      * ```roslaunch mongodb_store mongodb_store.launch db_path:=/home/<your_user_name>/icrai_mongo```
      * *NOTE*: Do not forget to replace <your_user_name> with your actual user name.

1. Load topological map on the mongoDB:
    * Whilst MongoDB is running (see previous step) run:

      ```rosrun topological_utils load_yaml_map.py $(rospack find tutorial)/maps/icrai_top.tpl```

    * *NOTE*: Do not do this more than once, if you need to reinsert the original map, delete the map from the db and repeat instruction on previous bulletpoint. To delete the map from the mongoDB run:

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
