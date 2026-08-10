## Capabilities
> [!NOTE]
> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

| BookIt | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Add a new event | mod/bookit:addevent | ✅ | ✅ | ✅ | - | - |
| Add an instance of this plugin to a course | mod/bookit:addinstance | ✅ | - | - | - | - |
| Edit an event | mod/bookit:editevent | ✅ | - | - | - | - |
| Edit internal fields of an event | mod/bookit:editinternal| ✅ | - | - | - | - |
| Edit a resource | mod/bookit:editresource | ✅ | - | - | - | - |  
| Filter the events in the calendar | mod/bookit:filterstatus | ✅ | - | - | - | - |
| Manage the plugin settings | mod/bookit:managebasics | ✅ | - | - | - | - |
| Manage the master checklist | mod/bookit:managemasterchecklist | ✅ | - | - | - | - |
| View the BookIt activity | mod/bookit:view | ✅ | ✅ | ✅ | ✅ | ✅ |
| View all details of an event | mod/bookit:viewalldetailsofevent | ✅ | - | - | - | - |
| View all details of my own events | mod/bookit:viewalldetailsofownevent | ✅ | ✅ (own events) | ✅ (assigned events) |  ✅ (assigned events) | - |
| View my own event overview | mod/bookit:viewownoverview | ✅ | ✅ | ✅ | ✅ | - |
| Restricted view for observers | mod/bookit:viewrestrictedobserver | ✅ | ✅ | ✅ | ✅ | - |

Default Moodle Capabilities needed for BookIt roles:

| Purpose | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Select examiners in events form | moodle/course:enrolreview | ✅ | ✅ | ✅ | - | - |
| View role names in participants list |moodle/role:assign | ✅ | ✅ | ✅ | ✅ | ✅ |
| Select examiners in events form | moodle/user:viewdetails | ✅ | ✅ | ✅ | - | - |

## Role views

> [!NOTE]
> How to display the role names in the participants list:
> 1. Set the capability 'moodle/role:assign' for the role in question.
> 2. Set the appropriate checkbox in the "Allow role to view" matrix.
> 
> Note: Setting the capability 'moodle/role:assign' does not mean that someone with this role can actually assign roles - that needs the proper checkbox in the matrix "Allow role assignments"!

For each role in the left column, select which roles that they can view, search and filter by.

| Who / can see what | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| ----- | ----- | ----- | ----- | ----- |----- |
| Role Serviceteam | X | X | X | X | X |
| Role Bookingperson | X | - | - | X | - |
| Role Examiner | X | - | - | X | - |
| Role Supportonsite | X | - | X | - | - |
| Role Observer | X | - | X | - | - |

