# Users and Navigators

> Applies to v0.9.0. · Audience: administrators

Athena keeps two separate lists, on two Admin tabs:

- **Users** are logins: who can sign in, and with what role.
- **Techs** are the Digital Navigators who can be booked for appointments and credited with calls.

A navigator's login is linked to their tech, so appointments and calls they log default to them. Managers and admins who aren't navigators don't need a tech.

## Techs

A tech is the record for one Digital Navigator. Techs appear in the calendar's navigator filter, in the booking form, on the call log, and in [Navigator Availability](Navigator-Availability).

1. Open **Admin** and go to **Techs**.
2. Click **Add tech** and enter their name and start date.
3. Click **Save**.

## Roles

| Role | Access |
|---|---|
| **Manager** | View only |
| **Navigator** | View, add, edit, delete |
| **Admin** | The same as a navigator, plus every admin tool |

See [Roles and Permissions](Roles-and-Permissions) for the details.

## Add a user

1. Open **Admin** and go to **Users**.
2. Click **Add user**.
3. Enter their username.
4. Choose a **role**.
5. For a navigator, link the login to their **tech** (add the tech first).
6. Enter a temporary password and click **Save**.
7. Ask the new user to change their password once they login for the first time.

![The Users page](images/demo-admin-users.png)

## Change a role or remove a user

Once a user has been assigned a role, it is not possible to change their role. To prevent loosing statistics tied to a user, there is also no option to permanently delete a user. Instead, an admin can deactivate a user account. This will prevent that user from signing in with their account credentials, but will leave their existing statistics intact. 

To deactivate a user:

1. Open **Admin** and go to **Users**.
2. Find the user account you wish to deactivate.
3. Select **Deactivate** next to the user account.
4. Confirm the deactivation.

You can always reactivate an existing user account in the future. Until then, that account will not be able to be signed into, and will log out any active session.

## Locked accounts

To guard against password guessing, Athena locks an account after repeated wrong passwords:

| Failed attempts | Locked for |
|---|---|
| 5 | 5 minutes |
| each one after | double the last (10, 20, 40, 80 minutes) |
| 10 | until an admin resets it |

To reset a locked account, `[TODO confirm: the steps, in the web page or on the command line]`.

## Sessions

People are signed out after 30 minutes of inactivity, or 8 hours in total, whichever comes first.

## Related

- [Roles and Permissions](Roles-and-Permissions)
- [Navigator Availability](Navigator-Availability)