## Capabilities
> [!NOTE]
> The Role "Administrator" needs no specific capabilities assigned, this is done by Moodle anyway.

| BookIt | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Add a new event | mod/bookit:addevent | ✅ | ✅ | ✅ | - | - |
| Add an instance of this plugin to a course | mod/bookit:addinstance | ✅ | - | - | - | - |
| Edit an event | mod/bookit:editevent | ✅ | - | - | - | - |
| Edit internal fields of an event | mod/bookit:editinternal| ✅ | - | - | - | - |
| Filter the events in the calendar | mod/bookit:filterstatus | ✅ | - | - | - | - |
| Manage the plugin settings | mod/bookit:managebasics | ✅ | - | - | - | - |
| Manage the master checklist | mod/bookit:managemasterchecklist | ✅ | - | - | - | - |
| View the BookIt activity | mod/bookit:view | ✅ | ✅ | ✅ | ✅ | ✅ |
| View all details of an event | mod/bookit:viewalldetailsofevent | ✅ | - | - | - | - |
| View all details of my own events | mod/bookit:viewalldetailsofownevent | ✅ | ✅ *) | ✅ *) |  ✅ *) | - |
| View my own event overview | mod/bookit:viewownoverview | ✅ | ✅ | ✅ | ✅ | - |
| Restricted view for observers | mod/bookit:viewrestrictedobserver | - | - | - | - | ✅ |

*) "own event" = events this user created or is assigned to as examiner or support person.

Default Moodle Capabilities needed for BookIt roles:

| Purpose | Capability | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| -------- | -------- |-------- |-------- |-------- |-------- |-------- |
| Select examiners and support persons in events form | moodle/course:enrolreview | ✅ | ✅ | ✅ | ✅ | - |
| Select examiners and support persons in events form | moodle/user:viewdetails | ✅ | ✅ | ✅ | ✅ | - |
| Show email address on user selection | moodle/site:viewuseridentity | ✅ | ✅ | ✅ | ✅ | - |
| View role names in participants list | moodle/role:assign | ✅ | ✅ | ✅ | ✅ | - |

> [!NOTE]
> If you have `moodle/user:viewdetails` at **system level**, you can search everyone.
> 
> Otherwise we check which **courses** you *do* have that permission and search everyone who is enrolled on those courses.
> 
> Normally you can only search the user's name. If you have the `moodle/site:viewuseridentity` capability then we also let you search the fields which are listed as identity fields in the **'showuseridentity'** config option. For example, this might include the user's ID number or email.

## Role views

> [!NOTE]
> **How to display the role names in the participants list**:
> 1. Set the capability 'moodle/role:assign' for the role in question.
> 2. Set the appropriate checkbox in the "Allow role to view" matrix.
> 
> Note: Setting the capability 'moodle/role:assign' does not mean that someone with this role can actually assign roles - that needs the proper checkbox in the matrix "Allow role assignments"!

* Service Team: can view all role assigments.
* Booking Person / Examiner: can view "Service Team" and "Support on site" roles - _do they need to see "examiners" as well_?
* Support on Site: can view all role assignments except "Observer".
* Observer: can see no participants and thus no role assignment.

"For each role in the left column, select which roles that they can view, search and filter by."

| Who / can see what | Role Service Team | Role Booking Person | Role Examiner | Role Support on Site | Role Observer |
| ----- | ----- | ----- | ----- | ----- |----- |
| Role Service Team | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role Booking Person | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role Examiner | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role Support on Site | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role Observer | - | - | - | - | - |

