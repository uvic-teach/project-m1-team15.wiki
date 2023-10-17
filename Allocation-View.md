# Deployment Diagram
![Deployment Diagram-2 drawio](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-2/Deployment%20Diagram-2.png)

**Description:**  

Each Ecopower Microservice operates within its own dedicated Azure Container Application, all seamlessly integrated into a unified Azure Container Application Environment. The three distinctive Azure Container Applications include User Registration, Appointment Scheduling, and Data Analysis, all developed in Python using the robust Flask Framework.

Furthermore, within the Azure Container App Environment, we introduce an essential component named "ecopowerregistry." This is an Azure Container Registry which serves  for efficiently managing and updating Docker containers throughout the development process.

These microservices communicate to eachother through HTTP REST APIs. It's worth noting that these endpoints, while confined to the Azure Container Application Environment and safeguarded within a virtual network, are temporarily made accessible to the public to showcase the initial skeleton implementation of the API framework.

## User Registration Microservice

Github Repository: https://github.com/fawzanhussain/ecopower-registration

Endpoints: 

- Root: https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/

- createUser: https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users

- getUser: [https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>](https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/<username>)

- deleteUser: [https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>](https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>)

- createDevice: [https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>/devices](https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/<username>/devices)

- removeDevice: [https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>/devices](https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/<username>/devices)

- getAllDevices: [https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/\<username\>/devices/\<deviceid\>](https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/users/<username>/devices/<deviceid>)

## Appointment Scheduling Microservice

Github Repository: https://github.com/anmol-bhalla/EcoPower-Scheduling

Endpoints: 

- Root: https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/

- getEvent: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>)

- deleteEvent: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>)

- editEvent: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>)

- createEvent: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>)

- getAudit: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>/audit](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>/audit)

- createAudit: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>/audit](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>/audit)

- deleteAudit: [https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<event\>/audit](https://ecopower-scheduling--htrky3f.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<event>/audit)

## Data Analysis Microservice

Github Repository: https://github.com/jenessahiggs/ecopower-analytics

Endpoints: 

- Root: https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/

- getData: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<consumption\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<consumption>)

- deleteData: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<consumption\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<consumption>)

- startAnalytics: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<deviceinfo\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<deviceinfo>)

- getAnalytics: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<deviceinfo\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<deviceinfo>)

- deleteAnalytics: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<deviceinfo\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<deviceinfo>)

- getRecommendations: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<recommendations\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<recommendations>)

- removeRecommendations: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/\<recommendations\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/data/<recommendations>)

- auditResultsAvail: [https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/scheduling/\<username\>](https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/api/scheduling/<username>)

# Team Responsibility Table
This table shows which team members are working on each microservice component:

| Microservice                            | Team Member |
|-----------------------------------------|-------------|
| User Registration ("Registration")      |  Brent      |
|                                         |  Fawzan     |
| Appointment Scheduling ("Scheduling")   |  Leslie     |
|                                         |  Anmol      |
| Data Analysis ("Analytics")             |  Amanda     |
|                                         |  Jenessa    |