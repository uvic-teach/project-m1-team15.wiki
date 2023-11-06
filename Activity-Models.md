Specify the major process activity of your application with an activity diagram with regions (swim lanes). On your Wiki, create a section "Activity Model" where you include the Activity Diagrams. Please add a textual explanation (not just the diagram).

# Registration Microservice

![Activity_RegistrationMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/Activity_RegistrationMicroservice.png)

The user starts the registration process by filling the forms fields and clicking the signup button in the front-end. Here we are assuming that the homeowner has entered a valid email and username. When the user signs up, the UI signals the registration service to add a user to the database. If the user does not exist, a new entry is placed in the database, and a successful return value is returned. If the user already exists, a failing return message is sent. 

This return message is then 

Assuming the user has already logged in using a different service, the user navigates to the dashboard. Loading the dashboard requires checking the Registration Service for a username, then getting a list of devices for that user. Use the Analytics Database to get energy usage data for those devices and display it on the dashboard. Also check if an audit result is newly available, and if so, include a link on the dashboard. The user can navigate the dashboard once it's loaded. If a device has an energy usage warning, then the user can choose to view it in more detail by navigating to the warning message or device graph. The device graph also links to the warning message. The warning message links to recommendations for addressing the high energy usage, and the user can choose a recommendation to follow to mark the message as read. The activity has now ended.

# Scheduling Microservice
![Activity_SchedulingMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/Activity_SchedulingMicroservice.png)

Description: blah blah blah here

# Analytics Microservice

![Activity_AnalyticsMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/assets/75967325/3e41601b-8191-418e-8e89-479e5424c887)

Description: Assuming the user has already logged in using a different service, the user navigates to the dashboard. Loading the dashboard requires checking the Registration Service for a username, then getting a list of devices for that user. Use the Analytics Database to get energy usage data for those devices and display it on the dashboard. Also check if an audit result is newly available, and if so, include a link on the dashboard. The user can navigate the dashboard once it's loaded. If a device has an energy usage warning, then the user can choose to view it in more detail by navigating to the warning message or device graph. The device graph also links to the warning message. The warning message links to recommendations for addressing the high energy usage, and the user can choose a recommendation to follow to mark the message as read. The activity has now ended.