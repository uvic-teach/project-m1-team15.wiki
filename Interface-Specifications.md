- Documentation for each interface or links to external site like Postman or Swaggerhub

## User Registration
### `createUser` 
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `removeUser`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `authenticateUser`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `getUser`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `getAllDevices`

### `getDevice`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `addDevice`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `removeDevice`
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

### startTrackingDeviceData
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

## Appointment Scheduling
### `getTechnicianSchedule`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `getCalendar`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `getAuditChecklist`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**

### `auditResultsAvail`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**
 
### `getAuditResults`
**Syntax**

**Description**

**Parameters**

**Preconditions**

**Postconditions**