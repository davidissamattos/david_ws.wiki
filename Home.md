# Testing self-experimentation

This repository is a collection of packages for ROS. It is still under development.
The objective of this repository is to test an architecture for self-experimenting in robotics and autonomous systems. For testing this architecture, I took a problem from HRI in proxemic.
**This is not a final product and it does not have any warranty or support**

## What is self-experimenting?

## What is proxemic distance?

## What is ROS?

## Setup
Research environment and setup
System:
* Turtlebot 2 from Yujn Robotics
* ROS Indigo full installation in both computers
* Linux 14.04 LTS running on a Lenovo laptop
   - 8 GB
* VM Linux 14.04 LTS running on a Mac computer
   - macOS Sierra 10.12 
   - 2.7 GHz Intel Core i5
   - 8 GB 1867 MHz DDR3
   - Virtual Machine: Parallels 12

Some requirements for the installation of the whole system
* Turtlebot complete installation http://wiki.ros.org/Robots/TurtleBot
* Pocketsphinx package with its dependencies http://wiki.ros.org/pocketsphinx
   - I also had to run: `sudo apt-get install gstreamer0.10-gconf` 
* Python 2.7.x
   - Pip tools
   - Numpy, scipy, scikit-learn (for Machine Learning algorithms)
       - To install scikit-learn:

     `sudo apt-get install libatlas-base-dev gfortran build-essential gfortran libatlas-base-dev python-pip python-dev python-numpy python-scipy`

     `sudo pip install --upgrade pip`
     
     `sudo pip install -U scikit-learn`

   - OpenCV libraries (should be installed with the full turtlebot installation but it is nice to check)
   

Known issues:
* The gazebo simulator for the virtual machine does not work properly
* The lenovo computer internal microphone is really bad
