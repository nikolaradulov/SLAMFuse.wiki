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
./algorithm-vol.sh orbslam3
```
if you do not have slambench container, then create a directory `/deps/` at root
```
sudo docker cp orbslam3:/deps/orbslam3/ /deps/orbslam3/
```
```
cd /path/to/slambench/
```
```
./build/bin/slambench -i ./datasets/ICL_NUIM/living_room_traj2_loop.slam -load /deps/orbslam3/lib/liborbslam3-original-library.so --gui true
```
use `docker rm orbslam3` `docker rmi orbslam3-deps` `docker volume rm orbslam3-vol` `docker system prune` to clean the memory.

# Full Procedures: Docker for Algorithms ONLY
```
git clone --branch algorithm_volume https://github.com/nikolaradulov/slambench.git slambench
```
```
cd slambench && make eigen3 && make flann && make pangolin && make pcl && make slambench
```
```
make datasets/ICL_NUIM/living_room_traj2_loop.slam
```
```
cd /path/to/slambench/script
```
```
./alg_volume.sh orbslam3
```
now, you have IMAGE: orbslam3-deps, CONTAINER: orbslam3, VOLUME: orbslam3-vol
```
sudo docker cp orbslam3:/deps/orbslam3/ /deps/orbslam3/
```
You can mont the volume `orbslam3-vol` into your host machine, but `docker cp` is the easiest way, and everything you need for algorithm is in `/deps/orbslam3/`
```
cd /path/to/slambench
```
```
./build/bin/slambench -i ./datasets/ICL_NUIM/living_room_traj2_loop.slam -load /deps/orbslam3/lib/liborbslam3-original-library.so --gui true
```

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