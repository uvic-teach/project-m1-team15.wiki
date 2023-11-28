## Primary Presentation
![Activity_SchedulingMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/Activity_SchedulingMicroservice.png)


## Element Catalog

## Relevant Sequence Diagrams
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


## Context Diagram
N/A

# Variability Guide
No variability mechanisms for this view.

# Rationale
No significant decisions relevant to this view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)