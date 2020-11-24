# Context
The experiments made to assess the model replicate a team of Unmanned Aerial Vehicles (UAVs) performing a reconnaissance mission. The mission is composed of a set of independent tasks, represented by distinct locations randomly positioned on the map. The team needs to acquire aerial images of these locations using the most suitable sensors onboard in order to complete the mission. There is no collaboration among the members during a task execution, i.e., each task is performed by only one member.

# Tasks
Each task can be classified across 5 different types identified as 0, 1, 2, 3, and 4. The tasks selection at the beginning of the simulation is randomly done. Each type of task demands a distinct amount of ticks to be performed as listed bellow.

| Task Type | Tick Cost |
|:-------------:|:---:|
|       0       | 90 |
|       1       | 100 |
|       2       | 110 |
|       3       | 120 |
|       4       | 130 |

# Members
The team of UAVs is being simulated by a group of Dynamic Software Product Lines. This aspect allows the members to dynamically switch sensors accordingly to which task the member is executing. Moreover, the members possess an amount of fuel, mandatory to move around the map.

Each member of the team plays a set of roles described in the paperwork.

At the beginning of the simulation, it is randomly chosen the DSPL for each of the members, i.e., the set of sensors onboard. Also, the set of roles is randomly chosen for each member. Furthermore, the simulator does not allow the members to get an amount of fuel that is insufficient to reach the mission deadline.

## Sensors
In the simulation, 5 types of onboard sensors are available. Each sensor is capable of executing a certain set of tasks with a range of percentages of execution quality. Also, it exists one and only one sensor capable of accomplishing one type of task with maximum quality. The table below shows the default quality matrix used.

| Sensor / Task |  0  |  1  |  2  |  3  |  4  |
|:-------------:|:---:|:---:|:---:|:---:|:---:|
|       A       | 1.0 | 0.5 | 0.3 | 0.0 | 0.0 |
|       B       | 0.0 | 1.0 | 0.8 | 0.0 | 0.0 |
|       C       | 0.0 | 0.5 | 1.0 | 0.2 | 0.0 |
|       D       | 0.5 | 0.0 | 0.0 | 1.0 | 0.0 |
|       E       | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 |

## Roles
Below, we present in this subsection a brief description of implemented roles. To understand more deeply the roles is recommended to read the paperwork.

- Task Performer: execute tasks during the simulation;
- Task Allocator: allocate and distribute tasks to task performs;
- C2 Approach Manager: determine the more suitable C2 Approach to execute the mission.

# Token
The communication among members was implemented using a token-based communication system, inspired by the [following research](https://www.researchgate.net/publication/324042502_Solving_task_allocation_problem_in_multi_Unmanned_Aerial_Vehicles_systems_using_Swarm_intelligence). This token carries out useful information, such as a list of available tasks, a list of allocations (list of pairs mapping task performer to task), and control variables. The token distribution depends upon the current topology of the team and access to information varies with the roles each member play.

# Dynamic Changes
In the latest version of the simulation, three possible dynamic events are available: 

- Member Drop: one randomly chosen member is slaughtered during operation;
- Environment Change: it decreases the quality of all existent sensors of a randomly chosen type;
- Sensor Failure: it annuls one randomly chosen sensor of a randomly chosen member.

# C2 Approach
In every tick of execution, the team is organized in some C2 Approach, i.e., the structure of communication, distribution of information, and decision rights. There are 5 possibles C2 Approaches:

- Conflicted;
- Deconflicted;
- Coordinated;
- Collaborative;
- Edge.

More details about these organizations are presented in the paperwork.

# Observations
- All the parameters, including randomly generated ones, are related to the scenario seed. Hence, executions that use the same seed sets the scenario up with the same parameters.



