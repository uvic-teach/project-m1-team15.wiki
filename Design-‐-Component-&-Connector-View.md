- UML Component Diagram and textual description of design explaining each microservice
- Sequence Diagrams for each Scenario (each use case) and textual description

# Sequence Diagrams

## Analytics

### Use Case 3-1. View Dashboard
![3_1_SequenceDiagram drawio (1)](https://github.com/uvic-teach/project-m1-team15/assets/75967325/e1d01879-a1d7-416f-b258-0075f3e36480)

Description: Homeowner accesses dashboard. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard.

### Use Case 3-2. High Energy Usage Warnings
![3_2_SequenceDiagram drawio (1)](https://github.com/uvic-teach/project-m1-team15/assets/75967325/54071bcd-466c-493e-96d3-87d242b06fd5)

Description: Homeowner accesses dashboard. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard. One of the devices has a warning message for high energy usage. Homeowner may interact with analytics for the device with a warning, which loads more detailed analytics on that device. Homeowner then interacts with warning message and is taken to a page with recommendations for reducing abnormal energy usage. The recommendations/warning message is marked as read, and homeowner can choose to take action or not.

### Use Case 3-3. Remotely Control Power to Appliance
![3_3_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/blob/main/3_3_SequenceDiagram.jpg)

Description: 