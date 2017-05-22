## Config Interface
The parameters for running an experiment can be configured using the provided user interface. Run the interface by navigating to the top level of the Core Tools repo, and run:
```
$ python gui.py
``` 
In order to configure the experiment, select the desired parameters in both panes, including the robots to be used. Then click 'SAVE' to save the chosen parameters. Make sure the file is named 'config.yaml,' and overwrite the existing config.yaml file in the top level of the Core Tools repo. Then click 'RUN' to begin running the experiment. Proceed to the next section for running the experiment.

## Running an experiment
In order to run an experiment, start the interface. Alternatively, navigate to the Core Tools folder and run the startup shell script. This will use the parameters currently saved in 'config.py'
```
$ ./run.sh
```
You will be prompted to pick the main experiment script (default is "main_tester.py"), and choose if you want a new map generated. You will then be prompted to connect to the robots you will be using. The script will automatically initiate connections to the robots specified in run.sh, but additional robots can be connected to using ssh. 

Once all robots have been connected to, and the vicon_nav.launch file run on each, you will be prompted to run the main experiment code.

**NOTE**
Currently creating a new map requires the map.py file in the map_tools directory of the Cops and Robots repository

### Options for main_tester.py
There are several options available in the default experiment code that can be changed depending on the experiment. These options can be found and changed in the config.yaml file in the top level of the Core Tools diretory.

##### Robots in use
Choose 'True' to use a robot in the 'robots_to_use' section of the config file to use that robot, or 'False' to not use that robot.

##### Goal planner
Choose your goal planner type from one of the defaults listed, or your own custom planner. *See the ["Custom planners and robots"](https://github.com/COHRINT/core_tools/wiki/Custom-Planners-and-Robots) page for more information on creating custom goal planners and robot types.

##### Frame update limit
Choose the maximum number of update frames for the experiment. An update frame consists of each robot receiving a new action from its goal planner.

##### Robot type
Choose the type of robot each robot will be. *See the ["Custom planners and robots"](https://github.com/COHRINT/core_tools/wiki/Custom-Planners-and-Robots) page for more information on creating custom goal planners and robot types.

##### Pose source
Choose the source of pose information for the robots, i.e position and orientation data. For experiments using a camera system this will be the default 'tf' (for the 'transform' data published over ROS by a VICON camera system).