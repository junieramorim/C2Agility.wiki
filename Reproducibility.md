# Goal
The simulation was performed in batch mode using the _Repast_ tool, saving the results into files. Here, we provide more details on how to reproduce the experiment.

# Files Organization

- [batch_params.xml](https://github.com/junieramorim/C2Agility/blob/main/source/repast-workspace/batch/batch_params.xml) - In this file, the parameters to execute the simulation in batch mode are located. It is important to set a _seed_ for each scenario/trial whose results will be compared.

- [batch_configuration.properties](https://github.com/junieramorim/C2Agility/blob/main/source/repast-workspace/batch/batch_configuration.properties) - In this file, the output files are presented. It is important to highlight that the generation of these files depends upon the **local path** directory file organization.

- [input](https://github.com/junieramorim/C2Agility/blob/main/source/repast-workspace/input) - In this file, the input data to perform the simulation is located. This file is a CSV-like file, and is organized as follows:
    - ID - Identifier of the scenario;
    - Members - Quantity of members in the scenario;
    - Tasks - Quantity of tasks in the scenario;
    - Actions - Sequence of events (context changes) that will happen during the simulation, separated by **;**.

# Observations

- The interval between events contained in the [input](https://github.com/junieramorim/C2Agility/blob/main/source/repast-workspace/input) file is randomly chosen. This interval cannot be higher than the division of the total amount of ticks and the quantity of actions in each scenario.

- The seed value is limited in the interval _[2500, 916169]_ with steps of _1831_. These values were determined empirically.

- The batch execution occurs for each scenario, i.e., all the 500 executions were performed in batch mode for each scenario. The total number of executions is calculated by the multiplication of the number of scenarios and the total amount of actions methods (more details in the paperwork).

- It is **mandatory** to change the number of total hosts to execute the simulation from **2 (or other value)** to **1**. The reason for that is the lack of organization of the output files when executing in multiple hosts. The results are analyzed considering the organization provided by the execution of a singular host. We present reference images to illustrate this observation.

| ![Image of Batch Reference Startup Menu](https://github.com/junieramorim/C2Agility/blob/main/batch_execution1.png) | 
|:--:|
| *Reference Image of Batch Execution Startup Menu* |

| ![Image of Host Configuration in Batch Execution Menu](https://github.com/junieramorim/C2Agility/blob/main/batch_execution2.png) | 
|:--:|
| *Reference Image of Hosts Configuration in Batch Execution* |

