# Known issues

Problems we know about in the current release, and how to work around them. If you find another, please [open an issue](https://github.com/jancona/cygnet17/issues).

## The hotspot's name stops working

Rarely, after a restart, the hotspot decides its name is already taken on the network and renames itself, for example from `m17-hotspot.local` to `m17-hotspot-2.local`. The dashboard then seems to be gone from its usual address. We've seen it once, and haven't found the cause.

**Workaround:** open `http://m17-hotspot-2.local/` (or the hotspot's IP address, from your router), and restart the hotspot from the **System** admin page. It takes its own name back.

## Firmware for Repeater-Builder boards isn't recommended automatically

On the **Firmware** admin page, Repeater-Builder V3, V4 and MTR2K-446 boards look the same, so the page doesn't say which file is right for your board, or whether it's newer than what the board runs.

**Workaround:** pick the file by hand. For the Repeater-Builder V4 it's `mmdvm/Repeater-Builder_v4.bin`. Repeater boards in general have had less testing than the hotspot HATs.

## The Pi 4 and Pi 5 are untested

Cygnet is built for every Pi from the Zero W to the Pi 5, but we've only tested the Zero W, Zero 2 W and Pi 3B+. On the Pi 5 in particular, HATs may not work: its serial port and GPIO pins are numbered differently. Reports welcome.
