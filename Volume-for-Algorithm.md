# Populate volume using container of algorithm
For each algorithm, we create a container that can install all dependencies of algorithm. With dependencies, unbuild SLAMBench, and source code of algorithm, we are also able to generate a static library (.a file) for algorithm. This library, `algorithm.a`, can then be used to generated dynamic library for algorithm `algorithm.so` with the help of `libslambench-c-wrapper.a`, just make sure that common libraries that are linked to `algorithm.a` should also linked to `algorithm.so`

Dependencies are installed in `/deps/[algorithm_name]/` and `algorithm.a` is in `/deps/[algorithm_name]/lib`. These will then be mounted into a volume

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