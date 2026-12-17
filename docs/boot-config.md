# Boot configuration

The hotspot reads settings from a file named `m17-config.txt` on the SD card's boot partition (the **BOOT** drive you see when the card is in a computer). It applies them at the next start, then **deletes the file**, since it may hold passwords.

Use it to set up a new card without the wizard (see the [quick start](quick-start.md#setting-up-without-the-wizard)), or to recover a hotspot you can't reach: a changed WiFi password, or a forgotten admin password. The card comes with `m17-config.txt.sample`, which has every setting with notes: copy it to `m17-config.txt` and remove the `#` from the lines you want.

Settings that can't be applied (a misspelled key, a short password, a bad frequency) are listed on the **Logs** admin page, under the hotspot's events.

## Settings

| Setting | Meaning |
|---|---|
| `wifi_ssid`, `wifi_password` | Your WiFi network and its password |
| `wifi_ssid_2` … `wifi_ssid_10`, `wifi_password_2` … | More networks. When several are in range, the highest number wins |
| `wifi_country` | Two-letter country code, which sets the WiFi channels allowed (default `US`) |
| `callsign` | Your callsign, e.g. `N0CALL` |
| `hat` | The radio HAT: `cc1200`, `sx1255` or `mmdvm` (MMDVM_HS hotspot boards and MMDVM repeater boards). The SX1255 needs one extra restart |
| `modem_speed` | Serial speed to the HAT, only if your board differs from the usual one for its type (460800 for `cc1200`, 115200 for `mmdvm`) |
| `frequency` | Receive and transmit frequency in MHz, e.g. `439.500` |
| `rx_frequency`, `tx_frequency`, `duplex` | Separate frequencies, and `duplex=true`, for a duplex board |
| `power` | Transmit power in dBm (CC1200 HAT) |
| `rf_level` | Transmit power in percent, 0–100 (MMDVM_HS hotspot boards) |
| `reflector`, `module` | The reflector to link to, e.g. `M17-M17`, and its module, e.g. `C`. `reflector=none` for none |
| `dashboard_password` | The admin password, at least 8 characters |
| `hostname` | The hotspot's name on your network (default `m17-hotspot`) |
| `timezone` | e.g. `America/New_York` or `Europe/Warsaw` |
| `auto_update` | `auto` (default), `notify` (only check) or `off`. See [Updates](updates.md) |
| `update_hour` | Local hour, 0–23, in which updates run (default 3) |
| `user_password` | Password for the `m17` user, for SSH and the console |
| `ssh_key` | An SSH public key for the `m17` user |
| `enable_ssh_password` | `true` to allow SSH logins with a password as well as keys |

Gateway settings not listed here are on the **Expert** admin page, which edits the gateway's whole configuration. The [gateway's settings](https://github.com/jancona/m17/blob/master/docs/m17-gateway-configuration.md) are documented with m17-gateway.

## Restoring a backup

The **Backup** admin page downloads a backup of the hotspot's settings, a file named like `m17-backup-….zip`. To set up a new card like the old one, put that file on the new card's **BOOT** drive before its first start. It's restored at the next start, before any `m17-config.txt`, and then deleted, since it holds passwords and keys. The new hotspot comes up with the old one's name, settings, passwords and SSH keys.

If a backup can't be restored, it's renamed `….zip.failed`, and the **Logs** admin page says why. With several backups on the card, the newest is restored.

You can also restore a backup on the **Backup** admin page, which first shows what it would change.
