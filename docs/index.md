# Cygnet

Cygnet turns a Raspberry Pi and a radio HAT into an [M17](https://m17project.org/) hotspot. Download the image, write it to an SD card, boot it, and set it up from your phone. There's no operating system to install first and no installer script to run.

<a class="download" href="https://github.com/jancona/cygnet17/releases/latest">Download the latest release</a>

Then follow the [quick start](quick-start.md).

<img src="assets/screenshots/dashboard.png" width="1200" alt="The Cygnet dashboard: a station on the air now, the list of everything heard, text messages, and a map of stations">

## What you get

- **A setup wizard** on your phone. If the hotspot has no network, it starts its own WiFi network, **Cygnet-Setup-XXXX**, and the wizard opens when you join it. It sets your callsign, WiFi, radio HAT and its firmware, frequency, reflector and updates.
- **A dashboard** at `http://m17-hotspot.local/`: who's on the air, everything heard, text messages and a map of stations that send their position.
- **Admin pages** for every setting, the HAT's firmware, updates, backups and logs.
- **Automatic updates that can't strand you.** Every night the hotspot checks for new versions. A new system version is installed beside the running one, and if it doesn't start properly, the hotspot goes back to the old one by itself. See [Updates and rollback](updates.md).
- **Settings on the card's boot partition** if you'd rather not use a phone: see [Setting up without the wizard](quick-start.md#setting-up-without-the-wizard).

## What you need

- **A Raspberry Pi:** Zero W, Zero 2 W, 3, 4 or 5.
- **A radio HAT or board:** an M17 CC1200 or SX1255 HAT, an MMDVM_HS hotspot board (such as the MMDVM_HS Dual Hat), or an MMDVM repeater board (such as the Repeater-Builder V4).
- **A microSD card** of 4 GB or more, and a computer to write it.
- **A good power supply** for the Pi.
- **An amateur radio license**, and your callsign.

**Cygnet is in beta.** Tested so far: the MMDVM_HS Dual Hat, CC1200 and SX1255 HATs on a Zero W and a Zero 2 W, the CC1200 and SX1255 HATs on a Pi 5, and the Repeater-Builder V4 on a Pi 3B+. The Pi 4, and MMDVM boards on a Pi 5, haven't been tested yet. If you try one, please [tell us how it went](https://github.com/jancona/cygnet17/issues).

## Documentation

- [Quick start](quick-start.md): writing the card, the first boot, the setup wizard.
- [Troubleshooting](troubleshooting.md): when the hotspot can't be found, and other common problems.
- [Known issues](known-issues.md) in this release.
- [Updates and rollback](updates.md): how the hotspot keeps itself up to date.
- [Boot configuration](boot-config.md): every setting `m17-config.txt` takes, and restoring a backup from the card.

A full manual, with the admin pages page by page and repeater boards, is still to come. Meanwhile the hotspot's own **Help** page covers the dashboard and the admin pages.

## The software

Cygnet is free software. It's Alpine Linux with the Raspberry Pi OS kernel from [RasPINE](https://github.com/MW0MWZ/RasPINE), and an update system with two copies of the system, from [Pi-Star OS](https://github.com/MW0MWZ/Pi-Star_OS). On top are:

- [m17-gateway](https://github.com/jancona/m17), which connects the radio to M17 reflectors;
- [m17-web](https://github.com/jancona/m17-web), the setup wizard, dashboard and admin pages;
- the MMDVM firmware for many of the HATs, and MMDVM-Display and MMDVM-Info for a status screen, all originally by Jonathan Naylor, G4KLX;
- the [m17-apk](https://github.com/jancona/m17-apk) packages they come in, with the HATs' firmware.

The image itself is built in [jancona/cygnet17](https://github.com/jancona/cygnet17), where you can also [report a problem](https://github.com/jancona/cygnet17/issues). Want more than M17 (DMR, D-Star, YSF and so on)? [WPSD](https://wpsd.radio/) is the place for that.

Why "Cygnet"? M17 is also Messier 17, the Swan Nebula, and a cygnet is a young swan.
