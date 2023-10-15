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


### removeDevice
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

## Data Analysis
### getAnalytics 

**Syntax**

`getAnalytics(devices: Device[], startDate: DateTime, endDate: Datetime): Analytics[]`

**Description**

Returns data about given devices from start to end dates.

**Parameters**
- devices (Device[]): list of objects with identifying information about devices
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

`getRecommendations(devices: Device[]): Recommendations[]`

**Description**

Returns a list of recommendations to improve energy usage for given devices.

**Parameters**
- devices (Device[]): list of objects with identifying information about devices

**Preconditions**

Devices exist in data analytics database.

**Postconditions**

Returns recommendations.

**Error Handling**

400 Bad Request: Pre conditions not met

### removeDeviceData
**Syntax**

`removeDeviceData(devices: Device[]): Boolean`

**Description**

**Parameters**

**Preconditions**

**Postconditions**

**Error Handling**

400 Bad Request: Pre conditions not met

### startTrackingDevice
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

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

### getAuditChecklist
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