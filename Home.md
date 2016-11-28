# Testing self-experimentation

This repository is a collection of packages for ROS. It is still under development.
The objective of this repository is to test an architecture for self-experimenting in robotics and autonomous systems. For testing this architecture, I took a problem from HRI in proxemic.
**This is not a final product and it does not have any warranty or support**

## What is self-experimenting?

## What is proxemic distance?

## What is ROS?

## Setup
Research environment and setup
### System:
* Turtlebot 2 from Yujn Robotics
* ROS Indigo full installation in both computers
* Linux 14.04 LTS running on a Lenovo laptop
   - 8 GB
* VM Linux 14.04 LTS running on a Mac computer
   - macOS Sierra 10.12 
   - 2.7 GHz Intel Core i5
   - 8 GB 1867 MHz DDR3
   - Virtual Machine: Parallels 12

### Installation
Some requirements for the installation of the whole system
* Turtlebot complete installation. See the following websites
   - http://wiki.ros.org/Robots/TurtleBot
   - http://learn.turtlebot.com/
* Pocketsphinx package with its dependencies. Some important links:
   - http://wiki.ros.org/pocketsphinx
   - http://jokla.me/robotics/speech-recognition-ros/
   - http://wiki.ros.org/pocketsphinx
   - http://www.speech.cs.cmu.edu/tools/lmtool.html
   - I also had to run: `sudo apt-get install gstreamer0.10-gconf` 
* Python 2.7.x
   - Pip tools
   - Numpy, scipy, scikit-learn (for Machine Learning algorithms)
       - To install scikit-learn:

     `sudo apt-get install libatlas-base-dev gfortran build-essential gfortran libatlas-base-dev python-pip python-dev python-numpy python-scipy`

     `sudo pip install --upgrade pip`
     
     `sudo pip install -U scikit-learn`

   - OpenCV libraries (should be installed with the full turtlebot installation but it is nice to check)
  
   - web.py `sudo pip install web.py`. This is used for the jsonserver.py node. This node publishes JSON messages consumed a visualizer interface. Alternatives: rosbridge and rosjs (probably the best choice).ss

### Some additional configuration steps

Configure the .bashrc file. This step is well described in the turtlebot wiki, but I am listing just for completeness

Sourcing ROS setup and you catking workspace.

`source /opt/ros/indigo/setup.bash`

`source ~/david_ws/devel/setup.bash`

If you are using everything on the same computer (Simulation)`

`export ROS_MASTER_URI=http://localhost:11311`

`export ROS_HOSTNAME=localhost`

`export TURTLEBOT_3D_SENSOR=kinect`

For one basestation and one computer. Also configure your router to assign reserved dhcp ips to all computers involved

`export ROS_MASTER_URI=http://192.168.1.147:11311`

`export ROS_HOSTNAME=192.168.1.171`

`export TURTLEBOT_3D_SENSOR=asus_xtion_pro`

Maps. This is the map path:

`export TURTLEBOT_MAP_FILE=~/david_ws/src/tb_self_experimentation/misc/maps/jupiter_room457.yaml`

# Known issues:
* The gazebo simulator for the virtual machine does not work properly
* The lenovo computer internal microphone is really bad
