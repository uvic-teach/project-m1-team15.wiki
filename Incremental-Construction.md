# Tasks  
This milestone is one of two major design and construction "sprints". Your system is not expected to be complete at the end of milestone 3, but defined parts of the system should be complete and deployable. Make sure that you deliberately plan the parts that you want to finish in this "sprint".

On you wiki, include a page "Incremental Construction" where you describe the construction goals for the two sprints (Milestone 3 and Milestone 4). Before submission, report what was achieved in terms of the Milestone 3 goals and which adjustments you had to make to Milestone 4 goals (if any). Be prepared to demo your Milestone 3 result in the lab.

# Construction Goals for Milestone 3

## User Registration

- Create and Deploy Database
- Finish code for UC 1-1
- Focus on the all user related stuff for Milestone 3

## Appointment Scheduling

- Create and Deploy Database
- Finish UC 2-1
- Finish UC 2-2

## Data Analytics

**Create and Deploy Database**  

The database schema for this microservice will have two collections: raw data and calculated data.  
The raw data collection will store the data collected from the user's connected smart devices. This table will be called `RawData`. A single data point in this collection will contain the following fields:  
- `id`: A unique identifier for the data collection record
- `userID`: A unique identifier for the user who owns the appliance.
- `applianceID`: A unique identifier for the appliance.
- `timestamp`: The time at which the data was collected.
- `value`: The raw data collected from the appliance.  

The calculated data collection will store the results on calculations performed on the raw data. This table will be called `CalculatedData`. A single data point in this collection will contain the following fields:
- `id`: A unique identifier for the data calculation record
- `userID`: A unique identifier for the user who owns the appliance.
- `applianceID`: A unique identifier for the appliance.
- `timestamp`: The time at which the calculation was updated.
- `type`: The type of calculation performed (ex: average energy consumption over time).
- `result`: The result of the calculation.  
- `high_usage`: Boolean, true if the resulting value indicates that above average energy was used by the device.  

Both of these collections will be partitioned by userID and applianceID to ensure efficiency and scalability.    

**Finish code for Use Case 3-1** 
 
**Finish code for Use Case 3-2**  

# Achieved Goals and Resulting Milestone 4 Goal Changes

# Construction Goals for Milestone 4
## User Registration
- Finish code for UC 1-2 and 1-3
- Focus on the all device related stuff for Milestone 4
## Appointment Scheduling
- Finish UC 2-3
## Data Analytics
- Finish code for UC 3-3
- Finish API for interfaces used by registration microservice to remove all data related to a user or device