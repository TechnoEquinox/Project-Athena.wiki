# Clients

> Applies to v0.9.0. · Audience: navigators, managers

A **client** is a person your library has helped or is helping. Athena keeps one record per person, so their devices, appointments, and calls all stay together over time.

## What a client record holds

| Field | Notes |
|---|---|
| First and last name | Required |
| Phone | Optional |
| Email | Optional. Needed for Athena to email them about appointments |
| ZIP code | Used for the Dashboard map |
| Languages | One or more |
| Added | Date the record was created (filled in automatically) |

Phone and email are optional on purpose: collect only what you need.

## Find a client

Open **Clients** from the top menu.

![The client list](images/demo-clients-list.png)

## Add a client

1. Open **Clients** and click **Add client**.
2. Fill in the name and any other details you have.
3. Click **Save**.

If a client with the same details already exists, Athena warns you instead of quietly creating a duplicate. Check whether it is the same person. If it is a different person, you can override this message.

## The client page

Click a client's name to open their page. From top to bottom:

1. **Details.** Phone, email, ZIP code, languages, and the date added. **Edit** changes them.
2. **Upcoming appointments.** Future bookings for this client, soonest first. **Book appointment** books a new one. See [Appointments and Calendar](Appointments-and-Calendar).
3. **Appointments.** Past appointments that were logged. **Log appointment** records one. Shows the latest 10, with a count if there are more.
4. **Devices.** The devices this client has brought for help (a type and a description). Use **Add device**, **Edit**, or **Remove**.
5. **Calls.** Calls linked to this client. **Log call** adds one. See [Call Log](Call-Log).

![A client page](images/demo-client-page.png)

### Removing a device

Removing a device takes it off the client's current list. Past appointments still show it, marked as removed, so your history stays correct.

## Delete a client

Click **Delete** at the top of the client page and confirm.

Deleting a client also hides their devices, appointments, and calls. It is not permanent: an admin can restore them for 30 days, after which they are removed permanently.

## Who can do what

| Role | Can do |
|---|---|
| **Manager** | View clients |
| **Navigator** | View, add, edit, and delete clients, devices, and their history |
| **Admin** | The same as a navigator, plus restoring deleted records |

See [Roles and Permissions](Roles-and-Permissions).

## Privacy

Athena records only what you enter. It does not keep a log of who viewed a client's page.

## Related

- [Appointments and Calendar](Appointments-and-Calendar)
- [Call Log](Call-Log)