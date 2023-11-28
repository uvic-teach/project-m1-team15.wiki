# Primary Presentation

![AnalyticsModuleView](https://github.com/uvic-teach/project-m1-team15/assets/75967325/2aa32de6-46ca-4fb5-a725-f9c01aabeffd)

# Element Catalog

**Analytics Microservice**

This represents the entire Analytics Microservice application.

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
All the configuration occurs in app.py.

# Rationale
In order to ensure the application is as available as possible chose to use the following two tactics in the files in this view. 
- Ping/echo will be manifested by pinging analytics microservice for asynchronous API call to determine if audit results are available. 
- Exception handling will be handled by wrapping critical operations in a try/except clause.

Additionally, the code represented in this view will manifest the following design patterns.
- Event Sourcing: This is a behavioral pattern that will be used for data gathering and storage. All changes to an application state will be stored as a sequence of events, where each event represents a change of state. This will allow for easy replay of events to rebuild the state of the system if necessary.

- Command Query Responsibility Segregation (CQRS): This is a behavioral pattern that will be used for data calculations. The write model and read model will be separated. The write model will be responsible for handling commands that change the state of the system. The read model will be responsible for handling queries that retrieve data from the system. Each model can be optimized easily for their distinct purposes, which will improve scalability and performance.

- Model-View-Controller (MVC): This is a structural pattern that will be used to display the user dashboard. The pattern involves three components: the model (data), the view (user interface), and the controller (system logic). This approach will allow for easier application maintenance due to the separation of concerns.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)