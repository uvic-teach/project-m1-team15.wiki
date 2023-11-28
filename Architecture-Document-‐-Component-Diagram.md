# Primary Presentation
![C C_Diagram V5](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/C%26C_Diagram.drawio.png)

# Element Catalogue

## Subsystems

**User Registration**  
This subsystem is responsible for user registration. It encompasses a [user database](https://github.com/uvic-teach/project-m1-team15/wiki/Database-Schema#registration) containing two collections: A user table and a device table. The user table stores all user information required for login. The device table stores all devices corresponding to a specific user. Its interfaces include a user registration form, a user login form, and an interface for connecting a new device. Its behaviours include:
- [registering a new user](https://github.com/uvic-teach/project-m1-team15/wiki/Design-%E2%80%90-Component-&-Connector-View#uc-1-1-user-registration)
- authenticating a user
- removing a user
- getting a user, which is used by the data analytics and appointment scheduling subsystems
- [adding a device](https://github.com/uvic-teach/project-m1-team15/wiki/Design-%E2%80%90-Component-&-Connector-View#uc-1-2-connecting-electronic-devices)
- initiating tracking for a device, which sends a call to the data analytics subsystem
- getting a device
- getting all devices for a specific user, which is used by the data analytics and appointment scheduling subsystems
- [removing a device](https://github.com/uvic-teach/project-m1-team15/wiki/Design-%E2%80%90-Component-&-Connector-View#uc-1-3-removing-electronic-devices)
- removing device data, which is stored in the consumption database

**Appointment Scheduling**  
This subsystem is responsible for the scheduling of technician appointments. It encompasses an [event database](https://github.com/uvic-teach/project-m1-team15/wiki/Database-Schema#scheduling ) containing two collections: a technician table and an appointments table. The technician table stores information about the technician. The appointments table stores the necessary calendar information for each time slot. Its interfaces include a calendar for scheduling appointments and an audit checklist for each technician to reference during their appointment. Its behaviours include:
- getting a user, which sends a request to the user registration subsystem
- getting all devices for a specific user, which sends a request to the user registration subsystem
- getting the audit checklist
- getting the audit results
- notifying the data analytics subsystem that the audit results are available
- [scheduling an appointment](https://github.com/uvic-teach/project-m1-team15/wiki/Design-%E2%80%90-Component-&-Connector-View#uc-2-1-schedule-appointment)
- [editing an appointment](https://github.com/uvic-teach/project-m1-team15/wiki/Design-%E2%80%90-Component-&-Connector-View#uc-2-2-modifying-scheduled-appointment)
- getting an appointment
- getting a calendar
- getting a technician schedule

**Data Analytics**  
This subsystem is responsible for aggregating and displaying data collected from smart devices. It encompasses a [consumption database](https://github.com/uvic-teach/project-m1-team15/wiki/Database-Schema#data-analytics) containing two collections: a raw data table and a calculated data table. The raw data table stores data collected from the user's connected smart devices. The calculated data table stores the results of calculations performed on the raw data. Its interfaces include an analytics dashboard which displays energy consumption data for each smart device over time. Its behaviours include:
- getting a user, which sends a request to the user registration subsystem
- getting all devices for a specific user, which sends a request to the user registration subsystem
- tracking a device, upon initiation from the user registration subsystem
- removing device data, upon request from the user registration subsystem
- getting consumption data
- getting recommendations
- getting analytics
- displaying "Audit Results Available" message, upon notification from the appointment scheduling subsystem

# Context Diagram
This section contains a context diagram that shows the scope of the part of the system represented by this view. Typically, this diagram will show the scope of the view as a box surrounded by other boxes representing external entities. Lines are used to show the relations between the view's part of the system and the external entities.

# Variability Guide
This is used to describe variability mechanisms that the system is using in the portion described in the view. It will also describe how the variability mechanisms may be used, like how and when (build time, deploy time, run time).

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

# Rationale
Finally, describe the reasoning behind all significant design decisions within the scope of the view. Additionally, describe any significant alternative decisions that were rejected. Often this reasoning will include assumptions, constraints, results of analyses or experiments, and any requirements that were architecturally significant enough to affect the view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)
