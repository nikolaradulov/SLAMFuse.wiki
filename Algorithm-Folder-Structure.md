We wish to facilitate the introduction of new algorithms into SLAMBench, both by users and as part of the future developmental process. To do so we wish to automate as much as possible the creation of volumes. 

### Main Idea

We impose a folder structure to all the algorithms to be introduced, such that it allows us to easily generate a Dockerfile for the container needed to build the volume. At the time of writing the folder should have the following structure: 
```
├── name_of_the algorithm 
│   ├── src
│   ├── CMakeLists.txt
│   ├── dependency.txt
│   ├── libraries
│   |   ├── library 1
│   |   ├── library 2     
```

The main folder should have the name of the algorithm to be added. This is the folder that will be passed as an argument to the generator script. Inside the main folder there is a _src_ folder, containing the source code of the algorithm. The folder should also contain a _CMakeLists.txt_ file so that cmake can be used for building it.  

Building the container that allows us to populate the volume requires all the necessary dependencies to be installed onto the ubuntu 20.04 image the container is made from. As such all the dependencies must be specifies in the dependency.txt, of the following form:
```
DEFAULT: 
library_1=version
library_2=version

CUSTOM:
library_3
```
All the libraries in in the DEFAULT version will be installed using the default package manager from ubuntu 20.04. If the specified version is not found the script will search for it in the _libraries_ folder. If it is not found there or the installation fails it will install the version available via the package manager. 

All the libraries in the CUSTOM version must be provided within the _libraries_ folder. Each should be distributed in a folder with the name specified in dependencies.txt, and be installable via cmake. 