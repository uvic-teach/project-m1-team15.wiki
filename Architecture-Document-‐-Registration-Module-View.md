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
All the configurations occur in model.py

# Rationale
In order to ensure the application is as available as possible chose to use the following two tactics in the files in this view.
- Time stamps will be manifested by leveraging the python datetime library, and recording when any writing is done to the databases; this will be contained in a creation_date column. 
- Exception handling will be manifested by wrapping critical operations in a try/except clause.

Additionally, the code represented in this view will manifest the following design patterns.
- Singleton pattern lets us make a single instance of the database and application that is used throughout the project. 
- Decorator pattern is repeatedly use throughout our Flask application and in particular, it helps in declaring the root. 
- Factory pattern is useful to create the app with different configs.


Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)