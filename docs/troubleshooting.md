# Troubleshooting

Find the symptom, check the cause, apply the fix. Commands run in a shell on the device (SSH, or stock telnet/UART after a
fallback). Logs: `/tmp/musca/hook.log`, `/tmp/musca/supervisor.log` (RAM) and the persistent, size-bounded
`/opt/musca/state/log/`. They are designed not to hold keys or passwords; check before you share one. Do not reboot or
restart near a scheduled meal (40 minutes either side, on your clock and the feeder's, see the [install guide](install.md#path-b-manual)). Every `kill $(pidof muscad)` counts toward the hook's fallback: five restarts in ten minutes fall back to stock, so restart at most three times in ten minutes.

## Food did not come

First, who owns the meal? The **feeder MCU** runs the meal plan from the vendor app on its own clock, with Linux up or
down. Musca does not change it. A missed scheduled meal is therefore almost never a `muscad` problem.

| Check | Cause | Fix |
|---|---|---|
| Home Assistant "Feed event" / `event/feed` shows `fed` | Meal was dispensed; the hopper may be empty or jammed | Check the hopper; `food low` is tentative. Hand-feed now |
| Event shows `jammed` | Food stuck in the dispenser | Clear it by hand (power off first), then retry |
| Event shows `skipped` | Also produced at its time by every web-UI schedule entry (`manual: false`); the schedule page never dispenses food. Otherwise the feeder reported a skipped meal (reasons not decoded yet) | Do not rely on web-UI schedule entries. For a real skip, hand-feed and check the MCU clock offset |
| Remote feed answered `refused` (reason in the event) | A safety limit: `daily_limit`, `rolling_limit`, `busy`, `no_link`, rate limit | Wait, or raise `feed.max_portions_per_day` deliberately ([limits](safety-recovery.md#feed-safety-limits)). `no_link`: see "MCU link OFF" below |
| No feed buttons in HA | `feed.enabled = false` (the default) | Remote feeding is opt-in; see [install](install.md#6-optional-steps-each-separately) |
| Press did nothing, `dry_run` event | `feed.dry_run = true`: frames are logged, not sent | Set `dry_run = false`, restart `muscad` |
| MCU link `OFF` | No valid frames from the MCU | See the row below |
| Meal time came while the feeder was rebooting or in fallback | The MCU still feeds from its own plan; a rebooting board does not stop it | Check the vendor-app plan survived; if unsure, hand-feed and check the clock (`diag/mcu_clock`) |
| Meal never came and nothing else is wrong | The MCU plan itself is missing or wrong | Hand-feed. Musca cannot read, change or restore the plan while it runs; to change it, uninstall, edit it in the vendor app, install again |

When in doubt: hand-feed first, debug afterwards.

## The feeder

| Symptom | Likely cause | Fix |
|---|---|---|
| Not on the network after install and reboot | Hook fell back to stock, or Wi-Fi did not come up (`NET_FAIL` after 300 s) | Stock telnet/UART; read `/opt/musca/state/log/hook.log`; fix the cause, then `rm -f /opt/musca/state/boots`; see [recovery ladder](safety-recovery.md#recovery-ladder) |
| No Wi-Fi at all | Wrong or missing Wi-Fi copy; the unit was never joined to Wi-Fi in the vendor app; weak signal | Join Wi-Fi in the vendor app first (a factory-reset unit has no other way without UART). Check `/opt/musca/wpa_supplicant.conf` exists (mode 600). Power-cycle after moving the router or changing its channel |
| Reboots by itself every ~90 s | The MCU resets the board when it gets no valid frames from `muscad` | Make sure only `muscad` opens the serial port; check `pidof supervisor muscad`; read the supervisor log |
| Stock behaviour after a few boots (vendor `ctrl` runs, telnet is back) | Boot guard: 3 boots without 5 stable minutes, 5 crashes in 10 minutes, or `DISABLE` | Read the FALLBACK reason in `state/log/hook.log`. Boot counter reason only: `rm -f /opt/musca/state/boots /opt/musca/state/planned-used`, reboot, keep 5+ minutes of uptime. Other reasons: fix the cause |
| SSH refused / telnet gone | Telnet was turned off (`musca-harden off`) and the key does not match | UART, or power-cycle into a fallback; `/opt/musca/musca-harden stock` works only in an SSH session; from telnet/UART use `touch /opt/musca/DISABLE` and reboot |
| `install.sh` stops on space | `/opt` needs about 13 MB free | Remove old backups and archives from `/opt` and retry |

## MQTT and Home Assistant

| Symptom | Likely cause | Fix |
|---|---|---|
| `availability` stays `offline` | Wrong `mqtt.host`/user/pass, broker down, or a firewall between feeder and broker | Check `config.toml` and the supervisor log; test with `mosquitto_sub` from another host; restart `muscad` after edits |
| No "Musca P592" device in HA | MQTT integration without discovery, a different discovery prefix, or the retained message was cleared | Enable discovery in the integration; restart `muscad` to republish `homeassistant/device/musca_<id>/config` |
| An entity is missing | It needs a config switch: feed buttons need `feed.enabled`, sound/mic/LED entities their `[sound]`, `[mic]`, `[led]` switches; some diagnostics are off by default | Table in [Home Assistant](home-assistant.md#entities); set the switch, restart `muscad`, then reload the entity list |
| Duplicate or orphaned entities | `device_id` changed (it is derived from the Wi-Fi MAC when unset) | Set `device_id` explicitly; remove the old device in HA |
| Entities unavailable but feeder fine | Broker restarted without retained data, or HA restarted before the feeder | Wait for the next publish or restart `muscad` |
| MCU link `OFF` | Serial link broken or MCU silent | Wait one minute; if it stays, power-cycle the feeder; `mcu tx`/`mcu rx` lines in the supervisor log |
| "Host time synced" off | No NTP reachable (feeder has no internet) | Point `ntpd` at a local NTP server; the MCU meal plan keeps its own clock either way |

## The web UI is not reachable

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing answers right after a reboot | `muscad` starts before Wi-Fi/DHCP and retries the bind every 5 s | Wait a minute; the UI comes back by itself while the feeder keeps its address. Check the log for `web: http on` / `web: https on` (`web: listening on` with `[web.tls] enabled = false`) |
| Browser: "connection not private" / certificate warning on `https://<device-ip>/` | The certificate is self-signed (by design); a changed address or a first visit shows it | Compare the fingerprint with the install output, `muscad --web-tls-info` or the log line `web: https on ...`, then accept for this address (see [web-ui.md](web-ui.md#https)). A warning that comes back without a change on the device means a different certificate: do not accept it until the fingerprints match |
| "Connection refused" on port 443 right after a boot, but `http://<device-ip>:8080/` redirects | HTTPS starts after the kernel has enough randomness, up to about 60 s after boot | Wait a minute and retry; the log shows `web: https on ...` when it is up |
| The plain `http://<device-ip>:8080/` redirect goes nowhere or the browser cannot open 443 | The firewall rules were not regenerated, or `[web.tls] port` differs from what the browser uses | `musca-firewall` regenerates from the config (443 or `[web.tls] port` next to the plain port); open `https://<device-ip>[:<port>]/` |
| A reverse proxy shows `403` "HTTPS is on: point the reverse proxy at https://..." | The proxy talks plain HTTP to port 8080 (it worked before the update) | Repoint the proxy to `https://<device-ip>:443`, set `public_origin` to its `https://` name, or opt out with `[web.tls]` `enabled = false` (see [web-ui.md](web-ui.md#https)) |
| Web UI off after the update, log says `[web] invalid` and names `public_origin` | An explicit `[web.tls]` table together with an `http://...` `public_origin` | Set `public_origin = ""` (or an `https://` URL), restart `muscad` |
| Log warns `public_origin "http://..." is ignored while HTTPS is on` | `public_origin` still holds the old `http://` address (no `[web.tls]` table) | Set `public_origin = ""` in `config.toml` and delete the value in the settings overlay `config.web.toml` if it is there; restart `muscad` |
| Locked out over HTTPS (wrong or lost certificate, browser refuses) | A certificate problem you cannot click through | Over SSH: `muscad --config /opt/musca/muscad/config.toml --web-tls-reset` (removes imported certificates and trials, keeps the self-signed one) and restart `muscad`; or opt out: `[web.tls]` `enabled = false` in `config.toml`, restart `muscad`, use `http://<device-ip>:8080/` |
| Worked before, not now | DHCP gave the feeder a new address; the listener keeps retrying the old one forever and `public_origin` no longer matches | Add a DHCP reservation, set `bind`/`public_origin` to the new address (re-enable, see [web-ui.md](web-ui.md#enable)), restart `muscad` |
| Page loads, login gives 403 | A `public_origin` is set and you used a different URL; only the exact `public_origin` is accepted | Open that URL exactly (`https://<device-ip>/` or the proxy name), or set `public_origin = ""` |
| Login gives 429 | 5 wrong passwords: all logins locked for 60 s | Wait a minute |
| "Connection refused" | `[web] enabled = false`, wrong port, bad or empty `password_hash` | Fix `[web]`; the log says why the listener stayed closed; restart `muscad` |
| Port 8080 (or 443) in use | Another listener on the port | Choose another `[web] port` (or `[web.tls] port`); with a set `public_origin` keep its port in step |
| UI off, log says `config.web.toml ... the web UI stays OFF` | The settings overlay saved by the UI is broken (hand-edited, truncated) and changed a login-related value; falling back to `config.toml` could bring back an older setting, so the UI stays off (since m30) | Fix or delete `config.web.toml` next to `config.toml`, restart `muscad` (see [web-ui.md](web-ui.md)) |

Feeding is never affected by the web UI failing. See [web-ui.md](web-ui.md).

## Home Assistant shows the feeder online, but the web UI, SSH and ping do not reach it

The feeder is still on Wi-Fi and MQTT keeps working, but it has stopped receiving broadcast traffic (the part of
networking that finds devices on the LAN), so other devices cannot find it. This was seen with one router every 72 hours;
each time the Wi-Fi driver (Realtek) had just reported a channel switch by the router, so the most likely cause is a channel or
channel-width change that the driver does not recover from (not yet confirmed). So far only a power-cycle fixed it. Feeding is not affected: the feeder's controller feeds on its own schedule.

1. Fix the router's 2.4 GHz channel and set the channel width to 20 MHz; switch off automatic channel selection and
   channel optimisation (some routers do this on a timer, often at night).
2. Until then, power-cycle the feeder (unplug, wait 10 s, plug in). It joins Wi-Fi again and the web UI and SSH come back.
3. To help find the cause, before the power-cycle note the time, check whether another phone or laptop on the same Wi-Fi can
   ping the feeder, and look at your router's log for a channel change at that time. After the restart, share the supervisor
   log with the same time frame (see [asking for help](#asking-for-help)).

An automatic recovery without a power-cycle is being worked on.

## Asking for help

Open an issue with the supervisor log excerpt and your `muscad --version`, after removing addresses, serial numbers,
Wi-Fi names and credentials. Security problems: see [SECURITY.md](security.md). A hardware or flash incident that left a
device unrecoverable: [safety and recovery](safety-recovery.md#reporting-a-bad-outcome).
