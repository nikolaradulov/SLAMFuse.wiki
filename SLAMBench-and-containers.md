This page explains the porpoise of containers within SLAMBench and how they are employed.



![slambench-arch](https://github.com/nikolaradulov/slambench/assets/62757977/822d8339-1e8b-442e-84fa-f7131d2e7e89)

# Overview

Algorithms in Slambench often require conflicting versions of libraries originally the solution to this issue involves manually switching library versions whenever running a specific algorithm, which can be quite inconvenient. To address this problem, we have been developing a new solution that leverages containers and Docker volumes. This approach allows us to present each algorithm as a plug-and-play entity. By simply mounting the appropriate volume, users can effortlessly run the container and seamlessly work with their desired algorithm.

# Architecture
The main concern lies in separating the independent components of the benchmark: 
* the algorithm under stress
* the dataset used for stress the algorithm
* the code that puts the 2 in contact and analyses the performance 

As mentioned above the desire to do so comes from the wish to 