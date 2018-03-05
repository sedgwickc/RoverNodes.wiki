Drive Node
==========

Brief
-----
 - purpose: control rover movement
 - subscribes to: /rover_status, /drive_vel
 - publishes to: /drive_status
 - primary message type: geometry_msgs/Twist

Introduction
------------
The drive node provides an interface for controlling the movement of the rover. 
All movement of the rover is performed by this node. The drive node waits for 
Twist messages published to the /drive_vel topic.
