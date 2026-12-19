# EOS Firmware Architecture

Status: **draft for review**. No code has been written yet. When this document and the code disagree, this document describes the intent.

## 1. Purpose

EOS is a 2.4 GHz digital video and telemetry downlink for a two-stage rocket. The board flies on the sustainer.
The same PCB is built twice and runs one firmware image in one of two roles:

| Role | Inputs | Outputs |
|---|---|---|
| **Air** (sustainer) | OV5647 (MIPI CSI), Runcam Split 4 (NTSC via TVP5150), IMU, battery/power sensing | FLRC downlink at ~1.5 Mbit/s; SD card recording |
| **Ground** | FLRC downlink (selection diversity across a directional and an omni antenna), local NTSC VRX (TVP5150) | USB HS composite device: 3× UVC (H.264) + 1× CDC (telemetry and control) |

Requirements, as agreed:

- The downlink is one-way during flight and never waits on the ground.
- Before arming, the ground can send *arm*, *start recording* and *stop recording*. After arming, the rocket accepts no commands.
- Both video streams are sent at the best quality the budget allows. Telemetry and system state are sent alongside.
- The air board records everything except the analog video to SD (the Split 4 records its own). The OV5647 is recorded at its highest resolution that reaches at least 30 fps.
- Glass-to-USB latency is about 100–150 ms, so it isn't noticeable next to Featherweight or Altus Metrum telemetry on a live stream.
- Operation is under FCC Part 97.

## 2. Hardware facts that drive the design

Taken from `kicad/` (netlist export, Dec 2026).

| Block | Part | Connection | Firmware implication |
|---|---|---|---|
| MCU | ESP32-P4NRW32X (rev 3.x, 32 MB PSRAM, 32 MB flash GD25Q256) | | ESP-IDF ≥ v5.5 (must support P4 rev 3; confirm at M0) |
| Radio | Wio-LR2021 (U18) | SPI: GPIO28 CS, 29 MOSI, 30 SCK, 31 MISO; GPIO32 BUSY; GPIO33 RESET; DIO7→GPIO26 (IRQ1); DIO8→GPIO27 (IRQ2) | One half-duplex transceiver, one band at a time, so any uplink must be a time slot |
| 2.4 GHz FEM | SE2436L (U17), +27 dBm | LR2021 DIO9→CPS (LNA_EN), DIO10→CTX, DIO11→CRX; CSD tied high | DIO9–11 configured as `DIO_FUNCTION_RF_SWITCH`, so the LR2021 sequences the FEM itself |
| Antenna select | SE2436L ANT_SEL | **Tied to GND via R70 (10k)** | **Ground board needs a rework:** bodge ANT_SEL to J4 pin 3 or 4 (GPIO21/GPIO20). The air board keeps the default (one conformal antenna on J10). |
| Video decoder | TVP5150AM1 (U11) | BT.656 Y0–7 → GPIO45–52, PCLK → GPIO53, HS/VS/FID → GPIO4/3/2, RESETB → GPIO5, PDN pulled up, I²C on ONBOARD bus | One analog input per board (J8 → AIP1A); NTSC |
| Camera | OV5647 via 24-pin DF30 flex (J6) | CSI 2-lane, SCCB on GPIO22/23, MCLK from on-board TCXO; camera LDOs enabled by GPIO15 (IO0_PowerEN) | Power-sequence through GPIO15 |
| Split 4 power | Q2 low-side switch | GPIO6 (SPLIT4_EN) | Firmware switches Runcam power |
| IMU | LSM6DSV32X (U7) | I²C ONBOARD bus (GPIO9/10, shared with TVP5150), INT1 → GPIO11 | ±32 g / 4000 dps, FIFO, SFLP quaternion |
| SD | microSD, 4-bit SDMMC | GPIO39–44 (CLK 43, CMD 44, D0–3 39–42); IO rail from internal LDO (V_SD); card power switch Q1 gate on GPIO54 (SD_RST) | Firmware can power-cycle a hung card; UHS-I possible |
| Power | TPS63071 (BATT→5 V), LM66200 muxes | 5V_PG → GPIO1, ON_BATT → GPIO0, BATT_ADC → GPIO19 (ADC1_CH3, divider 0.227) | Report battery voltage and power source |
| USB | J1 = FS USB-Serial-JTAG (debug/console/flash); J2 = HS OTG | | Ground composite device on J2; console always on J1 |
| LED | RGB on GPIO18/13/12 | | Status display |
| Reserved | J4 (Qwiic, GPIO20/21), J9 (2.4 G backup), J11 (915 MHz) | | Not used on this flight, apart from the ground ANT_SEL bodge |

> Pin numbers above come from the netlist and the P4 symbol. Re-check them against the P4 datasheet pin table at M0. `components/board/board_pins.h` will be the single source of truth.

## 3. System overview

```
AIR
 OV5647 ─CSI─► ISP ─► YUV420 1920×1080@30 ─┬─► JPEG enc (HW) ─────────────────────────► Recorder ─► SD (exFAT)
                                           └─► PPA scale 960×540 ─► H.264 stream A ─┬─► Recorder
 Split 4 ─NTSC─► TVP5150 ─BT.656─► DVP ─► deinterlace/PPA 640×480 ─► H.264 stream B ┤
 IMU FIFO · ADC · system/radio/encoder stats ─► Telemetry ─► Recorder (full rate)   │
                                                         └► Beacon (decimated)      ▼
                                                                         Link TX: packetizer ► FEC ► scheduler ► LR2021 ► FEM

GROUND
 FEM(ANT1/ANT2 via ANT_SEL) ► LR2021 RX ► schedule follower ► FEC decode ► reassembly ─┬─► UVC #1 OV5647 (H.264)
                                                                                      └─► UVC #2 Runcam (H.264)
 VRX ─NTSC─► TVP5150 ─► DVP ─► deinterlace ─► H.264 (high bitrate) ─────────────────────► UVC #3 Local analog (H.264)
 Beacon telemetry, link stats ◄──► CDC (COBS-framed binary) ◄──► host tools ──► commands → uplink slot
```

H.264 is sent to the ground host as-is. The P4 has no hardware H.264 decoder, so the ground station can't transcode, and doesn't need to.

## 4. Operating modes (air role)

### 4.1 Modes

| | **SAFE** | **ARMED** |
|---|---|---|
| Entered by | Every boot (cold or warm, unless warm-reset retention applies, §4.3) | ARM command, **or** IMU flight detection, **or** warm reset while ARMED |
| Downlink | Superframe with an uplink window: `B │ D×N │ U` | `B │ D×N`, no uplink window |
| Accepts commands | Yes: `ARM`, `REC_START`, `REC_STOP`, `PING`, `SET_PROFILE` | **No.** The receiver is never enabled. |
| Recording | Follows the NV `recording` parameter (toggled by command) | **Always on**. Entering ARMED sets NV `recording = 1`. |
| Leaves by | | Power cycle only (→ SAFE) |

ARMED can't be cleared over RF. A power cycle returns the board to SAFE, which still transmits and still accepts commands. Because entering ARMED sets NV `recording = 1`, recording carries on after a power cycle until someone sends `REC_STOP` in SAFE.

### 4.2 Arm preconditions

`ARM` is evaluated against a health mask: SD mounted and writable with at least X GB free, OV5647 frames arriving, TVP5150 locked to a signal, battery above threshold, IMU responding. If any check fails, the command is rejected and the reason bitmask is echoed in the beacon. The ground can resend with `force = 1`. After arming, the next beacon shows `mode = ARMED`. A lost `ARM` packet is harmless: the rocket is still in SAFE and listening, so the ground just resends.

### 4.3 Resets in flight

- **Warm reset** (panic, task or interrupt watchdog, software reset): the mode is kept in LP RAM, protected by a magic number and CRC (a `retained_state` struct holding mode, flight phase, launch timestamp, session id and superframe counter). On boot, a valid ARMED record takes the board straight back to ARMED. That means transmitting immediately and recording into a new file segment of the same session.
- **Power loss or cold boot**: the LP RAM record is invalid, so the board boots into SAFE, which still transmits. Recording resumes if NV `recording = 1`.
- **Brownout reset**: whether LP RAM survives depends on how far the rail sagged. The CRC catches corruption. If the record is lost, IMU flight detection is the backstop.
- **IMU flight detection** runs continuously in SAFE. Entering ARMED this way has the same effect as the ARM command, including forced recording. It also covers an ARM packet that never arrived before launch. Default rule (configurable):
  - *launch:* |a| > 3 g sustained for 250 ms, or
  - *in flight:* | |a| − 1 g | > 0.7 g sustained for 1.5 s, **or** |ω| > 200 dps sustained for 1.5 s.

  Known gap: a reset during a calm parachute descent looks like rest and stays in SAFE. That's acceptable, since SAFE still sends video and only loses about 7% of airtime to the uplink window. A false positive on the pad is fixed with a power cycle.

### 4.4 Flight phase (telemetry and logging only)

`PAD → BOOST1 → COAST1 → SEP → BOOST2 → COAST2 → APOGEE → DESCENT → LANDED`, estimated from the IMU alone: burns from acceleration, separation from the shock signature, apogee approximately from the sign change of integrated vertical velocity, landing from more than 30 s of stillness after more than 60 s of flight. **Nothing safety-relevant depends on the phase.**

After LANDED plus N minutes (default 10, configurable, can be disabled), the downlink drops to **beacon-only** to save battery and to help direction-finding with the directional antenna. Recording continues until the card is full or power is removed. (*Armed means recording.*)

## 5. Radio link

### 5.1 PHY

| Use | FLRC rate | CR | Effective rate | Sensitivity (DS, 31 B, 1% PER) |
|---|---|---|---|---|
| **D**: data slots | 2.6 Mbps (BW 2.666 MHz) | 3/4 | 1.95 Mbps | −99 dBm |
| **B**: beacon, **U**: uplink | 650 kbps (BW 0.74 MHz) | 1/2 | 325 kbps | about −105 to −106 dBm (−104 dBm is the CR 3/4 figure) |

- Fixed-length packets with a 32-bit sync word unique to the pair, a 32-bit CRC, a 32-bit AGC preamble, and Gaussian BT 0.5.
- The LR2021 uses its 1024-byte TX and RX FIFO configuration so a whole 511-byte packet can be loaded at once.
- Both ends know the schedule, so modulation is switched in standby between slots. The guard time for that switch is a benchmark item (M2).
- One fixed **flight profile**. `SET_PROFILE` in SAFE can choose a stored alternative, for example a "robust" one with a lower bitrate and more FEC. **A profile only changes bitrate and FEC, never resolution or frame rate**, so the UVC descriptors on the ground never change.

### 5.2 Superframe (50 ms; the rocket is the timing master)

```
ARMED: | B |D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|        ≈ 19 D slots
SAFE : | B |D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|D|  U  |      ≈ 17 D slots + uplink window
```

Airtime is worked out from datasheet §18.3. Inter-packet gaps are estimated and will be measured at M2.

| Item | Bits on air | Time |
|---|---|---|
| D: 511 B @ 2.6M CR3/4 | 101 uncoded + (4088+32+6)·4/3 | 2.15 ms + ~0.2 ms gap |
| B: 128 B @ 650k CR1/2 | 101 + (1024+32+6)·2 | 3.4 ms (+ guards for the modulation switch) |
| U: 48 B command @ 650k CR1/2, with TX→RX→TX turnaround | | ~3.5 ms window |

Usable payload in ARMED is about 19 × 503 B / 50 ms ≈ **1.53 Mbit/s**, before FEC. SAFE gives about 1.37 Mbit/s.

Every beacon carries the **schedule for the next superframe** (slot count, D rate, whether U is present, profile id). The ground follows it. B's modulation never changes, so the ground can always find the link again by listening for B.

### 5.3 Packet formats (initial; versioned)

**D packet** (511 B):
```
u8  type        DATA | PARITY
u8  ver_flags
u16 seq         link-global, wraps
u16 block_id    FEC block
u8  shard_idx
u8  k, m        data / parity shards in this block
--- payload (502 B): one or more chunks ---
chunk: u8 stream_id | u8 flags(SOF,EOF,KEY) | u16 frame_no | u16 offset | u16 len | data…
```
Chunks let both streams share one packet and let a frame span several packets. Telemetry overflow (event messages) can also ride in a chunk with `stream_id = TLM`.

**B packet** (128 B): `type, ver, sf_no, mode, next_schedule, callsign[8]`, then a telemetry snapshot: time since boot and since launch, flight phase, health mask, battery voltage and power source, temperatures (P4, LR2021, board), IMU decimated (accel, gyro, quaternion), SD state, free space and bytes written, recording flag, per-stream encoder bitrate and frame counters, TX counters, `last_cmd_seq`, `last_cmd_result`.

**U packet** (48 B, ground → air, SAFE only): `type, ver, callsign[8], u32 cmd_seq, u8 cmd, args[…], hmac[8]`.

### 5.4 Commands and security

- A command sets a target state and is idempotent. The ground resends each superframe until `last_cmd_seq` echoes it in the beacon. **No ACK packets exist.**
- Authentication: HMAC-SHA256 over the header, sequence number, command and arguments, truncated to 8 bytes. The P4 has a SHA accelerator. A pre-shared key is provisioned over the J1 console into NVS. `cmd_seq` must be greater than the last accepted value, which is stored in NV, so replays are rejected.
- This is signing, not encryption: the content stays readable, which is permitted under Part 97.
- Ground transmissions happen only in U, scheduled from the timestamp of the beacon's sync-word IRQ, with a 0.5 ms guard on each side. With one ground station there are no collisions. Extra stations would be plain ALOHA, which is acceptable.
- **Part 97 identification:** the callsign is in every B (air) and every U (ground) packet.

### 5.5 FEC

- Systematic Cauchy Reed-Solomon over GF(2⁸), packet-level erasure coding. FLRC CRC failures and missing sequence numbers count as erasures.
- **A block spans 2 frame periods (66 ms) and holds the packets of both streams** for that window, about 20 data + 6 parity packets at the default allocation. The block length is configurable.
- Because the code is systematic, data packets go out as soon as they're produced. **Clean reception adds no latency.** Only a block with losses waits for its parity, which costs at most one extra frame period (33 ms).
- Fade tolerance per block is about 6 consecutive packets (~14 ms), or more if the losses are scattered. Longer fades, such as plume or antenna nulls, are accepted. The decoder recovers at the next refresh (§6.4).
- Parity is unequal: blocks containing keyframe data get a higher m. Within a block, shards are ordered with OV5647 ahead of Runcam, so with partial recovery OV5647 wins (priority telemetry > OV5647 > Runcam). Telemetry rides in B, which is already the most robust tier.

### 5.6 Default bandwidth allocation (ARMED)

| Item | Rate |
|---|---|
| OV5647 H.264 960×540@30 (CBR) | ~750 kbit/s |
| Runcam H.264 640×480@30 (CBR) | ~250 kbit/s |
| FEC parity (~26%) | ~380 kbit/s |
| Headers, chunk overhead, headroom | ~150 kbit/s |
| Telemetry | in B (128 B × 20 Hz ≈ 20 kbit/s) |

These are starting points, to be tuned from real encoder output.

### 5.7 Ground selection diversity

- ANT_SEL is driven from the bodged J4 GPIO, configured per board. The mapping of logic level to port (J10 or J9) is checked at bring-up.
- The ground knows every slot boundary, so **it switches only in the gap between packets.**
- Each antenna has an exponentially smoothed RSSI (`GetFlrcPacketStatus`) and CRC-pass rate. The ground stays on the better antenna and listens on the other during scheduled *probe* slots: 1 in 16 D slots, chosen from parity shards so a failed probe costs nothing. Switching uses hysteresis (≥ 3 dB, with a minimum dwell time).
- The ground starts on the omni (pad and low altitude). The directional is pre-pointed upward and takes over automatically as the rocket climbs.
- Manual override over CDC: `AUTO`, `FORCE_OMNI` or `FORCE_DIR`.

### 5.8 Link budget (planning numbers)

27 dBm + 2 dBi + 17 dBi − 3 dB = 43 dB. Free-space path loss at 2.44 GHz is 20·log₁₀(d in km) + 100.2 dB.

| Slant range | Received | D margin (−99) | B margin (~−105) |
|---|---|---|---|
| 10 km | −77 dBm | 22 dB | 28 dB |
| 25 km | −85 dBm | 14 dB | 20 dB |
| 40 km | −89 dBm | 10 dB | 16 dB |
| 60 km | −93 dBm | 6 dB | 12 dB |

Take 1–2 dB off D for 511-byte packets compared with the 31-byte datasheet figure. The FEM's LNA is not counted. Range alone doesn't break the link at any plausible slant range for a 75 kft apogee. Short fades are the expected failure, which is why the design puts its effort into FEC and fast recovery rather than rate scheduling.

## 6. Video

### 6.1 OV5647 (air)

- 1920×1080@30, RAW10 over 2-lane CSI, through the ISP (AE/AWB/demosaic/CCM) to YUV420. Frame buffers are in PSRAM.
- **Recording:** hardware JPEG at 1080p30 (the encoder is rated for 1080p@40). Quality is tuned to about 6–9 MB/s; a configurable JPEG Q keeps it under what the card can sustain.
- **Downlink:** PPA scales to 960×540, which feeds H.264 stream A.
- The camera rails and TCXO come up through GPIO15 before SCCB init. The sensor driver is `esp_cam_sensor` (OV5647 is supported upstream), and capture runs through `esp_video` and `esp_driver_cam`.

### 6.2 Runcam Split 4 and ground VRX (TVP5150, NTSC)

- The TVP5150 outputs 720×480i at 59.94 fields/s as BT.656 with embedded syncs, captured through the P4 DVP/CAM controller (`esp_cam_ctlr_dvp`). HS, VS and FID are available if embedded-sync capture proves unreliable.
- Deinterlacing: bob, or field-weave with motion fallback (to evaluate), producing 640×480 square-pixel frames at 29.97 fps through the PPA.
- **Air:** H.264 stream B at about 250 kbit/s. This stream is not recorded, because the Split 4 records its own.
- **Ground:** single-stream H.264 at a high bitrate (about 4–6 Mbit/s, since USB has plenty of room), sent to UVC #3.

### 6.3 H.264 encoder usage

- Air uses the hardware encoder in **dual-stream mode** (A at 960×540@30 plus B at 640×480@30 is about 24.7 Mpx/s, against a limit of 62 Mpx/s). Baseline profile, CAVLC, CBR rate control at macroblock level with a VBV of about one frame. ROI can lower QP in the centre of the frame.
- **Latency depends on keeping frame sizes flat.** At 750 kbit/s an average P frame is about 3 KB, while a full IDR frame might be 20–30 KB, which is over 100 ms of airtime on its own. The plan:
  1. **Preferred:** periodic intra refresh: a band of intra macroblocks sweeps the frame over about 1 s, using P slices with I macroblocks. *It is not yet known whether `esp_h264` or the hardware exposes per-macroblock type control. This is risk R5.*
  2. **Fallback:** IDR frames every 1–2 s, encoded at a raised QP so each is at most 2–3× a P frame, with the VBV smoothing the rest. The cost is a short quality dip rather than a latency spike.
- SPS/PPS are repeated with every refresh or IDR so the ground can join the stream at any time.

### 6.4 Loss handling on the ground

- A frame is forwarded as soon as it's complete. Recovering a block with losses waits for parity, at most one extra frame period.
- If a frame can't be recovered, the default is **conceal**: generate an all-P-skip frame in its place (trivial to synthesize) and keep forwarding later frames. The picture smears until the next refresh, but motion continues and the UVC frame rate stays constant. The alternative mode, **freeze**, holds until the next refresh or IDR. It's selectable over CDC.

### 6.5 Latency budget (OV5647, glass → USB, clean link)

| Stage | Estimate |
|---|---|
| Exposure and rolling readout (mid-frame) | 17–33 ms |
| ISP, PPA scale | ~5 ms |
| H.264 encode (960×540) | ~8 ms |
| Sending one CBR frame at link rate | up to 33 ms |
| Beacon slot or jitter | ≤ 4 ms |
| Ground reassembly and jitter buffer | ~10 ms |
| USB UVC transfer | ~2 ms |
| **Total** | **~80–95 ms** |
| A loss recovered by FEC | +33 ms → **~115–130 ms** |

Host decode and display are outside the board and typically add 10–30 ms. The goal is **≤ 120 ms glass-to-USB with a clean link**, measured at M4 with an LED and timestamp rig.

## 7. Telemetry and sensors (air)

| Source | Recorded to SD | Downlink (B, 20 Hz) |
|---|---|---|
| LSM6DSV32X accel and gyro | 960 Hz (FIFO, INT1 watermark) | Decimated or averaged |
| SFLP game rotation vector | 120 Hz | Latest quaternion |
| Battery voltage, 5V_PG, ON_BATT | 10 Hz | Yes |
| Temperatures (P4 internal, LR2021, IMU) | 1 Hz | Yes |
| Health, mode, phase, recording, SD stats | On change and at 10 Hz | Yes |
| Encoder and link statistics | 10 Hz | Yes |
| Events (mode changes, phase, resets with reason, errors) | Always | Yes (last N, plus a chunk if needed) |

Timebase: a 64-bit microsecond counter since boot (`esp_timer`), plus `T_launch`. Every record and every video frame carries its capture timestamp, and the ground relays the rocket's timestamps so the host can line up video with telemetry.

## 8. Recording (SD)

- **exFAT** (FatFS with exFAT enabled), on a UHS-I U3/V30 high-endurance card of at least 128 GB. Each boot session gets a directory `S####/`, which survives warm resets.
- **One interleaved log format** (`.eos`), split into segments of about 1 GB:
  ```
  record: u16 magic | u8 type | u8 stream | u32 len | u64 t_us | payload… | u32 crc32
  ```
  Record types: MJPEG frame (OV5647 1080p), H.264 access units (streams A and B, the exact downlink bitstreams), IMU batch, sensors, health, events, and the full TX packet log (~190 kB/s, a copy of what was sent).
- Files are **preallocated**, so FAT allocation never happens in the write path. A writer task drains a PSRAM ring buffer of about 12 MB, which covers SD write stalls of 1 s or more at 9 MB/s. `fsync` runs every second, so power loss costs at most about a second.
- A card that stops responding triggers recovery: power-cycle it through Q1, remount, open a new segment, and log the event.
- **Ground:** optional raw log of received packets if a card is inserted (cheap, useful for analysis).
- Host tool `eos-demux`: `.eos` → `ov5647.mkv` (MJPEG, remuxed without re-encoding), `downlink_A.mp4` and `downlink_B.mp4`, plus `imu.csv`, `telemetry.csv` and `events.csv`.

## 9. Ground USB interface (J2, USB 2.0 HS)

TinyUSB composite device (`esp_tinyusb`):

| Function | Format | Notes |
|---|---|---|
| UVC #1 "EOS OV5647" | H.264 frame-based, 960×540@30 | Pass-through |
| UVC #2 "EOS Runcam" | H.264 frame-based, 640×480@30 | Pass-through |
| UVC #3 "EOS Local Analog" | H.264 frame-based, 640×480@30 | Encoded on the ground |
| CDC ACM "EOS Telemetry" | COBS-framed binary, CRC16 | Telemetry, link stats, commands, configuration |

- UVC uses **bulk** streaming endpoints, which avoids reserving isochronous bandwidth and keeps the endpoint and FIFO budget small. Each video function has one IN endpoint. The P4 DWC2 endpoint and FIFO budget for all four functions is risk R2, prototyped first with dummy streams.
- Resolution and frame rate are fixed, so the descriptors are static.
- CDC messages: `TELEMETRY` (decoded B), `LINK_STATS` (RSSI and SNR per antenna, PER, FEC recovered and failed, active antenna), `CMD_REQUEST` and `CMD_STATUS`, `CONFIG_GET` and `CONFIG_SET`, `LOG`.
- Host library `eosgs` (Python): decoding, CLI, CSV logging, command sending. `ARM` requires typed confirmation, because it can't be undone over RF.

## 10. Software structure

### 10.1 Repository layout

```
firmware/
  ARCHITECTURE.md
  CMakeLists.txt, sdkconfig.defaults, partitions.csv      (ESP-IDF project)
  main/            app_main: board init → role select (NVS) → start role
  components/
    board/         pin map, power sequencing (GPIO15, SPLIT4_EN, SD power), LEDs, ADC, retained_state
    lr20xx/        Semtech lr20xx driver + ESP SPI/IRQ HAL
    link/          superframe scheduler, slot tables, packetizer/reassembler, beacon, uplink, diversity, profiles
    fec/           GF(2^8) Cauchy RS erasure codec           (pure C, host-testable)
    video/         ov5647 capture, tvp5150 driver + DVP capture, deinterlace, ISP/PPA, h264/jpeg wrappers, P-skip synth
    recorder/      ring buffer, .eos writer, segment and preallocation management, card recovery
    telemetry/     LSM6DSV32X driver (FIFO, SFLP), sensor sampling, schema
    control/       mode state machine (SAFE/ARMED), flight detection, flight phase, commands + HMAC
    usb_ground/    TinyUSB descriptors, 3× UVC pumps, CDC protocol
    proto/         shared wire formats (packets, CDC messages, .eos records)   (host-testable)
  test/host/       unit tests for fec, proto, link scheduler and reassembler, control (plain CMake + Unity)
  tools/
    eosgs/         Python ground-station library and CLI
    eos_demux/     log demuxer
    linksim/       software loopback: air pipeline → lossy channel (Gilbert–Elliott bursts) → ground pipeline
```

Role is stored in NVS (`role = air|ground`) and set over the J1 console. One image is built and flashed to both boards. The air role never drives J4 pins.

### 10.2 Tasks and cores

| Core | Task (priority high → low) | Role |
|---|---|---|
| 0 | `radio` (ISR-driven, GPTimer slot clock), `link_tx` / `link_rx`, `fec` | both |
| 1 | camera, ISP and encoder callbacks, `encode_mux` | air |
| 1 | `telemetry` (IMU FIFO drain), `control` | air |
| 1 | `rx_reassembly`, `uvc_pump`×3, `cdc`, `local_analog` | ground |
| 1 | `recorder` (lowest real-time priority; throttles MJPEG Q if the ring passes a high-water mark) | air |

The task watchdog covers every real-time task. A panic leads to a warm reset with `retained_state` kept (§4.3).

### 10.3 PSRAM budget (air, approximate)

| Use | Size |
|---|---|
| ISP 1080p YUV420 frame buffers (×3) | 9.3 MB |
| Scaled and deinterlaced buffers, H.264 reference frames | ~4 MB |
| JPEG output buffers | ~1 MB |
| Recorder ring | 12 MB |
| Link queues and FEC blocks | ~1 MB |
| Margin | ~4 MB |

## 11. Risks (prototype these first)

| # | Risk | How it's retired |
|---|---|---|
| R1 | Sustained FLRC throughput: inter-packet gap, SPI refill of 511-byte packets, time to switch modulation | Two-board PER and throughput test at M2; this sets the real budget |
| R2 | 3× UVC + CDC on P4 DWC2 HS (endpoints, FIFO, bulk UVC on Linux, Windows, macOS) | Dummy-stream composite device at M1 |
| R3 | ISP + JPEG 1080p30 + dual H.264 + 9 MB/s SD at the same time (PSRAM bandwidth, CPU) | Full air pipeline benchmark at M3 |
| R4 | TVP5150 BT.656 interlaced capture through the P4 DVP | Capture test at M1 |
| R5 | Intra refresh support in the H.264 encoder | API and hardware investigation at M3; otherwise the QP-capped IDR fallback |
| R6 | Thermal and current at +27 dBm, ~95% duty, for more than 30 min (FEM, U15 LDO dissipation) | Bench soak with temperature logging at M2 |
| R7 | LR2021 HF PA drive level into the SE2436L for +27 dBm; ANT_SEL logic level and port mapping | Power meter or SA calibration at M2 |
| R8 | Whether LP RAM retention survives brownout | Fault-injection test at M6 |

## 12. Milestones

| M | Content | Exit criteria |
|---|---|---|
| M0 | Bring-up: rails, LED, console, flash, I²C scan (IMU, TVP5150), SD mount and write benchmark, LR2021 SPI, FEM control | Every peripheral responds; SD ≥ 15 MB/s sustained |
| M1 | USB composite with dummy streams (R2); TVP5150 capture (R4); OV5647 capture | Host sees 3 cameras + CDC; analog frames captured |
| M2 | FLRC link: TX/RX, slot scheduler, beacon, PER vs attenuation, throughput (R1), soak (R6), power calibration (R7) | Measured budget at least 1.4 Mbit/s; PER curves recorded |
| M3 | Air pipeline: ISP, JPEG recording, dual H.264, recorder (R3, R5) | 30 min recording without frame drops |
| M4 | End to end: packetizer, FEC, reassembly, UVC passthrough, latency rig | ≤ 120 ms glass-to-USB on a clean link |
| M5 | Control: SAFE/ARMED, commands + HMAC, flight detection, phases, ground diversity, `eosgs`, `eos-demux` | Full pad-procedure dry run |
| M6 | Hardening: resets and fault injection (R8), card-pull recovery, long soak, ground range test (attenuators, then line-of-sight) | Flight readiness review |

`linksim` and the host unit tests are written alongside M2–M4, so FEC, reassembly and concealment can be tested against burst loss without RF.

## 13. Open items

- Default number of minutes from LANDED to beacon-only, or whether to disable it (default 10 min).
- Final Runcam downlink resolution (640×480 vs 480×360) once real encoder quality at 250 kbit/s has been seen.
- Every pin in §2 to be re-checked against the P4 datasheet at M0 and captured in `board_pins.h`.
