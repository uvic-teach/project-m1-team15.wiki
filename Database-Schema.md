# Registration

# Scheduling
The database schema for this microservice will have two collections: Technician data and Appointment info.
The technician data collection will store information about the technician. This table will be called `Technician`. A single data point in this collection will contain the following fields:

- `id`: A unique identifier for the data collection record.
- `username`: A unique identifier for the technician.
- `email`: technician's associated email.

The Appointment info will contain all the necessary information about the suitable time slot and will be called `Appointment`. A single data point in this collection will contain the following fields:
- `id`: A unique identifier for the data collection record.
- `time`: The time chosen for the appointment.
- `confirmation_status`: Final update about the status of the appointment.

# Data Analytics
The database schema for this microservice will have two collections: raw data and calculated data.  
The raw data collection will store the data collected from the user's connected smart devices. This table will be called `RawData`. A single data point in this collection will contain the following fields:  
- `id`: A unique identifier for the data collection record
- `userID`: A unique identifier for the user who owns the appliance.
- `applianceID`: A unique identifier for the appliance.
- `time_created`: The time at which the data was collected.
- `value`: The raw data collected from the appliance.  

The calculated data collection will store the results on calculations performed on the raw data. This table will be called `CalculatedData`. A single data point in this collection will contain the following fields:
- `id`: A unique identifier for the data calculation record
- `userID`: A unique identifier for the user who owns the appliance.
- `applianceID`: A unique identifier for the appliance.
- `time_updated`: The time at which the calculation was updated.
- `type`: The type of calculation performed (ex: average energy consumption over time).
- `result`: The result of the calculation.  
- `high_usage`: Boolean, true if the resulting value indicates that above average energy was used by the device.  
- `num_Associated_Records`: Number representing the number of records in RawData are used to calculate result  

Both of these collections will be partitioned by userID and applianceID to ensure efficiency and scalability. 
