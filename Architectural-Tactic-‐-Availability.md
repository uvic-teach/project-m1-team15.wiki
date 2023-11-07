# Tasks (REMOVE BEFORE SUBMISSION)
Work through the checklist of deciding on how to address the quality attribute of Availability in your system. (See Week 7's lecture/reading content.) Select appropriate architectural tactics to ensure availability based on your decisions. Your architecture should use at least three architectural availability tactics. 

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

# Possible Tactics (REMOVE BEFORE SUBMISSION)
- Ping/echo. In this tactic, an asynchronous request/response message pair is exchanged between nodes; it is used to determine reachability and the round-trip delay through the associated network path. In addition, the echo indicates that the pinged component is alive. The ping is often sent by a system monitor. Ping/echo requires a time threshold to be set; this threshold tells the pinging component how long to wait for the echo before considering the pinged component to have failed (“timed out”). Standard implementations of ping/echo are available for nodes interconnected via Internet Protocol (IP).

- Sanity checking. This tactic checks the validity or reasonableness of specific operations or outputs of a component. It is typically based on a knowledge of the internal design, the state of the system, or the nature of the information under scrutiny. It is most often employed at interfaces, to examine a specific information flow.

- Exception detection. This tactic focuses on the detection of a system condition that alters the normal flow of execution.

- Redundant spare. This tactic refers to a configuration in which one or more duplicate components can step in and take over the work if the primary component fails. This tactic is at the heart of the hot spare, warm spare, and cold spare patterns, which differ primarily in how up-to-date the backup component is at the time of its takeover.

- Rollback. A rollback permits the system to revert to a previous known good state (referred to as the “rollback line”)—rolling back time—upon the detection of a failure. Once the good state is reached, then execution can continue. This tactic is often combined with the transactions tactic and the redundant spare tactic so that after a rollback has occurred, a standby version of the failed component is promoted to active status. Rollback depends on a copy of a previous good state (a checkpoint) being available to the components that are rolling back. Checkpoints can be stored in a fixed location and updated at regular intervals, or at convenient or significant times in the processing, such as at the completion of a complex operation.

- Exception handling. Once an exception has been detected, the system will handle it in some fashion. The easiest thing it can do is simply to crash—but, of course, that’s a terrible idea from the point of availability, usability, testability, and plain good sense. There are much more productive possibilities. The mechanism employed for exception handling depends largely on the programming environment employed, ranging from simple function return codes (error codes) to the use of exception classes that contain information helpful in fault correlation, such as the name of the exception, the origin of the exception, and the cause of the exception Software can then use this information to mask or repair the fault.

- Retry. The retry tactic assumes that the fault that caused a failure is transient, and that retrying the operation may lead to success. It is used in networks and in server farms where failures are expected and common. A limit should be placed on the number of retries that are attempted before a permanent failure is declared.

- Graceful degradation. This tactic maintains the most critical system functions in the presence of component failures, while dropping less critical functions. This is done in circumstances where individual component failures gracefully reduce system functionality, rather than causing a complete system failure.

- Transactions. Systems targeting high-availability services leverage transactional semantics to ensure that asynchronous messages exchanged between distributed components are atomic, consistent, isolated, and durable—properties collectively referred to as the “ACID properties.” The most common realization of the transactions tactic is the “two-phase commit” (2PC) protocol. This tactic prevents race conditions caused by two processes attempting to update the same data item at the same time.

- Exception prevention. This tactic refers to techniques employed for the purpose of preventing system exceptions from occurring. The use of exception classes, which allows a system to transparently recover from system exceptions, was discussed earlier. Other examples of exception prevention include error-correcting code (used in telecommunications), abstract data types such as smart pointers, and the use of wrappers to prevent faults such as dangling pointers or semaphore access violations. Smart pointers prevent exceptions by doing bounds checking on pointers, and by ensuring that resources are automatically de-allocated when no data refers to them, thereby avoiding resource leaks.
