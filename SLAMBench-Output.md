In SLAMBench each algorithm has it's specific outputs, which are set in the **sb_init_slam_system** function. It's mandatory for a algorithm to have the pose output set, and it should be the main output. Each output should be registered with an OutputManager in order to be displayed by the SLAMBench app. 

When Pangolin is run to create the GUI, 