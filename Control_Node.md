MissionPlanner
==============

Introduction
------------
The mission_planner node is repsonsible for the following tasks:
 - reacting to sensor data
 - determining rover moevements
 - reacting to power status
 - reacting to commands from base station

The mission_planner node monitors sensor data from the navigation and sensor
nodes and will react to environmental changes as they come up using
behaviours defined in the mission_planner class. The mission_planner node also
supports the completion of defined missions received from the base station.

