# Registration Microservice

![State Diagram (Registration Dashboard)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/UPDATED_ConnectDevices_UserDiagram.png)

**Description**
The Device Registration system has four states:
- Initial Pseudostate: This is the starting state. When a user first adds a device, the device registration enters this initial state.
- Connecting Device to EcoPower: After initialization, the user connects their device to EcoPower by entering their device details on the EcoPower application.
- Pending: Upon entering their device details, the user will wait as the EcoPower system attempts to add the data to the database. During this state, EcoPower will check to see if this value is valid and/or is duplicated.
- Approved: If the device is unique and valid, the Database will hold an approved message to be deployed to the EcoPower system
- Rejected: If the device is invalid and duplicated, the Database will hold a rejected message to be deployed to the EcoPower system
- Finalizing: Once the status has been confirmed, the Database will send the message to the EcoPower system to be sent to the user.
- Send message to User about Status: Now that the message has been created, the EcoPower system will now deploy a message to the user letting them know about the status of their device and actions
- Final State: The message has been sent to the user and the process is now completed. 

# Scheduling Microservice

![State Diagram (Scheduling Microservice)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/scheduler_stateModel_diagram.drawio.png)

**Description**
The scheduler system has seven states:
- Initial Pseudostate: This is the starting state. When a user first creates an account the scheduler enters this initial state. Once the user presses on the calendar button on their device, this state transitions into the calendar display. 
- Calendar display: This state displays an intractable calendar that displays appointment information and facilitates transitions into other states.
- Display available times: Whenever a homeowner would like to schedule or reschedule an audit appointment the service enters this state. Only exit is when homeowner selects an appointment time, and the calendar transitions to the updating calendar state.
- Updating calendar: This state updates the calendar information when new information is acquired such as a new appointment time or new technician availability. Service stays in this state until data is successfully updated.
- Generate audit checklist, send to technician: Two days before scheduled audit, service generates an audit checklist to technician. Remain in this state until audit checklist is complete and saved in scheduling service.
- Send final audit report to homeowner: If audit has been completed by technician, report is sent to homeowner. Once report is sent, service returns to calendar display state.
- Final state: If the user data has been deleted, state loop is exited.

These states and transitions form a cycle that continues as long as the user exists, as they may always schedule an appointment and technicians are updating their availability.

# Analytics Microservice

![State Diagram (Analytics Dashboard)](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/State%20Diagram%20(Analytics%20Dashboard).png)

**Description**  
The analytics system has six states:
- Initial Pseudostate: This is the starting state of the dashboard. When a user creates an account, the dashboard enters this state. The list of the user’s smart home devices is retrieved.
- Data Polling: After initialization, the dashboard enters this state. It routinely polls data from the smart home devices about their states and energy consumption. If there is no new data or user interactions, the dashboard enters this state.
- Data Calculation: Once the data is polled, the dashboard enters this state. It performs calculations such as average energy consumption over time.
- Data Display: After calculations, the dashboard enters this state upon user interaction. It displays the data to users in the form of easy-to-read graphs in a dashboard format.
- Data Deletion: If a user deletes their account, their data is removed from the analytics dashboard database.
- Final State: If the user device list and data has been deleted, the state loop is exited.


These states and transitions form a cycle that continues as long as the user is interacting with the dashboard or there are changes in device states or new data available.