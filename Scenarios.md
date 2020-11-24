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
The UAVs are implemented in the simulator as Dynamic Software Product Lines (DSPL). This aspect allows the members to dynamically configure themselves according to information obtained from the environment and from their own systems. It enables the members to switch sensors accordingly to the tasks allocated. The activation or deactivation of features onboard occur autonomously in runtime. 

However, these runtime reconfigurations are limited by two elements: the member's fuel, and the mission's deadline. The fuel defines the members' autonomy and it includes the movement to the task to be executed. In turn, the time limit to perform the mission, in ticks, defines the system execution time slice.

Each member of the team plays a set of 1, 2 or 3 roles randomly chosen and described in the paperwork. Furthermore, the team of members operates an initial C2 Approach pre-selected as De-Conflicted. Such a C2 Approach is implemented as a network with ring topology.

The members are created, at the beginning, with a random feature model that defines different ser of sensors onboard. When the fuel finishes or the sensors have issues, the member gets unavailable to perform any task and such occurrence defines a dynamic context.


## Sensors
In the simulation, 5 types of onboard sensors are available. Each sensor has a compatibility level to a type of task represented by a quality value in percentage. Sensors whose quality to perform a certain type of task is 0, means that it is not capable of performing it. In turn, quality 1 indicates a sensor completely compatible with that type of task.

The table below shows the default quality matrix used.

| Sensor / Task |  0  |  1  |  2  |  3  |  4  |
|:-------------:|:---:|:---:|:---:|:---:|:---:|
|       A       | 1.0 | 0.5 | 0.3 | 0.0 | 0.0 |
|       B       | 0.0 | 1.0 | 0.8 | 0.0 | 0.0 |
|       C       | 0.0 | 0.5 | 1.0 | 0.2 | 0.0 |
|       D       | 0.5 | 0.0 | 0.0 | 1.0 | 0.0 |
|       E       | 0.0 | 0.0 | 0.0 | 0.0 | 1.0 |

These sensors are features within the members' Feature Model, that guides their implementation.


## Roles
Below, we present in this subsection a brief description of implemented roles. More details about them can be found in the paperwork.

- Task Performer: execute tasks during the simulation;
- Task Allocator: allocate and distribute tasks to task performs;
- C2 Approach Manager: determine the more suitable C2 Approach to execute the mission.

Each member can perform one, two or three roles simultaneously according to the C2 Approach operated.

# Token
The communication among members was implemented using a token-based communication system, inspired by the [following research](https://www.researchgate.net/publication/324042502_Solving_task_allocation_problem_in_multi_Unmanned_Aerial_Vehicles_systems_using_Swarm_intelligence). This token carries out useful information, such as a list of available tasks, a list of allocations (list of pairs mapping task performer to task), and control variables. 

The network topology used by the C2 Approach operated defines how the token is exchanged by the members. Besides, the information within it depends on the roles played by the member that it is manipulating the token.


# Dynamic Changes
In the latest version of the simulation, three possible dynamic events are available: 

- Member Drop: one member is randomly removed from the team, simulating an UAV down during the mission execution.
- Environment Change: it decreases the quality of a random sensor type in all members that have it.
- Sensor Failure: it disables one randomly chosen sensor of a randomly chosen member.


# C2 Approach
The C2 Approach defines how the members interact and how they exchange information. In the proposed model, it is represented by the network topology. Such information exchanging provides an awareness level that will affect how it will deal with the mission, i.e., how it will allocate the tasks.

Based on a well known literature in Command and Control domain, there are 5 possibles C2 Approaches:

- Conflicted;
- De-Conflicted;
- Coordinated;
- Collaborative;
- Edge.

An important assumption is that the system is always operating a C2 Approach.

More details about these organizations are presented in the paperwork.

# Observations
The RePast Symphony framework uses a seed to generate the random values used by the simulation. To create similar conditions of comparison, we use a set of predefined seeds in order to generate similar random numbers in scenarios that will be compared. In such case, we can compare different factors reducing the randomness impacts.




