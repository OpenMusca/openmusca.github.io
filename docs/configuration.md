# Configuration reference

`muscad` reads one TOML file. On an M1 install it is `/opt/musca/muscad/config.toml`; `muscad` itself defaults to
`/opt/muscad/config.toml` (a symlink created by the boot hook) and accepts `--config <path>`. Keep the file mode at
`0600`: it can hold the MQTT password. The installer never overwrites an existing config.

Command line: `muscad [--config <path>] [--dry-run] [--help|--version]`. `--dry-run` builds and logs every feed frame
but never writes it to the UART, and implies `feed.enabled`.

Unknown keys are ignored (an old key does not stop the daemon), except in the tables `[mqtt.tls]`, `[web.tls]`,
`[web.oidc]` and `[wifi_setup]`: there a misspelt or unknown key is an error (see the notes of each table). A wrong value for a known key does, with the key named
in the error. The one exception is `[web]`: any invalid value in it (range, cross-field, or a wrong type such as `port = "8080"`) only
disables the web UI, with a warning in the log and the reason in the web status; feeding, MQTT and the rest start normally.
What still stops `muscad`: a TOML syntax error anywhere in the file (an unparseable document, also one confined to `[web]`)
and any invalid value or type error in another section. If the merged `config.toml` + `config.web.toml` leaves `[web]`
invalid, the `[web]` of `config.toml` alone is used (warning naming the overlay); the whole overlay is then ignored.
Only `[mqtt] host` is required. A change takes effect after `muscad` restarts: `kill $(pidof muscad)`
and the supervisor respawns it.

This page is checked against `agent/crates/musca-core/src/config.rs` by `tools/docs/check-config-docs.py` (part of
`tools/ci/run-all.sh`): a key without a row here, a row without a key, or a different default fails the test. The
Default column therefore holds the literal default, `unset` for optional keys, and `required` where there is none.
The `m1` package ships a template that sets some keys explicitly (notably `feed.enabled = false`).

## Top level

| Key | Type | Default | Notes |
|---|---|---|---|
| `device_id` | string | `unset` | Id used in topics and Home Assistant unique ids. `[a-z0-9_-]`, 1 to 32 characters; invalid values refuse to start. Unset: derived from the `wlan0` MAC (`p592_<last 3 bytes>`), then the hostname, then `p592`. Set it explicitly if you want ids that survive a Wi-Fi module swap. |
| `device` | string | `p592` | Compiled-in device module. Only `p592` exists. |
| `serial_port` | string | `unset` | Serial port of the feeder MCU. Unset: the device module's default (`/dev/ttyS3` on the P592). `muscad` must be the only process that opens it; two openers steal each other's bytes. |
| `tz` | string | `Europe/Berlin` | IANA time zone for the local schedule and the MCU clock offset. Change it, the default is the author's. A bundled tz database is used, not the device's. |
| `max_portions_per_hour` | integer | `20` | Hard cap on portions dispensed per rolling hour (monotonic clock), enforced by the agent for manual feeds. Valid 1 to 50; anything else logs a warning and uses the default. Lower it if in doubt. This is in addition to the fixed per-request limits (see [safety](safety-recovery.md#feed-safety-limits)). |
| `feed_counter_file` | string | `/opt/musca/state/feed_today.json` | File that keeps the remote-feed day counter (`feed.max_portions_per_day`) and the feeds of the rolling 24 h limit across `muscad` restarts and reboots. Written atomically with mode 0600 whenever the count changes; an unreadable or corrupt file counts as "limit reached" for 24 h, never as unlimited, and is replaced at once by a "limit reached" marker so that restarts and reboots do not extend those 24 h. Delete it to reset the counter. Keep it on the flash volume, not in RAM. |
| `state_dir` | string | `/opt/muscad` | Directory for state and schedule on the writable flash volume. Do not point it at RAM (`/tmp`) if you want state to survive a reboot. |

## `[mqtt]`

| Key | Type | Default | Notes |
|---|---|---|---|
| `mqtt.host` | string | `required` | Broker host or IP. The M1 template ships `192.0.2.1`, a documentation address, so a fresh install starts but connects nowhere until you edit it. |
| `mqtt.port` | integer | `1883` | Broker port. `1883` is plain MQTT; with `[mqtt.tls]` set the broker's TLS port, usually `8883` (it is not changed for you). Run the broker on the local network only; see [SECURITY.md](security.md). |
| `mqtt.user` | string | `unset` | Broker user; used only if `pass` is set too. Use a dedicated account with access to `musca/#` and `homeassistant/#` only. |
| `mqtt.pass` | string | `unset` | Broker password, stored in clear text in the file (mode 0600). Never reuse a password from elsewhere. Without `[mqtt.tls]` it travels in clear on the network. |
| `mqtt.tls` | table | see below | Optional TLS to the broker, the `[mqtt.tls]` table. Off by default (plain MQTT as before). Release builds include the `mqtt-tls` feature. |

At start `muscad` logs how the broker connection is protected and publishes it as the diagnostic sensor
**MQTT transport** (`tls` or `plaintext`; attributes `auth`, `pinned`, `warning`). Plain MQTT without user and
password is logged as a warning: anyone on the network can then read the state and send feed commands.

### `[mqtt.tls]`

TLS to the broker with rustls (no OpenSSL). The broker certificate is always verified: CA chain from `ca_file`, the
host name (or `server_name`) and the validity dates; there is no switch to turn verification off and no built-in
root store. With `enabled = true` there is never a fallback to plain MQTT: if TLS cannot run (a build without the
`mqtt-tls` feature, an unreadable `ca_file`, a failed handshake), MQTT stays off and the log says why, every
reconnect attempt (5 s), e.g. `mqtt: ...; tls: tls handshake with broker.lan:8883 failed: invalid peer certificate:
UnknownIssuer`. Feeding and the MCU are not affected. The files are read on every connection attempt, so fixing
a file needs no restart. An invalid value in this table (for example `enabled = true` without `ca_file`) makes the
whole config invalid, like any other section: `muscad` then runs degraded on its last-known-good config. If that
config ran with TLS, MQTT keeps that TLS setup. If it was plain MQTT and the rejected `config.toml` configures
`[mqtt.tls]` (in any spelling, even with a syntax error in it), MQTT stays **off** while degraded, never plain MQTT:
the log says `MQTT stays OFF while degraded (no plaintext fallback)` every minute, and the web status shows it.
Feeding, the MCU meal plan and the web UI behave as in any degraded start. Fix the table; `muscad` restarts into the
fixed file by itself. The web settings cannot change this table.

- `enabled` (bool, `false`): turn TLS on.
- `ca_file` (string, required when enabled): absolute path of the PEM bundle of the CA(s) that signed the broker
  certificate, e.g. `/opt/musca/muscad/mqtt-ca.pem`. A self-signed broker certificate does not work as its own CA;
  create a small CA and sign the broker certificate with it (the certificate must name the broker host, as DNS name
  or IP address, in its subjectAltName).
- `spki_pin_sha256` (string, empty): optional pin of the broker's public key, checked in addition to the CA: SHA-256
  of the leaf's SubjectPublicKeyInfo DER, 64 hex characters or `sha256//<base64>` (`openssl x509 -in server.crt
  -pubkey -noout | openssl pkey -pubin -outform der | sha256sum`). A renewal with the same key keeps working.
- `server_name` (string, empty): the name the certificate must carry, when `mqtt.host` is not in it (for example the
  host is an IP and the certificate only names `broker.lan`). Empty: `mqtt.host`.
- `client_cert`, `client_key` (string, empty): optional client certificate (PEM chain) and key (PEM, PKCS#8, PKCS#1
  or SEC1), absolute paths, both or neither. Keep the key file mode `0600`.
- `unsynced_clock` (string, `wait`): what to do while the system clock is not set (the P592 has no battery clock and
  starts near 1970 until NTP has run). The firmware's time floor is the start (UTC) of the day of the commit the
  firmware was built from, so every new release raises it. `wait`: no connection until the clock is at least the
  time floor (log: `system clock not set ... waiting for NTP`); then normal verification. `floor`: connect anyway and
  verify the dates as of the time floor (a certificate that expired before that day is still refused, one that
  expired later is not). Use `floor` only where the device never gets NTP, and then preferably with
  `spki_pin_sha256`.

```toml
[mqtt]
host = "broker.lan"
port = 8883
user = "musca"
pass = "..."

[mqtt.tls]
enabled = true
ca_file = "/opt/musca/muscad/mqtt-ca.pem"
```

## `[mcu]`

The MCU link options. Defaults are the conservative ones; anything that writes to the MCU beyond the basic exchange is
off.

| Key | Type | Default | Notes |
|---|---|---|---|
| `mcu.status_keepalive` | bool | `false` | Send the vendor's host status message (CMD 0x09) about every 61 s. Purpose unknown; leave off. |
| `mcu.time_query` | bool | `true` | Read-only: ask the MCU for its version and clock at link-up and log them (also periodically, see `time_check_interval_s`). Safe. |
| `mcu.set_time` | bool | `false` | Set the MCU clock from the host clock. Only acts if the host clock is NTP-synced and plausible. Off because the frame has not yet been seen on the wire; the MCU clock drives its own meal schedule, so a wrong time moves meals. Enable only after you have compared the logged MCU and host clocks. The M1 package builder refuses to ship it as `true`. |
| `mcu.time_check_interval_s` | integer | `3600` | Seconds between MCU clock checks. With `set_time`, a drift of 2 s or more or a changed UTC offset re-sets the clock. |
| `mcu.answer_surplus` | bool | `true` | Answer the MCU's food-surplus query like the stock firmware does without a cloud, so the MCU does not wait for a reply. Needs a plausible host clock. |
| `mcu.group_rx_watch` | bool | `true` | Count received broadcast/multicast frames on `wlan0` (AF_PACKET socket with a BPF filter, no traffic sent) and publish `state/diag/group_rx` (needs `mcu.diag`). Detects "associated, unicast fine, no group frames for 10 min", armed by the first group frame since the link came up (a silent LAN never arms). After a real link loss or a muscad restart it re-arms without a group frame if one was seen within the last 6 h (stamp `/tmp/musca/wlan-group-seen`), with twice the silence (20 min) for that first verdict. The socket follows `wlan0` (reopened when the interface is re-created; a missing interface counts as link down). RX-only taps (ARP, IPv4, IPv6), no TX clones. |
| `mcu.group_rx_heal` | bool | `false` | Default OFF (observe only: DEAD is logged and published, no request is written, counted or backed off) until the soft steps are proven on the device. When on: write a request file (`/tmp/musca/wlan-group-req`, `<word> <uptime-s>`) for the Wi-Fi watchdog of the boot hook (`musca-wlan.sh`; `WLAN_GROUP=0` there ignores it, requests older than `WLAN_GROUP_MAXAGE`=900 s are dropped). At most one request per 30 min, 6 h after 3 without effect. Soft steps only, never a reboot or a driver reload. `reassociate` and `reconnect` run at any time (they never touch the MCU); `iface` waits for the meal windows and a trusted clock. |
| `mcu.group_rx_steps` | list of strings | `["reassociate", "reconnect"]` | The ladder, one step per request (the last repeats): `reassociate` (`wpa_cli reassociate`), `reconnect` (`disconnect` + `reconnect`), `iface` (interface down/up, supplicant restart). Unknown names are ignored. A channel-switch hint file (`/tmp/musca/wlan-chsw-hint`, mtime only) shortens the 10 min to 2 min once; it never acts alone. |
| `mcu.ntp_stamp` | string | `/tmp/musca/ntp-sync` | Stamp file written by the NTP hook on each sync; a fresh stamp is the proof of a synced host clock for `set_time`. An empty string disables the stamp and falls back to the kernel flag only, which busybox `ntpd` does not clear reliably. |
| `mcu.ntp_stamp_max_age_s` | integer | `10800` | Maximum age of that stamp in seconds. |
| `mcu.ack_feed_log` | bool | `false` | Acknowledge every MCU feed-log record the way the stock firmware does after the cloud confirmed it. Never seen on the wire, so off. The M1 package builder refuses to ship it as `true`. |
| `mcu.lan_rx_low_per_min` | integer | `40` | Threshold of the diagnostic "LAN RX low": packets per minute received on `wlan0` (`rx_packets`). A healthy link shows about 400 per minute; after an access-point channel switch the radio can stay at about 7 (unicast still works, group-addressed receive is dead). Needs `mcu.diag`. |
| `mcu.lan_rx_low_samples` | integer | `3` | Consecutive one-minute samples below `mcu.lan_rx_low_per_min` before "LAN RX low" turns on (minimum 1). |
| `mcu.diag` | bool | `true` | Publish read-only diagnostics to Home Assistant under `state/diag/` (host time synced, MCU clock offset, boot slot, kernel build, muscad version, uptime, Wi-Fi signal, last feed). Reads `/proc` files only and never sends anything to the MCU. See [Home Assistant](home-assistant.md#diagnostics). |

The "Hopper 1/2 food low" binary sensors (tentative decoding of the MCU status message) need no setting: they are
always announced, read only from frames the MCU sends on its own, and are independent of `mcu.diag` and `feed.enabled`.
See [Home Assistant](home-assistant.md#food-low-tentative).

## `[feed]`

| Key | Type | Default | Notes |
|---|---|---|---|
| `feed.enabled` | bool | `false` | Announce the feed buttons and the portion number in Home Assistant and accept feed commands. Off by default: the MCU feeds on its own schedule and a fresh install must not react to MQTT commands. Turn on only after a dry run, and only on a network where nobody untrusted can publish to the broker. |
| `feed.dry_run` | bool | `false` | Build and log every feed frame but never write it to the UART. Use it first on a new setup. The M1 package builder refuses to ship it as `true`. |
| `feed.max_portions_per_day` | integer | `10` | Cap on portions fed remotely (Home Assistant, MQTT) per day. The MCU's own meals do not count; there is no lock window around them. The day ends at local midnight (`tz`) while the host clock is NTP-synced, otherwise a rolling 24 h window applies. Valid 1 to 50; anything else logs a warning and uses the default (never unlimited, never everything refused). The count survives restarts and reboots (see `feed_counter_file`). A refused request is reported as `daily_limit`. Independent of the wall clock, at most twice this cap per rolling 24 h (`rolling_limit`, see [safety and recovery](safety-recovery.md#feed-safety-limits)). The current count is shown in Home Assistant as "Remote feeds today". |
| `feed.min_interval_s` | integer | `60` | Minimum spacing of two accepted remote feeds, in seconds. `0` turns the spacing off: a second feed is accepted as soon as the first one is finished (a feed still running is refused as `busy`). Valid 0 to 3600; anything else logs a warning and uses the default. The daily, hourly and rolling caps stay in force. A refused request is reported as `interval`. With `0`, a command that the broker delivers twice (MQTT QoS 1 after a reconnect) can feed twice, so keep the per-day cap low. |

## `[sound]`

Speaker clips from Home Assistant. Off by default; needs the own kernel (a sound card). See
[Home Assistant](home-assistant.md#speaker-sounds-optional).

| Key | Type | Default | Notes |
|---|---|---|---|
| `sound.enabled` | bool | `false` | Announce the sound button, select and volume, and accept the commands. |
| `sound.device` | string | `/dev/snd/pcmC0D0p` | ALSA playback node. |
| `sound.level_db` | float | `-20.0` | Old name of the ceiling, used only if `max_level_dbfs` is unset; never above -20. |
| `sound.max_level_dbfs` | float | `unset` | Level of 100 % volume in dBFS. Unset: -20. Limited to -60 .. -6. |
| `sound.volume_file` | string | `/opt/musca/state/sound_volume.json` | Persisted volume. Empty: RAM only. |
| `sound.min_interval_s` | integer | `10` | Minimum seconds between two clips; values below 10 are raised to 10. |

## `[mic]`

Microphone level sensor. Off by default: nothing is captured. Only RMS and peak numbers are published, never audio. See
[Home Assistant](home-assistant.md#microphone-level-optional).

| Key | Type | Default | Notes |
|---|---|---|---|
| `mic.enabled` | bool | `false` | Announce the sensors and measure. |
| `mic.device` | string | `/dev/snd/pcmC0D1c` | ALSA capture node. |
| `mic.rate` | integer | `16000` | Capture rate, `16000` or `48000`; anything else refuses to start. |
| `mic.interval_s` | integer | `10` | Seconds between two 1 s measurements; values below 5 are raised to 5. |
| `mic.spl_offset_db` | float | `unset` | Calibration: estimated dB SPL = dBFS + this (within +-200). Unset: dBFS only. |

## `[audio_rx]`

Experimental audio receiver (Snapcast client or RTP listener). Off by default: with `mode = "off"` nothing is started and no
entity is announced. Whether the receiver runs is the Home Assistant switch "Audio receiver", which is off after every
`muscad` start unless `autostart = true`. The sink (`musca-sink`) enforces the volume cap and the no-sound file (it refuses to start and stops while that file exists). `muscad` only starts, stops and restarts it (backoff 5 s to 300 s, fixed 60 s after a refused start). An
invalid config or a missing binary makes the receiver unavailable with a log warning; `muscad` keeps running. See
[Home Assistant](radio.md).

| Key | Type | Default | Notes |
|---|---|---|---|
| `audio_rx.mode` | string | `off` | `off`, `snapcast` (`musca-snap` connects to a snapserver and feeds the sink) or `rtp` (`musca-sink --rtp` listens for RTP). Any other value makes the receiver unavailable (warning). |
| `audio_rx.autostart` | bool | `false` | Start the receiver right after `muscad` starts. `false`: only the HA switch turns it on. |
| `audio_rx.bin_dir` | string | `/opt/musca/bin` | Directory with `musca-snap` and `musca-sink`. Must be an absolute path. |
| `audio_rx.host` | string | `""` | `snapcast` only: IPv4 address of the snapserver. Required there; private LAN (RFC 1918), loopback or link-local only. Public addresses and host names are refused. |
| `audio_rx.port` | integer | `0` | `snapcast`: snapserver port; `rtp`: UDP port to listen on. `0` means 1704 (`snapcast`) or 5004 (`rtp`). 0 to 65535. |
| `audio_rx.bind` | string | `""` | `rtp` only: this device's concrete unicast IPv4 address to listen on. Required there; never `0.0.0.0`, broadcast or multicast. |
| `audio_rx.codec` | string | `l16` | `rtp` only: `l16` or `opus`. Anything else is refused. |
| `audio_rx.volume_db` | float | `-20.0` | Software attenuation of the sink in dB. Clamped to -60 .. -6 (the sink itself refuses anything above -6). |
| `audio_rx.max_seconds` | integer | `600` | Auto-stop of one sink run, 1 to 3600 (outside: receiver unavailable). While the switch is on, `muscad` restarts the receiver afterwards. |
| `audio_rx.nosound_file` | string | `/opt/musca/state/no-sound` | Absolute path. While this file exists the sink refuses to start and stops. Create it to silence the device at once. |
| `audio_rx.name` | string | `Futterautomat` | `snapcast` only: client name shown in Snapcast / Music Assistant. 1 to 63 characters of `A-Z a-z 0-9 . _ : -`. |

## `[led]`

The MCU status LED. See [Home Assistant](home-assistant.md) for the matching select entity.

| Key | Type | Default | Notes |
|---|---|---|---|
| `led.enabled` | bool | `true` | Send LED modes and announce the select and the diagnostic sensor. `false`: `muscad` never sends an LED frame. |
| `led.mode` | string | `status` | `status`: the online value while MQTT is connected, the offline value otherwise; `on`: always 1; `off`: always 0. Anything else is rejected at start. |
| `led.online_value` | integer | `1` | Mode sent while MQTT is connected, 0 to 3. |
| `led.offline_value` | integer | `2` | Mode sent while MQTT is down, 0 to 3. Set it equal to `online_value` to never show "offline". |
| `led.recheck_s` | integer | `10` | Seconds between comparing the MCU's echoed mode with the target; a mismatch re-sends. At least 1. |

## `[web]`

The local web UI (settings, status, feed buttons). Off by default. Served by `muscad` itself on the LAN; see
[web-ui.md](web-ui.md) for enabling it and its threat model. Settings changes made in the UI are written
to an overlay file (`config.web.toml`) next to this one.

| Key | Type | Default | Notes |
|---|---|---|---|
| `web.enabled` | bool | `false` | Start the web UI. |
| `web.bind` | string | `127.0.0.1` | Listen address, an IP literal. The default is loopback only; set the LAN address (or `0.0.0.0`) deliberately. |
| `web.port` | integer | `8080` | TCP port. |
| `web.password_hash` | string | `""` | Login password as `pbkdf2-sha256$<iterations>$<salt hex>$<hash hex>`. Never put a plain password here. Empty: password login cannot succeed. |
| `web.allow_test_feed` | bool | `false` | Show the "test feed" button. It goes through the normal manual-feed path and its rate limiter. |
| `web.log_view` | bool | `true` | Read-only "Log" card: the last 500 lines of muscad's own log, secrets redacted. Logged-in sessions only. |
| `web.allow_restart` | bool | `true` | "Restart muscad" button (never a device reboot). Logged-in sessions only; refused (409 with the reason) during a meal window, an OTA restart and while muscad has been up for less than 5 minutes, so repeated clicks cannot trip the boot hook's fall-back to stock. |
| `web.password_login` | bool | `true` | Password login (the break-glass path). `false` is accepted only together with `[web.oidc] enabled = true`. |
| `web.public_origin` | string | `""` | The origin users type in the browser, `https://host[:port]` without path (for example `https://musca.lan` for a reverse proxy in front of the HTTPS listener). Empty (recommended): `<scheme>://<Host header>` of the connection (`https://` while HTTPS is on). When set it is the only `Origin` the POST CSRF check accepts, and `[web.oidc] redirect_uri` defaults to `<public_origin>/oidc/callback`. While HTTPS is on, an `http://...` value is ignored with a warning when there is no `[web.tls]` table, and invalid (web UI off, reason in the log) when there is one. |
| `web.allowed_hosts` | array of strings | `[]` | Extra `Host` header values accepted. Always accepted: IP literals, `localhost`, the host of `public_origin`. Any other Host gets `421` (DNS-rebinding guard). Add a name used in the browser (e.g. `["musca.lan"]`); `["*"]` switches the check off. File-only, not editable in the UI. An invalid `[web]` section (this key included) disables the web UI with a warning in the log; the rest of muscad starts normally (a TOML syntax error in the file still stops it). |
| `web.tls` | table | `unset` | HTTPS for the web UI, the `[web.tls]` table (see below). Unset means HTTPS **on** with the defaults below. |
| `web.oidc` | table | see below | OpenID Connect login, the `[web.oidc]` table. Needs a build with the `web-oidc` feature. |

### `[web.tls]`

HTTPS for the web UI, see [web-ui.md](web-ui.md#https). **On by default, also when the table is absent**: the UI is served on
`port` over a self-signed certificate and the plain `[web] port` only redirects. Needs a `muscad` built with the `web-https`
feature (every release has it).

| Key | Type | Default | Notes |
|---|---|---|---|
| `[web.tls] enabled` | bool | `true` | `false` serves plain HTTP on `[web] port` (log: `web UI runs in PLAINTEXT`). With `true` there is never a fallback to plain HTTP: without a usable certificate (or a build without `web-https`) the web UI stays off. |
| `[web.tls] port` | integer | `443` | HTTPS port. Must differ from `[web] port`. |
| `[web.tls] http` | string | `"redirect"` | The plain `[web] port`: `"redirect"` answers `GET`/`HEAD` with `307` to HTTPS and every other method with `403`; `"off"` does not open it. |

Write it as a **table** (`[web.tls]` on its own line) with `enabled`, `port` and `http` as plain `key = value` lines of their
own. The shell tools (the firewall generator, the boot audit and the device checks) read the file with simple line patterns
and do not see the inline form `tls = { port = 8443 }` under `[web]`: they then assume the defaults (HTTPS on, port 443), so a
non-default port would be blocked by the firewall. `muscad` itself cannot tell the two forms apart, so nothing warns you.
The certificate store (`web-tls/` next to `config.toml`) is not configuration.

### `[wifi_setup]`

First-time Wi-Fi setup over a temporary access point (hold button 3, next to the LED, for about 2 s to open it; hold it again to close it, or it closes by
itself after 15 minutes without a setup attempt, and in any case after 30 minutes). Needs a `muscad` built with the `wifi-setup` feature, which is **not** in the default build yet;
on any build the section is off unless `enabled = true`. The AP never opens because of a network request.

| Key | Type | Default | Notes |
|---|---|---|---|
| `wifi_setup.enabled` | bool | `false` | Watch for the button-3 hold and allow the setup AP. `false`: no AP, no Wi-Fi state is touched. |
| `wifi_setup.channel` | integer | `6` | 2.4 GHz channel of the setup AP, `1`..`13`. |
| `wifi_setup.offline_auto_setup_s` | integer | `0` | Open the setup AP by itself after this many seconds without IPv4 while credentials are stored. `0` = off; otherwise `600`..`86400`, any other value is ignored with a warning. |

### `[web.oidc]`

Authorization Code flow with PKCE against a confidential client. All keys default to empty/false except where noted.
`client_secret` is write-only: it never appears in the settings API or the log.

- `enabled` (bool, `false`): turn OIDC login on.
- `issuer` (string): exact issuer string, `https://host/application/o/<slug>/` for Authentik.
- `client_id`, `client_secret` (string): the confidential client's credentials.
- `auth_method` (string, `basic`): `basic` (client_secret_basic) or `post` (client_secret_post).
- `redirect_uri` (string): must equal the URI registered at the IdP; the path must be `/oidc/callback`.
- `scopes` (string, `openid profile email`): requested scopes.
- `allowed_groups`, `allowed_subs`, `allowed_emails` (list of strings): login is allowed when any entry matches; at
  least one list must be non-empty.
- `ca_file` (string): PEM bundle of the CA(s) that signed the IdP's TLS certificate.
- `spki_pin_sha256` (string): optional pin of the IdP's public key, SHA-256 of the leaf's SubjectPublicKeyInfo DER,
  as 64 hex characters or `sha256//<base64>`. A certificate renewal with the same key keeps working. Without
  `ca_file` it is the only trust anchor (self-signed IdP certificate).
- `cert_pin_sha256` (string): removed; kept only so an old config gets a clear error instead of being ignored.

## `[camera]`

Periodic or on-demand JPEG snapshot published over MQTT. Off by default.

| Key | Type | Default | Notes |
|---|---|---|---|
| `camera.enabled` | bool | `false` | Enable snapshots. |
| `camera.command` | list of strings | `[]` | Capture command (argv, no shell). Runs as a child process in its own process group and is killed on timeout. It writes one JPEG to stdout, or to `output_file` when that is set. |
| `camera.output_file` | string | `unset` | Read the JPEG from this file after the command exited 0 (removed before each run) instead of from stdout. |
| `camera.timeout_s` | integer | `20` | Kill the capture after this many seconds, 1 to 120. |
| `camera.min_interval_s` | integer | `10` | Minimum seconds between two capture starts, whatever asked (button, automation, periodic). 1 to 3600. |
| `camera.interval_s` | integer | `0` | Periodic snapshot every N seconds; 0 = only on demand. Accepted: 300 to 86400. Any other value turns periodic snapshots off with a warning in the log; it is never raised. |
| `camera.max_bytes` | integer | `524288` | JPEGs larger than this are rejected (MQTT message size, broker limits). 16 KiB to 4 MiB. |
| `camera.retain` | bool | `false` | Publish the image of a button press retained, so Home Assistant shows the last snapshot after a restart (the image then stays on the broker). Periodic images are never retained. With `false`, muscad publishes one empty retained message to the image topic after its first MQTT connect; it removes an image that an earlier run with `true` left on the broker. |
| `camera.daynight` | table | see below | Day/night control, the `[camera.daynight]` table. |
| `camera.meal_guard` | table | see below | Capture meal guard, the `[camera.meal_guard]` table. |

An invalid `[camera]` or `[camera.daynight]` section does not stop muscad: it logs one warning and runs with the camera
off and day/night manual, everything else of the config stays.

A snapshot request (button or periodic) is refused, without starting the capture command, while another capture runs
(`busy`), within `min_interval_s` of the last start (`rate_limited`), near a meal or without a trusted clock
(`meal_window`, `clock_untrusted`, see `[camera.meal_guard]`), or when `MemAvailable` in `/proc/meminfo` is below
40 000 kB or cannot be read (`low_memory`). The reason is the `rejected` attribute of the snapshot status. A refusal by
the meal or memory guard does not count as a start for `min_interval_s`. A refused periodic snapshot is skipped; the
next one comes a full interval later. The capture command runs at nice 10, with an address-space limit of 48 MiB, as
the first choice of the kernel's out-of-memory killer, and is killed when muscad's capture thread ends.

### `[camera.meal_guard]`

No snapshot near a meal. On by default; the window is 30 minutes on each side of a meal (fixed). A meal is checked on
the local time (`tz`, daylight saving time included) and on the MCU's feeding clock; inside the window on either clock
the request is refused (`meal_window`). Without a trusted clock (the ntpd stamp of `mcu.ntp_stamp` missing or stale,
or an unknown `tz`) every request is refused (`clock_untrusted`).

- `enabled` (bool, `true`): `false` turns the capture guard off (logged at start-up). It does not follow
  `[updater.meal_guard]`.
- `meals` (list of `"HH:MM"`, `["07:00", "18:00"]`): local meal times.
- `include_schedule` (bool, `true`): also guard the enabled entries of muscad's own `schedule.json`, including entries
  added later.
- `mcu_utc_offset_min` (integer, `60`, -720 to 840): UTC offset of the MCU's feeding clock in minutes.

An invalid value (a bad time, an offset out of range) does not stop muscad: it logs a warning and the whole table uses
its defaults (on). The two tables `[camera.meal_guard]` and `[updater.meal_guard]` are independent, so a meal that moves
must be edited in both `meals` lists (the times of `schedule.json` reach both through `include_schedule`).

### `[camera.daynight]`

IR-cut coil and IR LED control, independent of the snapshot. Default off: nothing is exported or written and there is no
Home Assistant entity. Limits are enforced again in `musca-camera`.

- `enabled` (bool, `false`): turn day/night control on.
- `swap` (bool, `false`): exchange the day and night coil lines. The default mapping is of low confidence; check on the
  device which one gives the right filter position.
- `day_gpio` (integer, `50`), `night_gpio` (integer, `53`): coil lines. Each must be 50 or 53, and they must differ.
- `pulse_ms` (integer, `200`): length of the one coil pulse, 1 to 250.
- `min_interval_s` (integer, `10`): minimum seconds between two switches, 1 to 3600.
- `pwm_channel` (integer, `1`): PWM channel of the IR LED; only 1 is accepted.
- `ir_duty_pct` (integer, `0`): IR LED duty in percent while in night mode, 0 to 70. 0 = the LED is never on.
- `mode` (string, `"manual"`): `"auto"` switches day and night by itself from the scene brightness of the periodic
  snapshot, and adds the option `auto` to the Home Assistant select. Needs `camera.enabled = true`, a capture command
  that prints the brightness line (`musca-cam`, with auto exposure) and `camera.interval_s` between 300 and 86400 (a
  value outside that range turns periodic snapshots off, and with them the camera and auto mode). Picking `day` or
  `night` in Home Assistant leaves auto until you pick `auto` again.
- `to_night_below` (number, `0.05`), `to_day_above` (number, `0.5`): brightness (`lum`, shown in the retained state
  `state/daynight`) below which it goes to night, and above which it goes to day. `to_day_above` must be greater.
  The defaults are a guess: look at `lum` at dusk and dawn and set both. With the filter out and the IR LED on, the same
  scene is much brighter, so keep `to_day_above` well above the night reading.
- `dwell_samples` (integer, `3`, 1 to 100), `dwell_s` (integer, `120`, 120 to 86400): a switch needs this many
  consecutive new snapshots on the same side of a threshold, spanning at least this many seconds. A `dwell_s` below 120
  is replaced by 120 with a warning in the log (auto mode only). Only the periodic snapshots count, never a press of
  the snapshot button.
- `max_sample_age_s` (integer, `900`, 10 to 86400): a brightness value older than this is ignored (no switch). Must be
  larger than `camera.interval_s` plus `camera.timeout_s`.

After a failed switch auto pauses for five minutes (or `min_interval_s` if longer). Switches always obey `min_interval_s`, and
two switches that auto starts are always at least 10 minutes apart, whatever the settings (a pending switch waits).

## `[detect]`

Cat detection on each successful snapshot. Off by default. The detector is a separate program (`musca-detect`): it gets the
JPEG on stdin and prints one JSON line; nothing is written to disk. The result goes to `musca/<id>/state/detect` (JSON, not
retained) with a diagnostic `Detection status` entity (and an `NPU state` entity with `npu` or `auto`), and to
`musca/<id>/state/cat` (JSON, not retained) with the binary sensor `Cat present` (see
[Home Assistant](home-assistant.md#cat-detection-optional)). Detection never gates or delays a feed.

| Key | Type | Default | Notes |
|---|---|---|---|
| `detect.enabled` | bool | `false` | Enable detection. Needs `camera.enabled = true`; otherwise it stays off with a warning in the log. |
| `detect.backend` | string | `cpu` | `cpu`, `npu` or `auto`. `npu` and `auto` use the NPU only while it is ready (see below), checked before every detection; when it is not, `auto` runs on the CPU and `npu` reports `npu_unavailable`. The NPU is a lab feature (`NPU_LOAD`, below); keep `cpu` unless you set that up. |
| `detect.command` | list of strings | `["/opt/musca/bin/musca-detect"]` | Detector command (argv, no shell). muscad appends `-m DIR -t N -s S -M BYTES --backend cpu\|npu`, plus `-T 8` for the NPU. |
| `detect.model_dir` | string | `/opt/musca/model` | Model directory of the CPU backend. |
| `detect.npu_model_dir` | string | `/opt/musca/model/npu/nanodet-plus-m_320` | Model directory of the NPU backend. |
| `detect.threads` | integer | `1` | CPU threads of the detector, 1 or 2. |
| `detect.timeout_s` | integer | `10` | Kill a CPU detector after this many seconds, 1 to 60. The NPU detector has a fixed limit of 14 seconds. |
| `detect.min_mem_kb` | integer | `56000` | No detection starts while `MemAvailable` is below this (kB), 40000 to 200000 (`rejected: low_memory`). |
| `detect.score_min` | number | `0.40` | Minimum score of a reported cat or dog, 0.20 to 0.90. |

An invalid `[detect]` section does not stop muscad: it logs one warning and runs with detection off.

One detector runs at a time and never at the same time as a capture: a snapshot request while the detector runs is
refused as `busy`, and a frame that arrives while one is waiting replaces it. The detector runs at nice 19, with an
address-space limit of 200 000 kB, as the first choice of the kernel's out-of-memory killer, and is killed when
`MemAvailable` drops below 12 000 kB while it runs.

**NPU backend.** The NPU is usable only while `/tmp/musca/npu.status` says `status=ready` (written by the boot hook when
`NPU_LOAD=1` loaded the module) and `/dev/npu` exists. Before each NPU detection muscad takes the lock
`/tmp/musca/npu.lock` (the detector holds it while it runs; the NPU lab tools refuse to run while it is held), waits up to
7 seconds until the driver holds no task (`/sys/module/ax620e_npu/refcnt` = 0; otherwise the attempt fails as `busy`), and
marks the first NPU detection of each boot in `state/npu-session`, so that a reset during it switches the NPU off at the next
boot (see `NPU_LOAD`). A failed NPU detection is not repeated on the CPU. After a failure the next 1, then 2 detections skip
the NPU (on the CPU with `auto`); three failures in a row, or five within an hour, switch the NPU off until the next reboot
(`npu_state: disabled_runtime`, also kept across a muscad restart in `/tmp/musca/npu-runtime-disabled`). The failure count
and the skips also survive a muscad restart in the same boot (`/tmp/musca/npu-runtime-policy`). A rejected NPU model
switches it off until muscad restarts. muscad never loads, unloads or resets the NPU module and never reboots for it.

## `[updater]`

The over-the-air updater (signed Ed25519 bundles, A/B with automatic roll-back). The fetch and verify half is built;
the real install target is not (`install_target = none` verifies only), so it is not part of the M1 path and setting
these keys changes nothing on a normal install. See [architecture](architecture.md#updates-planned).

| Key | Type | Default | Notes |
|---|---|---|---|
| `updater.url` | string | `unset` | Device-facing update URL (`https://updates.example.org/musca/<device>/<channel>/`). Only ever use an HTTPS URL you trust. |
| `updater.fetch_script` | string | empty | Command run in the background on an explicit `cmd/update` MQTT message (one more reason to restrict who can publish). Empty = this muscad's own `muscad bundle-fetch`: it downloads the signed bundle (`manifest`, `manifest.sig`, payloads) from `updater.url`, verifies the Ed25519 signature, the anti-rollback counter and every sha256 before it installs anything. A path overrides the command (tests). The URL always comes from this file, never from MQTT. |
| `updater.allow_http` | bool | `false` | Accept a plain `http://` `updater.url`. The signature protects the bundle either way; TLS only adds confidentiality. |
| `updater.ca_file` | string | empty | PEM bundle anchoring an `https://` `updater.url` (no built-in root store). `https` needs a muscad built with the `web-oidc` feature; without it `https` URLs are refused with a clear message. |
| `updater.spki_pin_sha256` | string | empty | Alternative trust anchor: SHA-256 of the server certificate's SubjectPublicKeyInfo (same syntax as the OIDC pin). |
| `updater.install_target` | string | `none` | The OTA enable switch. `none` (default): `bundle-fetch` verifies manifest, signature and payload hashes into staging, then refuses (exit 80); nothing outside staging is touched. `mpkg`: install the m-package bundle into `/opt/musca` (P3b.0): per file with a journal, a backup in the `rollout-m.sh` format (so `rollout-m.sh --rollback mNN` undoes it), restart of muscad only, then a trial that muscad commits and the boot hook rolls back. Only `bin/muscad`, `bin/musca-sink`, `bin/musca-snap`, `bin/musca-cam` and `share/**` may change; anything else (boot hook, supervisor, Wi-Fi/firewall scripts, removals) is refused with "host rollout needed". Needs a device that was rolled out with the OTA bootstrap package and rebooted once. The retired `appimg-legacy` and any other value count as `none`. |
| `updater.staging_dir` | string | `/tmp/musca-ota` | Staging directory, deleted recursively and recreated for every fetch, removed afterwards. Rule: absolute, plain components (no `..`), below `/tmp` or `/run` (tmpfs), last component starts with `musca`, and never equal to, a parent of, or inside the state dir, `/opt`, `/opt/musca` or the marker dir; otherwise the fetch fails before anything is deleted. |
| `updater.commit_after_s` | integer | `300` | Not used since the m-package OTA (P3b.0): the commit waits for the boot hook's `trial-stable` witness (the new muscad ran `STABLE` s with an IPv4 address) and an MCU round trip instead. Still accepted so existing configs load. |
| `updater.meal_guard` | table | see below | Meal guard, the `[updater.meal_guard]` table. |

### `[updater.meal_guard]`

No install and no reboot near a meal. On by default.

- `enabled` (bool, `true`): `false` turns every check off (logged at start-up).
- `meals` (list of `"HH:MM"`, `["07:00", "18:00"]`): local meal times.
- `include_schedule` (bool, `true`): also guard the enabled entries of muscad's own `schedule.json`.
- `margin_min` (integer, `40`): minutes on each side of a meal.
- `install_budget_min` (integer, `10`): expected length of a fetch and install; an install is refused when a window
  starts within this many minutes. 0 = only the window itself.
- `reboot_budget_min` (integer, `15`): a reboot is refused when a window starts within this many minutes (on either
  clock), so that the fallback of an unhealthy new image cannot land inside a window. 0 = only the window itself.
- `mcu_utc_offset_min` (integer, `60`): UTC offset in minutes of the clock the MCU feeds on (fixed, no daylight saving
  time). The meals are guarded on this clock and on local time (`tz`). The accepted range is the one of
  `[camera.meal_guard]` (-720 to 840).

This table is independent of `[camera.meal_guard]`, so a meal that moves must be edited in both `meals` lists (the
times of `schedule.json` reach both through `include_schedule`).

## Hook settings (`musca.conf`)

The boot hook has its own shell-syntax file, `/opt/musca/musca.conf`, separate from the TOML above: `NTP_SERVER`,
`NTP_LOCAL`, `NTP_FALLBACK_AFTER`, `SSH_PORT`, `WIFI_MTU`, `MOUNT_LAYERS`, `MAX_CRASHES`, `WINDOW`, `MAX_BOOTS`, `STABLE`,
`NET_FAIL`, `STRAY_SERVICES`. The shipped file lists the defaults, commented out. The fail-safe values (`MAX_BOOTS`,
`MAX_CRASHES`, `NET_FAIL`) are what return the device to the stock start-up; do not raise them without a reason.
Updates keep an existing `musca.conf`, so new keys take effect only once you add them.

`NPU_LOAD` (default `0`, lab only): `1` loads the NPU kernel module once, after the boot was stable for `STABLE` seconds,
and only if a module built for exactly the running kernel is installed (`kmod/npu/<kernel build-id>/`, with the module's sha256
in that directory's own `SHA256SUMS`; updates never touch this directory). The stock kernel in slot A never loads it. The result is in `/tmp/musca/npu.status`. If the device
resets while the module is loaded, the next boot records it: during loading or the first detection the NPU is switched
off at once (`state/npu-disabled`); later, the second such reset switches it off (`state/npu-unclean` counts them).
Neither file is removed automatically; delete both to try again. Feeding is never affected.

### Wi-Fi watchdog (`musca.conf`)

After the first IPv4 address, a background loop in the boot hook (`musca-wlan.sh`) probes the link and steps up a ladder when it
stays bad. All keys are optional; missing or invalid values fall back to the defaults. They are commented out in the shipped file.

| Key | Default | Meaning |
|---|---|---|
| `WLAN_WD` | `1` | `0` turns the watchdog off. `touch /opt/musca/state/wlan-wd-off` is a live kill switch. |
| `WLAN_PROBE` | `30` | Seconds between probes (minimum 5). |
| `WLAN_FAIL` | `90` | Seconds of bad probes before the link counts as failed. |
| `WLAN_R2` | `60` | Seconds after that when rung 2 (interface down/up, supplicant and DHCP restart) follows rung 1 (restart a dead supplicant, renew the lease, `wpa_cli reassociate`), which runs at once. |
| `WLAN_R4` | `300` | Seconds after that when the optional recovery reboot may be considered. |
| `WLAN_REBOOT` | `0` | `1` allows a counted recovery reboot (see `docs/safety-recovery.md` for the gates). Off by default. |
| `WLAN_REBOOT_CLASSES` | `gone nosup deadpath` | Failure classes that may lead to a reboot. |
| `WLAN_REBOOT_MAX_DAY`, `WLAN_REBOOT_GAP` | `2`, `10800` | At most this many reboots per 24 h, at least this many seconds apart. |
| `WLAN_REBOOT_LATCH`, `WLAN_HEALTHY_RESET` | `2`, `21600` | After this many reboots without a healthy stretch of this many seconds, no more reboots. |
| `WLAN_RELOAD` | `0` | Only exactly `1` enables the last-resort Wi-Fi driver reload (rmmod/insmod, at most once per 7200 s). **Experimental, leave it off:** if the driver hangs while unloading, only a power cycle recovers the device, and a reboot does not help. Not for unattended use. |
| `WLAN_MEAL_OFFSETS` | `60 120` | Minutes added to UTC for the meal-window check (no reboot around the meals). |
| `WLAN_CLOCK_TRUST` | `172800` | Seconds an NTP-stamped clock stays trusted; an untrusted clock means no reboot. |
| `WLAN_GW` | empty | Ping target; empty means the default gateway. |
| `WLAN_GROUP` | `1` | `0` ignores the requests that muscad writes when `mcu.group_rx_heal` is on. |
| `WLAN_GROUP_GAP` | `600` | Seconds between two applied group-RX requests. |
| `WLAN_GROUP_MAXAGE` | `900` | Requests older than this many seconds are stale and dropped. |

There is no driver-reload rung in this release.

### Time source (NTP)

The hook runs busybox `ntpd` for the host clock only; it never sets the MCU clock or an RTC.

| Key | Default | Meaning |
|---|---|---|
| `NTP_SERVER` | `pool.ntp.org` | Public NTP server. Alone (no `NTP_LOCAL`) it is the only source, as in earlier releases. With `NTP_LOCAL` it is the fallback; `""` means never ask the internet. |
| `NTP_LOCAL` | empty | Local NTP source(s) asked first, for example your router or the Home Assistant host (`"192.0.2.1"`, `"homeassistant.lan"`). Several are space separated. Only host names and addresses are accepted; anything else is logged and ignored (then `NTP_SERVER` alone is used). |
| `NTP_FALLBACK_AFTER` | `300` | Seconds without an NTP sync from `NTP_LOCAL` (no stamp from `ntp-script`, or ntpd reported `unsync`) before `NTP_SERVER` is added. The fallback lasts until the next boot; the local sources stay in the list. |

Example, router first and the pool only if the router does not answer:

```sh
NTP_LOCAL="192.0.2.1"   # your router (documentation address, RFC 5737)
#NTP_SERVER=pool.ntp.org
```

The hook log (`/tmp/musca/hook.log`) shows `ntp: local ... first` at boot and `ntp: no sync from ... fallback ... added`
when it switched. A local source must itself be synced (stratum 1 to 15); an unsynced router counts as "no sync".

The hook installs an empty root crontab: no RTC write (`hwclock -w`), no internet NTP job. `keep-stock-cron` keeps the
stock crontab instead, including its per-minute `hwclock -w`.
