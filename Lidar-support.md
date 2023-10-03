LiDAR-based SLAM utilizes LiDAR sensors, which is a highly accurate device that uses laser pulses to measure distances to nearby objects, to construct a 3D map of the surrounding environment. LiDAR sensors’ ability to provide detailed and precise spatial information makes them an essential tool in the development and implementation of state-of-the-art SLAM systems. The lidar algorithms introduced into SLAMBench4.0 are:

* A-LOAM
* Fast-LOAM
* LeGO-LOAM
* KISS-ICP C++

Several datasets supporting Lidar have been added:
* KITTI
* Newer College
* DARPA Subterranean Challenge
* NSH indoor and outdoor

For compatibility with SLAMBench, all datasets are transformed into a single SLAMFile, composed of numerous
SLAMFrames. Specifically for a LiDAR frame, the sensor
attribute in a SLAMFrame includes the calibration intrinsics
and extrinsics of the LiDAR sensor, while the Data pointer
points to the raw LiDAR data corresponding to a specific
timestamp. Frames from other sensors are structured similarly but differ in the data format, intrinsic, and extrinsic.
These SLAMFrames will then be passed to the algorithm
based on their timestamps as input data via SLAMBench
API.