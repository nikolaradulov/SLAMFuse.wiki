This page explains the porpoise of containers within SLAMBench and how they are employed.



![slambench-arch](https://github.com/nikolaradulov/slambench/assets/62757977/822d8339-1e8b-442e-84fa-f7131d2e7e89)

# Overview

Algorithms in Slambench often require conflicting versions of libraries originally the solution to this issue involves manually switching library versions whenever running a specific algorithm, which can be quite inconvenient. To address this problem, we have been developing a new solution that leverages containers and Docker volumes. This approach allows us to present each algorithm as a plug-and-play entity. By simply mounting the appropriate volume, users can effortlessly run the container and seamlessly work with their desired algorithm.

# Architecture
The main concern lies in separating the independent components of the benchmark: 
* the algorithm under stress
* the dataset used for stress the algorithm
* the code that puts the 2 in contact and analyses the performance 

As mentioned above,the desire to do so comes from the wish to get rid of annoying dependency issues that arrise from all these different components being developed separately. In order to successfully separate them we use docker containers and volumes. 

**Docker container** = lightweight, standalone, and executable software package that includes everything needed to run an application, including the code, runtime, system tools, libraries, and dependencies. It provides an isolated and consistent environment, ensuring that the application behaves the same regardless of the underlying infrastructure.
 
**Docker volume** = A Docker volume is a designated location for persistently storing data that can be shared between containers and the host machine. It allows data to be decoupled from the container's lifecycle, ensuring its persistence even when containers are stopped or removed.

NOTE: The following has been written at development time
We currently have under consideration 2 possible architectures for the system. The difference lies in the way dataset volumes are created. 
Version 1:
  
![diagram](https://github.com/nikolaradulov/slambench/assets/62757977/ee57c997-a4fe-41cd-b5a5-7665f2804ad0)

<br>
Version 2
![diagramv2](https://github.com/nikolaradulov/slambench/assets/62757977/f97d84df-5775-4c43-953f-39c48a8521c4)

