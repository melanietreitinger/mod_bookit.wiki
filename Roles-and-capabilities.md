## Capabilities
> [!NOTE]
> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

Context of role is always: course, activity

| BookIt | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Add a new event | mod/bookit:addevent | ✅ | **X** | **X** | - | - |
| Add an instance of this plugin to a course | mod/bookit:addinstance | X | - | - | - | - |
| Add a resource to BookIt | mod/bookit:addresource | X | - | - | - | - |
| Edit an event | mod/bookit:editevent | X | - | - | - | - |
| Edit internal fields of an event | mod/bookit:editinternal| X | - | - | - | - |
| Edit a resource | mod/bookit:editresource | X | - | - | - | - |  
| Filter the events in the calendar | mod/bookit:filterstatus | X | - | - | - | - |
| Manage the master checklist | mod/bookit:managemasterchecklist | X | - | - | - | - |
| View the BookIt activity | mod/bookit:view (instance) | X | X | X | X | X |
| View all details of an event | mod/bookit:viewalldetailsofevent | X | - | - | - | - |
| View all details of my own events | mod/bookit:viewalldetailsofownevent | X | **X** (own events) | **X** (assigned events) |  **X** (assigned events) | - |
| View my own event overview | mod/bookit:viewownoverview | X | X | X | X | - |

Default Moodle Capabilities needed for BookIt roles:

| Purpose | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Select examiners in events form | moodle/course:enrolreview| X | X | X | - | - |
| View role names in participants list |moodle/role:assign| X | X | X | X | X |
| Select examiners in events form | moodle/user:viewdetails| X | X | X | - | - |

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

