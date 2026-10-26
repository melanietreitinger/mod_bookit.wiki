## Context
The BookIt Privacy API associates BookIt booking data with the system context, since bookings and configuration are not stored per instance.

## Data stored
Booking data is collected and described through assigned users and notes, checklist status, change history, resource assignments and administrative records modified by the user. The user’s personal sorting preference for the booking overview is also taken into account.

## Export
The export includes bookings associated with the user and their related checklist, history, and resource data, as well as booking records modified by the user.

## Deletion
When an individual’s data is deleted, bookings created by the user and their dependent data are removed; references to the user in shared records are anonymized. Deleting all data in the system context removes booking data and anonymizes user references in administrative records. The sorting preference is exported and deleted; Moodle messages are listed as a subsystem in use.

Free text may contain names or other information that cannot be associated with users through their IDs. Such mentions therefore cannot be reliably identified as belonging to a specific person.