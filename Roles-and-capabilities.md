> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

| Implemented in access.php | Capability | Role Service team | Role Booking person | Role Examiner | Role Support on site | Role Observers |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| ✅ | viewalldetailsofevent | X | (own events) | (assigned events) |  - | - |
| ✅ | addevent | X | X | X | - | - |
| ✅ | editevent | X | - | - | - | - |
| ✅ | editinternal| X | - | - | - | - |
| ✅ | addresource | X | - | - | - | - |
| ✅ | editresource | X | - | - | - | - |  


> [!CAUTION]
>!! Edit here to continue this table!!

Question: Do these roles all have to be created manually? Here: https://moodle4.visioex.de/admin/roles/manage.php they have now all been created on the basis of the "Authenticate user" role and assigned the above rights.