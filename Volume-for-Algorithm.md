# Populate volume using container of algorithm
The volume of algorithm is everything inside `/deps/[algorithm-name]/`, it contains all the dependencies of algorithm. 

`lib` directory: all libraries of algorithm, include the _final algorithm library_ that will be run on SLAMBench (ie. `liborbslam3-original-library.so`).

# Procedures
**use ORB-SLAM3 as example**

```
cd /path/to/dockerfile
```
```
docker build -t orbslam3-deps .
```
```
docker run -d \
   --name=orbslam3\
   --mount source=orbslam3-vol,destination=/deps/orbslam3\
   orbslam3-deps
```
Use script:
```
cd path/to/slambench/script
```
```
./alg_volume.sh orbslam3
```
# Source code of related algorithms
All of these are modified to used by corresponding dockerfile, using `cmake ..` and `make` independently won't work. For example, I comment out the `find_package(Eigen3)`, and specify `EIGEN3_INCLUDE_DIR` explicitly using `-DEIGEN3_INCLUDE_DIR=/path/to/.../` because all deps of the algorithm are installed at particular location.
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