### This reference is still work-in-progress.

__*All data provided in this reference is the result of analyzing network traffic of the original app.
There is no guarantee about the accuracy of this information.*__

_Field types marked with `?` are optional and can be `null`._

## Methods

### getAppSharedSecret
#### Parameters
| Name | Type | Description |
|---|---|---|
| userName | String | The user name of the user |
| password | String | The password of the user (same as in the web version of Untis) |

#### Response
| Name | Type | Description |
|---|---|---|
| result | String | Contains the login secret required for authenticated API requests |

### getExams2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| id | Int | The ID of the target element (usually a student or teacher) |
| type | String | The type of the target element (usually STUDENT or TEACHER) |
| startDate | [UntisDate](#untisdate) | The start date of the desired exam range |
| endDate | [UntisDate](#untisdate) | The end date of the desired exam range |
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [ExamResult](#examresult) | Contains the requested exams |

### getHomeWork2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| id | Int | The ID of the target element (usually a student) |
| type | String | The type of the target element (usually STUDENT) |
| startDate | [UntisDate](#untisdate) | The start date of the desired homework range |
| endDate | [UntisDate](#untisdate) | The end date of the desired homework range |
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [HomeworkResult](#homeworkresult) | Contains the requested homework |

### getOfficeHours2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| klasseId | Int | The target class ID |
| startDate | [UntisDate](#untisdate) | Start date for the office hours |
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [OfficeHoursResult](#officehoursresult) | Contains the requested office hours |

### getStudentAbsences2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| startDate | [UntisDate](#untisdate) | The start date of the desired absence range |
| endDate | [UntisDate](#untisdate) | The end date of the desired absence range |
| includeExcused | Boolean | Include excused absences |
| includeUnExcused | Boolean | Include unexcused absences |
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [AbsenceResult](#absenceresult) | Contains the requested absences |

### getTimetable2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| id | Int | The ID of the target element |
| type | String | The type of the target element |
| startDate | [UntisDate](#untisdate) | The start date of the desired timetable range |
| endDate | [UntisDate](#untisdate) | The end date of the desired timetable range |
| masterDataTimestamp | Long | _(unknown usage)_ |
| timetableTimestamp | Long | _(unknown usage)_ |
| timetableTimestamps | List&lt;Long&gt; | _(unknown usage)_ |
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [TimetableResult](#timetableresult) | Contains the requested timetable |

### getUserData2017
#### Parameters
| Name | Type | Description |
|---|---|---|
| auth | [UntisAuth](#untisauth) | Authentication |

#### Response
| Name | Type | Description |
|---|---|---|
| result | [UserDataResult](#userdataresult) | Contains the requested user data |

### searchSchool
#### Parameters
| Name | Type | Description |
|---|---|---|
| search | String | Search by school ID, name or address |
| schoolid | Int | Search by school ID |
| schoolname | String | Search by school name |

All elements are optional.

#### Response
| Name | Type | Description |
|---|---|---|
| result | [SchoolSearchResult](#schoolsearchresult) | Contains the search results |

## Data Types

### AbsenceResult
| Name | Type | Description |
|---|---|---|
| absences | List&lt;[UntisAbsence](#untisabsence)&gt; | A list of all matching absences |

### ExamResult
| Name | Type | Description |
|---|---|---|
| id | Int | The ID of the target element |
| type | String | The type of the target element (usually STUDENT or TEACHER) |
| exams | List&lt;[UntisExam](#untisexam)&gt; | A list of all exams for the target element within the date range specified in the request |

### HomeworkResult
| Name | Type | Description |
|---|---|---|
| homeWorks | List&lt;[UntisHomework](#untishomework)&gt; | A list of all homework for the target element within the date range specified in the request |
| lessonsById | Map&lt;String, [UntisHomeworkLesson](#untishomeworklesson)&gt; | A map between [UntisHomework](#untishomework).lessonId and corresponding subject- klassen- and teacher-ID |

### OfficeHoursResult
| Name | Type | Description |
|---|---|---|
| officeHours | List&lt;[UntisOfficeHour](#untisofficehour)&gt; | A list of all office hours for the target class within the date range specified in the request |

### SchoolSearchResult
| Name | Type | Description |
|---|---|---|
| size | Int |  |
| schools | List&lt;[UntisSchoolInfo](#untisschoolinfo)&gt; | A list of all matching school results |

### TimetableResult
| Name | Type | Description |
|---|---|---|
| timetable | [UntisTimetable](#untistimetable) | The timetable for the date-time range specified in the request |
| masterData | [UntisMasterData](#untismasterdata) | _(unknown usage)_ |

### UserDataResult
| Name | Type | Description |
|---|---|---|
| masterData | UntisMasterData | Master data of the authenticated user |
| userData | UntisUserData | User data of the authenticated user |
| settings | UntisSettings | Miscellaneous settings for the app _(not used in BetterUntis)_ |
| messengerSettings | UntisMessengerSettings? | Settings for the Untis Messenger app |

### UntisAbsence
| Name | Type | Description |
|---|---|---|
| id | Int | Absence element id |
| studentId | Int |  |
| klasseId | Int |  |
| startDateTime | String |  |
| endDateTime | String |  |
| owner | Boolean |  |
| excused | Boolean |  |
| excuse | UnknownObject? |  |
| absenceReasonId | Int |  |
| absenceReason | String |  |
| text | String |  |

### UntisAuth
| Name | Type | Description |
|---|---|---|
| user | String |  |
| otp | Long |  |
| clientTime | Long |  |

### UntisDate
| Name | Type | Description |
|---|---|---|


### UntisExam
| Name | Type | Description |
|---|---|---|
| id | Int |  |
| examType | String |  |
| startDateTime | String |  |
| endDateTime | String |  |
| departmentId | Int |  |
| subjectId | Int |  |
| klasseIds | List&lt;Int&gt; |  |
| roomIds | List&lt;Int&gt; |  |
| teacherIds | List&lt;Int&gt; |  |
| invigilators | List&lt;[UntisInvigilator](#untisinvigilator)&gt; |  |
| name | String |  |
| text | String |  |

### UntisHomework
| Name | Type | Description |
|---|---|---|
| id | Int |  |
| lessonId | Int |  |
| startDate | String |  |
| endDate | String |  |
| text | String |  |
| remark | UnknownObject? |  |
| completed | Boolean |  |
| attachments | List&lt;UnknownObject&gt; |  |

### UntisHomeworkLesson
| Name | Type | Description |
|---|---|---|
| id | Int | The homework ID |
| subjectId | Int | The subject the homework is from |
| klassenIds | List&lt;Int&gt; | ID list of every related class |
| teacherIds | List&lt;Int&gt; | ID list of every related teacher |

### UntisInvigilator
| Name | Type | Description |
|---|---|---|
| id | Int |  |
| startTime | String |  |
| endTime | String |  |

### UntisMasterData
| Name | Type | Description |
|---|---|---|
| timeStamp | Long |  |
| absenceReasons | List&lt;AbsenceReason&gt; |  |
| departments | List&lt;Department&gt; |  |
| duties | List&lt;Duty&gt; |  |
| eventReasons | List&lt;EventReason&gt; |  |
| eventReasonGroups | List&lt;EventReasonGroup&gt; |  |
| excuseStatuses | List&lt;ExcuseStatus&gt; |  |
| holidays | List&lt;Holiday&gt; |  |
| klassen | List&lt;Klasse&gt; |  |
| rooms | List&lt;Room&gt; |  |
| subjects | List&lt;Subject&gt; |  |
| teachers | List&lt;Teacher&gt; |  |
| teachingMethods | List&lt;TeachingMethod&gt; |  |
| schoolyears | List&lt;SchoolYear&gt; |  |
| timeGrid | TimeGrid |  |

### UntisOfficeHour
| Name | Type | Description |
|---|---|---|
| id | Int |  |
| startDateTime | String |  |
| endDateTime | String |  |
| teacherId | Int |  |
| imageId | Int |  |
| email | String? |  |
| phone | String? |  |
| displayNameRooms | String |  |
| displayNameTeacher | String |  |
| registrationPossible | Boolean |  |
| registered | Boolean |  |

### UntisSchoolInfo
| Name | Type | Description |
|---|---|---|
| server | String |  |
| useMobileServiceUrlAndroid | Boolean |  |
| useMobileServiceUrlIos | Boolean |  |
| address | String |  |
| displayName | String |  |
| loginName | String |  |
| schoolId | Int |  |
| serverUrl | String |  |
| mobileServiceUrl | String |  |

### UntisTimetable
| Name | Type | Description |
|---|---|---|
| displayableStartDate | String |  |
| displayableEndDate | String |  |
| periods | List&lt;Period&gt; |  |

### UntisUserData
| Name | Type | Description |
|---|---|---|
| elemType | String? |  |
| elemId | Int |  |
| displayName | String |  |
| schoolName | String |  |
| departmentId | Int |  |
| children | List&lt;UnknownObject&gt; |  |
| klassenIds | List&lt;Int&gt; |  |
| rights | List&lt;String&gt; |  |
