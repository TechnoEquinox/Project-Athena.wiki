# Appointments and Calendar

> Applies to v0.9.0. · Audience: navigators, managers, admins

Use the **Calendar** to book appointments for clients, see who is working with whom, and keep a record of what happened afterward.

## Two kinds of "appointment"

Athena keeps these separate on purpose.

| | What it is | Where you see it |
|---|---|---|
| **Booking** | A future appointment on the calendar. It has a client, a navigator, a time, a location, and optional notes. | Calendar, and **Upcoming appointments** on the client page |
| **Logged appointment** | The record of an appointment that happened: when, who helped, where, and how long. This is what the Dashboard counts. | **Appointments** on the client page |

A booking becomes a logged appointment when you mark it completed and log it (see [After the appointment](#after-the-appointment)).

## The calendar

Open **Calendar** from the top menu, next to **Dashboard** and **Clients**.

![The calendar](images/demo-calendar.png)

- Each navigator has their own color, so you can see who is booked at a glance.
- Use the navigator filter to show **All** navigators or just one.
- Click a booking to open its details.

## Book an appointment

You can book from the calendar or from a client's page. Both use the same form and show the same bookings, so something booked in one place appears in the other right away.

> **Before you start:** appointments can only be booked for clients who already exist. If the person is new, [add them as a client](Clients) first.

### From the calendar

1. Open **Calendar** and click **Book appointment**.
2. Search for the **Client** and pick them. Their email, phone, and language appear so you can confirm you have the right person.
3. Choose the **Navigator**. If you are signed in as a navigator, this is already you.
4. Pick an open day and time. Only times the navigator is available are offered.
5. Choose the **Location**.
6. Add **Notes** if you want to (optional).
7. Click **Book**.

![The Book an appointment form](images/demo-book-appointment.png)

### From a client's page

1. Open the client from **Clients**.
2. In **Upcoming appointments**, click **Book appointment**.
3. Follow the same form. The client is already filled in.

### How open times are decided

Athena builds the list of open times from what an admin has set up under [Navigator Availability](Navigator-Availability):

- the days and hours each navigator works (including alternating weeks)
- the standard appointment length
- the down-time kept free between appointments
- any time off
- appointments already booked

If a time is taken while you are filling in the form, Athena says **That time is no longer available**. Pick another time and save again.

### Location

- The **Location** list comes from the locations an admin has set up (see [Locations](Locations)).
- Once the library has any locations, you must choose one. If there is only one option configured, it is chosen for you.
- A booking's location **cannot be changed afterward**. If it is wrong, delete the booking and book it again.

## See and manage a booking

Click a booking on the calendar, or its date in **Upcoming appointments** on the client page, to open its details: client, date and time, navigator, location, contact information, notes, and status.

From the details you can:

- change its status to completed, cancelled, or no-show
- log the appointment once it has happened
- delete the booking

Only **scheduled** bookings that haven't ended show under **Upcoming appointments** on the client page. Completed, cancelled, and deleted ones don't.

## After the appointment

1. Open the booking and mark it **Completed**.
2. Choose to **log appointment**. The form opens with the time and navigator already filled in.
3. Fill in the remaining details and save.

The appointment now appears under **Appointments** on the client page and counts toward the [Dashboard](Dashboard).

If an appointment wasn't booked in advance (a walk-in, for instance), open the client and click **Log appointment** under **Appointments**.

## Emails to clients

If the client has an email address on record and email is set up, Athena sends:

| When | Email |
|---|---|
| A booking is made | Confirmation |
| 24 hours before | Reminder |
| 24 hours after you mark it completed | Follow-up |
| A booking is rescheduled or cancelled | Notice |

Clients without an email address simply don't receive them. An admin can change the wording under [Email Templates](Email-Templates).

## Who can do what

| Role | Can do |
|---|---|
| **Manager** | View the calendar and bookings |
| **Navigator** | Book, change, and delete bookings. When booking, the navigator defaults to themselves |
| **Admin** | Everything a navigator can, for any navigator |

See [Roles and Permissions](Roles-and-Permissions).

## Troubleshooting

| Problem | What to check |
|---|---|
| No open times appear | The navigator has no availability set, is on time off that day, or is fully booked. An admin can check [Navigator Availability](Navigator-Availability). |
| I can't find the client | Only existing clients can be booked. [Add the client](Clients) first. |
| The Location list is empty | No locations exist yet. An admin can add them under [Locations](Locations). |
| The client didn't get an email | They have no email on record, or email isn't set up yet. |
| A booking is missing from the client page | Only upcoming, scheduled bookings show there. |

## Related

- [Clients](Clients)
- [Navigator Availability](Navigator-Availability) (admins)
- [Locations](Locations) (admins)
- [Email Templates](Email-Templates) (admins)