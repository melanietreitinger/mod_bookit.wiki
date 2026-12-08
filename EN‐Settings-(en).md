# BookIt Admin Settings

After installation, a **new menu item** appears in Moodle's main navigation:

<img width="75%" height="75%" alt="EN-nav-menuitem" src="https://github.com/user-attachments/assets/7cf4a9a7-6f9f-4321-9818-7072743e9173" />

The configuration is also available under **Plugins → Activities**:

<img width="50%" height="50%" alt="EN-siteadministration-bookit" src="https://github.com/user-attachments/assets/35237351-db5a-4ffd-84d2-509701f56822" />

BookIt's admin settings are divided into the following sections:
- Calendar
- Events
- Custom booking fields
- Rooms
- Week plans
- Institutions
- Notifications
- General settings

The Calendar, Rooms, Weekplans, and Institutions sections can also be managed by users with the `mod/bookit:managebasics` 
capability such as the “Service team” role (assigned in the System context).


## General Settings (site admins only)
The “General settings” section is available only to administrators (site admins).

After installation, install the **BookIt roles** first.

> #### :bulb: For detailed information about BookIt roles, see the [BookIt Roles documentation](https://github.com/melanietreitinger/mod_bookit/wiki/DE%E2%80%90Rollen-(Deutsch)).

<img width="600" height="350" alt="EN-role-install" src="https://github.com/user-attachments/assets/3477b2a3-6549-4ecc-8cc9-768e93d38557" />

> #### :point_up: “Service team” role
> The “Service team” role must be assigned at the system level (“Assign system roles”)
> for users with this role to be able to manage BookIt settings.

## Calendar
Configure the calendar settings here:

| Setting | Config key | Default value |
|---------|------------|---------------|
| Weekdays shown in the calendar | weekdaysvisible | Mon–Fri |

## Events
Configure the booking form settings here:

| Setting | Config key | Default value |
|---------|------------|---------------|
| Optional fields | `calendar_optional_fields` | Semester, Institution, Additional examiners,<br>Accommodations, Notes, Internal notes |
| Earliest year available for selecting a date | `eventminyear` | One year ago |
| Latest year available for selecting a date | `eventmaxyear` | One year ahead |
| Default event duration | `eventdefaultduration` | 60 min |
| Maximum event duration | `eventmaxduration` | 480 min |
| Event duration increment | `eventdurationstepwidth` | 5 min |
| Start time increment | `eventstartstepwidth` | 5 min |
| Additional time before an event | `extratimebefore` | 15 min |
| Additional time after an event | `extratimeafter` | 15 min |
| Usernames for the examiner pool | `examiner_pool_usernames` | Empty |

## Custom Booking Fields

You can define custom fields for the booking form.

This uses the [Custom fields API](https://moodledev.io/docs/5.2/apis/core/customfields).

Example:

<img width="50%" height="50%" alt="EN-customfield-admin" src="https://github.com/user-attachments/assets/a56c0917-afc4-41d5-8c9c-c985bc54ea75" />


**View in the booking form:**

<img width="50%" height="50%" alt="EN-customfield-bookingform" src="https://github.com/user-attachments/assets/99137a77-8236-4de1-a3e3-5578085d0882" />

## Rooms

> #### :point_up: BookIt requires at least one room with an active weekplan in order to book events.

After installation, BookIt already includes **a default room with a default weekplan**.

<img width="50%" height="50%" alt="EN-default-room" src="https://github.com/user-attachments/assets/9f30e225-3e71-4d67-85e6-28accb020c18" />

**The default room has the following properties:**

- Number of places: 0 (= unlimited)
- Room mode: “Free selection inside slots”
- Overlapping events: Not allowed

**Room settings overview:**

| Setting | Description |
|---------|-------------|
| Name | Name shown in the event form |
| Short name | Abbreviation shown in the calendar, max. 6 characters |
| Number of places | The number of participants is limited by the available places. Enter “0” for unlimited places. |
| Description | Room description shown in the room details |
| Location | Enter the building and room number here |
| Color | Color of events in this room in the calendar |
| Room mode | See the description below |
| Overlapping events | See the description below |
| Override global `extratimebefore` setting? | Overrides the global additional time before an event for this room. If this option is active, the value can also be edited for each individual event, which takes place in this room. |
| Override global `extratimeafter` setting? | Overrides the global additional time after an event for this room. If this option is active, the value can also be edited for each individual event, which takes place in this room. |
| Active | Makes the room available for event selection |

### Room Modes

| Mode | Description |
|------|-------------|
| Free selection inside slots | Bookings can start at any time. |
| Bookings can only start at the beginning of slots | Only one booking per slot is allowed. |
| Only fill days top to bottom | Only the next available time can be selected. |

**Free selection inside slots**
- Any start time within the defined booking hours (weekplan) can be selected.
- The duration can also be selected freely and is limited by `eventmaxduration`.

**Bookings can only start at the beginning of slots (= fixed slots)**
- Only the time slots defined in the weekplans can be booked.
- Example: An auditorium can only be booked in fixed two-hour slots.
- For this mode to work as intended, the associated weekplan must also be divided into slots.

**Only fill days top to bottom (= consecutive bookings)**
- Event durations are flexible, but each event must start immediately after the previous event (or its teardown time), unless it is the first event of the day.
- This makes it possible to use a room as efficiently as possible.

### Overlapping Events

| Option | Description |
|--------|-------------|
| Allow no overlaps | Events cannot be booked if another event is already scheduled at that time, regardless of its status. |
| Allow all overlapping events | Events can be booked even if another event is already scheduled at that time. |
| Allow overlapping with non-confirmed events | Events cannot be booked if an event with the “confirmed” status is already scheduled at that time. |

## Weekplans

In BookIt, you can define weekplans that specify when bookings can be made.

Each room must be assigned a weekplan in order to be bookable.

<img width="50%" height="50%" alt="EN-room-weekplan" src="https://github.com/user-attachments/assets/6c3e7d6f-e9f2-469a-841b-aa6d429e3911" />


After installation, BookIt already includes a default room with a default weekplan.

**The default weekplan is defined as follows:**
- Mon–Fri, 9:00–17:00
- Duration: Unlimited

### Validity
Weekplans can be valid indefinitely or for a specific period.

Bookings cannot be made unless a weekplan is active for the requested period.

<img width="50%" height="50%" alt="EN-weekplan-assignment" src="https://github.com/user-attachments/assets/41d3bda2-56d4-4ef9-9651-871e8a9cd902" />


### Blockers
Blockers can be used to restrict the regularly available times that have been defined.

**No** bookings can be made during these times.

- Blockers can apply to a specific room or globally.
- “Global” means that the blocker applies to all rooms.

<img width="75%" height="75%" alt="EN-weekplan-blockers" src="https://github.com/user-attachments/assets/c44790e7-e081-4081-983e-a645a4f968c8" />

## Institutions
Manage the list of institutions available for selection in the booking form here.

Selecting an institution is for informational and organizational purposes only.

After the plugin is installed, a “Default institution” is already created.

You can rename or delete this “Default institution” and add other institutions:

<img width="50%" height="50%" alt="EN-institutions" src="https://github.com/user-attachments/assets/fc1d8205-0283-4cea-8d82-db9f9f946cdf" />

## Notifications

Configure recipients and message templates for booking status changes here.

| Setting | Config key | Default value |
|---------|------------|---------------|
| Service addresses for booking requests | `bookingstatus_service_addresses` | Empty |
| Notify the Service team | `bookingstatus_notify_serviceteam` | Yes |
| Notify the person who made the booking | `bookingstatus_notify_bookingperson` | Yes |
| Notify the person in charge | `bookingstatus_notify_personincharge` | Yes |
| Notify additional examiners | `bookingstatus_notify_otherexaminers` | Yes |

You can configure notification settings for each of the following statuses:
- New
- In progress
- Confirmed
- Cancelled
- Rejected

| Setting | Config key | Default value |
|---------|------------|---------------|
| Send notification for \<status> | `bookingstatus_enabled_<status>` | Yes |
| Subject for \<status> | `bookingstatus_subject_<status>` | Example for “New”:<br>Booking request received: `###EVENTNAME###` on `###BOOKINGDATE###` |
| Message for \<status> | `bookingstatus_body_<status>` | Example for “New”:<br>Thank you for your booking request for `###EVENTNAME###` on `###BOOKINGDATE###`.<br>We have received your request and will review it shortly. |

The following placeholders can be used:
- `###EVENTNAME###`
- `###BOOKINGDATE`
- `###BOOKINGSTATUS###`
- `###OLDBOOKINGSTATUS###`
- `###EVENTURL###`
- `###ROOM###`
- `###STARTTIME###`
- `###ENDTIME###`
- `###BOOKINGPERSON###`
- `###PERSONINCHARGE###`
- `###OTHEREXAMINERS###`
