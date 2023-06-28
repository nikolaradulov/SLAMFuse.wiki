NOTE: Created to test how good of a solution docker represents for the dependency issues of slambench.

# Main Idea

The sandbox environment contains 3 main parts:
   * a loader program that gets passed a shared library, loads it and executes a function ''mock``. This is done to replicate the way SLAMBench behaves when ran against an algorithm. 
   * A pseudo algorithm implementation ''app1.cpp``. This just implements a small function that draws a ascii figure of darth vader and outputs a message dependent on the version of the dynamic library it's meant to use. To be more clear it uses to fake libraries created to mock depedency issues seen in SMALBench. One is static one is dynamic. Both come as version 1.0 and 2.0 s.t the versions are mutually exclusive. As such if the version installed is not supported it app1.cpp will throw a compilation error for the static library and a runtime error for the dynamic one. 
   * Another pseudo alforithm using only version 2.0 of the libraries mentioned above. Same logic applies

The aim is to 2 volumes, one for each app which contain all the needed dependecies. These can then be mounted in the loader container for an easy way to run the two apps without having to deal with the hassle of dependency conficts.

