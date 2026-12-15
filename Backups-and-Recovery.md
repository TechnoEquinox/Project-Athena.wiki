# Backups and Recovery

> Applies to v0.9.0. · Audience: administrators

Athena stores your clients' information, so it protects that data with automatic backups. A backup you have never tested is not a backup, so please read the [Restore](#restore) section before you need it.

## How backups work

| What | Detail |
|---|---|
| **Nightly backup** | Athena saves a copy of the database to the server every night |
| **Back up now** | An admin can start a backup at any time from [Maintenance](Maintenance) |
| **USB copy** | A copy is also written to a USB drive plugged into the server. You may leave the drive in or remove it between backups |
| **Encryption** | Backups are encrypted, so a lost drive or copied file can't be read without the key |
| **Retention** | The last 14 daily backups and 12 monthly backups are kept |

## Keep the key safe

Backups are locked with a public key and opened with a **private key**. Without the private key, a backup cannot be restored.

- Store the private key somewhere safe and **off the Athena server**, such as a password manager or a sealed envelope held by the library director.
- Make sure at least two trusted people know where it is.
- Never email it or leave it on the server.

`[confirm: where the installer shows or stores the key, and what the admin must save during install]`

## Check that backups are working

Each week:
1. Open [Maintenance](Maintenance) and look at the latest backup.
2. If you use a USB drive, confirm it is plugged in at least occasionally and has free space.

## Rotate the USB drive

A drive that stays plugged in is protected by the same room as the server. For protection from fire, flood, or theft, take a drive off site regularly.

## Restore

Restore a backup if the server fails, the data is damaged, or records were removed after the retention window.

1. Get Athena installed on a working server. See [Installing Athena](Installing-Athena).
2. Locate the backup you want, from the server or the USB drive. `[confirm: where files are stored and how they are named]`
3. Have your private key ready.
4. `[confirm: exact restore steps or commands]`
5. Sign in and check recent clients, appointments, and calls.

> Practice a restore on a test copy before you rely on it. `[confirm: is there a recommended way to test?]`

## Deleted a record by mistake?

You may not need a backup. Deleted clients, appointments, and calls are hidden, not erased, and an admin can restore them for 30 days. `[confirm: where]`

## Uninstalling

Athena includes an uninstall script. `[confirm: what it removes, whether it keeps backups, and the command]`

## Related

- [Maintenance](Maintenance)
- [Security and Privacy](Security-and-Privacy)
- [Troubleshooting](Troubleshooting)