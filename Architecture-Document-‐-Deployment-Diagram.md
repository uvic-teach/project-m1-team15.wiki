## Primary Presentation
![Deployment Diagram-2 drawio](https://github.com/uvic-teach/project-m1-team15/assets/65056763/129a525f-1946-4be5-8229-3a5527db120a)

## Element Catalog

|Element|Description|
|-|-|
|Azure Container Application Environment|A fully managed severless container services provided by Microsoft to simplify the deployment and management of containerized apps|
|User Registration Container App|All functionality and code for the Registration Microservice|
|Data Analysis Container App|All functionality and code for the Analytics Microservice|
|Appointment Scheduling Container App|All functionality and code for the Scheduling Microservice|
|Azure Container Registry|A managed docker registry service for storing and managing container images; automatically integrated with azure containers for feasible versioning and updates|
|Users and Device Database|A PostgreSQL database deployed on Microsoft Azure, for the Registration Microservice|
|Device Analytics Database| A PostgreSQL database deployed on Heroku, for the Analytics Microservice|
|Scheduling Database|A PostgreSQL database deployed on Heroku,for the Scheduling Microservice|

### Elements and their Properties
### Relations and their Properties
### Element Interfaces
### Element Behaviour
## Context Diagram

TODO: Add here a context diagram that graphically shows the scope of the part of the system represented by this view. A context diagram typically shows the part of the system as a single, distinguished box in the middle surrounded by other boxes that are the external entities. Lines show the relations between the part of the system and the external entities.

## Variability Guide
TODO: Describe here any variability mechanisms used in the portion of the system shown in this view, along with how and when (build time, deploy time, run time) those mechanisms may be exercised.

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

## Rationale
TODO: Describe here the rationale for any significant design decisions whose scope is limited to this view. Also describe any significant rejected alternatives. This section may also indicate assumptions, constraints, results of analysis and experiments, and architecturally significant requirements that affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)