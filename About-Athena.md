# About Athena

> Applies to v0.9.0.

Athena replaces the spreadsheets and forms that Digital Navigation programs often use to track their work with one web application that all staff share.

## What it does

- **Clients.** One record per person (name, phone, email, ZIP code, languages), with their devices, appointment history, upcoming appointments, and calls in one place. Phone and email are optional. Athena warns before creating a duplicate client.
- **Appointments and calendar.** A calendar color-coded by Digital Navigator, filterable by navigator. Appointments are booked for existing clients, with the client's contact details filled in, and a location chosen from the library's list. Open times come from each navigator's availability.
- **Call log.** Record each call with who took it and a status: Needs Call, Needs Email, Needs Attention, No Action Required, or Outgoing. Calls can be linked to a client.
- **Dashboard.** Appointment and call counts over time, average appointment pace, appointments by location, device types, and a ZIP code map.
- **Client emails.** Booking confirmations, 24-hour reminders, follow-ups, and reschedule and cancel notices, with templates each library can edit. Athena sends email only and does not receive it.
- **Administration.** Manage users, locations, navigator availability, backups, and updates from the web interface.

## Design principles

- **Self-hosted.** It runs on a server your library controls, and client data stays there.
- **Collect only what is needed.** Few fields, most of them optional.
- **No telemetry.** Athena does not report usage to anyone, including the developer.
- **Open source.** Free to use under the GNU AGPL-3.0. Any library can install it and adapt it.

## What it is not

- It is not a public website. It is meant for staff on the library's internal network.
- It does not collect patron feedback yet.

## Where to go next

- How people are allowed to use it: [Roles and Permissions](Roles-and-Permissions)
- Setting it up: Requirements and Installing Athena