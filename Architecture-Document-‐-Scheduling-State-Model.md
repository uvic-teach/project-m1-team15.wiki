# Primary Presentation
![State Diagram (Scheduling)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/scheduler_stateModel_diagram.drawio.png)

# Element Catalog
**Initial Pseudostate:**
This component represents the starting state. When a user first creates an account the scheduler enters this initial state. Once the user presses on the calendar button on their device, this state transitions into the calendar display element. 

**Calendar display:**
This element represents an intractable calendar that displays appointment information and facilitates transitions into other states.

**Display available times:**
The element represents a state that the system enters whenever a homeowner would like to schedule or reschedule an audit appointment. Only exit is when the homeowner selects an appointment time, and the calendar then transitions to the updating calendar state.

**Updating calendar:**
This element represents a state which updates the calendar information when new information is acquired such as a new appointment time or new technician availability. Service stays in this state until data is successfully updated.

**Generate audit checklist, send to technician:**
This element represents a state which is entered two days before scheduled audit. When it is entered by the service, an audit checklist is generated based on device information and sent to the technician. The service remains in this state until the audit checklist is complete and saved in scheduling service.

**Send final audit report to homeowner:**
This element represents a state which is entered if an audit has been completed by a technician. In this state, the service sends the audit report to the homeowner. Once the report is sent, the service returns to calendar display state.

**Final state:**
This element represents a state which is entered if the user data has been deleted. This state loop is exited. 


# Context Diagram
N/A

# Variability Guide 
There is no variability built into this state model.

# Rationale 
The reason the calendar microservice was built in this way was to display helpful calendar data when in a sort of idle state and offer the user many different options for functionality from that idle state. 

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)