<!-- ============================================================================================================== -->
# 1 Prerequisites
## 1.1 Recommended System:
* Linux distribution
* [Windows WSL2](https://github.com/nikolaradulov/slambench/wiki/SLAMBench:-Windows-WSL2)

## 1.2 Docker
Install [Docker Engine](https://docs.docker.com/engine/install/) <br>
If you are using Windows10 WSL2, you can either install [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) or run following command:
```
$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh
$ sudo service docker start
```
<!-- ============================================================================================================== -->
# 2 Generate Algorithm Volume
```
$ git clone https://github.com/nikolaradulov/slambench.git slambench
$ cd ./slambench/scripts
$ ./algorithm-sh [algorithm name]
```
Replace [algorithm name] by `kfusion`, `lsdslam`, `orbslam2`, `orbslam3`, `openvins`, `aloam`, `legoloam`
<br>
Now you have 
* **Docker IMAGE:** [algorithm name]-deps
* **Docker CONTAINER:** [algorithm name]
* **Docker VOLUME:** [algorithm name]-vol