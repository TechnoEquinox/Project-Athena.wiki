# Call Log

> Applies to v0.9.0. · Audience: navigators, managers

The call log is where you record phone calls to and from the Digital Navigation line, so nothing falls through the cracks and the Dashboard can report call volume.

## What a call entry holds

| Field | Notes |
|---|---|
| **Client** | Link the call to an existing client. |
| **Received** | Date and time. Defaults to now. Change it to back-date a call you are entering later |
| **Tech** | The navigator who took the call. Defaults to you |
| **Status** | One of the five below |
| **Notes** | What the caller needed and what was said |

## Statuses

The status says what still needs to happen.

| Status | Meaning |
|---|---|
| **Needs Call** | Someone needs to call this person back |
| **Needs Email** | Someone needs to reply by email |
| **Needs Attention** | A navigator or manager should look at this |
| **No Action Required** | Handled, or just information |
| **Outgoing** | A call a navigator placed |

## Log a call

1. Open **Call Log** from the top menu and click **Log call**.
2. Choose the **Client**, if they are already in Athena.
3. Check the **Received** time and the **Tech**.
4. Choose a **Status** and add **Notes**.
5. Click **Save**.

You can also log a call from a client's page: open the client and click **Log call** under **Calls**. The client is already filled in.

![The Log call form](images/demo-call-log.png)


## Who can do what

| Role | Can do |
|---|---|
| **Manager** | View calls |
| **Navigator** | Log, edit, and delete calls |
| **Admin** | The same as a navigator |

## Related

- [Clients](Clients)
- [Dashboard](Dashboard), which shows inbound and outbound call counts