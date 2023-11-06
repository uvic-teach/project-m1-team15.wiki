For each microservice component, identify or plan at least one design pattern that you have in your design. (It may be a pattern that you implement or even a pattern that's implied by the library or framework you are using.) On your Wiki, create a section "Design Patterns" where you describe each of these design patterns in general and how they manifest in your design.

# User Registration

For the User Registration System, we have decided to use the Abstract Factory System because it is simple to use, allows for scalable code and makes for good code quality. In terms of what we're doing, this Design Pattern helps our microservice combine various components together and allow them to become more cohesive. 

Link: https://flask.palletsprojects.com/en/2.3.x/patterns/appfactories/

# Appointment Scheduling

For the Scheduling System, the Observer design pattern seems the most appropriate. This pattern allows for a one-to-many relationship between objects, enabling them to be informed of changes and updates. So, the other microservices can be easily notified regarding any updates for the current or future appointment schedules for EcoPower customers.

# Data Analytics  

The implementation of this microservice will utilize three different design patterns:  

- **Event Sourcing:** This is a behavioral pattern that will be used for data gathering and storage. All changes to an application state will be stored as a sequence of events, where each event represents a change of state. This will allow for easy replay of events to rebuild the state of the system if necessary.  

- **Command Query Responsibility Segregation (CQRS):** This is a behavioral pattern that will be used for data calculations. The write model and read model will be separated. The write model will be responsible for handling commands that change the state of the system. The read model will be responsible for handling queries that retrieve data from the system. Each model can be optimized easily for their distinct purposes, which will improve scalability and performance.  

- **Model-View-Controller (MVC):** This is a structural pattern that will be used to display the user dashboard. The pattern involves three components: the model (data), the view (user interface), and the controller (system logic). This approach will allow for easier application maintenance due to the separation of concerns.  