For each microservice, describe the stateful bahviour with a UML Statemachine. Make sure that the Statemachines are able to communicate with appropriate events (or messages) that are also consistent with your Sequence Diagrams (update if need be) and Activity Diagrams (see below). On your Wiki, create a section "State Models" where you include the Statemachine Diagrams. Please add a textual explanation (not just the diagrams).

# Registration Microservice
# Scheduling Microservice
# Analytics Microservice
![State Diagram (Analytics Dashboard)](https://github.com/uvic-teach/project-m1-team15/blob/main/State%20Diagram%20(Analytics%20Dashboard).drawio)
**Description**  
The analytics system has six states:
- Initial Pseudostate: This is the starting state of the dashboard. When a user creates an account, the dashboard enters this state. The list of the user’s smart home devices is retrieved.
- Data Polling: After initialization, the dashboard enters this state. It routinely polls data from the smart home devices about their states and energy consumption.
- Data Calculation: Once the data is polled, the dashboard enters this state. It performs calculations such as average energy consumption over time.
- Data Display: After calculations, the dashboard enters this state. It displays the data to users in the form of easy-to-read graphs in a dashboard format.
- Idle: If there is no new data or user interactions, the dashboard enters this idle state.
- Update: If there are any changes in device states or new data available, the dashboard goes back to the Data Polling state from either the Idle or Data Display states.  

These states and transitions form a cycle that continues as long as the user is interacting with the dashboard or there are changes in device states or new data available.