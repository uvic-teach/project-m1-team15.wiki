# Primary Presentation

![RegistrationModuleView](https://github.com/uvic-teach/project-m1-team15/blob/main/Registration_ModuleView.png)

# Element Catalog
**Registration Microservice**

This represents the entire Registration Microservice application.

**model.py**

This file contains the main code for our application. It defines the application setup, database tables, and API endpoints.

**utilities.py**

This file contains methods that are not API endpoints, and model.py may access these methods to complete requests.

**dockerfile**

This file when deployed creates the database using model.py.

**config.py**

This is a short script to create the database tables that were defined in model.py.

# Context Diagram
N/A

# Variability Guide
This is used to describe variability mechanisms that the system is using in the portion described in the view. It will also describe how the variability mechanisms may be used, like how and when (build time, deploy time, run time).

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

# Rationale
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)