# Checklist

1. Allocation of responsibility
- All microservices should be available at least 99% of the time for user satisfaction, as users may register/login, book appointments, or view the analytics dashboard at any time. The analytics dashboard should be consistently polling data from smart devices. Each microservice should be responsible for their own failure detection, prevention, and repairs.

2. Coordination model
- Each microservice should coordinate their own work under faulty conditions, as well as their own repairs and reintroduction. Multiple microservices may work together for integration faults.

3. Data model
- The User Registration data will need to be highly available as it is used by the other microservices. The other microservice databases should also be available at least 99% of the time for user satisfaction, as users may book/change appointments or view the analytics dashboard at any time. Failures due to unavailable/incorrect data include: app crashing, missed appointments, incorrect device analytics, users unable to login, and incomplete user profiles. Faulty data should be recognized and repaired as soon as possible.

4. Management of resources
- The list of user devices is required for all services to meet availability attributes. Resource consumption could be modeled using the database sizes.

5. Mapping among architectural elements
- Any of the microservices could produce faulty behavior. All microservices can be quickly reconfigured and deployed. Any affected artifacts should be taken offline during this time. Unavailability may be predicted when there are scheduled system outages.

6. Binding time decisions
- The availability plan should work for all variations.

7. Choice of technology
- Microsoft Azure was chosen to host the project. Python is being used as the primary programming language, with Flask and VSCode. This gives us an advantage as Python is a relatively simple language and is quick to debug.

# Selected Tactics

## Registration Microservice
The registration microservice is using time stamps and exception handling for covering availability detection. The time stamps will be manifested by leveraging the python datetime library, and recording when any writing is done to the databases; this will be contained in a creation_date column. The exception handling will be manifested by wrapping critical operations in a try/except clause.

## Scheduling Microservice
The Scheduling Microservice is using time stamps, exception handling and sanity checking for covering availability detection. Time stamps will be used via the datetime library and will record the moment in time when an appointment is scheduled/rescheduled. This data will be stored in the appointment database. Exception handling will be used by putting all critical operations in a try/except statement to avoid exceptions being thrown. Sanity checking will be used to verify that all appointments scheduled/rescheduled are valid appointments (with a reasonable upcoming date and location, given the user's information).

## Data Analytics Microservice
The data analytics is using ping/echo and exception handling. Ping/echo will be manifested by pinging analytics microservice for asynchronous API call to determine if audit results are available. The exception handling will be handled similar to registration microservice, by wrapping critical operations in a try/except clause.

# Testing Availability

We plan to test whether availability is met by running a set piece of code that contains exception handling branches and observing the database to see whether the operations contain an allocated timestamp. We should expect the timestamp to be within 2-3 minutes of executing the command. 
