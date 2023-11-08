# Registration Microservice

![Activity_RegistrationMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-3/Activity_RegistrationMicroservice.png)

Description: The user starts the registration process by filling the forms fields and clicking the signup button in the front-end. When the user signs up, the UI signals the registration service to add a user to the database. If the user does not exist, a new entry is placed in the database, and a successful return value is returned. If the user already exists, a failing return message is sent. 

This resulting return message is then displayed to the Homeowner, and based on that message they either continue the registration process and connect their first device, or either try signing up again with different credentials or login with their existing account. They then start the device registration process by filling out and submitting the form with their device information. This signals the Registration Service to authenticate that the given user exists. If the user exists, write a new entry to the device table; otherwise skip and return an error message. The resulting return message is then sent back to the homeowner where they have successfully registered an account and a device.

# Scheduling Microservice
![Activity_SchedulingMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/Activity_SchedulingMicroservice.png)

Description: For scheduling an in-person appointment with the homeowner, the technician first fills out their availability into the calendar UI, and it is then stored in the scheduling database. To view the available time slots, the homeowner accesses the calendar button on the EcoPower app, which displays all the options graphically. The homeowner then chooses a suitable slot and schedules the appointment. If the time slot is not valid, they can update the information in the app. 

The scheduling service then accepts the new appointment and updates the calendar and the scheduling db with this information. The technician is alerted of this appointment via the scheduling service, and they perform the audit at that time. After the audit, the technician generates a checklist which is provided to the Analytics Service, which verifies it. The audit is now successfully completed and the technician can sign off. The Homeowner can view the final report in the UI.

# Analytics Microservice

![Activity_AnalyticsMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/assets/75967325/3e41601b-8191-418e-8e89-479e5424c887)

Description: Assuming the user has already logged in using a different service, the user navigates to the dashboard. Loading the dashboard requires checking the Registration Service for a username, then getting a list of devices for that user. Use the Analytics Database to get energy usage data for those devices and display it on the dashboard. Also check if an audit result is newly available, and if so, include a link on the dashboard. The user can navigate the dashboard once it's loaded. If a device has an energy usage warning, then the user can choose to view it in more detail by navigating to the warning message or device graph. The device graph also links to the warning message. The warning message links to recommendations for addressing the high energy usage, and the user can choose a recommendation to follow to mark the message as read. The activity has now ended.