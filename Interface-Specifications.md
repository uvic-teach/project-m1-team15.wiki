- Documentation for each interface or links to external site like Postman or Swaggerhub

## User Registration
- `createUser` 
- `removeUser`
- `authenticateUser`
- `getUser`
- `getAllDevices`
- `getDevice`
- `addDevice`
- `removeDevice`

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

### getRecommedendations
**Syntax**

`getRecommedendations(devices: Device[]): Recommendations`

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### removeDeviceData
**Syntax**

`removeDeviceData(devices: Device[]): Boolean`

**Description**

**Parameters**

**Preconditions**


**Postconditions**


## Appointment Scheduling
- `getTechnicianSchedule`
- `getCalendar`
- `getAuditChecklist`
- `auditResultsAvail` 
- `getAuditResults`