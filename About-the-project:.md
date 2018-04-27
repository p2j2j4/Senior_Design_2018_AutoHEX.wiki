Our mulitrotor copter features 6 rotors (Hexacopter, plus orientation) and utilizes Navio2 as an onboard flight controller. The emlid image
running on the raspberry pi contains a ros indigo install, the rplidar_ros package from robopeak, the mavros node, and our very own custom package detect_avoid. The mavros node communicates with Arducopter via a wireless internet connection. Future work will allow for the GCS and FCU to communicate via 3DR telemetry. 

The detect_avoid package is a compilation of various sources from the internet (ranging from ros_erle_takeoff_land to ros tutorials and community forums) combined with an ambitious senior design group's creative ideas. This package has one simple goal: subscribe to the laser scan data, process this data, respond with velocity commands when an object is too close, and publish the commands on a mavros topic. Thus we will be avoiding all object that near the copter.

Version 1.4 release notes:
The package.xml file is up to date!

Our copter specs:
- 1.04 pound, original design, 3D printed frame (held together with epoxy and super-glue)
- Rpi 3 flashed with emlid's image
- Navio2 Flight Board
- APM latest version (3.4.6)
- RPLIDAR A2
- Aikon SEFM 45A ESC's using BLHeli flashed with the latest version (I dont recall the version number v6.6 maybe)
- Dys Mars brushless motors
- SBUS reciever - FRsky x4r
- Taranis Q X7 trasmitter
Added bonus: the copter flies!!
