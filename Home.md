# ROS

General info about working with the Robot Operating System (ROS)

## Basics

- `rosversion -d` -check ROS version currently installed 
- `catkin_make` -to build packages. Sometimes the build process can fail due to parallelism which could be disabled with `-j1` option, so `catkin_make -j1`
- `catkin_make_isolated` - to build all the packages individually. This should be done if you have non-standard catkin packages.
- make sure to __install/update__ bootstrap dependencies: `sudo apt-get install python-rosdep python-rosinstall-generator python-wstool python-rosinstall build-essential`

## setup _catkin_ws_ workspace

-  Unlimited workspaces can be created using `mkdir <workspace_name>` anywhere in your system. Need to source the catkin environment var from ROS _installation directory (/opt/ros/)_ before creating a new workspace: `source /opt/ros/kinetic/setup.bash`
-  After running __catkin_make__ in the newly created workspace `source setup.bash` from `..catkin_ws/devel` to overlay the workspace on top of current environment. Add `source catkin_ws/devel/setup.bash` to the .bashrc to avoid doing it the next time. 
- `rosdep install <package>` is used for installing system dependencies required by the package. If say catkin_make fails due to required pre-installation of dependencies, you could try: `rosdep install --from-paths src --ignore-src` assuming all the dependencies are in the _src_ folder. 
- also run `sudo apt-get update && sudo apt-get upgrade` to upgrade system level packages

## Packages

- ROS packages cloned from git or otherwise need to be put in `catkin_ws/src`
- They could alternatively be installed in the ROS installation directory __/opt/ros/kinetic__: 
`sudo apt-get install ros-[version]-<package-full-name>` 
- check package dependencies directly: `rosdep what-needs <package-full-name>` 
- update dependency list: `rosdep update` 
- run `catkin_make` to build all packages
- add empty **CATKIN_IGNORE** file to the package to exclude it from _catkin_make_ builds
- check if the package is installed `rospack find [package_name]`
 


## ROS nodes, topics and services
### Nodes

- Master Node - contains a lookup table for topics, handles comms between nodes: `roscore`
- `rosnode info node_name` - get info about the _node_name_ node
- `rosnode list` - list active nodes

#### Node parameters
- `rosparam get [param_name]` -get ROS parameter
- `rosparam list` - list all ROS parameters

### Topics

- `rostopic list [/topic_name]` - lists currently active topics in _topic_name_ branch 
- `rostopic pub [/topic_name std_msgs/String "Hello"]` - publish message to ROS topic _topic_name_ of _String_ type _std_msgs/String_
- `rostopic echo [/topic_name]` - displays messages published to a topic _topic_name_. Good for debugging.

### Services
Services implement a _request/reply_ communications model

## running ROS package

- _roslaunch_ is for launching multiple ROS nodes either locally or remotely via SSH:
`roslaunch <package_name> <package_name.launch>`
- _roscore_ launches master ROS node. Automatically launched by roslaunch. 
- _rosrun_ allows to run an executable in ROS packages from anywhere. 
`rosrun <package_name> <executable>` 

## rqt
Awesome package for data capture, viewing and processing.
- make sure that plugins are actually installed: `sudo apt-get install ros-kinetic-rqt-robot-plugins` and `sudo apt-get install ros-<distro>-rqt-common-plugins`
- sometimes it doesn't launch. Remove the _~/.config/ros.org/rqt_gui.ini_ file
- If none of the above helps try `rqt --force-discover`
- run **rqt_console** for ROS_DEBUG output. Can also view rest of the ROS messages. Alternatively, it is possible to set log message level with **rqt_logger_level** for console output. 

## running ROS across multiple machines

- set the _hostname_ for the _master_ machine: `export ROS_HOSTNAME=[host_name] 
- you can view the current _hostame_ by typing: `echo $ROS_HOSTNAME` 
- one master needs to be running for all nodes to communicate, set in on the main machine(_master_): `export ROS_MASTER_URI=http://localhost:11311`
- set the same ROS_MASTER_URI address on the _slave_ machine (the one who is publishing to rostopic)
- set the hostname for the _slave_ machine: `export ROS_HOSTNAME=[host_name] 

- if running _roscore_ outputs an error _Coudn't find an AF_NET for_ set the ROS_IP for _master_ and slave machines according to their physical IPs: `export ROS_IP=[master_ip/slave_ip]`

- launch _roscore_ on the master _machine_
- launch node on the _slave_ machine
- launch a node on the _master_machine that subscribes to a topic published by _slave_ 

## Writing launch files
Launchfiles are useful to run multiple nodes and configurations. More info on formatting on (http://wiki.ros.org/roslaunch/XML)  
ROS _launchfile_ example:

``` xml

<launch>
  <!--Launch rosbag to record video stream -->
  <arg name="topic1" default="/raspicam_node/camera_info" />
  <arg name="topic2" default="/raspicam_node/image/compressed" />
  <arg name="dir" default="/home/pi3/bagfiles/Test_06-15-2017/" />
  <!-- set max record duration -->
  <arg name="duration" default="120" />

  <node type="record" pkg="rosbag" name="recorder" output="screen" args="-o$(arg dir) --duration=$(arg duration) $(arg topic1) $(arg topic2)" >

  </node>

  <!--Launch the camera node @VGA resolution -->
  <node type="raspicam_node" pkg="raspicam_node" name="raspicam_node" output="screen">

    <param name="camera_info_url" value="package://raspicam_node/camera_info/camerav2_VGA.yaml"/>
    <param name="width" value="640"/>
    <param name="height" value="480"/>
    <param name="framerate" value="90"/>

    <param name="camera_frame_id" value="raspicam"/>

  </node>

</launch>

```
## Building (wihout cmake)

Build settings: `g++ -Wall -c "%f" -I/opt/ros/kinetic/include -L/opt/ros/kinetic/lib -Wl,-rpath,/opt/ros/kinetic/lib -lroscpp -lrosconsole -lrostime -lm -std=c++11`

## Building (with cmake)
Use catkin to generate a package:
http://wiki.ros.org/ROS/Tutorials/CreatingPackage
Tutorial:
http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29

## roscpp

- class methods as [callbacks](http://wiki.ros.org/roscpp_tutorials/Tutorials/UsingClassMethodsAsCallbacks)


## packaging ROS package (dreadfull)
This is sometimes necessary if the package has not been built for a specific system (debian jessie, etc). This requires __bloom__ (a release autotool (http://wiki.ros.org/bloom)) to release the package into upstream repository _(git)_ and generate platform specific artifacts The procedure is the following:

- download .tar archive or upstream repo to configure bloom
- download release repo
- check the tracks.yaml file for release configuration 
- git-bloom-release <ros_distro>
- push the generated local copy to git
- clone from git to the destination folder
- if the above is successful build the package!

Packages successfully built so far:
- (http://wiki.ros.org/opencv3)
