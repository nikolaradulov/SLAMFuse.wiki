NOTE: this page might be removed/changed in the future. Used for notes in exploring the code base

In order to be able to run a dataset with an algorithm in SLAMBench the datasets need to be packed in _.slam_ files. To this end the dataset-generator is used. The code for it can be found at /slambench/framework/dataset-tools/dataset-generator.cpp:
* It uses specified readers for each dataset in turn. These ca be found in /slambench/framework/dataset-tools/include with thir respective implementations in /slambench/framework/dataset-tools
* 
