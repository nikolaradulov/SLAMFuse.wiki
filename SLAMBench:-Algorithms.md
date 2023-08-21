# Write Dockerfile for Algorithms
# Source code of related algorithms
All of these are modified in order to be used by corresponding dockerfile, you CANNOT complie them using normal `cmake ..` and `make`. For example, I comment out the `find_package(Eigen3)`, and specify `EIGEN3_INCLUDE_DIR` explicitly using `-DEIGEN3_INCLUDE_DIR=/path/to/.../` because all deps of the algorithm are installed at particular location.
<br><br>
LSD-SLAM
```
git clone --branch cpp https://github.com/yuhaozhang7/lsd_slam.git lsdslam
```
KFusion
```
git clone --branch update-master https://github.com/yuhaozhang7/kfusion.git kfusion
```
ORB-SLAM2
```
git clone --branch update-master https://github.com/yuhaozhang7/ORB_SLAM2.git orbslam2
```
ORB-SLAM3
```
git clone --branch master https://github.com/yuhaozhang7/ORB_SLAM3.git orbslam3
```
Open-VINS
```
git clone --branch rpng-master https://github.com/yuhaozhang7/open_vins.git openvins
```
A-LOAM
```
git clone --branch slambench https://github.com/yuhaozhang7/oh_my_loam.git aloam
```
LeGO-LOAM
```
git clone --branch slambench https://github.com/yuhaozhang7/LeGO-LOAM.git legoloam
```