## Capabilities
| Implemented in access.php | Capability | Role Serviceteam | Role Bookingperson | Role Examiner | Role Supportonsite | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| ... | context type of role | course, activity | course, activity | course, activity | course, activity | course, activity |
| ✅ | addevent | **X** | **X** | **X** | - | - |
| ✅ | addinstance | X | - | - | - | - |
| ✅ | addresource | X | - | - | - | - |
| ✅ | editevent | X | - | - | - | - |
| ✅ | editinternal| X | - | - | - | - |
| ✅ | editresource | X | - | - | - | - |  
| ✅ | view (instance) | X | X | X | X | X |
| ✅ | viewalldetailsofevent | X | - | - | - | - |
| ✅ | viewalldetailsofownevent | - | **X** (own events) | **X** (assigned events) | - | - |
| (Moodle) | moodle/course:enrolreview| X | X | X | - | - |
| (Moodle) | moodle/user:viewdetails| X | X | X | - | - |

> [!NOTE]
>!! Edit here to continue this table!!
>
> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.


> [!TIP]
> Roles as xml-files: https://ruhr-uni-bochum.sciebo.de/s/saeOOIUR5SJH7lo?path=%2FRollen%20zum%20Upload


## Role views
For each role in the left column, select which roles that they can view, search and filter by.

| | Role Serviceteam | Role Bookingperson | Role Examiner | Role Supportonsite | Role Observer |
| ----- | ----- | ----- | ----- | ----- |----- |
| Role Serviceteam | X | X | X | X | X |
| Role Bookingperson | X | - | X | X | - |
| Role Examiner | X | X | - | X | - |
| Role Supportonsite | X | X | X | - | - |
| Role Observer | X | - | X | - | - |

## Role views
For each role in the left column, select which roles that they can view, search and filter by.

| | Role Serviceteam | Role Bookingperson | Role Examiner | Role Supportonsite | Role Observer |
| ----- | ----- | ----- | ----- | ----- |----- |
| Role Serviceteam | X | X | X | X | X |
| Role Bookingperson | X | - | X | X | - |
| Role Examiner | X | X | - | X | - |
| Role Supportonsite | X | X | X | - | - |
| Role Observer | X | - | X | - | - |