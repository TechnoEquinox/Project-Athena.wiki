# Email Templates

> Applies to v0.9.0. · Audience: administrators

Athena can email clients about their appointments. Each library can change the wording to match its own voice. Athena only **sends** email. It does not receive replies.

Clients receive an email only if they have an email address on record.

## The emails

| Email | Sent |
|---|---|
| **Confirmation** | When an appointment is booked |
| **Reminder** | 24 hours before the appointment |
| **Follow-up** | 24 hours after a navigator marks an appointment completed |
| **Reschedule notice** | When an appointment is rescheduled |
| **Cancellation notice** | When an appointment is cancelled |

## Set up email sending

Email is configured once, during installation. The installer asks whether to set up email and, if you say yes, asks for your mail account details and tells you where to find each one.

To set it up later, run the installer again and answer **Y**. See [Installing Athena](Installing-Athena).

## Edit a template

1. Open **Admin** and go to **Email**. `[confirm]`
2. Choose the template to change.
3. Edit the **Subject** and the **Message**.
4. Click **Save**.

![The email template editor](images/demo-admin-email.png)

### What the editor can do

The editor supports **bold**, *italic*, underline, and links. Nothing else is accepted. This keeps email safe and consistent.

### Placeholders

Placeholders are filled in for each client when the email is sent. Type them in curly braces.

- {client_first_name}
- {client_last_name}
- {navigator_name}
- {appointment_date}
- {appointment_time}
- {library_name}
- {library_phone}
- {library_location}

### Send a test

Use the **Send test email** field to send the template to your own address before relying on it. If sending fails, Athena shows the reason.

### Go back to the original

**Back to built-in wording** restores a template to the wording that shipped with Athena.

## Related

- [Appointments and Calendar](Appointments-and-Calendar)
- [Installing Athena](Installing-Athena)