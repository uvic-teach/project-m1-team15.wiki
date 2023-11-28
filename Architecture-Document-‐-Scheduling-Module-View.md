# Primary Presentation 
This is the representation of the view, usually a diagram. It shows software elements and relations between them.

![SchedulingModuleView](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-4/SchedulingModuleView.drawio.png)


# Element Catalog
**Scheduling Microservice**

This represents the entire Scheduling Microservice application.

**app.py**

This file contains most of the code for our application. It defines the application setup, database tables, and API endpoints.

**utilities.py**

This file contains methods that are not API endpoints, and app.py may access these methods to complete requests.

**dockerfile**

This file when deployed creates the database using app.py.

**db_setup.py**

This is a short script to create the database tables that were defined in app.py.


# Context Diagram 
See [High Level View](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-High-Level-Module-View)

# Variability Guide 
All the configuration occurs in app.py

# Rationale 
In order to ensure the application is as available as possible chose to use the following three tactics in the files in this view.
- Time stamps will be used via the datetime library and will record the moment in time when an appointment is scheduled/rescheduled. This data will be stored in the appointment database.
- Exception handling will be used by putting all critical operations in a try/except statement to avoid exceptions being thrown.
- Sanity checking will be used to verify that all appointments scheduled/rescheduled are valid appointments (with a reasonable upcoming date and location, given the user's information).

Additionally, the code represented in this view will manifest the following design patterns.
- Observer design pattern allows for a one-to-many relationship between objects, enabling them to be informed of changes and updates. So, the other microservices can be easily notified regarding any updates for the current or future appointment schedules for EcoPower customers.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)