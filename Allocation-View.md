# Deployment Diagram
![Deployment Diagram-2 drawio](https://github.com/uvic-teach/project-m1-team15/assets/75967325/13f1c7a6-6efb-4224-ad35-dd5e60df285f)

**Description:**  
Each Ecopower Microservice operates within its own dedicated Azure Container Application, all seamlessly integrated into a unified Azure Container Application Environment. The three distinctive Azure Container Applications include User Registration, Appointment Scheduling, and Data Analysis, all developed in Python using the robust Flask Framework.

Furthermore, within the Azure Container App Environment, we introduce an essential component named "ecopowerregistry." This is an Azure Container Registry which serves  for efficiently managing and updating Docker containers throughout the development process.

These microservices communicate to eachother through HTTP REST APIs. It's worth noting that these endpoints, while confined to the Azure Container Application and safeguarded within a virtual network, are temporarily made accessible to the public to showcase the initial skeleton implementation of the API framework.

## User Registration Microservice

Github Repository

Endpoint: https://ecopower-registration--q2gy0u5.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/

## Appointment Scheduling Microservice

Github Repository

Endpoint:

## Data Analysis Microservice

Github Repository

Endpoint: https://ecopower-analytics--87vudli.mangostone-dbcf4991.canadacentral.azurecontainerapps.io/

// Describe/show evidence of successful deployment of skeleton microservice stubs?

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