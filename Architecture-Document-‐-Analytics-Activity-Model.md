# Primary Presentation
![Activity_AnalyticsMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/assets/75967325/3e41601b-8191-418e-8e89-479e5424c887)

# Element Catalogue
- Homeowner
- Dashboard UI
- Analytics Database
- Registration API
- Scheduling API

# Relevant Sequence Diagrams

## UC 3-1. View Dashboard
![3_1_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/8deb8f8f-7d94-4004-9f9a-77f9ee353804)

**Description:**  
Homeowner accesses dashboard. Dashboard asynchronously checks if user has audit results available, and if so, will display a message on UI. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard.

## UC 3-2. High Energy Usage Warnings
![3_2_SequenceDiagram](https://github.com/uvic-teach/project-m1-team15/assets/75967325/a1fb0584-93ac-4c78-a2be-92d676338134)

**Description:**  
Homeowner accesses dashboard. Dashboard asynchronously checks if user has audit results available, and if so, will display a message on UI. Dashboard loads basic analytics for all devices connected to homeowner's account. These analytics are displayed on dashboard. One of the devices has a warning message for high energy usage. Homeowner may interact with analytics for the device with a warning, which loads more detailed analytics on that device. Homeowner then interacts with warning message and is taken to a page with recommendations for reducing abnormal energy usage. The recommendations/warning message is marked as read, and homeowner can choose to take action or not.

## UC 3-3. Remotely Control Power to Appliance
![UC-3-3 Sequence Diagram](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/sequence-diagrams/3_3_SequenceDiagram.jpg)

**Description:**  
With the application open, the user selects their Appliance List to see an overview of the smart home appliances they have connected. The user's appliance data is stored by the User Registration microservice, so it must be fetched from their database. Once the appliance list has been retrieved, it is displayed on the user interface. The user selects their "Saved Lighting Appliance" from the list to view details about that particular fixture. They choose to turn the light off, and that input is fed to the lighting appliance. The new status of the light is returned and displayed to the user. Users may also choose to set up timers for lights.

# Context Diagram
N/A

# Variability Guide
No variability mechanisms for this view.

# Rationale
No significant decisions relevant to this view.

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)
