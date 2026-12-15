# Navigator Availability

> Applies to v0.9.0. · Audience: administrators

This is where you tell Athena **when each navigator can be booked**. The open times shown when someone books an appointment are built from these settings, so if no times appear, start here.

## What you set

| Setting | What it does |
|---|---|
| **Working days and hours** | The days and times each navigator takes appointments. Set separately for every navigator |
| **Alternating weeks** | Give a navigator a different schedule on Week 1 and Week 2 |
| **Appointment length** | The standard length of an appointment, in minutes |
| **Down-time between appointments** | A buffer left free after each appointment |
| **Time off** | Days or hours a navigator is unavailable (vacation, training), which can be entered for one or several navigators at once |

![Navigator Availability](images/demo-admin-availability.png)

## Set a navigator's schedule

1. Open **Admin** and go to **Navigator Availability**.
2. Choose the navigator.
3. For each day they work, add a start and end time. Add more than one block for a split day, such as a lunch break.
4. For alternating schedules, select the Alternating Weeks option. Select a start date for this schedule, then start by setting the schedule for Week 1 followed by Week 2.
5. Click **Save**.

Athena checks the times and tells you if blocks overlap or end before they start.

## Add time off

1. On the same page, scroll down to **Blocked Days**.
2. Click the button **Block Days**
3. Select the date/dates to block off
4. Check the **All Navigators** box if you want to block off the entire day for all Digital Navigators. (If unchecked, you can select the specific Digital Navigators that you want to block)
5. Add a description that will appear on the calendar (e.g. Christmas, PTO, etc)
6. Click **Save**.

Existing bookings are not cancelled automatically. If time off covers appointments that are already booked, you will be presented with an alert to schedule these appointments.

## Setting the appointment length and down-time

You can set both the appointment length and the down-time on a per navigator basis. Find a combination that works best for your team:

- **Appointment length:** how long each bookable slot is.
- **Down-time:** extra minutes held free between appointments.

## If no times appear when booking

Check, in order:
1. The navigator has availability set for that day.
2. They are not on time off.
3. The day isn't already full.
4. For alternating weeks, you are looking at the right week.

## Related

- [Appointments and Calendar](Appointments-and-Calendar)
- [Users and Navigators](Users-and-Navigators)