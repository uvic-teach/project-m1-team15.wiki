# Primary Presentation
![State Diagram (Registration)](https://github.com/uvic-teach/project-m1-team15/blob/main/AddUser_StateModel_Diagram.png)

# Element Catalog
**Initial Pseudostate** 
This is the starting state of adding User Information. A User completes entering their information in the application

**Connecting User Info to EcoPower** 
After initialization, the application connects the user information to the database for querying. 

**pending** 
Once the data has been handed over to the database, it will be assigned a pending state

**approved** 
If the user data is unique, the data will be added to the database and it will receive an approved seal of status.

**rejected** 
If the user data is duplicated, the data will NOT be added to the database and it will receive a rejected seal of status.

**finalizing** 
After the user data has an approved or rejected status, it will be assigned a finalizing state. The database will complete its operations. 

**Send message to User about Status** 
Once the operations have been completed, the user will know if their information has been successfully added or not. 

**Final State** 
This marks the end of the process; where the user information was processed in this procedure.


# Context Diagram
N/A

# Variability Guide
This is used to describe variability mechanisms that the system is using in the portion described in the view. It will also describe how the variability mechanisms may be used, like how and when (build time, deploy time, run time).

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

# Rationale
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)