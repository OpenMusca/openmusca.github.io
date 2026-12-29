# Architecture

Status words: **works** = running on a real device; **experimental** = built and partly tested, not for users;
**planned** = designed, not implemented.

## Layers

```
BootROM -> SPL (stock, never touched)
              |  slot register 0x02390024
              +-> slot A: stock U-Boot -> stock kernel -> stock userland   (recovery path)
              +-> slot B: our U-Boot  -> kernel B (stock copy today)       (experimental)
                                            |
                          rcS -> /opt/system_init.sh  (the M1 hook)
                                            |
                              supervisor -> muscad -> UART3 -> feeder MCU
                                               |
                                               +-> MQTT -> broker -> Home Assistant
```

### A/B slots

The flash holds two copies of U-Boot and kernel (`mtd3`/`mtd7` slot A, `mtd4`/`mtd8` slot B). The stock SPL chooses a slot
from a register. Our scheme never marks slot A as bootable-and-final, so a warm reboot of A passes through our U-Boot in
B, and any power cut returns to the untouched stock slot A. A fail-safe by construction: the stock chain is never
overwritten. Boot stage markers written to a register that survives a warm reset let you see how far a boot got from
Linux, without a UART.

### Our U-Boot in slot B (experimental)

Built from the public Axera SDK U-Boot 2020.04 plus our patches (`tools/build/patches/uboot/`, GPL-2.0-or-later):
XINCUN SPI-NAND support, A/B selection, a fixed FIT unpack, no environment writes during boot, checked flash reads.
The "clean" build links none of the SDK files that carry a no-redistribution header. It boots our own kernel from `mtd8`
on the development device. A mainline-based U-Boot port is in preparation (`tools/build/patches/uboot-mainline/`).

### Kernel variants (experimental)

Each step towards upstream Linux is its own variant on top of the previous one, built twice with identical SHA-256,
checked offline against the previous variant (config, symbols, device tree, register tables), independently reviewed,
and only then tested in slot B with slot A as the fallback.

| Variant | State |
|---|---|
| stock 4.19.125 (slot A) | works; untouched fallback |
| our 4.19.125 build: upstream `8250_dw` UARTs, clean-room DWC3 USB glue, XINCUN SPI-NAND, own audio codec driver, no vendor `ax_*` modules | works; runs in slot B on the development device |
| + pads from the device tree via upstream `pinctrl-single` (vendor pad table and pinctrl drivers removed) | device-tested once (all pad registers equal to the previous kernel) |
| + upstream `i2c-designware` with clock gates in our clock driver | built and reviewed, not yet on a device; the RTC driver is left out until its effect on time-keeping is decided |
| + own upstream-style watchdog driver | built and reviewed, not yet on a device |
| all three combined | built; review pending |
| Linux 6.12 LTS with our device tree and drivers | compile-tested; NAND bring-up on the device step by step |
| 4.19.x CIP (longer-term-support patches) | builds, not yet booted on a device |
| + NPU device-tree node and a 32 MiB reserved memory pool, open NPU driver as a module | device-tested on the development device (test jobs bit-exact); experimental, not in release builds |

Drivers written for these steps are kept in upstream style; drafts for mainline submission (platform, watchdog, audio,
GC2083 sensor, clock/reset controller) are prepared but not sent.

The vendor Wi-Fi module is refused on any kernel other than the stock one (different `sk_buff` layout, it would corrupt
packets). Our own `8733bu` module, built from the Realtek GPL source, is shipped per kernel release and verified by
SHA-256 before it is loaded.

### The M1 hook (works)

M1 changes no flash partition. `/opt` is a writable UBIFS volume and the stock `rcS` runs `/opt/system_init.sh` if it
exists. The package installs our script there. It:

1. loads a verified Wi-Fi module when needed and brings up Wi-Fi and DHCP the way stock does (reusing the stock-generated
   Wi-Fi credentials, kept mode 0600 and never logged);
2. starts NTP, optionally dropbear (SSH, key-only), then `supervisor`;
3. never starts the vendor `ctrl`, `cloud`, `agora`, `logUpload`, `ble`, `media` or watchdog programs;
4. counts boots and watches `muscad`. After 3 boots without a stable `muscad` (stable = 5 minutes), 5 restarts in 10
   minutes, or no IPv4 address in 300 s, it runs the stock start-up instead and re-enables telnet (**boot guard**).
   `/opt/musca/DISABLE` forces the stock path.

### `muscad` and `supervisor` (Rust, `agent/`)

Two static armv7 (musl) binaries, built reproducibly in a pinned Docker image. Design notes: `agent/DESIGN.md`.

| Crate | Role |
|---|---|
| `musca-core` | config, scheduler, MQTT with retained availability and last will, Home Assistant discovery, clock/NTP handling, device id |
| `musca-p592` | the P592: MCU framing and CRC, UART link, feed with safety limits, LED, decoding, HA entity table |
| `musca-camera` | snapshot runner and day/night control for an external capture command (experimental; compiled into every build, inert without a `[camera]` section); streaming is a stub |
| `musca` | the binaries `muscad` and `supervisor` |

`supervisor` pets `/dev/watchdog` and respawns `muscad`; it keeps a bounded crash log (last words, signal sender,
process list) on flash. `muscad` is the only process that opens the MCU serial port; the MCU feeds on its own
schedule whether or not `muscad` runs. Details of the topics and entities: [Home Assistant](home-assistant.md).

### Camera (experimental, no image yet)

The vendor camera stack (ISP, encoder, kernel modules) is not used. The chosen path is: sensor raw frames into DRAM by our
own capture driver, then a software ISP and JPEG encoder on the CPU (`musca-cam`), started by `muscad` as a child process
and published as a snapshot over MQTT. Today the sensor and the MIPI link run in a test-only kernel module, but no raw frame
reaches DRAM yet, so this path produces no image. Sensor and link bring-up and the capture-DMA safety steps are done; the rest is in development. The snapshot plumbing in `muscad` is off by default
([configuration](configuration.md#camera)).

### NPU and cat detection (experimental, not in release builds)

An open-source NPU driver, ported to our 4.19 kernel and hardened, passed the device test ladder (steps 0 to 10) on the
development device with bit-exact results. The driver module is not part of any release package and is not loaded by default
(`NPU_LOAD=0`). The NPU is an optional backend: `muscad` can run a detection child on each snapshot (`[detect]`, off by
default). It uses the CPU by default and the NPU only when the owner sets `backend = npu` or `auto` and the module is loaded;
detection never gates or triggers a feed. It needs camera snapshots, which do not exist yet, so nothing is detected on a real
device today. Musca ships no detection model ([bring your own](https://github.com/OpenMusca/musca/blob/main/docs/detection-models.md)).

### Own userland (planned)

`br2-musca/` is a Buildroot external tree for an own root filesystem (replacing the vendor initramfs), so the full
image contains no vendor userland. Not part of the M1 install.

### Updates (planned)

Signed update bundles applied by muscad itself (Ed25519 signature, anti-rollback counter) in an A/B scheme with a U-Boot boot counter and automatic roll-back,
published on a mirror and on GitHub releases. Keys are generated by the maintainers; the repository holds only a
placeholder public key. Until this exists, updates are manual: build, verify the checksum, install. See
[SECURITY.md](security.md).

## Design rules

- Local first: no vendor cloud, no outbound connections except NTP and (planned) the update mirror.
- Every step has a documented way back to stock; destructive steps need an explicit decision by the owner of the device.
- One owner of each resource: one process on the MCU serial port, one hook on `/opt/system_init.sh`.
- No vendor code or binaries in this repository or in published images ([legal](legal.md)).
