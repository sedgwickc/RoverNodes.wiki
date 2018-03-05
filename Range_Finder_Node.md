Range_finder Node
=================

Brief
-----
 - Purpose: publish ranger finder data continuously
 - subcribes to: /rover_status
 - publishes to: /range_finder
 - primary message type: sensor_msgs/LaserScan

Introduction
------------
The ranger_finder node is a simple node that manages the laser range finder. The
laser range finder is mounted to a servo on the front of the rover. The servo
sweeps 180 degrees covering the environment in front of the rover. At each
degree, range data is captured and published to the /range_finder topic. The
specific laser range finder being used at the moment is the LidarLite v2. 
