Specify the major process activity of your application with an activity diagram with regions (swim lanes). On your Wiki, create a section "Activity Model" where you include the Activity Diagrams. Please add a textual explanation (not just the diagram).

# Registration Microservice

![Activity_RegistrationMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/Activity_RegistrationMicroservice.png)

# Scheduling Microservice
![Activity_SchedulingMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/commit/d27f415abbf67bd962f18a2ae7c0dee7b5095951#diff-2e654df32c7290477a03c2b29a02d4631c1808880f7901626db3331188e5fde2)

Description: blah blah blah here

# Analytics Microservice

![Activity_AnalyticsMicroservice drawio](https://github.com/uvic-teach/project-m1-team15/assets/75967325/3e41601b-8191-418e-8e89-479e5424c887)

Description: Assuming the user has already logged in using a different service, the user navigates to the dashboard. Loading the dashboard requires checking the Registration Service for a username, then getting a list of devices for that user. Use the Analytics Database to get energy usage data for those devices and display it on the dashboard. Also check if an audit result is newly available, and if so, include a link on the dashboard. The user can navigate the dashboard once it's loaded. If a device has an energy usage warning, then the user can choose to view it in more detail by navigating to the warning message or device graph. The device graph also links to the warning message. The warning message links to recommendations for addressing the high energy usage, and the user can choose a recommendation to follow to mark the message as read. The activity has now ended.