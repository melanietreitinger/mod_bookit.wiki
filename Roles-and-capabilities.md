> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

| Implemented in access.php | Capability | Role Service team | Role Booking person | Role Examiner | Role Support on site | Role Observers |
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

> [!CAUTION]
>!! Edit here to continue this table!!


> [!TIP]
> Roles as xml-files: https://ruhr-uni-bochum.sciebo.de/s/saeOOIUR5SJH7lo?path=%2FRollen%20zum%20Upload
> like here: https://moodle4.visioex.de/admin/roles/manage.php
