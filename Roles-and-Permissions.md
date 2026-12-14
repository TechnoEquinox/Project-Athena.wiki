# Roles and Permissions

> Applies to v0.9.0.

Every person who signs in to Athena has one of three roles. The role decides what they can see and change.

| Role | Who it is for | Can view | Can add and edit | Can delete |
|---|---|---|---|---|
| **Manager** | Program leads and auditors | Everything except admin pages | No | No |
| **Navigator** | Digital Navigators | Clients, appointments, calendar, calls, dashboard | Yes | Yes |
| **Admin** | The person who runs Athena | Everything, including admin pages | Yes | Yes |

Only an **admin** can:

- Add and manage users and their roles
- Manage locations and navigator availability
- Edit email templates
- Use the Maintenance page (backups, updates, server health)
- Restore deleted records

A navigator's login is tied to their navigator record, so appointments and calls they log default to them.

## Deleting is reversible

When a record is deleted, Athena hides it instead of erasing it. An admin can restore it for 30 days. After that it is removed permanently.

## Sessions

You are signed out automatically after a period of inactivity (30 minutes), and after a maximum session length (8 hours) even if you stay active.