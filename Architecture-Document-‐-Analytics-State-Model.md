# Primary Presentation
![State Diagram (Analytics Dashboard)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/State%20Diagram%20(Analytics%20Dashboard).png)

# Element Catalog
**Initial Pseudostate** 

This is the starting state of the dashboard. When a user creates an account, the dashboard enters this state. The list of the user’s smart home devices is retrieved.

**Data Polling** 

After initialization, the dashboard enters this state. It routinely polls data from the smart home devices about their states and energy consumption. If there is no new data or user interactions, the dashboard enters this state.

**Data Calculation** 

Once the data is polled, the dashboard enters this state. It performs calculations such as average energy consumption over time.

**Data Display** 

After calculations, the dashboard enters this state upon user interaction. It displays the data to users in the form of easy-to-read graphs in a dashboard format.

**Data Deletion** 

If a user deletes their account, their data is removed from the analytics dashboard database. This is a temporary state and once data is finished being removed the application moves to the final state.

**Final State** 

If the user device list and data has been deleted, the state loop is exited.


# Context Diagram
N/A

# Variability Guide

**Devices**

The connected devices are associated with the user in the Registration Microservice. The devices or user is also removed via the Registration Microservice.

**Data Available**

The available data comes from reading a connected smart device's energy usage at particular moments in time. How frequently the data is read is configurable and saved separately for each user.

# Rationale

The data analytics microservice chose to use the following two design patterns that are impacting this view.

**Event Sourcing**

This is a behavioral pattern that will be used for data gathering and storage. All changes to an application state will be stored as a sequence of events, where each event represents a change of state. This will allow for easy replay of events to rebuild the state of the system if necessary.

**Command Query Responsibility Segregation (CQRS)**

This is a behavioral pattern that will be used for data calculations. The write model and read model will be separated. The write model will be responsible for handling commands that change the state of the system. The read model will be responsible for handling queries that retrieve data from the system. Each model can be optimized easily for their distinct purposes, which will improve scalability and performance.

**Other Information**

Additionally, we assume:

- The application will cycle through these states for each user, and will continue in a cycle as long as the user is interacting with the dashboard, there are changes in device states, or new data available. 
- The user's list of devices is updated frequently so all devices are polled.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)