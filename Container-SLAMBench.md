**WARNING: as the system is in development, changes occur more frequently than we update the docker hub image. As such we recommand using the alternative intructions.**
# Dependencies
We have tried to make our latest version of slambench as portable as possible. Currently it's been tested with Ubuntu 20.04 and on Windows 10 using WSL2. It should work on any Linux distribution at least in command line interface mode, and on WSL1 again in command line interface only. Before using the tool 
**Docker** needs to be installed on the host machine. See installation instructions [here](https://docs.docker.com/engine/install/). For windows we recommend Docker Desktop. 

# Installation
The tool requires no installation per say. All you need is get the image and the associated Volumes. For the volumes see [Demos](https://github.com/nikolaradulov/slambench/wiki/Demos) and [Volume for Algorithm](https://github.com/nikolaradulov/slambench/wiki/Volume-for-Algorithm) 
The image can either be downloaded from Docker Hub or manually built. The **starter.py** script can handle this for you by simply executing:
`python3 starter.py install`. 
It will first try to download the image and if that fails it will build it from scratch. If the script is not run from within the _slambench_ folder it will clone it in the location it was run from in order to build the image. For more information on starter.py see: [Demos](https://github.com/nikolaradulov/slambench/wiki/Demos)

# Alternative instructions:
* The image can simply be downloaded by executing: `docker pull slambench/main`
* The image can be built by doing (recommended, but takes longer): 
  1. `git clone --branch SLAMBench-conteinarisation https://github.com/nikolaradulov/slambench.git`
  2. `cd ./slambench`
  3. `docker build . -t slambench/main`

**starter.py is there mainly to set the right variables for using the gui from within the container**