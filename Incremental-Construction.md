# Construction Goals for Milestone 3

## User Registration

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| Design database | Involved determining essential fields  | Yes  |     See the Database Schema Wiki Page                                                                   |
| Deploy database |  Database deployed in PostgreSQL Azure Database | Yes | Cheapest plan was 1 vCore(s), 5 GG, at ecopower-userdata.postgres.database.azure.com (roughly 40 $ a month)|
| Code for UC 1-1 | See use case for details  | Yes        |  Implemented register_user, get_user, register_device, get_all_devices |
| Code for UC 1-2 |  See use case for details   | Yes        | Implemented register_user, get_user, register_device, get_all_devices |

## Appointment Scheduling

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| Design database |   Involved determining essential fields  |      Yes      |   See the Database Schema Wiki Page                                                         |
| Deploy database |  Database Deployed on PostgreSQL Heroku Database |  Yes   |   Cheapest plan was 5$ a month at ec2-34-202-53-101.compute-1.amazonaws.com|
| Code for UC 2-1 |  See use case for details  | Yes  | Implemented createTechnician, getTechnician, createAppointment, getAppointment |
| Code for UC 2-2 |   See use case for details    |  Yes    |  Implemented createTechnician, getTechnician, createAppointment, getAppointment |

## Data Analytics

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| Design database | Database is planned, and script was created for desired tables/columns | Yes| Plan in Database Schema wiki page |
| Deploy database |  Database Deployed on PostgreSQL Heroku Database   | Yes  | Cheapest plan was 5$ a month at ec2-3-212-70-5.compute-1.amazonaws.com   |
| Code for UC 3-1 | See use case for details | Yes         | Implemented add_raw_data, get_analytics, get_analytics_device  |
| Code for UC 3-2 | See use case for details  | Yes        | Implemented add_raw_data, get_analytics, get_analytics_device  |

# Construction Goals for Milestone 4

## User Registration

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| UI for UC 1-1   | Milestone 3 tested API with Postman   | Yes | Uses cli app in ecopower-frontend microservice (see demo)          |
| UI for UC 1-2   | Milestone 3 tested API with Postman   | Yes | Uses cli app in ecopower-frontend microservice (see demo)          |
| Code/UI for UC 1-3 |                                | Yes | Implemented API and front end uses cli app (see demo)              |                                   

Note: Focus on device-related tasks for Milestone 4

## Appointment Scheduling

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| UI for UC 2-1 | Milestone 3 tested API with Postman  | Yes | Uses cli app in ecopower-frontend microservice (see demo)                                            |
| UI for UC 2-2 | Milestone 3 tested API with Postman  | Yes | Uses cli app in ecopower-frontend microservice (see demo)                                                                       |
| Code/UI for UC 2-3 |                              | No         |                                                                        |

## Data Analytics

| Task            | Details                           | Completed? | Notes                                                                  |
|-----------------|-----------------------------------|------------|------------------------------------------------------------------------|
| UI for UC 3-1 | Milestone 3 was tested API with Postman | Yes | Uses cli app in ecopower-frontend microservice (see demo) |
| UI for UC 3-2 | Milestone 3 was tested API with Postman | Yes | Uses cli app in ecopower-frontend microservice (see demo) |
| Code for UC 3-2 | Milestone 3 did not include functionality for recommendations | Yes | Implemented get_recommendations API and front end connection |
| Code for UC 3-1 and 3-2 | Missing functionality for audit available check | No | Scheduling microservice was not able to complete API for this, so unable to meet this requirement in Analytics microservice. |
| Code/UI for UC 3-3 | See use case for details | No | Out of scope for this microservice, required major refactor to multiple microservices. Will not implement. |