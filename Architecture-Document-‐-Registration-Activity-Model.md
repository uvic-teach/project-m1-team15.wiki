# Primary Presentation

![Activity_RegistrationMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/Activity_RegistrationMicroservice.png)

# Element Catalogue
- Homeowner
- User Interface
- Registration Service
- User Database
- Analytics Dashboard

# Relevant Sequence Diagrams

## UC 1-1. User Registration
![UC-1-1 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/SENG350_UseCase1.1_Seq.drawio.png)

**Description:**  
Homeowner accesses Registration Page. The UI signals the Registration Service to add a user and their corresponding details. The Registration Service checks if the user exists. If the user does not exist, the Registration Database creates a new user profile and returns a success message. 

## UC 1-2. Connecting Electronic Devices
![UC-1-2 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/1_2_SequenceDiagram.png)

**Description:**  
The Homeowner fills out a form that includes the device information and vendor, then clicks the submit button. This invokes the registerNewDevice function, and the UI maps this function to the addDevice interface of the Registration System. The Registration System then authenticates the user by querying for the user. If that user is valid, then usercheck will be True, and the Registration System will add a device by creating a new entry in the database. The return value should indicate a successful or unsuccessful write, and this will be returned to the user.

## UC 1-3. Removing Electronic Devices
![UC-1-3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/1_3_SequenceDiagram.png)

**Description:**  
The homeowner click a button that is mapped to a particular device; this will invoke the removeDeviceButton API to the UI, where the UI will request to remove the device with the removeDevice API. An assertion is then made that asserts that the passed through user actually exists in the database; if True, then the Registration System will remove a device from the database with delDeviceRecord, and then remove the device history from the AnalyticsService with the removeDeviceHistory API. The return value indicate success or failure is returned to the user.

# Context Diagram
N/A

# Variability Guide
No variability mechanisms for this view.

# Rationale
No significant decisions relevant to this view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)