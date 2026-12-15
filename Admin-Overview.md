# Admin Overview

> Applies to v0.9.0. · Audience: administrators

An **admin** is the person (or small group) who runs Athena for a library. Admins can do everything a navigator can, plus the setup and upkeep tasks in this section.

[![Athena Admin Overview](https://img.youtube.com/vi/VIDEO_ID_ADMIN/hqdefault.jpg)](https://youtu.be/VIDEO_ID_ADMIN)

*Watch the Admin Overview video for a tour of these pages.*

## Admin tools

Open **Admin** from the top menu. It has eight tabs:

| Tab | What it is for | Page |
|---|---|---|
| **Users** | Who can sign in, and as what role | [Users and Navigators](Users-and-Navigators) |
| **Techs** | The Digital Navigators who can be booked and credited with appointments and calls | [Users and Navigators](Users-and-Navigators#techs) |
| **Navigator Availability** | When each navigator can be booked | [Navigator Availability](Navigator-Availability) |
| **Locations** | The places appointments happen | [Locations](Locations) |
| **Email** | The wording of emails sent to clients | [Email Templates](Email-Templates) |
| **Restore** | Bring back clients, appointments, and calls that were deleted | [Restore](Restore) |
| **Audit Log** | A record of who did what in Athena | [Audit Log](Audit-Log) |
| **Maintenance** | Server health, backups, updates, restart, and reboot | [Maintenance](Maintenance) |

Backups are part of the **Maintenance** tab. See [Backups and Recovery](Backups-and-Recovery) for how they work.

## First-time setup checklist

Do these in order after installing. Later steps depend on earlier ones.

1. **Add a tech for each Digital Navigator** (the **Techs** tab). Availability and bookings are tied to them. [Users and Navigators](Users-and-Navigators#techs)
2. **Add users** (the **Users** tab) so staff can sign in, and link each navigator's login to their tech. [Users and Navigators](Users-and-Navigators)
3. **Add your locations** so appointments can be booked at them. [Locations](Locations)
4. **Set each navigator's availability** so open times appear on the calendar. [Navigator Availability](Navigator-Availability)
5. **Set up email**, then review the templates. [Email Templates](Email-Templates)
6. **Check that backups are running**, and know how to restore. [Backups and Recovery](Backups-and-Recovery)

## Regular upkeep

| How often | What to do |
|---|---|
| Weekly | Check **Maintenance** for Ubuntu and Athena updates, and install them |
| Weekly | Confirm the latest backup completed under the **Maintenance** tab |
| Monthly | Skim the **Audit Log** for anything unexpected |
| As needed | Update availability and time off, add or remove users and techs, adjust locations |
| After staff changes | Remove access for anyone who has left |

## Related

- [Roles and Permissions](Roles-and-Permissions)
- [Security and Privacy](Security-and-Privacy)
- [Troubleshooting](Troubleshooting)