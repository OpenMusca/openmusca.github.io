# Web UI

A small web page served by `muscad` on your LAN, over HTTPS: status (incl. system load, RAM, flash, temperature and kernel), settings and an optional test feed. It is
**off by default** and opening it is a deliberate step. It never replaces Home Assistant; feeding is not affected
whether the UI is on, off or broken.

## Enable

The manual way, on the device (an installer step will do this for you):

1. Back up the config: `cp -p /opt/musca/muscad/config.toml /opt/musca/muscad/config.toml.bak`.
2. Choose a password of at least 12 characters (the tool refuses fewer than 8), not used anywhere else. Make the hash on the
   device from an **SSH session or UART, never telnet** (telnet sends what you type in clear text). The password goes in on
   stdin (over SSH use `ssh -t root@<device-ip> ...` so it has a terminal), so it is not in `ps`; it is visible on screen while you type, so make sure nobody watches and clear the terminal after:
   ```
   /opt/musca/bin/muscad --hash-password       # type the password, press Enter; prints pbkdf2-sha256$...
   ```
3. Check that the config has no `[web]` section yet: `grep -n '^\[web\]' /opt/musca/muscad/config.toml` must print nothing. A reinstall
   keeps an earlier config, and a second `[web]` is invalid TOML (`muscad` then refuses to start); in that case edit the existing
   section instead. Append to `/opt/musca/muscad/config.toml` (keep the file mode `0600`; append with `cat >> file <<'EOF'` or edit
   with busybox `vi`):
   ```
   [web]
   enabled = true
   bind = "<device-ip>"          # the LAN address, never 0.0.0.0
   port = 8080
   password_hash = "pbkdf2-sha256$..."
   public_origin = ""
   allow_test_feed = false
   log_view = true               # default; false hides the Log card
   allow_restart = true          # default; false removes the Restart muscad button
   ```
   Leave `public_origin` empty unless a reverse proxy needs it (see [HTTPS](#https)); never `https://<device-ip>`.
4. Restart: `kill $(pidof muscad)` (the supervisor starts it again). `/tmp/musca/supervisor.log` (RAM, lost at reboot; persistent copy
   `/opt/musca/state/log/log.0`) must say `web: http on ...: redirect only` at once and `web: https on ...` with the certificate
   fingerprints (up to a minute after a reboot, see [HTTPS](#https)). With `[web.tls] enabled = false` it says `web: listening on ...`
   instead (plain HTTP).
   If it shows a config error: `cp -p config.toml.bak config.toml; kill $(pidof muscad)`. Restart at most three times in ten
   minutes (a fifth makes the hook fall back to stock).

This manual enable was tested on a P592 on 20.11.2026 (PASS): enable, log in, status page as described below, disable with
`config.toml` byte-identical to the backup.

Give the feeder a **DHCP reservation**: the address in `bind` has to stay the same. After a reboot
the UI comes back by itself (the listener retries every 5 s until the address is there); with a changed address it retries
forever, so enable it again with the new address (the self-signed certificate follows the new address by itself).
Switch it off again by removing the `[web]` section (or `enabled = false`) and restarting `muscad`. Settings saved from the UI
live in `config.web.toml` and stay in force after that; delete that file too (see below) for a complete switch-off.
Key reference: [configuration](configuration.md#web).

## Log in

Open `https://<device-ip>/` from a device on the same LAN. `http://<device-ip>:8080/` still works as a link: it answers with a
redirect to the HTTPS address. The browser warns about the certificate the first time (see [HTTPS](#https)). With `public_origin`
empty any name the browser sends in `Host` that muscad accepts works for login (with a set `public_origin` only exactly that
origin does; a wrong one gives 403). Five wrong passwords lock logins from that client address for 60 seconds (other hosts are unaffected;
60 failures from many hosts within any sliding 10-minute window lock everybody for 60 seconds); a session is bound to the client address it was issued to (exact address, IPv4 and IPv6; IPv6 privacy-address rotation can therefore force a new login); using the cookie from another address ends it and needs a new login (no proxy trust: behind a reverse proxy the proxy's address is the client, so the binding does not apply there); at most 4 sessions at a time (the oldest is
replaced); they end after 30 idle minutes (the cookie is renewed while you use the page) or when `muscad` restarts.
The `Host` header must be an IP, `localhost`, the host of `public_origin` or listed in `web.allowed_hosts`, else `421`.

## What it can do

| Page | Can | Cannot |
|---|---|---|
| Status | version, boot slot, uptime, MCU link, MQTT state, next feed, the last feeds | show hopper level (not estimated yet) |
| Schedule | on the P592 the schedule editor is hidden: the meal plan runs in the feeder itself (MCU) | read or change the feeder MCU's own meal plan |
| Settings | MQTT host/port/user/password, timezone, portion cap per hour, LED, sound, `public_origin` | change `[feed]`, `[mcu]`, the web login, network or firmware |
| Test feed | one deliberate feed, only if `allow_test_feed = true`, with a confirm tick box | bypass the rate limits and daily cap |
| Log | the last 500 lines of muscad's own log (an in-memory ring, lost at a restart; `log_view = false` hides it), secrets masked | read any file, choose a path or a length, show older or other logs (use `/opt/musca/state/log/` over SSH) |
| Restart muscad | exits muscad cleanly so the supervisor starts it again (`allow_restart = false` removes it), with a tick box | reboot the device, restart while a meal window is open or an update restart is pending |

Settings are saved to an overlay file `config.web.toml` next to `config.toml`, which is never rewritten. Most changes need
a `muscad` restart (the page tells you). Delete `config.web.toml` and restart to undo all UI changes (also if a wrong `public_origin` saved in the UI makes every login return 403). If `config.web.toml` is invalid, it is ignored as a whole and `config.toml` applies; the log says so. The one exception is
the `[web]` section: if the broken overlay changes a `[web.oidc]` value (such as an `allowed_*` list or the client secret; the UI can
edit these), or a hand-edited one sets `password_hash`, `password_login`, `allowed_hosts` or `enabled` differently from `config.toml`, or
the overlay cannot be read or is not valid TOML at all, the web UI stays off, so an older OIDC setting or wider access list does not silently come back.
Fix or delete the overlay and restart. Feeding and MQTT run either way. A test feed moves
food: use it only on purpose, never to "see if it works" near a meal.

## Security notes

- **LAN only.** Do not forward the port on your router and do not put the feeder on a guest or shared network.
- **HTTPS by default** (self-signed certificate, see [HTTPS](#https)): the password and the session cookie are encrypted on
  the LAN. Only `[web.tls] enabled = false` gives plain HTTP again, where they cross the LAN in clear text and anyone who can
  sniff your Wi-Fi can read them.
- Over HTTPS every cookie is sent with `Secure` and the session cookie is named `__Host-musca_sid` (another service on the
  same host name cannot overwrite it); the old cookie name is not accepted, so everybody has to log in once after the
  update. There is no HSTS header (see below).
- Stored secrets never move to a new destination silently: a new MQTT host needs the broker password typed again (or
  cleared), and a new OIDC `issuer`, `ca_file` or `spki_pin_sha256` needs the client secret again. Otherwise the save is
  refused and nothing is written.
- One shared password, no per-user audit. It is stored salted (PBKDF2-SHA256, 120000 rounds) in `config.toml`, so keep that
  file private and the password strong.
- Someone on the LAN can keep the UI locked by failing logins; this does not stop feeding or MQTT.
  - **Behind a reverse proxy** every request arrives from the proxy's address, so all users share ONE lockout bucket:
    five wrong passwords from anybody lock logins for everybody for 60 seconds. The client address is not taken from
    `X-Forwarded-For` (it can be forged).
  - **Global lock:** 60 failures within any sliding 10-minute window (so a slow guesser below 6 per minute never
    triggers it) lock all logins for 60 seconds. Two or more LAN addresses (each is
    limited to 5 failures per lock) can reach that and keep the whole UI locked indefinitely by repeating it. This is a
    known limit (denial of service of the UI only, never of feeding, the schedule or MQTT); a restart of muscad clears
    the counters. The feeder itself is operated by its own buttons and the schedule as usual.
- **Connection limits** (fixed, not configurable): at most 4 connections at a time, one request each. The request line
  and headers must arrive within 4 s of connecting and the whole request within 10 s (else `408`); each connection is
  closed 15 s after it was accepted at the latest, response included, however slowly the client reads. A 5th
  connection gets `503 busy` at once, and `web: all 4 connection slots busy, N connection(s) refused ...` is logged at
  most once a minute. Someone on the LAN can still keep the UI busy by reconnecting all the time (UI only, never
  feeding or MQTT); that log line shows it.
- **A bad `[web]` value never stops the feeder.** If `[web]` is invalid (`bind`, `public_origin`, `allowed_hosts`,
  `password_login` without OIDC, `[web.oidc]`), muscad logs `config: [web] invalid (...); the web UI is DISABLED` and starts
  without a web listener; feeding, the MCU link and MQTT run normally. Fix `config.toml` and restart muscad.
- **Log view.** `GET /api/logs` needs a session and returns only the in-memory ring of muscad's own log lines. It takes no
  parameter (a query string or a path suffix is a 404), so no file can be chosen. Every line is masked when stored (and once more when read; a line is cut to 4 KiB first, and to 400 bytes after masking): values after
  `password`, `pass`, `psk`, `token`, `key`, `ssid`, `secret`, `auth`, `cookie`, `csrf`, `user`, `username`, `pwd`, `identity`, ... (`key=value`, `"key":"value"`, `key 'value'`),
  `Bearer`/`Basic` tokens, `user:password@` in URLs, `pbkdf2-` hashes, PEM blocks, MAC addresses, device ids (`p592_...`) and any 32+ character token-like
  string. The masking is a safety net, not a guarantee: other services' logs stay on the device.
- **Restart muscad.** `POST /api/restart` needs a session, the CSRF token, a same-origin `Origin` and the body `{}`, like every
  state-changing call. At most one accepted request per 60 seconds (`429`), and none while muscad has run for less than 5 minutes (`409`; this survives the restart, so a few quick clicks can never reach the boot hook's limit of 5 restarts in 10 minutes that falls back to stock). The main loop refuses it (`409`, with the reason) while the update meal guard
  would refuse a reboot (inside a meal window, a window about to start, or the clock is not trusted yet), while an update's restart is pending, or while an update trial or
  journal is open: the same rules as the update restart. It then exits muscad with status 0 one second after the reply; the supervisor
  restarts it within seconds (the feeder MCU keeps its own meal plan meanwhile). It never reboots the device and never touches
  the MCU or the schedule. Both switches default to on: they need a logged-in session, add no new unauthenticated surface and
  the restart only repeats what a settings save asks you to do by hand.
- Never paste the password or the hash into an issue or chat.

## After a reboot or address change

Troubleshooting: [web UI unreachable](troubleshooting.md#the-web-ui-is-not-reachable).

Boot audit: the supervisor hook's listener audit (`hook.log`, 30 s after boot) treats `tcp/<port>` as expected only while
`/opt/musca/muscad/config.toml` has `[web]` with `enabled = true` (and logs `web enabled: tcp/<port> expected`); with the
web UI off, a web listener is reported as `UNEXPECTED listener`. The HTTPS port (443, or `[web.tls] port`) is expected under the
same rule (`web tls on: tcp/443 expected`) unless `[web.tls] enabled = false`; with `http = "off"` the plain port is not expected
any more. A missing listener is never reported. The firewall (`musca-firewall`) opens the HTTPS port next to the plain one with the
same address rule, and only the plain port with `[web.tls] enabled = false`.

## HTTPS

`muscad` serves the web UI over HTTPS itself (rustls, no OpenSSL; needs a build with the `web-https` feature, which every release
has). It is **on by default**, also for a config without any `[web.tls]` table. Nothing is written to your config when you update.

- **Ports.** HTTPS listens on **443** (`[web.tls] port`), so `https://<device-ip>/` needs no port. The plain `[web] port` (default
  8080) only redirects: `GET`/`HEAD` get `307` to the same path and query on `https://<host>[:<tls port>]`, every other method
  gets `403`. No page, API call or cookie is served over plain HTTP. `http = "off"` closes the plain port completely.
- **Certificate.** On first use (at install, at a `rollout-m.sh` run, otherwise at the first start) `muscad` creates a
  self-signed certificate and key in `/opt/musca/muscad/web-tls/` (mode 0700; `self.pem` 0600). The key never leaves the
  device: it is not in the config, or a backup. The certificate covers the device's addresses and the
  names in `public_origin` and `allowed_hosts`, is valid for 397 days and is re-issued with the same key (about 30 days
  before it ends, or when a wanted address is missing). The certificate fingerprint changes then and the browser asks once more;
  the public-key (SPKI) fingerprint stays the same.
- **First visit (trust on first use).** The browser shows a certificate warning because nobody signed the certificate. Compare
  the fingerprint the browser shows with the one printed by the install (`web tls certificate SHA256 ...`), by `rollout-m.sh`,
  `check-m-post.sh`, `/opt/musca/bin/muscad --config /opt/musca/muscad/config.toml --web-tls-info` (read-only, public data only)
  or the log line `web: https on ... (certificate self-signed, sha256 AB:CD:..., spki sha256 ...)`. Compare over SSH or
  at the device, not over the same network path you want to verify. If they match, accept the certificate for this address;
  the browser then warns again only if the certificate changes. With `curl`: `curl --pinnedpubkey sha256//<base64 of the spki
  hash> -k https://<device-ip>/` (the pin is the check; `-k` only skips the missing CA).
- **Right after a boot** HTTPS may take up to a minute: it starts once the kernel has enough randomness. The redirect on the
  plain port is there at once. "Connection refused" on 443 within that minute is normal.
- **No HSTS.** The page sends no `Strict-Transport-Security` header: browsers ignore it for IP addresses, and with a
  self-signed certificate it would turn any certificate problem into a lock-out. Use an `https://` bookmark.
- **`[web.tls]` keys:** `enabled` (default `true`), `port` (default `443`), `http` (`"redirect"` default, or `"off"`); see
  [configuration](configuration.md#webtls).
- **Opt out:** `[web.tls]` with `enabled = false`, restart `muscad`: the UI is plain HTTP on the `[web] port` again (the log says
  `web UI runs in PLAINTEXT`). Never a silent downgrade: if HTTPS cannot start (no usable certificate, a build without
  `web-https` with `enabled = true`), the web UI stays off and the log says why; feeding is not affected.
- **Using a host name** (`https://musca.lan/`): add the name to `web.allowed_hosts` (else the `Host` check answers `421`) and restart
  `muscad`; the certificate is re-issued for it and the fingerprint check above applies again. Leave `public_origin` empty
  unless a reverse proxy in front of the feeder uses a different name than the browser sees on the device.
- **`public_origin`:** keep it `""` (recommended: the page checks the origin the browser used) or an `https://...` URL (a
  reverse proxy name). A `http://...` value with no `[web.tls]` table is ignored with a warning in the log
  (`public_origin "http://..." is ignored while HTTPS is on`): edit it to `""` in `config.toml` or in the settings. With an
  explicit `[web.tls]` table an `http://` origin makes `[web]` invalid (the web UI stays off and the log says why).
  `https://<device-ip>` is not recommended: after a rollback to a firmware without HTTPS the login breaks.
- **Reverse proxy.** Point the proxy at `https://<device-ip>:443` (the device certificate is self-signed: let the proxy pin the
  device public key, which survives renewals, or skip verification on a trusted LAN segment only) and set `public_origin =
  "https://<proxy name>"`. A proxy that still talks plain HTTP to port 8080 no longer works: the plain port answers a request
  carrying `X-Forwarded-For`, `X-Forwarded-Proto`, `Forwarded` or `Via` with `403` and the text "HTTPS is on: point the reverse
  proxy at https://<device>:<tls port>, or set [web.tls] enabled = false". Repoint the proxy, or opt out as above.
- **Rolling back** to a firmware without HTTPS: the config needs no change (an older `muscad` ignores `[web.tls]`); use
  `http://<device-ip>:8080/`. The certificate store stays on the device.
- **Locked out** (certificate problem, forgotten fingerprint check)? See
  [troubleshooting](troubleshooting.md#the-web-ui-is-not-reachable).

Not yet: importing your own certificate in the UI.
