Detailed Interface Specifications for the following Microservices:

- [**User Registration**](#user-registration)
- [**Data Analysis**](#data-analysis)
- [**Appointment Scheduling**](#appointment-scheduling)



<h1 id="user-registration">User Registration</h1>

### createUser 
**Syntax**

`createUser (userID: int, userName: string, addressName: string, creationDate: DateTime): Boolean`

**Description**

Creates a new user in the system, given the parameters

**Parameters**
- userID(int): integer count representing user count
- userName(string): string representing the user’s name
- addressName(string): string representing the user’s address
- creationDate (DateTime): creation date of the user account


**Preconditions**
- creationDate represents the date that the account was opened in PST time. 
- userName and addressName can contain a combination of numbers, symbols, characters and letters, to be inclusive of all members of the community. 
- userID represents the user’s account ID as an integer

**Postconditions**
- Return true or false, once user has been created. If true, the account has been created. If false, the creation process has failed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### removeUser
**Syntax**

`removeUser (userID: int): boolean`

**Description**

Removes user from the system, given the parameters

**Parameters**
- userID(int): integer count representing user count

**Preconditions**
- userID represents the user’s account ID as an integer

**Postconditions**
- Return true or false once user has been deleted. If true, the user has been deleted. If false, the deletion process has failed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### authenticateUser
**Syntax**

`authenticateUser (userName: string): boolean`

**Description**

Authenticates whether or not a user is in the system, given the parameters

**Parameters**
- userName(string): string representing the user’s name 

**Preconditions**
- userName can contain a combination of numbers, symbols, characters and letters, to be inclusive of all members of the community 

**Postconditions**
- Return true or false once user has been authenticated. If true, the user exists. If false, the user does not. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getUser
**Syntax**

`getUser (userID: int): String`

**Description**

Gets user details from the system, given the user ID

**Parameters**
- userID(int): integer count representing user count

**Preconditions**
- userID represents the user’s account ID as an integer

**Postconditions**
- Return the user details once the function has been executed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getAllDevices
**Syntax**

`getAllDevices(user_id: int): String[]`

**Description**

Gets all device details from the system for a given user.

**Parameters**
- user_id (int): unique identifier for user

**Preconditions**
- user_id exists in database

**Postconditions**
- Return all device_id's in a String array once the function has been executed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getDevice
**Syntax**
`getDevice(device_id: int): String[]`

**Description**

Gets all device information for a given device id.

**Parameters**

- device_id (int): unique identifier for the device

**Preconditions**
- device_id exists in database

**Postconditions**
- Return the device details in a string array once the function has been executed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### addDevice
**Syntax**

`addDevice(userID, deviceDetails[]): boolean`

**Description**

Adds a new device to a user, given the userID and a String of deviceDetails

**Parameters**

- userID(int): integer count representing user count
- deviceDetails[]: String of Device details

**Preconditions**
- userID represents the user’s account ID as an integer and deviceDetails[] is a String array representing the device to be added

**Postconditions**
- Return true or false once the device has been added. If true, the device has been added. If false, the device has not been added. 

**Error Handling**
- 400 Bad Request: Pre conditions not met


### removeDevice
**Syntax**

`removeDevice(userID, deviceDetails[]): boolean`

**Description**

Removes a new device to a user, given the userID and a String of deviceDetails

**Parameters**
- userID(int): integer count representing user count
- deviceDetails[]: String of Device details


**Preconditions**
- userID represents the user’s account ID as an integer and deviceDetails[] is a String array representing the device to be added

**Postconditions**
- Return true or false once the device has been removed. If true, the device has been removed. If false, the device has not been removed. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

<h1 id="data-analysis">Data Analysis</h1>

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
- Devices exist in database.
- State date is before end date.
- End date is current time or in the past. 
- Start and end date are in same time zone as database. 

**Postconditions**
- Returns device data.

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getRecommendations 
**Syntax**

`getRecommendations(device_id: string): Recommendations[]`

**Description**

Returns a list of recommendations to improve energy usage for given device.

**Parameters**
- device_id (string): identifies device to get recommendations about

**Preconditions**
- Device exist in data analytics database.

**Postconditions**
- Returns valid recommendations.

**Error Handling**
- 400 Bad Request: Pre conditions not met

### removeDeviceData
**Syntax**

`removeDeviceData(device_id: string): Void`

**Description**

Removes data associated with device from data analytics database. 

**Parameters**
- device_id (string): identifies device to remove

**Preconditions**
- Device exists.

**Postconditions**
- All data associated with device removed from data analytics database.

**Error Handling**
- 400 Bad Request: Pre conditions not met

### startTrackingDevice
**Syntax**

`startTrackingDevice(device: Device): Void`

**Description**

Begins tracking energy usage of devices in data analytics database.

**Parameters**
- device (Device): an object with all required identifying information about device, like `device_id` and `manufacturer`

**Preconditions**
- Connected to device.

**Postconditions**
- Device added to data analytics database.
- Microservice begins tracking energy usage of devices.

**Error Handling**
- 400 Bad Request: Pre conditions not met

<h1 id="appointment-scheduling">Appointment Scheduling</h1>

### getTechnicianSchedule
**Syntax**

`getTechnicianSchedule(month: int, year: int): schedules[]`

**Description**

returns compiled data for all technician scheduled based on their availability. 

**Parameters**
- month (int): an integer representing the desired month.
- year (int): an integer representing the desired year.

**Preconditions**
- month is no less than 1, and no greater than 12.
- year is no less than the current year, and no greater than the current year plus 2.

**Postconditions**
returns a list of all technician availability data. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getCalendar
**Syntax**

`getCalendar(month: int, year: int): Calendar[]`

**Description**

returns compiled data about all available appointment times for the given month in the given year.

**Parameters**
- month (int): an integer representing the desired month.
- year (int): an integer representing the desired year.

**Preconditions**
- month is no less than 1, and no greater than 12.
- year is no less than the current year, and no greater than the current year plus 2.

**Postconditions**
- returns all data needed to display a calendar.

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getAuditChecklist
**Syntax**

`getAuditChecklist(user: string, devices: string[]): checklist[]`

**Description**

Analyzes data about a particular user and their devices, then produces a checklist for an audit technician to work through. 

**Parameters**
- user (string): a string representing a specific user's information.
- devices (string[]): a list storing the data for all of a user's devices. 

**Preconditions**
- user must be a valid, registered user with a currently scheduled appointment.
- devices must be in the valid devices format.

**Postconditions**
- returns an audit checklist in string form. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### rescheduleAppointment
**Syntax**
`rescheduleAppointment(appointment: DateTime, newAppointment: DateTime): boolean`

**Description**

reschedules a previously scheduled appointment.

**Parameters**
- appointment (DateTime): a DateTimestoring the information of the original appointment.
- newAppointment (DateTime): a DateTimestoring the information of the new desired appointment time. 

**Preconditions**
- newAppointment must be some time in the future that is available on the calendar. 
- appointment must be a valid, scheduled appointment. 

**Postconditions**
- returns a boolean confirming whether or not the appointment was successfully scheduled. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### getScheduledAppointment
**Syntax**

`getScheduledAppointment(user: string): appointment[]`

**Description**

Returns a list of all scheduled appointments for a given user

**Parameters**
- user (string): a string containing the information of a given user

**Preconditions**
- user must be a valid registered user.

**Postconditions**
- returns a list of all appointments for that user

**Error Handling**
- 400 Bad Request: Pre conditions not met

### scheduleAppointment
**Syntax**

`scheduleAppointment(newAppointment: DateTime): boolean`

**Description**

schedules an appointment at the given time.

**Parameters**
- newAppointment (DateTime): a DateTime containing the information of a new appointment.

**Preconditions**
- newAppointment must be in the future, and must be a valid time in the calendar for an appointment. 

**Postconditions**
- returns a boolean confirming if the appointment was successfully scheduled or not. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### saveAuditResults
**Syntax**

`saveAuditResults(auditResults: string[]): boolean`

**Description**

saves the results of an audit as input by a technician. 

**Parameters**
- auditResults (string[]): the results of an audit after following the checklist.

**Preconditions**
- auditResults must be in the same format as the audit checklist.

**Postconditions**
- returns a boolean confirming if the results were successfully saved or not. 

**Error Handling**
- 400 Bad Request: Pre conditions not met

### auditResultsAvail
**Syntax**

`auditResultsAvail(appointment: DateTime): boolean`

**Description**

confirms whether or not the audit results are available for a particular appointment.

**Parameters**
- appointment (DateTime): the appointment of which the audit results are desired. 

**Preconditions**
- appointment must be a valid appointment that has already happened. 

**Postconditions**
- returns a boolean confirming if the audit results are available or not. 

**Error Handling**
- 400 Bad Request: Pre conditions not met
 
### getAuditResults
**Syntax**

`getAuditResults(appointment: DateTime): auditResults`

**Description**

returns the audit results for a specific appointment. 

**Parameters**
- appointment (DateTime): a specific appointment to which the audit results are desired. 

**Preconditions**
- appointment must be a valid appointment that has already occurred and has its audit results available. 

**Postconditions**
- returns a string list containing the audit results for that particular audit.

**Error Handling**
- 400 Bad Request: Pre conditions not met
