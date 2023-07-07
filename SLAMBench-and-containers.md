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


Version 2
![diagramv2](https://github.com/nikolaradulov/slambench/assets/62757977/f97d84df-5775-4c43-953f-39c48a8521c4)

**06/07/2023**: 
Currently slambench allows for multiple algorithms to be loaded at the same time in order to ease the comparison between algorithms. The models proposed above assume that the algorithm volumes contain the dependencies needed and that on execution inside the benchmark these are loaded inside the main container for execution. In order for this model to work the solution would be to have each volume mounted into a separate location within the main container, with the algorithms only searching for dependencies within their volumes. 
* To ensure this the folder structure and the code of the algorithms needs to be modified such that the directory structure within each volume mirrors the required structure for the algorithm to find its dependencies.

An easier solution might be to have the algorithms running on independent instances of the main container that communicate together to a visualizer tool in order to enable comparison between algorithms. 
* Most separation
* Easier to add algorithms in the future
* Tougher solution to implement

![architecture v2-2](https://github.com/nikolaradulov/slambench/assets/62757977/66d7f848-50ff-422a-8217-d8a283044036)




Another idea would be to have independent containers with unique images for each algorithm, the image being essentially a SLAMBench build with the dependencies for a specific algorithm, with the same algorithm always being loaded. 
* Easy to implement 
* should use more storage ( significant?)
* Might be harder for users to add new algorithms ( might is the important word. I believe it can be automated however)
![architecture v3](https://github.com/nikolaradulov/slambench/assets/62757977/ca5b1e74-5e4f-423c-8b58-82ef9a848356)
