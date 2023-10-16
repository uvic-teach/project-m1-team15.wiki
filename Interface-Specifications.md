## User Registration
### createUser 
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### removeUser
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### authenticateUser
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getUser
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getAllDevices
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getDevice
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### addDevice
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met


### removeDevice
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

## Data Analysis
### getAnalytics 

**Syntax**

`getAnalytics(devices: string[], startDate: DateTime, endDate: Datetime): Analytics[]`

**Description**

Returns data about given devices from start to end dates.

**Parameters**
- devices (string[]): list of strings representing a `device_id` that identifies devices
- startDate (DateTime): earliest date and time to access data from
- endDate (Datetime): latest date and time to access data from

**Preconditions**

State date is before end date, and end date is not after current date and time. Start and end date are in PST.

**Postconditions**

Returns device data.

**Error Handling**

400 Bad Request: Pre conditions not met

### getRecommendations 
**Syntax**

`getRecommendations(device_id: string): Recommendations[]`

**Description**

Returns a list of recommendations to improve energy usage for given device.

**Parameters**
- device_id (string): identifies device to get recommendations about

**Preconditions**

Device exist in data analytics database.

**Postconditions**

Returns recommendations.

**Error Handling**

400 Bad Request: Pre conditions not met

### removeDeviceData
**Syntax**

`removeDeviceData(device_id: string): Void`

**Description**

Removes data associated with device from data analytics database. 

**Parameters**
- device_id (string): identifies device to remove

**Preconditions**

Device exists.

**Postconditions**

All data associated with device removed from data analytics database.

**Error Handling**

400 Bad Request: Pre conditions not met

### startTrackingDevice
**Syntax**

`startTrackingDevice(device: Device): Void`

**Description**

Begins tracking energy usage of devices in data analytics database.

**Parameters**
- device (Device): an object with all required identifying information about device, like `device_id` and `manufacturer`

**Preconditions**

Connected to device.

**Postconditions**

Device added to data analytics database and microservice begins tracking energy usage of devices.

**Error Handling**

400 Bad Request: Pre conditions not met

## Appointment Scheduling
### getTechnicianSchedule
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getCalendar
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### scheduleAppointment
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### rescheduleAppointment
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getScheduledAppointment
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### getAuditChecklist
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### saveAuditResults
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### auditResultsAvail
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met
 
### getAuditResults
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met
