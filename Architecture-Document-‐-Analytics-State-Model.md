**Primary Presentation**
![State Diagram (Analytics Dashboard)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/State%20Diagram%20(Analytics%20Dashboard).png)

**Element Catalog**

**Initial Pseudostate ** 
This is the starting state of the dashboard. When a user creates an account, the dashboard enters this state. The list of the user’s smart home devices is retrieved.

**Data Polling ** 
After initialization, the dashboard enters this state. It routinely polls data from the smart home devices about their states and energy consumption. If there is no new data or user interactions, the dashboard enters this state.

**Data Calculation ** 
Once the data is polled, the dashboard enters this state. It performs calculations such as average energy consumption over time.

**Data Display ** 
After calculations, the dashboard enters this state upon user interaction. It displays the data to users in the form of easy-to-read graphs in a dashboard format.

**Data Deletion ** 
If a user deletes their account, their data is removed from the analytics dashboard database. This is a temporary state and once data is finished being removed the application moves to the final state.

**Final State ** 
If the user device list and data has been deleted, the state loop is exited.


**Context Diagram**
N/A

**Variability Guide**
This is used to describe variability mechanisms that the system is using in the portion described in the view. It will also describe how the variability mechanisms may be used, like how and when (build time, deploy time, run time).

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

**Rationale**
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)