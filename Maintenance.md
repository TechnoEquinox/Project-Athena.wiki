# Maintenance

> Applies to v0.9.0. · Audience: administrators

The **Maintenance** page lets an admin look after the server from the browser, without logging in to it. Only admins can see it.

![The Maintenance page](images/demo-admin-maintenance.png)

## Server health

Shows how busy the server is: processor use, memory, and disk space (with a pie chart of the disk). Check it when Athena feels slow. If the disk is nearly full, free up space before it fills, because a full disk can stop backups and updates.

## Back up now

Starts a backup immediately. Use it before an update or any big change. See [Backups and Recovery](Backups-and-Recovery).

## Updates

The **Updates** card has the checks for keeping everything current. Updates are always started by you. Nothing installs on its own.

### Ubuntu updates

Shows the server's operating system updates that are waiting, and a log of the last time updates were run.

1. Click to check for updates.
2. Review the list.
3. Click to install them.

Some updates need a restart to finish. You will be prompted to restart the server if necessary.

### Athena updates

Shows whether a newer version of Athena is available.

1. Click to check for a new release. `[confirm: label]`
2. Read what the new version changes.
3. Click to install it.

Things to know:
- Athena only offers the **latest** release.
- Each release is verified as genuine before it is installed.
- **There is no automatic rollback.** Take a backup first (**Back up now**).

### Athena's containers

Athena also has a button to update its containers, which delivers security fixes for its components between full releases.

## Restart services and reboot

Use these when something isn't working, or after updates that ask for a restart.

- **Restart services** restarts Athena without rebooting the whole server.
- **Reboot** restarts the server. Athena is unavailable for a few minutes.

Both ask you to **sign in again** before they run. Tell staff before rebooting. Usually, most services come back online within a minute or two.

## Related

- [Backups and Recovery](Backups-and-Recovery)
- [Updating Athena](Updating-Athena)
- [Troubleshooting](Troubleshooting)