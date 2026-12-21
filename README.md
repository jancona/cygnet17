<h1>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/cygnet-logo-dark.svg">
  <img src="docs/assets/cygnet-logo-light.svg" alt="Cygnet" width="320">
</picture>
</h1>

Cygnet is a ready-to-flash SD card image for an [M17](https://m17project.org/) hotspot or repeater: a Raspberry Pi with a CC1200, SX1255 or MMDVM radio HAT or board, running [m17-gateway](https://github.com/jancona/m17) and [m17-web](https://github.com/jancona/m17-web) (setup wizard, dashboard and admin pages).

Download the image, write it to a card, boot, and set it up from your phone. No Raspberry Pi OS install and no installer script. OS updates are installed to a second root partition and roll back automatically if the new version doesn't come up healthy.

**User documentation is at [cygnet17.org](https://cygnet17.org):** the [quick start](https://cygnet17.org/quick-start.html), [troubleshooting](https://cygnet17.org/troubleshooting.html), [known issues](https://cygnet17.org/known-issues.html), [updates and rollback](https://cygnet17.org/updates.html) and the [boot configuration](https://cygnet17.org/boot-config.html) settings. Its source is the Markdown in [`docs/`](docs/), so it also reads here. This README covers how the image works and how to build it.

**Cygnet is in beta.** It's tested on a Raspberry Pi Zero W and a Zero 2 W with an MMDVM_HS_Dual_Hat, CC1200 or SX1255 HAT, on a Pi 5 with a CC1200 or SX1255 HAT, and on a Pi 3B+ with a Repeater-Builder V4. The Pi 4, and MMDVM boards on a Pi 5, haven't been tested. Current problems are listed under [known issues](https://cygnet17.org/known-issues.html).

## What's in it

| | |
|---|---|
| **Base** | Alpine Linux userland with the Raspberry Pi OS kernel and firmware, from [RasPINE](https://github.com/MW0MWZ/RasPINE) |
| **Hardware** | Raspberry Pi Zero W, Zero 2 W, 3, 4, 5 (one 32-bit armhf image for all) |
| **M17** | m17-gateway; m17-web behind nginx; Mosquitto, for the gateway's status over MQTT; MMDVM-Display for a status screen (off until `Display` is set in `/etc/mmdvm-display/MMDVM-Display.ini`); HAT firmware (CC1200, MMDVM_HS, MMDVM) and the SX1255 I2S codec overlay, from the [m17-apk](https://github.com/jancona/m17-apk) package repository; stm32flash |
| **Updates** | A/B root partitions with boot watchdog, health check and automatic rollback, based on [Pi-Star OS](https://github.com/MW0MWZ/Pi-Star_OS) |
| **Footprint** | Logs in RAM to spare the SD card, except the gateway's activity log (one line per event) and the update events log, which are kept on `/data` so they survive reboots; settings on a separate `/data` partition |

## Logins

The user is `m17` with password `m17hotspot`; the wizard's SSH step, `user_password` in `m17-config.txt` or `passwd` changes it. SSH accepts keys only (add one with `ssh_key`), unless `enable_ssh_password=true` is set. `root` is locked; use `doas` (or `sudo`, which maps to it). The admin pages' password is m17-web's own (`/var/lib/m17-web/admin-password`), set in the wizard, on the Security page or with `dashboard_password`.

## Boot configuration

`m17-config.txt` on the boot partition is read at the next boot by `m17os-config` and then deleted. Its keys are listed in [`boot/m17-config.txt.sample`](boot/m17-config.txt.sample) and on the [Boot configuration](docs/boot-config.md) page. A settings backup (`m17-backup-….zip`) on the boot partition is restored first, then deleted; one that can't be restored is renamed `….zip.failed`. Problems go to `/data/m17os/config.log` and the events log (`m17os-slot-info`).

The setup wizard ([m17-web](https://github.com/jancona/m17-web)) applies the same keys, through `m17os-config --apply` (settings on stdin, a `warning:`/`reboot:`/`network:`/`gateway:` result on stdout). It runs as its own user and reaches root only through `/usr/local/libexec/m17os/admin-helper`, which accepts a fixed set of commands. `reflector=none` means no reflector (RF only). The gateway settings go into `/etc/m17-gateway.ini`, which the admin pages' Expert page edits.

### The setup access point

`m17os-netwatch` starts an open access point, **Cygnet-Setup-XXXX** (the last four characters of the WiFi MAC address), at 192.168.4.1, with hostapd and dnsmasq answering every name with the hotspot so phones open the wizard: 90 seconds after boot with no network, or after 5 minutes without a working one. While it's up and nobody is connected, it retries the saved WiFi every 10 minutes. After the wizard applies new WiFi details, it leaves the access point and comes back if it can't join within a minute. `doas m17os-setup-ap start|stop|status` controls it by hand.

## Updates

```bash
doas m17os-upgrade --check     # is there a newer release?
doas m17os-upgrade --install   # install it to the other slot, then reboot
m17os-slot-info                # which slot is running, versions, recent update events
doas m17os-rollback            # go back to the previous slot
```

How it works:

- The card has two root partitions. An update is written to the one that isn't running, and its kernel and device trees go to that slot's own directory on the boot partition (`slotA/`, `slotB/`). Switching slots means changing one line, `os_prefix=` in `config.txt`, so the running system is never modified.
- After switching, the new slot is **pending**. On each boot the watchdog counts an attempt. Then the health check waits for the network (if one is configured), m17-gateway (if a callsign is set) and the dashboard. Hooks live in `/etc/m17os/health.d/`. If they pass, the slot is marked good. If they don't, the Pi reboots, and after three failed attempts it switches back to the previous slot.
- Upgrades, pending boots, health check results and rollbacks are recorded in `/data/log/m17os-events.log`, which survives the reboots they cause.
- `/data` holds everything that must survive an update: WiFi, SSH keys, the gateway configuration and host files, the display settings, m17-web's settings and history, home directories, the `m17` password, the machine ID (generated on first boot), and the DHCP client ID.
- If a slot won't boot at all, put the card in a PC and change `os_prefix=slotA/` to `os_prefix=slotB/` (or the reverse) at the end of `config.txt`.

### Automatic updates

Every night in the update hour (03:00 local time unless `update_hour` says otherwise, plus a random delay of up to 45 minutes), `m17os-autoupdate` checks for updates:

1. **A new OS release:** installed to the other slot, and the hotspot reboots into it. The health check and rollback described above guard it. A release this hotspot rolled back from (listed in `/data/var/lib/m17os/rolled-back`) is skipped, so a broken release isn't installed and rolled back again every night; the next release is installed as usual. `doas m17os-upgrade --install`, or Install on the admin pages, still installs it deliberately.
2. **Otherwise, new M17 packages** (m17-gateway, m17-web, firmware) from the m17-apk repository: upgraded in place (with `apk upgrade <packages>`, which touches their dependencies only when a new version needs it), and the gateway or m17-web restarted if they changed. Other Alpine packages and the kernel come only with OS releases, which are rebuilt at least monthly: a kernel upgraded with apk wouldn't match the slot's boot files.

Nothing is installed during a transmission: it waits up to 30 minutes for the gateway to be idle, and otherwise tries the next night. With `auto_update=notify` it only records what is available; with `off` it does nothing. Results go to the event log that `m17os-slot-info` shows.

OS releases and packages both come through the project's own domain, so the URLs built into every hotspot don't depend on where they're hosted. OS releases come from `https://dl.cygnet17.org/latest` (`UPDATE_URL` in `/etc/m17os/m17os.conf`), which redirects to this repository's latest GitHub release. Packages come from `https://apk.cygnet17.org`, the m17-apk repository's GitHub Pages site. Releases up to 2026.12.17.1 have the GitHub URLs built in. Those still work, and the next OS update replaces them.

```bash
doas m17os-autoupdate --status   # policy, update hour, last result
doas m17os-autoupdate --dry-run  # what would be updated now
doas m17os-autoupdate --now      # update now (still waits for an idle gateway)
```

To change the settings later, edit `/var/lib/m17os/autoupdate.conf` (`AUTO_UPDATE=auto|notify|off`, `UPDATE_HOUR=0-23`) or drop a new `m17-config.txt` on the boot partition.

### The reflector list

`m17os-hostfile` downloads `M17Hosts.txt`, the list of M17 reflectors, to `/var/lib/m17-gateway/`. It runs nightly at 02:00 (from `/etc/periodic/daily`), after boot if the list is more than a day old (the `m17os-hostfile` service, in the background, trying until there's a network), and from the Updates admin page. A download that fails or isn't a host file leaves the old list alone. The gateway reads the list only when it starts, so it's restarted if the reflectors changed, once it's idle and only if it was running. The user's own `OverrideHosts.txt` isn't touched.

## Hardware notes

- The HAT uses the PL011 UART on GPIO 14/15 (`/dev/ttyAMA0`); Bluetooth is moved to the mini UART (`dtoverlay=miniuart-bt`), and no serial console is started.
- **SX1255:** `hat=sx1255` (or `doas m17os-hat set sx1255`) enables I2S and the `genericstereoaudiocodec` overlay, then needs a reboot. Those pins (GPIO 18–21) are the CC1200 HAT's BOOT0/NRST lines, so the overlay is only enabled for the SX1255.
- The Pi has no clock battery. The time is saved to `/data` every 15 minutes and at shutdown, and restored at boot (never moving the clock backwards); `ntpd` keeps it right once the network is up.
- `scp` and `sftp` work (OpenSSH's `sftp-server` alongside Dropbear).
- **HAT firmware:** the wizard's Firmware step compares the version the HAT reports with the files from the m17-firmware packages and offers to flash a newer one. Nothing is flashed without asking. By hand: `m17os-firmware list`, then `doas m17os-firmware flash mmdvm_hs/MMDVM_HS_Hat.bin` (for example). It stops the gateway, puts the HAT's STM32 into its bootloader through BOOT0/NRST (`Boot0Pin`/`NRSTPin` in `[Modem]`, GPIO 20 and 21 by default), writes and verifies the file with `stm32flash`, and starts the gateway again. A wrong file can't damage the board: the bootloader is in ROM, so flashing the right one fixes it.

## Building

Images are built by GitHub Actions on arm64 runners ([`.github/workflows/build.yml`](.github/workflows/build.yml)): on every push and pull request (as a check), nightly when the kernel or this repository changed (an M17 package change counts once the last release is a week old: hotspots update those in place) or the last release is a month old, and on demand. Releases are named `YYYY.MM.DD.N`.

To build locally you need Linux, root, and QEMU registered for 32-bit ARM (see below):

```bash
sudo apt-get install parted dosfstools e2fsprogs curl xz-utils zstd git rsync fdisk util-linux binutils
sudo scripts/build-image.sh 2026.11.17.1 out
```

**Architecture:** the image is a 32-bit armhf (ARMv6) system, so that one image runs on every supported Pi, including the original Zero W. The Zero 2 W and later run it on the 64-bit Raspberry Pi kernel. QEMU acts as the Zero W's CPU during the build; register it with, for example, `docker run --rm --privileged tonistiigi/binfmt --install arm`. `ALPINE_ARCH=aarch64` in the environment of `build-image.sh` or `tests/run-smoke.sh` builds or tests a 64-bit system instead, which isn't released.

**Releases up to 2026.12.13.1 were aarch64.** `m17os-upgrade` refuses a release for another architecture, so a hotspot installed from one of those gets no more OS updates. Write the new image to its card to move to armhf.

On a Mac, run the same thing in a privileged `debian:trixie` container (Docker or Colima). The Alpine version and the package repositories are set in [`build.conf`](build.conf). The M17 software's versions are set in [m17-apk](https://github.com/jancona/m17-apk); each release's `manifest.txt` lists the M17 packages it contains.

| Path | |
|---|---|
| `scripts/build-image.sh` | Partitions the image, installs Alpine, runs the chroot setup, builds slot A, writes the rootfs tarball and manifest |
| `scripts/setup-rootfs.sh` | Runs inside the chroot: packages (including the M17 ones), services, users, and the image's settings for the gateway and dashboard |
| `keys/m17-apk.rsa.pub` | The M17 package repository's signing key, trusted by the build and by every hotspot |
| `overlay/` | Files copied into the root filesystem: A/B tools, init scripts, nginx, doas |
| `boot/` | `config.txt`, `slot.conf` and the `m17-config.txt` sample for the boot partition |
| `tests/` | `unit.sh` (libraries and tools), `run-smoke.sh` (sets up the rootfs in a container and checks the result) |

### The website

[cygnet17.org](https://cygnet17.org) is GitHub Pages, built by its own Jekyll from [`docs/`](docs/) on `main` (Settings → Pages: deploy from a branch, `main`, `/docs`; the custom domain is in [`docs/CNAME`](docs/CNAME)). Each page is plain Markdown that reads on GitHub too: link between pages by their `.md` names, which become `.html` on the site. The layout and stylesheet are in `docs/_layouts/` and `docs/assets/`. A change under `docs/` alone doesn't build an image or count as a change for the nightly release.

To preview it locally:

```bash
docker run --rm -p 4000:4000 -v "$PWD/docs":/srv/jekyll jekyll/jekyll:pages jekyll serve
```

### Signing releases

`m17os-upgrade` verifies a release's checksum. If `/etc/m17os/release.pub` exists, it also requires a valid [minisign](https://jedisct1.github.io/minisign/) signature on `manifest.txt`, which lists the rootfs checksum. To turn signing on:

```bash
minisign -G -W -p keys/release.pub -s release.key   # -W: no password, for CI
```

Commit `keys/release.pub` and add the contents of `release.key` as the repository secret `MINISIGN_SECRET_KEY`. Keep a copy of `release.key` offline. Images built after that only accept signed updates. Only release builds are signed, so pushes and pull requests build without the secret.

This repository signs its releases with the key in [`keys/release.pub`](keys/release.pub) (minisign key ID `806421099057CCCE`).

## Differences from Pi-Star OS

The A/B update system, boot configuration file and `/data` layout come from Pi-Star OS, renamed (`m17os-*`). Changes:

- **Health check hooks** in `/etc/m17os/health.d/` instead of a built-in Pi-Star MCP check.
- **Reboot on a failed health check**, so a slot that boots but isn't healthy still gets rolled back.
- **An interrupted upgrade is noticed.** `slot.conf` is written before `config.txt` switches slots. If power fails in between, the watchdog sees that the old slot booted and clears the pending state, instead of marking a slot that never ran as good.
- **`slot.conf` is parsed, not sourced.** It sits on a FAT partition anyone can edit.
- **Optional minisign signatures** on the release manifest.
- **M17 settings in the boot configuration file**, and a HAT tool for the SX1255's overlays.

## Credits and license

- [Pi-Star OS](https://github.com/MW0MWZ/Pi-Star_OS) and [RasPINE](https://github.com/MW0MWZ/RasPINE) by Andy Taylor, MW0MWZ, for the A/B update system, the boot configuration processor, the build approach and the Alpine + Raspberry Pi kernel base.
- The M17 Project's [hotspot installer](https://github.com/M17-Project/m17-hotspot-installer) and [rpi-dashboard](https://github.com/M17-Project/rpi-dashboard), which the image started from.

GPL-2.0, like Pi-Star OS, from which parts of this repository are derived. See [LICENSE](LICENSE).
