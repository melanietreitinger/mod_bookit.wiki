> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

| Implemented in access.php | Capability | Role Service team | Role Booking person | Role Examiner | Role Support on site | Role Observers |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| ... | context type of role | course, activity | course, activity | course, activity | course, activity | course, activity |
| ✅ | viewalldetailsofevent | X | (own events) | (assigned events) | - | - |
| ... | view | X | X | X | X | X |
| ... | addinstance | X | - | - | - | - |
| ✅ | addevent | X | X | X | - | - |
| ✅ | editevent | X | - | - | - | - |
| ✅ | editinternal| X | - | - | - | - |
| ✅ | addresource | X | - | - | - | - |
| ✅ | editresource | X | - | - | - | - |  


> [!CAUTION]
>!! Edit here to continue this table!!


> [!TIP]
> see here: https://moodle4.visioex.de/admin/roles/manage.php
> Roles as xml-file Status 14.11.2024
