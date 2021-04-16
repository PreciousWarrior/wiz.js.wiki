# Client

### `constructor` 
Initializes the client class.

`email`: The email of the user. 

`password`: The password of the user. 

`schoolCode` (optional, non case senstitive, default-: "PSN"): The [school code](ha) of the user.

# Methods
### `async start()`
Start the client. You will not be able to access any properties or functions without first calling the start function and waiting for the client to start.

### `async pause()`
Pauses the automatic cookie refresh feature of the library.

### `async getUser()`
Returns a [User](user) object.

### `async getZoomMeetings()`
Returns an array of [unknown](user) objects containing the user's zoom meetings.

### `async getClasses()`
Returns an array of [Classes.ClassListDS](user) objects containing the user's classes.

### `async getCheckedAssessments()`
Returns an array of [AssessMe.teacher.AssessmentSummaryDS](user) objects containing the user's checked assignments.

### `async getEvents()`
Returns an array of [Classes.eventDS](user) objects containing the current school events.

### `async getAttendenceSummary()`
Returns an array of [Classes.StudentAttendanceDS](user) objects containing the attendence for all the semesters and years of the user.

### `async getNotificationCount()`
Returns a Number with the user's current unread notification count.


# Properties

### `user`
Contains the regular User object but with modifications to make some properties easier to access.

### `api`
Contains the instance of the internal API object. 

# Example

TODO




