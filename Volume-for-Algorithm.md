# Populate volume using container of algorithm
In the volume of algorithm are everything inside `/deps/[algorithm-name]/`, it contains all the dependencies of algorithm. 

1. `lib` directory: all libraries of algorithm, include the _final algorithm library_ will be run on SLAMBench (ie. `liborbslam3-original-library.so`).
2. `wrapper` directory: contains `libslambench-c-wrapper.a` and `null.cpp` which are used to generate dynamic library of algorithm. 
3. `libpath.txt`: contains the command `export LD_LIBRARY_PATH=...` which are needed to declare the path to all dynamic libraries that are linked to _final algorithm library_ before run it.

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