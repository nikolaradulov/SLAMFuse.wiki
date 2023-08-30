<!-- ==================================================Prerequisites============================================================ -->
# 1. Prerequisites
## 1.1 Recommended System:
* Linux distribution.
* [Windows WSL2](https://github.com/nikolaradulov/slambench/wiki/SLAMBench:-Windows-WSL2).  # NEED TO CHANGE THE LINK IF MOVES TO PAMELA-PROJECT

## 1.2 Docker
Install [Docker Engine](https://docs.docker.com/engine/install/). <br>
If you are using Windows10 WSL2, you can EITHER install [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) OR run following command:
```
$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh
$ sudo service docker start
$ sudo chmod 777 /var/run/docker.sock
```


<!-- ==============================================Algorithm Volume========================================================= -->
# 2. Generate Algorithm Volume
```
$ sudo apt-get install git
$ git clone https://github.com/nikolaradulov/slambench.git slambench # NEED TO CHANGE THE LINK IF MOVES TO PAMELA-PROJECT
$ cd ./slambench/scripts
$ ./algorithm-vol.sh [algorithm name]
```
Replace [algorithm name] by `kfusion`, `lsdslam`, `orbslam2`, `orbslam3`, `openvins`, `aloam`, `legoloam`.
<br>
Now you have: 
* **Docker IMAGE:** [algorithm name]-img
* **Docker CONTAINER:** [algorithm name]
* **Docker VOLUME:** [algorithm name]-vol

The `[algorithm name]-vol` contains all the necessary components for  evaluating algorithm on SLAMBench.

<!-- ==============================================Build SLAMBench without Docker (OPTIONAL)========================================================= -->
# 3. Build SLAMBench without Docker (OPTIONAL) 
**If you are using Ubuntu-20.04**, you can skip the process of building **SLAMBench Container** and **Dataset Volume**, and build SLAMBench on your host machine instead.

## 3.1 Build SLAMBench
```
$ sudo apt-get -y install libvtk6.3 libvtk6-dev unzip libflann-dev wget mercurial git gcc g++ cmake python-numpy freeglut3 freeglut3-dev libglew-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev libxmu-dev libxi-dev libboost-all-dev cvs libgoogle-glog-dev libatlas-base-dev gfortran gtk2.0 libgtk2.0-dev libyaml-dev build-essential libyaml-cpp-dev
$ cd /path/to/slambench
$ make eigen3
$ make flann
$ make pangolin
$ make pcl
$ make opencv
$ make slambench
```
## 3.2 Build Dataset
```
$ make ./datasets/KITTI/2011_09_30_drive_0027/2011_09_30_drive_0027_sync.slam
```
## 3.3 Copy Dependencies and Libraries
```
$ sudo mkdir /deps
$ sudo docker cp [algorithm name]:/deps/[algorithm name]/ /deps/[algorithm name]/
```
The first `[algorithm name]` specifies the container name. <br>
The last `/deps/[algorithm name]/` specifies the destination of copy, you can replace it with you customized path. <br>
After these instructions, you will have:
```
├── deps
│   ├── [algorithm name]
│   |   ├── wrapper
│   |   ├── lib      # this directory contains libraries of the algorithm that are needed by SLAMBench (ie. liblegoloam-original-library.so)
│   |   ├── [dep 1]
│   |   ├── [dep 2]
```
**Hints:** 
* **Do not copy the deps to other directories**, otherwise some files cannot be found at runtime. <br>
* If Docker images takes too much memory, use `docker rm [algorithm name]`, `docker volume rm [algorithm name]`, `docker rmi [algorithm name]-img` and `docker system prune` to free memory.

## 3.4 Modify configuration file (OPTIONAL)
For some algorithms, like `aloam` and `legoloam`, you will have extra `configs` directory which contains `configs.yaml`. It allows user to customize the configuration for different dataset without re-compile the algorithm. To modify it:
```
$ sudo nano /deps/[algorithm name]/configs/configs.yaml
```
Use **Ctrl + O** then **Enter** to save the file. Use **Ctrl + X** to exit Nano.

## 3.5 Run the algorithm
```
$ ./build/bin/slambench -i ./datasets/KITTI/2011_09_30_drive_0027/2011_09_30_drive_0027_sync.slam -load /deps/legoloam/lib/liblegoloam-original-library.so --gui true
```
Add `-h` or `--help` to list parameters, for example, you can use `-configs` or `--configuration` to specify the path to your own configuration file in A-LOAM and LeGO-LOAM.

<!-- ==============================================Visualization========================================================= -->
# Visualize Experiment Results
## Save results
To save the result you would need `--log-file [filename]` and `--save-groundtruth [filename]` , for exmaple, `--log-file ./results/log_files/LeGO-LOAM_KITTI_07.txt --save-groundtruth ./results/groundtruth/KITTI_07.txt`, you need a `_` in the log filename, as the string before the first `_` will be used as a label in visualization.
```
$ ./build/bin/slambench -i ./datasets/KITTI/2011_09_30_drive_0027/2011_09_30_drive_0027_sync.slam -load /deps/legoloam/lib/liblegoloam-original-library.so --gui true --log-file ./results/log_files/LeGO-LOAM_KITTI_07.txt --save-groundtruth ./results/groundtruth/KITTI_07.txt
```
## Visualize results
```
$ sudo apt-get install python3-pip
$ pip install matplotlib
$ pip install scipy
$ python3 ./scripts/visualize.py -gt ./results/groundtruth/KITTI_07.txt -a ./results/log_files/LeGO-LOAM_KITTI_07.txt ./results/log_files/A-LOAM_KITTI_07.txt -o ./results/exp1/ -plt
```
`-gt`: specify the file of groundtruth you saved **(optional)** <br>
`-a`: specify log files of algorithms **(required)** <br>
`-o`: specify output folder **(required if `-plt` is not enabled)** <br>
`-plt`: plot the figure or not **(required if `-o` is not enabled)** <br>

