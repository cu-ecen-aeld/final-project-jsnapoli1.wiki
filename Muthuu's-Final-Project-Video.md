# Overview
This page provide's an overview of Muthuu SVS contributions to the AESD Final Project

# Video Outline
See [final project demo video](https://drive.google.com/file/d/1LkTgy0mhxgTDtFLidpms9lQFVmwJNGL4/view?usp=sharing)

The video demonstrates:
* Required items for the PageSpeak system
* Proper setup of camera with respect to content
* Operation of the system
* Press button
* See green light on camera
* wait a few moments and hear audio of page read

# Challenges
My most difficult challenge when implementing this project were:

* Rescoping sprint issues when tasks became too difficult and required a pivot
* developing for different architectures between the rpi5 and rpi3 between each group member made it hard for replicating bugs like the camera test not compiling 
* Original project proposed using espeak-ng, however, it required a unique yocto recipe to include it
vs espeak which had existing support in meta-oe
...
# Lessons Learned
The most important topics I learned from this project were:

* Scoping sprint issues properly, or after discovering an blocker, pivot and create sub issues to accomplish the goal.
* Using the log files for yocto effectively in debugging. Isolate the problem by building the individual recipes till success.
...