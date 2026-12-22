# Status screen

Cygnet can show what the hotspot is doing on a small OLED screen, like the ones fitted to many MMDVM hotspot HATs. The screen is off until you turn it on in the admin pages.

<img src="assets/screenshots/status-screen.png" width="600" alt="Two pictures of the status screen: the Cygnet logo with Ready, the hotspot's address and its temperature; and the message Safe to power off">

## What works

- **OLED screens with 128×64 pixels, connected by I2C** (the kind with four pins). We've tested a 1.3" one with an SH1106 chip, on an MMDVM_HS Dual Hat. The common 0.96" ones with an SSD1306 chip should work too, but we haven't tried one yet.
- **Other screens:** the software, [MMDVM-Display](https://github.com/M17-Project/MMDVM-Display), also supports Nextion, LCDproc and some other screens. We haven't tried those on Cygnet, and the admin pages don't set them up.

If you try a screen we haven't tested, please [tell us how it went](https://github.com/jancona/cygnet17/issues).

## Turn it on

1. Open the admin pages (**Admin** on the dashboard) and go to **Status screen**.
2. Under **Screen**, choose your screen:
   - **OLED, 1.3" (SH1106)**
   - **OLED, 0.96" (SSD1306)**

   If you don't know the chip, go by the size. A wrong choice does no harm: the picture is garbled, shifted or missing, and you can choose the other one.
3. If your screen is mounted the other way up, tick **Turn the picture upside down**.
4. **Save.**

The screen says "Initializing" for a moment and then shows the Cygnet logo. From now on it starts with the hotspot. Saving doesn't restart the gateway, so it doesn't interrupt a QSO. Updates keep your choice, and so do [backups](boot-config.md#restoring-a-backup).

To turn the screen off, choose **None** and save.

If there's no **Status screen** page, your hotspot needs updating first: see [Updates and rollback](updates.md).

## What it shows

- **When nobody is talking:** the Cygnet logo, "Ready", the hotspot's IP address and the Pi's temperature. The picture moves by a few pixels every minute, so that it doesn't burn in.
- **During a call:** who is calling and the destination, then "Standby" for a few seconds.
- **When the hotspot shuts down or restarts:** "Shutting down" or "Restarting", with "Don't power off". After a shutdown, wait for **"Safe to power off"** before you unplug the Pi.

For about half a minute after the hotspot starts, calls may not appear on the screen yet.

## If the screen stays blank

- **Choose the other screen** on the **Status screen** page and save.
- **Check the connection.** With the hotspot shut down and unplugged, make sure the HAT is seated firmly on the Pi's header and the screen in its socket.
- **Still blank?** Please [open an issue](https://github.com/jancona/cygnet17/issues) and say which Pi, HAT and screen you have.
