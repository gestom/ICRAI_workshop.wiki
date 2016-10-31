## 1. Install ROS and STRANDS packages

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

## 2. Set-Up your catkin workspace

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

