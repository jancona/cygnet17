# Troubleshooting

## The Cygnet-Setup network doesn't appear

- **Give it time.** The first start takes two or three minutes, with a restart or two, and the setup network appears 90 seconds after the hotspot starts without a network.
- **It only appears when the hotspot has no network.** With an Ethernet cable plugged in, or WiFi details in `m17-config.txt` that work, the hotspot joins that network instead: open `http://m17-hotspot.local/setup/` from a computer on it.
- **Check the card.** The Pi's green light should flicker while it starts. If it doesn't, write the card again.
- **Check the power supply.** A weak supply can keep the Pi restarting, especially with a HAT fitted.

## The wizard doesn't open when I join Cygnet-Setup

Phones sometimes skip their sign-in page. Open a browser and go to `http://192.168.4.1/`. Any `http://` address works too (not `https://`). If your phone says the network has no internet and offers to disconnect, choose to stay connected.

## The hotspot can't be found

If `http://m17-hotspot.local/` doesn't open:

- **On a Mac with macOS 15 or later:** browsers other than Safari need permission to find devices on your network. Open **System Settings → Privacy & Security → Local Network** and turn on your browser. (For Brave, the entry is **Brave Browser Helper (Aperitif)**.) Then quit the browser and open it again. Safari is allowed by default.
- **Try the name without `.local`:** `http://m17-hotspot/`. Many home routers know their devices by name.
- **Use its address.** Your router's list of connected devices shows the hotspot's IP address (look for `m17-hotspot`). Open `http://` followed by that address, for example `http://192.168.1.42/`.
- **Older Android phones** can't look up `.local` names. Use the address instead.
- **Check you're on the same network.** A guest WiFi network, or a phone on mobile data, can't reach the hotspot.
- **Did you give it another name?** Use that name: `http://yourname.local/`.
- **Two hotspots with the same name** on one network: the second one calls itself `m17-hotspot-2.local`. Give each its own name on the **Network** admin page.
- **Is it on your network at all?** If the hotspot couldn't join your WiFi (a mistyped password, or a 5 GHz-only network on a Pi Zero), it starts the **Cygnet-Setup** network again after a minute or two. Join it and fix the WiFi details.

## The hotspot was working, and now it's gone from the network

- **Your WiFi changed** (a new router, a new password, or a move): when the hotspot has had no working network for 5 minutes, it starts **Cygnet-Setup** again. Join it and add the new network. Or put the card in a computer and add an [`m17-config.txt`](quick-start.md#setting-up-without-the-wizard) with the new details.
- **After a power cut**, if the hotspot started before your router did, it tries its saved WiFi again every 10 minutes while nobody is connected to Cygnet-Setup, so it finds the router by itself.
- **The name stopped working, but the address works:** see [Known issues](known-issues.md).

## I forgot the admin password

Shut the hotspot down and put its SD card in a computer. On the **BOOT** drive, create a file named `m17-config.txt` containing one line:

```
dashboard_password=a-new-password
```

The password must be at least 8 characters. Put the card back and start the hotspot. The file is deleted once it's been read.

## Nobody is heard, or the radio doesn't transmit

- **Look at the admin pages.** A card at the top of each admin page says when something is wrong (the gateway isn't running, it can't reach the radio HAT or the reflector) and links to the page that helps.
- **Check the HAT type** on the **Radio** admin page. **Detect** asks a CC1200 HAT or MMDVM board what it is. The SX1255 HAT doesn't answer; choose it by hand.
- **Check the frequency** matches your radio, and that your radio is set to M17 with a matching channel access number (CAN; usually 0).
- **Check the firmware.** The **Firmware** admin page shows what the HAT runs and whether newer firmware is available. MMDVM boards need firmware with M17 support.
- **Read the logs.** The **Logs** admin page has the gateway's log, the hotspot's events, and the system log.
- **Restart the gateway** from the **System** admin page.

## Changing the HAT

Shut down, swap the HAT, and start the hotspot again. Then choose the new HAT on the **Radio** admin page, or go through **System → Run setup again**. The SX1255 HAT needs one more restart after it's chosen, to turn on its audio interface (and one after it's taken away).

## Something broke after an update

If a new system version doesn't start properly, the hotspot goes back to the previous one by itself. If it started but something doesn't work, go back by hand: **Updates** admin page → **Go back to** the previous version. Your settings stay as they are. See [Updates and rollback](updates.md), and please [report the problem](https://github.com/jancona/cygnet17/issues).

## Still stuck?

[Open an issue](https://github.com/jancona/cygnet17/issues) and say which Pi and HAT you have, which Cygnet version (on the **System** admin page), and what you tried. A copy of the **Logs** page helps.
