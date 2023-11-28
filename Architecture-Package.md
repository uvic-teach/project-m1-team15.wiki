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
TODO: This section describes the requirements (original or derived) addressed by the software architecture, with a short statement about where in the architecture each requirement is addressed.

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
TODO: Each of the views specified in [Views](https://wiki.sei.cmu.edu/confluence/display/SAD/Views) provides a different perspective and design handle on a system, and each is valid and useful in its own right. Although the [view](https://wiki.sei.cmu.edu/confluence/display/SAD/Views)s give different system perspectives, they are not independent. Elements of one view will be related to elements of other views, and we need to reason about these relations. For example, a module in a decomposition view may be manifested as one, part of one, or several components in one of the component-and-connector views, reflecting its runtime alter-ego. In general, mappings between views are many to many. This section describes the relations that exist among the view. As required by ANSI/IEEE 1471-2000, it also describes any known inconsistencies among the views.

# Rationale
TODO: This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

Optional: This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

# Directory
### Glossary and Acronyms
TODO: This section provides citations for each reference document. All references should be anchored so they can be be linked or transcluded from other pages.

### Referenced Materials
TODO: This section provides citations for each reference document. All references should be anchored so they can be be linked or transcluded from other pages.


## Template for View
1. Primary Presentation

TODO: Add here the diagram (or non-graphical representation) that shows the elements and relations in this view. Indicate the language or notation being used. If it's not a standard notation such as UML, add a notation key.

2. Element Catalog
TODO: This section can be organized as a dictionary where each entry is an element of the Primary Presentation. For each element, provide additional information and properties that the readers would need that would not fit in the Primary Presentation. Optionally, you can add interface specifications and behavior diagrams (e.g., UML sequence diagrams, statecharts).

    1. Elements and their Properties
    2. Relations and their Properties
    3. Element Interfaces
    4. Element Behaviour
3. Context Diagram

TODO: Add here a context diagram that graphically shows the scope of the part of the system represented by this view. A context diagram typically shows the part of the system as a single, distinguished box in the middle surrounded by other boxes that are the external entities. Lines show the relations between the part of the system and the external entities.

4. Variability Guide

TODO: Describe here any variability mechanisms used in the portion of the system shown in this view, along with how and when (build time, deploy time, run time) those mechanisms may be exercised.

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

5. Rationale

TODO: Describe here the rationale for any significant design decisions whose scope is limited to this view. Also describe any significant rejected alternatives. This section may also indicate assumptions, constraints, results of analysis and experiments, and architecturally significant requirements that affect the view.

6. Mapping Requirements to Architecture 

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

## Reminders - Maintainers 
Build the documentation package using the GitHub Wiki, [using the Template for a View (discussed in class) and also the Template for Documentation Beyond Views (discussed in class).](https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template)

care about similar things as developers - but also need to do impact analysis
need to know about:
- general idea behind system
- who did what
- decomposition, interfaces, dependencies
- rationale and constraints

![image](https://github.com/uvic-teach/project-m1-team15/assets/75967325/9f2e3a69-b237-498d-b718-4f45255591ac)
