# Tasks  
Work through the checklist of deciding on how to address the quality attribute of Availability in your system. (See Week 7's lecture/reading content.) Select appropriate architectural tactics to ensure availability based on your decisions. Your architecture should use at least three architectural availability tactics. 

Create section "Architecture Tactics - Availability" where you 
1. include your check list 
2. the architecture tactic you selected 
3. how this tactic is manifested in your design 
4. how you plan to test whether your quality attribute objective will be met. 

# Checklist

1. Allocation of responsibility
- All microservices should be available at least 99% of the time for user satisfaction, as users may register/login, book appointments, or view the analytics dashboard at any time. The analytics dashboard should be consistently polling data from smart devices. Each microservice should be responsible for their own failure detection, prevention, and repairs.

2. Coordination model
- Each microservice should coordinate their own work under faulty conditions, as well as their own repairs and reintroduction. Multiple microservices may work together for integration faults.

3. Data model
- The User Registration data will need to be highly available as it is used by the other microservices. The other microservice databases should also be available at least 99% of the time for user satisfaction, as users may book/change appointments or view the analytics dashboard at any time. Failures due to unavailable/incorrect data include: missed appointments, incorrect device analytics, users unable to login. Faulty data should be recovered if possible.

4. Management of resources
- The list of user devices is required for all services to meet availability attributes. Resource consumption could be modelled using the database sizes.

5. Mapping among architectural elements
- Any of the microservices could produce faulty behaviour. All microservices can be quickly reconfigured and deployed. Any affected artifacts should be taken offline during this time.

6. Binding time decisions
- The availability plan should work for all variations.

7. Choice of technology
- Each microservice team can choose their own programming language(s). Microsoft Azure was chosen to host the project.
