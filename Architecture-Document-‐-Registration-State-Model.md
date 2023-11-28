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
No variability mechanisms for this view.

# Rationale
No significant decisions relevant to this view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)