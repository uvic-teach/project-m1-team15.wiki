# Primary Presentation

![AnalyticsModuleView](https://github.com/uvic-teach/project-m1-team15/blob/main/milestone-4/HighLevelModuleView.drawio.png)

# Element Catalog

**Registration Microservice**

This element represents the registration microservice and all it's components. See the associated module view. This element doesn't use any of the other services but it provides user and device information to both. 

**Scheduler Microservice**

This element represents the scheduler microservice and all it's components. See the associated module view. This element uses the registration and analytics services and provides audit data to the analytics service. 

**Analytics Microservice**

This element represents the analytics microservice and all it's components. See the associated module view. This element uses the registration and scheduler services and provides device analytics information to the scheduler service. 


# Context Diagram

N/A


# Variability Guide

There is no variation in this model.


# Rationale

The rationale for this design was to create three distinct services that function as independently as possible and maximize their availability. The individual design decisions for each microservice are specified in those views for [Registration](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Registration-Module-View), [Scheduling](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Scheduling-Module-View), and [Analytics](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Document-%E2%80%90-Analytics-Module-View).

Return to [Architecture Document](https://github.com/uvic-teach/project-m1-team15/wiki/Architecture-Package)