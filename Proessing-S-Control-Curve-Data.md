# Setting up the data

1. Download the folder of data you want to analyze from the `Flippybots/Data` folder on the Drive. [Link here.](https://drive.google.com/drive/u/0/folders/12ZVLtYsPnx_OkUTg5tY4E4eDKTdY_p5C). 
2. Unzip the folder and look for a sub-folder with a name in a similar format to `sweep_k_<lowest k value>_to_<highest k value>_offset_<lowest offset>_to_<highest offset>`. This folder contains all of the results for each individual experiment.

# Generating plots
1. Setup the repo. Note that since all data processing happens in python, you don't need to build the simulator. Just setup the python libraries. [Instructions here.](https://github.com/melindamalley/ArmyAntSim/wiki/Installation)
2. Run `python <path_to_your_ArmyAntSim>/process_data/process_s_curve.py <path-to-sweep-directory-from-earlier>`. You can use an optional argument `-m <metric_name>` to plot a specific graph. To plot just the comparison between center-of-mass and center-of-bounding-box, either type `-m cob-com` or `-m com-cob`. 