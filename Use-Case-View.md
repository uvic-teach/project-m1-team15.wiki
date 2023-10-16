# Use Case Diagram

The Use-Case Diagram implements the individual use cases from the following microservices:

- [User Registration](#user-registration)
- [Data Analysis](#data-analysis)
- [Appointment Scheduling](#appointment-scheduling)


![Use Case Diagram Milestone 1 drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-1/final%20Use%20Case%20Diagram%20Milestone%201.drawio.png)

# Use Cases

<h1 id="user-registration">User Registration</h1>

### UC 1-1. User Registration

**Description:**  
Homeowners can register for the service.

**Actors:**
- Homeowner (primary)

**Assumptions:**
- The homeowner has downloaded EcoPower on their device and has internet access.
- The homeowner has an understanding of the English language and knows the appropriate details.

**Steps:**
1. Homeowner accesses the application
2. Homeowner accesses the Registration page
3. Homeowner enters their personal details
4. Homeowner enters their house size and details
5. Homeowner connects their smart devices to their account
6. Homeowner books an initial consultation appointment

**Variations:**  
None

**Issues:**  
None

### UC 1-2. Connecting Electronic Devices

**Description:**  
Homeowners can add/connect a new device.

**Actors:**
- Homeowner (primary)
- Connected devices

**Assumptions:**
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.

**Steps:**
1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects "Add EcoPower supported device".
3. Homeowner selects their device from the list, and clicks "Add to My Profile".

**Variations:**  
2.1 Homeowner's desired device might not be visible, if it is not supported.

**Issues:**  
None

### UC 1-3. Removing Connected Electronic Devices

**Description:**  
Homeowners can delete a connected device from their dashboard.

**Actors:**
- Homeowner (primary)
- Connected Device

**Assumptions:**
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.

**Steps:**
1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects “Manage connected devices”.
3. Homeowner selects their device from the list, and clicks "Remove from My Profile".

**Variations:**  
None

**Issues:**  
None

<h1 id="appointment-scheduling">Appointment Scheduling</h1>

### UC 2-1. Scheduling Appointment

**Description:**  
Homeowners can schedule an in-person appointment with a technician to service their home.

**Actors:**
- Homeowner (primary)
- Technician

**Assumptions:**
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.

**Steps:**
1. Homeowner has need to schedule appointment
   1. Homeowner is notified that in-person audit is available
   2. Homeowner has registered and needs an initial appointment for connecting appliances
2. Homeowner opens calendar view for upcoming appointments based on the service
3. Technicians' availability is presented on the calendar
4. Homeowner selects a date and time for appointment
5. Homeowner receives notification of upcoming appointment prior to.
6. Homeowner is notified when appointment is completed.

**Non-Functional:**  
Initial Appointment duration: time to conduct must not exceed 1 hour.

**Issues:**  
What if there are no times available for an initial appointment?

### UC 2-2. Modifying Scheduled Appointment

**Description:**  
Homeowners can reschedule or cancel a previously scheduled appointment with a technician.

**Actors:**
- Homeowner (primary)
- Technician

**Assumptions:**
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has previously scheduled an appointment for some time that hasn’t passed yet.

**Steps:**
1. Homeowner navigates to the ‘appointment’ section of the application.
2. Homeowner selects “reschedule or cancel an appointment”.
3. Homeowner interacts with the calendar to reschedule or cancel their appointment.
4. Relevant technician is alerted of the modified appointment time.

**Non-Functional:**
- Fault tolerance: rescheduling an appointment must be able to tolerate the sudden disconnection of the homeowner. 
- Timeframe: Homeowner may only freely reschedule an appointment if the previously scheduled appointment is greater than 48 hours in the future. If it is sooner than that, the homeowner must pay a small fee. 

**Issues:**  
None

### UC 2-3. Conducting an In-Person Energy Audit of a Home 

**Description:**  
Technician interacts with the system to conduct an energy audit of a homeowner’s home by working through an interactive checklist and recording data. 

**Actors:**
- Technician (primary)
- Homeowner 

**Assumptions:**
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has scheduled an appointment for the current time. 
- Technician has arrived at the home and is prepared to begin the audit. 

**Steps:**
1. Technician navigates to the ‘audit checklist’.
2. Technician works through the checklist, while recording important data on aspects of the home such as: insulation, appliances and lights. 
3. Technician completes the audit and the system emails the homeowner the recorded findings. 
4. Homeowner is emailed a customer-feedback survey. 

**Variations:**  
3.1. If Technician finds any safety hazards, they will alert the homeowner and explain the problem before leaving. 

**Non-Functional:**
- Timeframe: Time to conduct audit should be under 2 hours. 

**Issues:**  
None

<h1 id="data-analysis">Data Analysis</h1>

### UC 3-1. View Dashboard

**Description:**
The dashboard allows users to view detailed information about the energy consumption of their appliances in an intuitive visual format that includes graphs.

**Actors:**
- Homeowner (primary)

**Assumptions:**
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.
- The homeowner has connected at least one smart appliance to their mobile device which EcoPower can read data from.

**Steps:**
1. Homeowner navigates to the "Dashboard" section of the application
2. Homeowner can scroll up or down to view information if needed
3. Homeowner can interact with graphs to enlarge them, explore specific time periods, and view different types of visualizations.

**Variations:** 
2.1 If audit results are available, Homeowner can see message on UI directing them to audit results.

**Issues:**  
None

### UC 3-2. High Energy Usage Warnings

**Description:**  
When one or more connected appliances consumes an above average amount of energy, the graph associated with it will have a warning message which allows users to get recommendations on how to improve energy usage.

**Actors:**
- Homeowner (primary)
- Connected devices

**Assumptions:**
- The homeowner has installed EcoPower on their mobile device and has created an account on the application.
- The homeowner is logged into their account.
- The homeowner has connected at least one smart appliance to their mobile device which EcoPower can read data from.
- One connected smart appliance uses an above average amount of energy.

**Steps:**
1. Homeowner navigates to the "Dashboard" section of the application
2. Homeowner sees a warning message on one of the graphs
3. Homeowner interacts with warning message to enlarge it
4. Homeowner navigates to a recommendations page from warning message
5. Homeowner chooses to follow a recommendation or chooses to ignore the warnings

**Variations:**  
2.1 If audit results are available, Homeowner can see message on UI directing them to audit results.
3.1 Homeowner interacts with graph associated with warning message  
3.2 Homeowner continues to see warning message until they interact with it and chooses next steps

**Issues:**  
None

### UC 3-3. Remotely Control Power to Appliance

**Description:**  
Homeowners can remotely cut or restore power to any connected device.

**Actors:**
- Homeowner (primary)
- Connected device

**Assumptions:**
- Homeowner has installed EcoPower on their mobile device and has created an account on the application.
- Homeowner is logged into their account.
- Homeowner has connected at least one device to the app.

**Steps:**
1. Homeowner navigates to the dashboard section of the application.
2. Homeowner selects “manage connected devices”.
3. Homeowner selects the device to cut or restore power to. 
4. System sends a signal to the power meter attached to the connected device and tells it to stop or start the flow of electricity. 

**Issues:**  
None