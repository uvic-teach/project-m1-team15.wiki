# User Registration

For the User Registration System, we are using the Singleton pattern. This pattern lets us make a single instance of the database and application that is used throughout the project. In addition, the Decorator pattern is repeatedly use throughout our Flask application and in particular, it helps in declaring the root. Finally, the Factory pattern is useful to create the app with different configs. 



# Appointment Scheduling

For the Scheduling System, the Observer design pattern seems the most appropriate. This pattern allows for a one-to-many relationship between objects, enabling them to be informed of changes and updates. So, the other microservices can be easily notified regarding any updates for the current or future appointment schedules for EcoPower customers.

# Data Analytics  

The implementation of this microservice will utilize three different design patterns:  

- **Event Sourcing:** This is a behavioral pattern that will be used for data gathering and storage. All changes to an application state will be stored as a sequence of events, where each event represents a change of state. This will allow for easy replay of events to rebuild the state of the system if necessary.  

- **Command Query Responsibility Segregation (CQRS):** This is a behavioral pattern that will be used for data calculations. The write model and read model will be separated. The write model will be responsible for handling commands that change the state of the system. The read model will be responsible for handling queries that retrieve data from the system. Each model can be optimized easily for their distinct purposes, which will improve scalability and performance.  

- **Model-View-Controller (MVC):** This is a structural pattern that will be used to display the user dashboard. The pattern involves three components: the model (data), the view (user interface), and the controller (system logic). This approach will allow for easier application maintenance due to the separation of concerns.  