# Documentation Roadmap and Overview
This section provides information that will help readers of this software architecture document find helpful information quickly. Readers seeking an overview should begin here, as should readers interested in answering a specific question.

## Purpose and Scope of This Document
This document specifies the software architecture for EcoPower: a web application that allows homeowners to connect their smart home devices to their mobile device and manage energy consumption in one place. All information regarding the software architecture may be found in this document, although much information is incorporated by reference to other documents.

## How This Document is Organized
- This Documentation Roadmap and Overview provides general information about this document as well as quick transitions to detailed information relating to the architecture.
- The [Architecture Background](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#architecture-background) provides information about the software architecture, including the [System Overview](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#system-overview) and [Mapping Requirements to Architecture](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#mapping-requirements-to-architecture). It explains the constraints and influences that led to the current architecture and the major architectural approaches that have been utilized.
- [Views](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#views) and [Mapping Between Views](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#mapping-between-views) specify the software architecture.
- The [Rationale](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#rationale) section explains the main design choices of the software architecture and why they were made. It mentions the use of architectural styles, design patterns, COTS issues, and trade studies. It also compares the chosen approaches with other alternatives that were rejected.
- The [Directory](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#directory) contains Referenced Materials and Glossary and Acronyms. [Referenced Materials](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#referenced-materials) provides look-up information for documents that are cited elsewhere in this document. [Glossary and Acronyms](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package#glossary-and-acronyms) is an index of architectural elements and relations giving their definition, as well as where each is used in this document.

## How a View is Documented
The architectural views in this document are all documented using the following five categories:

**Primary Presentation**  
This is the representation of the view, usually a diagram. It shows software elements and relations between them. 

**Element Catalog**  
This contains information about every element in the view as shown in Primary Presentation section. The additional information about each element includes Elements and their Properties, Relations and their Properties, Element Interfaces, and Element Behavior. It may also include interface specifications and behavior diagrams like sequence diagrams.

**Context Diagram**  
This section contains a context diagram that shows the scope of the part of the system represented by this view. Typically, this diagram will show the scope of the view as a box surrounded by other boxes representing external entities. Lines are used to show the relations between the view's part of the system and the external entities.

**Variability Guide**  
This is used to describe variability mechanisms that the system is using in the portion described in the view. It will also describe how the variability mechanisms may be used, like how and when (build time, deploy time, run time).

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

**Rationale**  
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

# Architecture Background

## Problem Background

### System Overview
The system is described [here](https://github.com/uvic-teach/project-m1-team15/wiki/System-Description).

## Solution Background

### Mapping Requirements to Architecture
|Requirement|Architecture|
|------|------|
|Use Case 1-1|This use case is satisfied in the registration microservice. It can be seen in more detail in the UC 1-1 sequence diagram.|
|Use Case 1-2|This use case is satisfied in the registration microservice. It can be seen in more detail in the UC 1-2 sequence diagram.|
|Use Case 1-3|This use case is satisfied in the registration microservice. It can be seen in more detail in the UC 1-3 sequence diagram.|
|Use Case 2-1|This use case is satisfied in the scheduling microservice. It can be seen in more detail in the UC 2-1 sequence diagram [link] or the scheduling state model|
|Use Case 2-2|This use case is satisfied in the scheduling microservice. It can be seen in more detail in the UC 2-2 sequence diagram [link] or the scheduling state model|
|Use Case 2-3|This use case is satisfied in the scheduling microservice. It can be seen in more detail in the UC 2-3 sequence diagram [link] or the scheduling state model|
|Use Case 3-1|This use case is satisfied in the analytics microservice. It can be seen in more detail in the UC 3-1 sequence diagram|
|Use Case 3-2|This use case is satisfied in the analytics microservice. It can be seen in more detail in the UC 3-2 sequence diagram|
|Use Case 3-3|This use case is satisfied in the analytics microservice. It can be seen in more detail in the UC 3-3 sequence diagram|
|Availability Tactics In Registration|The availability of our registration service is ensured through using time stamps for tracking the order in which data is added to a database. It also uses exceptions handling to handle any critical operations.|
|Availability Tactics In Scheduling|The availability of our scheduling service is ensured through using time stamps for tracking the order in which data is added to a database. It also uses exceptions handling to handle any critical operations. Finally, it uses sanity checks to verify all appointments scheduled are valid.|
Availability Tactics In Analytics|The availability of our analytics service is ensured through using ping/echo for checking if audit results are available. It also uses exceptions handling to handle any critical operations.|

See sequence diagrams 1-1 through 1-3 in [Registration Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Registration-Activity-Model), sequence diagrams 2-1 through 2-3 in [Scheduling Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Scheduling-Activity-Model), and sequence diagrams 3-1 through 3-3 in [Analytics Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Analytics-Activity-Model).

# Views 
### Module Views 
- [Entire System](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-High-Level-Module-View)
- [Registration Microservice](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Registration-Module-View)
- [Scheduling Microservice](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Scheduling-Module-View)
- [Analytics Microservice](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Analytics-Module-View)

### C&C Views
- [Component Diagram](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Component-Diagram)
- [Registration State Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Registration-State-Model)
- [Scheduling State Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Scheduling-State-Model)
- [Analytics State Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Analytics-State-Model)
- [Registration Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Registration-Activity-Model)
- [Scheduling Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Scheduling-Activity-Model)
- [Analytics Activity Model](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Analytics-Activity-Model)

### Allocation Views
- [Deployment Diagram](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Deployment-Diagram)

# Mapping between Views
| Deployment Diagram  | Component Diagram|
| ------------- | ------------- |
| \<\<Heroku PostgreSQL Server\>\> Scheduling Database | :Event Database  |
| \<\<Heroku PostgreSQL Server\>\> Device Analytics Database | :Consumption Database  |
| \<\<Azure PostgreSQL Server\>\> User and Device Database | :User Database  |
| \<\<executionEnvironment\>\> User Registration Container App |\<\<subsystem\>\> User Registration  |
| \<\<executionEnvironment\>\> Data Analysis Container App |\<\<subsystem\>\> Data Analysis  |
| \<\<executionEnvironment\>\> Appointment Scheduling App | \<\<subsystem\>\> Appointment Scheduling |


# Rationale
The EcoPower software architecture embodies a set of design decisions shaped by careful consideration of architectural styles, design patterns, COTS (Commercial Off-The-Shelf) issues, and trade studies. This section sheds light on the key design choices and their rationale, with a focus on the individual design patterns utilized in each microservice.

**Architectural Styles and Design Patterns**

The overarching architectural style chosen for EcoPower is the microservices architecture, fostering modularity and scalability. Each microservice employs specific design patterns aligned with its functional requirements.

**User Registration System:**
* Singleton Pattern: Ensures a single instance of the database and application, promoting consistency and resource efficiency.
* Decorator Pattern: Strategically used in the Flask application for declaring the root and enhancing flexibility.
* Factory Pattern: Facilitates the creation of the app with different configurations, promoting adaptability.

**Appointment Scheduling:**
* Observer Pattern: Enables a one-to-many relationship between objects, ensuring efficient communication among microservices regarding updates to appointment schedules.

**Data Analytics:**
* Event Sourcing: Facilitates data gathering and storage by storing changes as a sequence of events, allowing for easy state reconstruction.
* CQRS (Command Query Responsibility Segregation): Separates write and read models for optimized data calculations, enhancing scalability and performance.
* MVC (Model-View-Controller): Used for displaying the user dashboard, ensuring a clear separation of concerns and improving application maintenance.

**Alternatives Considered**

Throughout the design process, alternative approaches were evaluated to ensure the selection of the most suitable strategies for each microservice. Noteworthy alternatives and their reasons for rejection include:

* Monolithic Architecture: Considered initially but rejected due to scalability challenges and difficulties in maintaining a monolithic codebase.

**Quantitative and Qualitative Analyses**

To validate the fitness of the software architecture, quantitative and qualitative analyses were performed. These analyses, including performance testing and user feedback sessions, demonstrated the microservices architecture's scalability, responsiveness, and alignment with project requirements.

**Conclusion**

The rationale section comprehensively outlines the major design decisions and considerations underlying the EcoPower software architecture. By strategically applying design patterns, evaluating alternatives, and conducting thorough analyses, the architecture emerges as a well-founded, scalable, and maintainable solution for the EcoPower project. The judicious use of design patterns contributes to the modularity and adaptability of each microservice, enhancing the overall system's cohesion and efficiency.

# Directory
### Glossary and Acronyms
No terms or acronyms have been added to the glossary.

### Referenced Materials
No material was referenced in this document.