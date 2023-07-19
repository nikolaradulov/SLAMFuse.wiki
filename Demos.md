# Running loading algorithms and datasets within containers
NOTE: This article might be subject to further revisions

We assume that all the dependencies needed are installed and that the main container is present on the host machine. For this refer back to [Installation Guide](https://github.com/nikolaradulov/slambench/wiki/Container-SLAMBench-for-WSL).

## Creating dataset volumes 

Slambench can't use datasets out of the box but luckily  tools have been provided to make life easier, in order for you to prepare the datasets you wish in the required format.
### Existing datasets 
We introduce out of the box support for the following datasets: 
* OpenLORIS [Shi et al, ICRA'20]: Lifelong SLAM dataset
* Bonn Dynamic [Palazollo et al. IROS'19]: Dynamic scene dataset
* UZH-FPV [Delmerico et al. ICRA'19]: Drone racing dataset
* ETH Illumination [Park et al, ICRA'17]: Illumination changes dataset
* VolumeDeform [Innmann et al, ECCV'16]: Non-rigid reconstruction
* EuRoC MAV [Burri et al, IJRR'16]: Micro Aerial Vehicle dataset
* ICL-NUIM [Handa et al, ICRA'14]: Synthetic dataset
* TUM RGB-D [Sturm et al, IROS'12]: A standard SLAM benchmark

In order 