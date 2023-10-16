# Component and Connectors (C&C) Diagram

The following C&C Diagram represents the architecture for the following microservices:

- [User Registration](#user-registration)
- [Appointment Scheduling](#appointment-scheduling)
- [Data Analytics](#data-analytics)


![C C_Diagram V5](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/C%26C_Diagram.drawio.png)

**Description:**  
There are three microservices; Data Analysis, User Registration, and Appointment Scheduling. 

User Registration stores a User Database with user data and the user's associated devices. 
- Produces interfaces for users: `createUser`, `removeUser`, `authenticateUser`, and `getUser`
- Produces interfaces for devices: `getAllDevices`, `getDevice`, `addDevice`, and `removeDevice`
- Requires interfaces from Data Analysis microservice: `removeDeviceData` and `startTrackingDevice`

Data Analysis stores a Consumption Database with data on each device connected to EcoPower and its energy usage over time.
- Produces interfaces for data analysis: `getAnalytics` and `getRecommedendations`
- Produces interface to begin tracking device data: `startTrackingDevice`
- Produces interface to remove device data: `removeDeviceData`
- Requires interfaces from User Registration microservice: `getUser` and `getAllDevices`
- Requires interface from Appointment Scheduling microservice: `auditResultsAvail`
- Requires interface from external system for each connected device: `getConsumptionData`

Appointment Scheduling stores an Event Database with data on scheduled in-person energy audits, technician's schedules, and the audit results.
- Produces interfaces for scheduling an appointment: `getTechnicianSchedule`, `getCalendar`, `scheduleAppointment`, `rescheduleAppointment` and `getScheduledAppointment`.
- Produces interface for technician to complete the audit: `getAuditChecklist` and `saveAuditResults`
- Produces interfaces for audit results: `auditResultsAvail` and `getAuditResults`
- Requires interfaces from User Registration microservice: `getUser` and `getAllDevices`

# Sequence Diagrams

<h1 id="user-registration">User Registration</h1>

### UC 1-1. User Registration
![UC-1-1 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/SENG350_UseCase1.1_Seq.drawio.png)

**Description:**  
Homeowner accesses Registration Page. The UI signals the Registration Service to add a user and their corresponding details. The Registration Service checks if the user exists. If the user does not exist, the Registration Database creates a new user profile and returns a success message. 

### UC 1-2. Connecting Electronic Devices
![UC-1-2 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/1_2_SequenceDiagram.png)

**Description:**  
The Homeowner fills out a form that includes the device information and vendor, then clicks the submit button. This invokes the registerNewDevice function, and the UI maps this function to the addDevice interface of the Registration System. The Registration System then authenticates the user by querying for the user. If that user is valid, then usercheck will be True, and the Registration System will add a device by creating a new entry in the database. The return value should indicate a successful or unsuccessful write, and this will be returned to the user.

### UC 1-3. Removing Electronic Devices
![UC-1-3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/1_3_SequenceDiagram.png)

**Description:**  
The homeowner click a button that is mapped to a particular device; this will invoke the removeDeviceButton API to the UI, where the UI will request to remove the device with the removeDevice API. An assertion is then made that asserts that the passed through user actually exists in the database; if True, then the Registration System will remove a device from the database with delDeviceRecord, and then remove the device history from the AnalyticsService with the removeDeviceHistory API. The return value indicate success or failure is returned to the user.

<h1 id="appointment-scheduling">Appointment Scheduling</h1>

### UC 2-1. Schedule Appointment

![2_1_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/6f404d80-670c-4581-b669-ec629dd35117)

**Description:**
The technician inputs their availability into the calendar UI. The UI will send this data to the scheduling service via the saveAvailability API which will save it in the scheduling database. When a homeowner presses the calendar button on their application, the UI will use the checkAvailbility API to get the scheduling service to return all of the information needed to display a calendar for the homeowner. The UI then displays all this data graphically. If the user inputs a valid appointment time, the UI invokes the scheduleAppointment API to get the scheduling service to save a new appointment date in the scheduling database. The UI receives a message from the scheduling service telling it if the appointment was successfully scheduled and the homeowner is alerted of their appointment status. If the appointment was successfully scheduled, the appropriate technician is alerted by the UI of the upcoming appointment. 

### UC 2-2. Modifying Scheduled Appointment
![2_2_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/ebf2b532-e5ee-48f4-9a24-38e152164470)

**Description:**
When a homeowner presses the reschedule button on their application, the UI will use the checkAvailbility API to get the scheduling service to return all of the information needed to display a calendar for the homeowner. The UI then displays all this data graphically. If the user inputs a valid appointment time, the UI invokes the rescheduleAppointment API to get the scheduling service to edit the old appointment date in the scheduling database. The UI receives a message from the scheduling service telling it if the appointment was successfully rescheduled and the homeowner is alerted of their new appointment status. If the appointment was successfully rescheduled, the appropriate technician is alerted by the UI of the new time for the upcoming appointment. 

### UC 2-3. Conducting an In-Person Energy Audit of a Home
![UC-2-3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/2_3_Sequence_Diagram.png)

**Description:**
Technician signs on to his scheduled appointment time. The UI signals the Analytics Service to generate an audit checklist for the registered devices. The Technician performs an audit, and passes it. If the devices prompt any error, the UI raises a flag with the Analytics Service, and the results are returned. The audit is completed and the Technician signs off. Final report generated is displayed to the Homeowner.

<h1 id="data-analytics">Data Analytics</h1>

### UC 3-1. View Dashboard
![3_1_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/8deb8f8f-7d94-4004-9f9a-77f9ee353804)

**Description:**  
Homeowner accesses dashboard. Dashboard asynchronously checks if user has audit results available, and if so, will display a message on UI. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard.

### UC 3-2. High Energy Usage Warnings
![3_2_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/a1fb0584-93ac-4c78-a2be-92d676338134)

**Description:**  
Homeowner accesses dashboard. Dashboard asynchronously checks if user has audit results available, and if so, will display a message on UI. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard. One of the devices has a warning message for high energy usage. Homeowner may interact with analytics for the device with a warning, which loads more detailed analytics on that device. Homeowner then interacts with warning message and is taken to a page with recommendations for reducing abnormal energy usage. The recommendations/warning message is marked as read, and homeowner can choose to take action or not.

### UC 3-3. Remotely Control Power to Appliance
![UC-3-3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/3_3_SequenceDiagram.jpg)

**Description:**  
With the application open, the user selects their Appliance List to see an overview of the smart home appliances they have connected. The user's appliance data is stored by the User Registration microservice, so it must be fetched from their database. Once the appliance list has been retrieved, it is displayed on the user interface. The user selects their "Saved Lighting Appliance" from the list to view details about that particular fixture. They choose to turn the light off, and that input is fed to the lighting appliance. The new status of the light is returned and displayed to the user. Users may also choose to set up timers for lights.