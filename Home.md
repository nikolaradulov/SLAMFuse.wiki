
![slambench-pipeline](https://github.com/nikolaradulov/slambench/assets/62757977/5f040e1f-7a7c-41e8-8971-20566ed8b31c)

**NOTE: in ubuntu run everything with sudo**

**SLAMBench** is a framework that supports a wide range of sensors and datasets, allowing the evaluation of SLAM systems using qualitative and quantitative metrics, with plug-and-play algorithm support. The current iteration, SLAMBench4.0 adds lidar support and introduces container approach
for SLAMBench, and contribute container implementations of the previously supported SLAM systems. For more details on Lidar support see [this page](https://github.com/nikolaradulov/slambench/wiki/Lidar-support). For more details on the benefits of containers please check out [this page](https://github.com/nikolaradulov/slambench/wiki/SLAMBench-and-containers)

SLAMBench can be either used with Docker containers or natively on the host device. For Container installation please see the instructions [here](https://github.com/nikolaradulov/slambench/wiki/Container-SLAMBench). An example of using the container version of SLAMBench is [here](https://github.com/nikolaradulov/slambench/wiki/Demos). **NOTE: algorithms utilizing cuda do not currently have container versions**

To use SLAMBench without docker have a lookTo use SLAMBench without docker have a look [here](https://github.com/nikolaradulov/slambench/wiki/SLAMBench)

Compared with other benchmark tools [16][14][21][22],
SLAMBench offers full control over the algorithm’s execution flow. It precisely calculates metrics for each frame and detects frames with significant relative pose errors (RPE). Furthermore, SLAMBench offers the capability to restart the algorithm from these pinpointed frames andincorporates an interface for the extraction and visualization of internal algorithmic processes. The last section on [this page](https://github.com/nikolaradulov/slambench/wiki/SLAMBench) contains instructions on visualisation.