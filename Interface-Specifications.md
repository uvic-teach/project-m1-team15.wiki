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

`getAnalytics(device: Device, startDate: DateTime, endDate: Datetime): Analytics`

**Description**

Returns data about given device from start to end dates.

**Parameters**
- device (Device): object with identifying information about device
- startDate (DateTime): earliest date and time to access data from
- endDate (Datetime): latest date and time to access data from

**Preconditions**

State date is before end date, and end date is not after current date and time. Start and end date are in PST.

**Postconditions**

Returns message history

**Error Handling**

400 Bad Request: Pre conditions not met

- `getRecommedendations`
- `removeDeviceData`

## Appointment Scheduling
- `getTechnicianSchedule`
- `getCalendar`
- `getAuditChecklist`
- `auditResultsAvail` 
- `getAuditResults`