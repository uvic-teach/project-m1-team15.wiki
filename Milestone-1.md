## System Description
EcoPower is a system that allows homeowners to monitor their energy consumption in real-time. Homeowners will install an app on their phone or computer, connect their appliances to the app, and gain insights on the energy usage of their appliances. Homeowners can assess their energy needs virtually and make adjustments as needed. EcoPower will facilitate remotely disconnecting a device from power, display data from connected appliances regarding energy usage, provide advice about higher energy consumption appliances and how to improve them, and scheduling an in-person appointment for additional energy consumption insights. The in-person appointment would be with a technician, ideally trained with EcoPower. The in-person appointment is called an "energy audit" and would inspect for common energy inefficiencies, such as heat losses through insulation gaps, faulty wiring, unused appliances, and more. 

Users will be able to synchronize their appliances in two ways. First, through the external manufacturer APIs of smart appliances. EcoPower will focus on including big name appliances first, such as devices from Samsung, Amazon, and Google. Second, EcoPower will synchronize device data through low-power Internet of Things (IoT) watt/power meters. In the future, EcoPower plans to have its own custom version of the IoT watt meters. This second method will allow homeowners to track their energy usage even if they don't own high-tech smart devices. 

To achieve these goals, the system has been split into three microservices: a registration service, an energy analysis/management service, and an audit/support scheduling system. The device connection service will allow for user registration and connecting/disconnecting devices in the user's home. The energy analysis/management service will display the data from connected device and provide insights into the data, such as if the device uses an above or below average amount of power for this type of appliance. If the energy usage is above average the energy analysis/management service will inform the user of this issue and provide suggestions for improvements, like ways to reduce the current device's energy consumption or alternative devices. Finally, the audit/support scheduling system will allow the users to schedule or reschedule/cancel appointments, and help to facilitate the technician's audit by ensuring they check all common inefficiencies and any specific energy concerns from the home's device data. 

As the energy sector transitions from fossil fuel to renewable energy sources, society requires granularity when monitoring and reducing electricity consumption. This is the goal of EcoPower - to help people take control of their power. 

## Use Case Diagram

![Use Case Diagram Milestone 1 drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-1/final%20Use%20Case%20Diagram%20Milestone%201.drawio.png)


## Use Case View
### Use Case 1-1. User Registration

#### Description

Homeowners can register for the service.

#### Actors
- Homeowner (primary)

#### Assumptions

* The homeowner has downloaded EcoPower on their device and has internet access.
* The homeowner has an understanding of the English language and knows the appropriate details


#### Steps

1. Homeowner accesses the application.
2. Homeowner accesses the Registration page
3. Homeowner enters their personal details
4. Homeowner enters their house size and details
5. Homeowner connects their smart devices to their account
6. Homeowner books an initial consultation appointment


#### Variations

None

#### Issues 

None


### Use Case 1-2. Connecting Electronic Devices

#### Description

Homeowners can add/connect a new device.

#### Actors
- Homeowner (primary)
- Connected devices

#### Assumptions

* The homeowner has installed EcoPower on their mobile device and has created an account on the application.
* The homeowner is logged into their account.

#### Steps

1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects "Add EcoPower supported device".
3. Homeowner selects their device from the list, and clicks "Add to My Profile".

#### Variations

2.1 Homeowner's desired device might not be visible, if it is not supported.

#### Issues 

None


### Use Case 1-3. Removing Connected Electronic Devices

#### Description

Homeowners can delete a connected device from their dashboard.

#### Actors
- Homeowner (primary)
- Connected Device

#### Assumptions

* The homeowner has installed EcoPower on their mobile device and has created an account on the application.
* The homeowner is logged into their account.

#### Steps

1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects “Manage connected devices”.
3. Homeowner selects their device from the list, and clicks "Remove from My Profile".

#### Issues 

None


### Use Case 2-1. Scheduling Appointment

#### Description

Homeowners can schedule an in person appointment for technician to service

#### Actors
- Homeowner (primary)
- Technician

#### Assumptions
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.

#### Steps
1. Homeowner has need to schedule appointment
   1. Homeowner is notified that in-person audit is available
   2. Homeowner has registered and needs an initial appointment for connecting appliances
2. Homeowner opens calendar view for upcoming appointments based on the service
3. Technicians' availability is presented on the calendar
4. Homeowner selects a date and time for appointment
5. Homeowner receives notification of upcoming appointment prior to.
6. Homeowner is notified when appointment is completed.

#### Non-Functional 
**Initial Appointment duration:** time to conduct must not exceed 1 hour.

#### Issues
What if there are no times available for an initial appointment?


### Use Case 2-2. Modifying Scheduled Appointment

#### Description

Homeowners can reschedule or cancel a previously scheduled appointment with a technician.

#### Actors
- Homeowner (primary)
- Technician

#### Assumptions
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has previously scheduled an appointment for some time that hasn’t passed yet.

#### Steps
1. Homeowner navigates to the ‘appointment’ section of the application.
2. Homeowner selects “reschedule or cancel an appointment”.
3. Homeowner interacts with the calendar to reschedule or cancel their appointment.
4. Relevant technician is alerted of the modified appointment time.

#### Non-Functional
- Fault tolerance: rescheduling an appointment must be able to tolerate the sudden disconnection of the homeowner. 
- Timeframe: Homeowner may only freely reschedule an appointment if the previously scheduled appointment is greater than 48 hours in the future. If it is sooner than that, the homeowner must pay a small fee. 

#### Issues
None


### Use Case 2-3. Conducting an In-Person Energy Audit of a Home 

#### Description

Technician interacts with the system to conduct an energy audit of a homeowner’s home by working through an interactive checklist and recording data. 

#### Actors
- Technician (primary)
- Homeowner 

#### Assumptions
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has scheduled an appointment for the current time. 
- Technician has arrived at the home and is prepared to begin the audit. 

#### Steps
1. Technician navigates to the ‘audit checklist’.
2. Technician works through the checklist, while recording important data on aspects of the home such as: insulation, appliances and lights. 
3. Technician completes the audit and the system emails the homeowner the recorded findings. 
4. Homeowner is emailed a customer-feedback survey. 

#### Variations
3.1. If Technician finds any safety hazards, they will alert the homeowner and explain the problem before leaving. 

#### Non-Functional
- Timeframe: Time to conduct audit should be under 2 hours. 

#### Issues
None


### Use Case 3-1. View Dashboard

#### Description

The dashboard allows users to view detailed information about the energy consumption of their appliances in an intuitive visual format that includes graphs.

#### Actors
- Homeowner (primary)

#### Assumptions
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.
- The homeowner has connected at least one smart appliance to their mobile device which EcoPower can read data from.

#### Steps
1. Homeowner navigates to the "Dashboard" section of the application
2. Homeowner can scroll up or down to view information if needed
3. Homeowner can interact with graphs to enlarge them, explore specific time periods, and view different types of visualizations.

#### Issues
None

### Use Case 3-2. High Energy Usage Warnings

#### Description

When one or more connected appliances consumes an above average amount of energy, the graph associated with it will have a warning message which allows users to get recommendations on how to improve energy usage.

#### Actors
- Homeowner (primary)
- Connected devices

#### Assumptions
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.
- The homeowner has connected at least one smart appliance to their mobile device which EcoPower can read data from.
- One connected smart appliance uses an above average amount of energy.

#### Steps
1. Homeowner navigates to the "Dashboard" section of the application
2. Homeowner sees a warning message on one of the graphs
3. Homeowner interacts with warning message to enlarge it
4. Homeowner navigates to a recommendations page from warning message
5. Homeowner chooses to follow a recommendation or chooses to ignore the warnings

#### Variations

3.1 Homeowner interacts with graph associated with warning message

3.2 Homeowner continues to see warning message until they interact with it and chooses next steps

#### Issues
None


### Use Case 3-3. Remotely Control Power to Appliance

#### Description

Homeowners can remotely cut or restore power to any connected device.

#### Actors
- Homeowner (primary)
- Connected device

#### Assumptions
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has connected at least one device to the app.

#### Steps
1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects “manage connected devices”.
3. Homeowner selects the device to cut or restore power to. 
4. System sends a signal to the power meter attached to the connected device and tells it to stop or start the flow of electricity. 

#### Issues
None



## Contributions

|Team Member Name|Task|Contributed by|
|------|------|------|
|Leslie|UC 3-3|created textual use case|
|Leslie|system description|added to system description|
|Leslie|UC 2-3|created textual use case|
|Leslie|UC 2-2|created textual use case|
|Jenessa|system description|started system description|
|Jenessa|UC 3-1|created textual use case|
|Amanda|UC 3-2|created textual use case|
|Amanda|use case diagram|updated use case diagram on drawIO for analytics dashboard service|
|Amanda|system description|updated system description|
|Brent|UC 2-1|created textual use case|
|Anmol|UC 1-2|created textual use case|
|Anmol|UC 1-3|created textual use case|
|Fawzan|UC 1-1|created textual use case|
|Fawzan|Writeup|reordered the use cases in more of a conceptual sense|
|Brent|use case diagram|created diagram and produced scheduling micro service|
|Fawzan|use case diagram| produced use case diagram for registration service|
|Leslie|use case diagram|updated use case diagram to include connected devices as an actor|


