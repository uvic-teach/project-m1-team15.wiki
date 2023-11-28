# Primary Presentation 
This is the representation of the view, usually a diagram. It shows software elements and relations between them.

![SchedulingModuleView](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-4/SchedulingModuleView.drawio.png)


# Element Catalog
## Scheduling Microservice

This represents the entire Scheduling Microservice application.

app.py

This file contains most of the code for our application. It defines the application setup, database tables, and API endpoints.

utilities.py

This file contains methods that are not API endpoints, and app.py may access these methods to complete requests.

dockerfile

This file when deployed creates the database using app.py.

db_setup.py

This is a short script to create the database tables that were defined in app.py.


# Context Diagram 
This section contains a context diagram that shows the scope of the part of the system represented by this view. Typically, this diagram will show the scope of the view as a box surrounded by other boxes representing external entities. Lines are used to show the relations between the view's part of the system and the external entities.

# Variability Guide 
All the configuration occurs in app.py

# Rationale 
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)