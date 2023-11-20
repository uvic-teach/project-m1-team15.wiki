## Documentation Roadmap
## How View is Documented
## System Overview
## Views (each one uses template for view)
### Module Views (High level and each module)
### C&C Views
- C&C Diagram
### Allocation Views (Deployment, Implementation, etc)
- Deployment Diagram
## Mapping between Views
## Rationale
## Mapping Requirements to Architecture
## Directory
### Glossary and Acronyms
### Referenced Materials

## Reminders - Documentation Package

Build an architecture documentation package for Maintainers as your stakeholders. As discussed in class, Maintainers need a good amount of detail in module and C&C views and also a reasonable focus on the allocation views. 

Build the documentation package using the GitHub Wiki, [using the Template for a View (discussed in class) and also the Template for Documentation Beyond Views (discussed in class).](https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template)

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


### Template Beyond of Views
1. Documentation Roadmap
2. How View is Documented
3. System Overview
4. Mapping between Views
5. Rationale
6. Directory - index, glossary, acronym

### Overview (using example from class)
Contents
- Documentation Roadmap
- How View is Documented
- System Overview
- Views (each one uses template for view)
    - Module Views (High level and each module)
    - C&C Views
    - Allocation Views (Deployment, Implementation, etc)
- Mapping between Views
- Rationale
- Mapping Requirements to Architecture
- Directory
    - Glossary and Acronyms
    - Referenced Materials


## Reminders - Maintainers 
care about similar things as developers - but also need to do impact analysis
need to know about:
- general idea behind system
- who did what
- decomposition, interfaces, dependencies
- rationale and constraints

![image](https://github.com/uvic-teach/project-m1-team15/assets/75967325/9f2e3a69-b237-498d-b718-4f45255591ac)
