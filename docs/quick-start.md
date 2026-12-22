# Quick start

From a new SD card to a working M17 hotspot in about fifteen minutes. You need a Raspberry Pi with a radio HAT or board (see [What you need](index.md#what-you-need)), a microSD card of 4 GB or more, a computer to write the card, and a phone, tablet or laptop with WiFi for the setup wizard.

## 1. Download the image

Go to the [latest release](https://github.com/jancona/cygnet17/releases/latest) and download the file whose name ends in `.img.xz` (`cygnet17-<version>.img.xz`). The same image works on every supported Pi. There's no need to unpack it: both programs below take the `.img.xz` as is.

## 2. Write the card

Use either of these:

- **[Raspberry Pi Imager](https://www.raspberrypi.com/software/):** choose your Pi model, then for the operating system scroll to the bottom and choose **Use custom**, and pick the `.img.xz` file. Choose the SD card and write. If Imager offers to apply **OS customization** settings, choose **No**: Cygnet doesn't use them. Its own [boot configuration file](#setting-up-without-the-wizard) does that job.
- **[balenaEtcher](https://etcher.balena.io/):** **Flash from file**, pick the `.img.xz`, select the SD card, and **Flash**.

Writing the card erases everything on it.

If you'd rather not use a phone for setup, or your Pi has no WiFi network to join yet and you'd like it to join one straight away, now is the time to [set it up without the wizard](#setting-up-without-the-wizard). Otherwise, eject the card.

## 3. Start it

1. With the Pi unplugged, fit the radio HAT on the Pi's header (or connect your repeater board) and attach its antenna. Don't transmit without an antenna or dummy load.
2. Put the card in the Pi. If your Pi has an Ethernet port and you want to use it, plug in the cable.
3. Power it on.

The first start takes two or three minutes: the hotspot grows its data partition to fill the card and restarts once (twice with an SX1255 HAT).

## 4. Run the setup wizard

**Over WiFi, from a phone.** If the hotspot has no network 90 seconds after it starts (no Ethernet cable, and no WiFi it knows), it starts its own WiFi network, **Cygnet-Setup-XXXX**, where XXXX is four letters or digits from its WiFi address.

1. On your phone, join **Cygnet-Setup-XXXX**. It's open: there's no password.
2. The setup wizard opens by itself, the way a hotel's WiFi login page does. If it doesn't, open a browser and go to `http://192.168.4.1/` (or any `http://` address).

**With Ethernet,** open `http://m17-hotspot.local/setup/` in a browser on a computer on the same network. If that name isn't found, see [The hotspot can't be found](troubleshooting.md#the-hotspot-cant-be-found).

<img src="assets/screenshots/wizard-hat.png" width="300" alt="The setup wizard on a phone, at step 4 of 10: it found an MMDVM HAT">

The wizard takes you through ten short steps:

1. **Admin password:** protects the admin pages. At least 8 characters. Nothing else can be changed until it's set.
2. **Network:** your WiFi network and its password, and the country you're in (which sets the WiFi channels the Pi may use). The Pi Zero W, Zero 2 W and Pi 3B only work with 2.4 GHz WiFi.
3. **Station:** your callsign, the time zone, and the hotspot's name on your network (`m17-hotspot` unless you change it).
4. **Radio HAT:** the wizard asks the HAT what it is, and chooses a CC1200 HAT or MMDVM board for you. The SX1255 HAT doesn't answer, so choose it yourself.
5. **Firmware:** what the HAT runs, and whether there's newer firmware for it. Nothing is installed unless you ask.
6. **Frequency:** the receive (and for a duplex board, transmit) frequency, and the transmit power. Pick a frequency your local band plan sets aside for digital voice or hotspots, and that nobody nearby uses.
7. **Reflector:** the M17 reflector and module to link to, such as `M17-M17` module `C`, or none for local radio only.
8. **Updates:** install updates automatically (recommended), only check, or don't check; and the hour they run. See [Updates and rollback](updates.md).
9. **SSH:** optional. A key or a password for logging in from a computer as the user `m17`.
10. **Review:** check everything and apply it.

When the wizard applies the settings, the hotspot leaves **Cygnet-Setup** and joins your WiFi. Put your phone back on your usual WiFi too. If the hotspot can't join your network within a minute, **Cygnet-Setup** comes back so you can fix the WiFi details.

## 5. Open the dashboard

On a phone or computer on the same network, open **`http://m17-hotspot.local/`** (if you gave the hotspot another name, use that name instead of `m17-hotspot`). If the page isn't found, see [The hotspot can't be found](troubleshooting.md#the-hotspot-cant-be-found).

<img src="assets/screenshots/dashboard-phone.png" width="300" alt="The dashboard on a phone, with a station on the air">

- The **Dashboard** shows who's on the air, everything heard, messages and a map. Anyone on your network can see it.
- **Admin** needs the admin password. It has every setting from the wizard and more: the HAT's firmware, the gateway's whole configuration (Expert), updates, backups, logs, and restarting or shutting down the hotspot. **System → Run setup again** goes back through the wizard.
- **Help** explains the dashboard and each admin page.

## 6. Try it with your radio

1. Set your radio to M17 on the hotspot's frequency, with **`/ECHO`** as the destination (`#ECHO` works too).
2. Key up and say something. You should appear in the card at the top of the dashboard.
3. Let go, and the hotspot plays your transmission back. If it sounds clear, your radio and the hotspot hear each other well.
4. Set the destination to **`/INFO`** and key up briefly. The hotspot says which reflector it's linked to.
5. Set the destination back to `@ALL` to talk through the reflector. Until you do, your voice stays on the hotspot.

Both also work as text messages, if your radio can send them. If nothing comes back, see [Nobody is heard, or the radio doesn't transmit](troubleshooting.md#nobody-is-heard-or-the-radio-doesnt-transmit).

The hotspot also speaks by itself when its link to the reflector is made, lost, not answered or refused, so expect to hear "is linked to" and the reflector's name after it starts. To turn that off, add `AnnounceLinks=false` under `[Reflector]` on the **Expert** admin page. The [m17-gateway documentation](https://github.com/jancona/m17/blob/master/docs/m17-gateway-commands.md) has the details.

## Turning it off

Use **Shut down** on the **System** admin page, and wait until the Pi's green light stops flashing before you unplug it. A [status screen](status-screen.md) tells you when it's safe. Pulling the power while it's writing can damage the SD card.

## Setting up without the wizard

You can give the hotspot its settings on the card itself, before the first start. The wizard is still there afterwards for anything you leave out.

1. After writing the card, take it out and put it back in your computer. A drive called **BOOT** appears. (If it doesn't, unplug and replug the card reader.)
2. On it, copy `m17-config.txt.sample` to a new file named `m17-config.txt`.
3. Open `m17-config.txt` in a text editor. Remove the `#` from the start of each line you want and fill in your values. For example:

   ```
   wifi_ssid=YourHomeNetwork
   wifi_password=YourHomePassword
   wifi_country=US
   callsign=N0CALL
   hat=cc1200
   frequency=439.500
   reflector=M17-M17
   module=C
   dashboard_password=choose-something
   ```

4. Save the file, eject the card, and start the hotspot.

At the next start the hotspot applies the settings and then **deletes the file**, since it may hold passwords. Then open `http://m17-hotspot.local/` from a computer or phone on the same WiFi. If something couldn't be applied (a misspelled setting, a short password), the **Logs** admin page says why.

The same file is also a way out: if your WiFi changes, put the card in a computer, add a new `m17-config.txt`, and start the hotspot again. [Boot configuration](boot-config.md) lists every setting, and how to restore a backup the same way.

## Logging in from a computer

You don't need to, but you can: `ssh m17@m17-hotspot.local`. The hotspot accepts SSH keys only, unless you allowed password logins in the wizard or on the **Security** admin page. The `m17` user's password starts as `m17hotspot`; set your own in the wizard's SSH step. Use `doas` (or `sudo`) for commands that need root.

## Next

- [Troubleshooting](troubleshooting.md) if something didn't work.
- [Status screen](status-screen.md): turn on the hotspot's small OLED screen, if it has one.
- [Known issues](known-issues.md) in this release.
- [Updates and rollback](updates.md): what happens at 3 a.m.
