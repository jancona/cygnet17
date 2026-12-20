# Updates and rollback

Cygnet keeps itself up to date, and is built so that a bad update can't leave you with a hotspot that won't start.

## What updates

There are two kinds of update:

- **System versions:** the whole operating system, including the kernel, Alpine Linux and the M17 software. A new one is released when something in it changes, at least once a month. Installing one restarts the hotspot.
- **M17 software:** m17-gateway, the web pages and the HATs' firmware files. These are updated in place between system versions, and the gateway or the web pages restart if they changed. The hotspot itself doesn't restart.

New firmware files don't change your HAT: firmware is only installed on the HAT when you ask, from the **Firmware** admin page.

## When updates run

By default, every night between 3:00 and 3:45 in the hotspot's time zone, the hotspot checks for a new system version, and installs it if there is one. Otherwise it installs any new M17 software.

It never updates in the middle of a transmission: it waits up to 30 minutes for the gateway to be idle, and if it never is, tries again the next night.

## The reflector list

The list of M17 reflectors and their addresses is downloaded every night at 2:00, and shortly after the hotspot starts if it's more than a day old. If any reflector changed, the gateway restarts to use the new list, and links to your startup reflector again. It waits for the gateway to be idle first, so it doesn't cut off a transmission. This happens whatever you choose for automatic updates.

Your own reflectors, on the **Expert** admin page, stay as they are.

## The Updates page

<img src="assets/screenshots/updates.png" width="1000" alt="The Updates admin page: the running and previous versions, buttons to check for updates and go back, the automatic update choices, and when the reflector list was last updated">

The **Updates** admin page shows the system version that's running and the previous one, and what the last automatic check found. From there you can:

- **Check for updates** now, and install what's found: a new system version (which then waits for you to restart), or new M17 software.
- **Go back** to the previous system version. Your settings stay as they are.
- Choose **when a new version is available**:
  - **Install it automatically** (recommended);
  - **Only check:** record what's available, and install it yourself;
  - **Don't check.**
- Choose the **hour** updates run. The hotspot may restart then, so pick a quiet time.
- See when the reflector list was last updated, under **Hostfiles**, and press **Update now** to download it again.

The automatic update choices are also in the setup wizard's Updates step, and in [`m17-config.txt`](boot-config.md) (`auto_update` and `update_hour`).

## Two copies of the system

The SD card holds two copies of the system, A and B, and your settings in a separate data partition that both share. The hotspot runs one copy. A new system version is written to the other copy while the hotspot keeps working, and the hotspot then restarts into it.

After that restart, the hotspot checks that the new version works: the network comes up (if one is set up), the gateway runs (once a callsign is set), and the web pages answer. If all goes well, the new version is kept.

If the check fails, the hotspot restarts and tries again. After three failed tries it goes back to the copy it was running before, by itself, with your settings as they were. It then skips that version in its automatic updates, so it doesn't install it and go back again every night; the next new version is installed as usual. (You can still install a skipped version by hand from the **Updates** page.)

If the hotspot started but something doesn't work the way it did, you can go back yourself: **Updates** page → **Go back to** the previous version.

## Releases are signed

Every system version is signed, and the hotspot only installs one with a valid signature. M17 software packages are signed too.

## From the command line

Over SSH, as the user `m17`:

```
m17os-slot-info                 # versions in each copy, and recent update events
doas m17os-upgrade --check      # is there a newer system version?
doas m17os-upgrade --install    # install it to the other copy; then restart
doas m17os-rollback             # go back to the previous copy
doas m17os-autoupdate --status  # update policy, hour and last result
doas m17os-autoupdate --now     # update now (still waits for an idle gateway)
doas m17os-hostfile             # update the reflector list now
```

The [Cygnet README](https://github.com/jancona/cygnet17#readme) explains how the two copies, the health check and rollback work in detail.
