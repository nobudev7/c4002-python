# c4002-python

[![PyPI version](https://img.shields.io/pypi/v/c4002-python.svg)](https://pypi.org/project/c4002-python/)
[![Test & Lint](https://github.com/nobudev7/c4002-python/actions/workflows/test.yml/badge.svg)](https://github.com/nobudev7/c4002-python/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

[🇺🇸 English](README.md) | [🇯🇵 日本語](README.ja.md)

Python driver and CLI tools for the **DFRobot C4002 (SEN0691) 24GHz mmWave Human Presence Detection Module**.

Provides robust UART packet framing, real-time telemetry decoding (static presence, motion distance, speed, direction, ambient light), automated room background noise calibration, and optional digital OUT pin monitoring on Raspberry Pi and other Linux systems.

---

> [!IMPORTANT]
> **Disclaimer**: This is an independent open-source library. It is not affiliated with, maintained by, or endorsed by DFRobot. All product names, logos, and brands are property of their respective owners.
>
> DFRobot's official repository ([`DFRobot/DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002)) also includes Raspberry Pi Python code under `python/raspberrypi/`. We continue to keep and maintain `c4002-python` as a separate library because its packaging, portability, and API better fit our needs — see [Why `c4002-python`?](#why-c4002-python) below for a detailed comparison.

---

![DFRobot C4002 mmWave Sensor](docs/images/c4002_sensor.jpeg)

## Features

* **Complete Telemetry Decoding**: Parses 32-byte binary notification frames from the C4002 sensor.
  * **Static Presence**: Detects stationary humans (breathing, sitting) with distance (m) and signal energy (0–100).
  * **Motion Tracking**: Measures distance (m), speed (m/s), signal energy (0–100), and direction (Approaching / Away).
  * **Ambient Light**: Decodes onboard light sensor intensity (Lux).
  * **Gate Bitmasks & Hold Timers**: Reports active distance gates and presence disappearance countdown.
* **Auto Environmental Calibration**: Built-in routine to sample room reflections and store the background noise floor, preventing false triggers.
* **Reliable Checksum Verification**: Validates 16-bit packet checksums to reject corrupted data.
* **Hardware Agnostic**: Tested on Raspberry Pi Zero W, but works with any Raspberry Pi and standard USB-to-UART TTL serial converter on Linux, macOS, or Windows.
* **Optional GPIO Monitoring**: Support for the module's digital OUT pin via `RPi.GPIO` (falls back gracefully if GPIO is unavailable).

---

## Hardware Wiring

The C4002 operates at **3.6V – 5.5V** with **3.3V TTL UART logic**. It can be powered directly from the Raspberry Pi 5V power rail.

<!-- ![Raspberry Pi Wiring Diagram](docs/images/wiring_diagram.png) -->
```
  Raspberry Pi GPIO Header                  DFRobot C4002
 ┌─────────────────────────┐               ┌─────────────┐
 │ Pin 2  [5V]             ├───────────────┤ VIN         │
 │ Pin 6  [GND]            ├───────────────┤ GND         │
 │ Pin 8  [GPIO 14 / TXD]  ├───────────────┤ RX          │
 │ Pin 10 [GPIO 15 / RXD]  ├───────────────┤ TX          │
 │ Pin 11 [GPIO 17]        ├───────────────┤ OUT (opt)   │
 └─────────────────────────┘               └─────────────┘
```

### Pinout Table (Raspberry Pi 40-Pin Header)

| C4002 Pin | Raspberry Pi Pin | Header Pin # | Description |
| :--- | :--- | :--- | :--- |
| **VIN** | 5V Power | Pin 2 or 4 | Power supply (3.6V – 5.5V) |
| **GND** | Ground | Pin 6, 9, or 14 | Common ground |
| **TX** | GPIO 15 (RXD0) | Pin 10 | Sensor TX $\rightarrow$ Pi RXD |
| **RX** | GPIO 14 (TXD0) | Pin 8 | Sensor RX $\leftarrow$ Pi TXD |
| **OUT** *(Optional)* | GPIO 17 | Pin 11 | Digital presence indicator (HIGH = presence) |


### Raspberry Pi Serial Port Setup

Ensure the hardware UART is enabled and the serial login console is disabled:

1. Run `sudo raspi-config`
2. Navigate to **Interface Options** $\rightarrow$ **Serial Port**
3. "Would you like a login shell to be accessible over serial?" $\rightarrow$ Select **No**
4. "Would you like the serial port hardware to be enabled?" $\rightarrow$ Select **Yes**
5. Reboot the Raspberry Pi: `sudo reboot`

The primary serial port will be accessible at `/dev/serial0`.

---

## Installation

### Install via pip (Recommended)

Install the latest release from [PyPI](https://pypi.org/project/c4002-python/):

```bash
# Standard installation
pip install c4002-python

# With optional Raspberry Pi GPIO support
pip install "c4002-python[gpio]"
```

### Install from GitHub

To install the latest development version directly from GitHub:

```bash
# Standard installation
pip install git+https://github.com/nobudev7/c4002-python.git

# With optional Raspberry Pi GPIO support
pip install "c4002-python[gpio] @ git+https://github.com/nobudev7/c4002-python.git"
```

### From Source (For Local Development)

```bash
git clone https://github.com/nobudev7/c4002-python.git
cd c4002-python
pip install -e .
```

To include optional Raspberry Pi GPIO support:

```bash
pip install -e ".[gpio]"
```

---

## Quick Start

```python
import time
from c4002 import C4002Sensor, TargetState

# Initialize sensor on default serial port and optional GPIO 17
sensor = C4002Sensor(port="/dev/serial0", baudrate=115200, out_pin=17)
sensor.connect()

try:
    while True:
        data = sensor.read_packet()
        if data and not getattr(data, "is_calibrating", False):
            print(f"State: {data.target_state_name} | Light: {data.ambient_light_lux} Lux")
            if data.presence_detected:
                print(f"  Presence: {data.presence_distance_m} m (Energy: {data.presence_energy}/100)")
                if data.target_state == TargetState.MOTION:
                    print(f"  Motion: {data.motion_distance_m} m at {data.motion_speed_m_s} m/s ({data.motion_direction_name})")
        time.sleep(0.5)
except KeyboardInterrupt:
    sensor.close()
```

Using as a context manager:

```python
with C4002Sensor(port="/dev/serial0") as sensor:
    data = sensor.read_packet()
    if data:
        print("Presence:", data.presence_detected)
```

---

## Onboard LED Control (Dark / Stealth Mode)

The C4002 module includes two onboard LEDs:
* **Blue RUN LED**: Operation / power indicator (blinks or stays solid blue).
* **OUT LED**: Detection indicator (lights up when presence/motion is detected).

You can control or completely disable both LEDs via software over UART:

```python
from c4002 import C4002Sensor, LedMode

with C4002Sensor(port="/dev/serial0") as sensor:
    # Turn off both LEDs (stealth/bedroom mode)
    sensor.turn_off_leds()

    # Or control each LED individually:
    sensor.set_run_led(False)       # Turn off blue RUN LED
    sensor.set_out_led(False)       # Turn off detection OUT LED
    sensor.set_run_led(True)        # Turn blue RUN LED back on
    sensor.set_led(run_led=LedMode.OFF, out_led=LedMode.OFF)
```

In the example scripts, pass the `--led-off` flag:

```bash
python3 examples/basic_monitor.py --led-off
python3 examples/minute_aggregator.py --led-off
```

> [!NOTE]
> Like sensor detection thresholds, the LED state is stored in volatile memory on the radar module. When the sensor is power-cycled (power disconnected or Raspberry Pi rebooted), the module reverts to its hardware default (RUN LED ON). Call `turn_off_leds()` on startup in your script or daemon to ensure it stays dark.

---

## Environmental Background Noise Calibration


Because 24GHz radar waves detect micro-movements, reflective objects (metal furniture, fans, moving curtains) can cause false presence triggers in an empty room. 

The sensor features built-in automatic background noise calibration:

```bash
python3 examples/auto_calibrate.py
```

1. Run the script.
2. Step out of the room within 10 seconds.
3. Keep the room empty for 30 seconds while the sensor samples static background reflections and stores dynamic noise thresholds.

---

## 1-Minute Time-Series Logging (Aggregation)

To log presence data into a CSV file for charting without missing transient movements (e.g., someone walking through the room for 10 seconds):

```bash
python3 examples/minute_aggregator.py --output presence_1min_timeseries.csv
```

* Samples sensor telemetry continuously at 1 Hz and aggregates into 1-minute rows.
* Generates metrics ideal for charting:
  * `occupancy_pct`: Occupancy percentage (`0.0% – 100.0%`) during the minute.
  * `avg_distance_m`: Mean presence distance (calculated only when presence is active).
  * `max_motion_energy`: Peak movement energy (`0 – 100`) recorded in that window.
  * `avg_light_lux`: Mean ambient light level.

---

## Telemetry Data Reference

`sensor.read_packet()` returns a `TelemetryData` object with the following attributes:

| Attribute | Type | Unit / Range | Description |
| :--- | :--- | :--- | :--- |
| `target_state` | `TargetState` | Enum (`0`, `1`, `2`) | `NO_TARGET`, `STATIC_PRESENCE`, or `MOTION` |
| `target_state_name` | `str` | String | Human-readable state name |
| `presence_detected` | `bool` | `True` / `False` | `True` if state is presence or motion |
| `ambient_light_lux` | `float` | Lux (0.0 – 6553.5) | Onboard ambient light intensity (note: 0.0–6553.5 is the Python/protocol value range, not the sensor's physical sensitivity range of ~0–50 Lux) |
| `presence_distance_m` | `float` | Meters | Distance to static presence target |
| `presence_energy` | `int` | `0` – `100` | Reflected signal energy of static target |
| `presence_countdown_s` | `int` | Seconds | Delay countdown before presence clears |
| `motion_distance_m` | `float` | Meters | Distance to moving target |
| `motion_speed_m_s` | `float` | m/s | Radial speed of moving target |
| `motion_energy` | `int` | `0` – `100` | Reflected signal energy of motion target |
| `motion_direction` | `MotionDirection` | Enum (`0`, `1`, `2`) | `AWAY`, `NO_DIRECTION`, or `APPROACHING` |
| `gate_bitmask` | `int` | Bitmask | Bit flags representing active distance gates |

---

## Running Unit Tests

Unit tests run without physical hardware using recorded raw telemetry packets:

```bash
# Using standard Python unittest
PYTHONPATH=src python3 -m unittest discover -s tests -p "test_*.py"

# Or using pytest (if installed)
PYTHONPATH=src pytest -v tests/
```

---

## Why `c4002-python`?

DFRobot's official [`DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002) repository focuses primarily on Arduino/C++ and also provides a standalone Raspberry Pi Python script under `python/raspberrypi/`. While the official repository covers a wider set of low-level configuration commands, `c4002-python` remains a separate, actively maintained library focused on repeatable Python 3 deployments: standard PyPI/`pip` packaging, configurable serial ports, optional `RPi.GPIO`, reliable blocking UART framing, typed dataclasses, and CI-verified unit tests.

### Side-by-Side Comparison

| Dimension | `c4002-python` (`v0.2.0`) | `DFRobot/DFRobot_C4002` (`v1.0.1`, `python/raspberrypi/`) | Preferable / Notes |
| :--- | :--- | :--- | :--- |
| **Distribution & Packaging** | Published on **PyPI** (`pip install c4002-python`); `pyproject.toml` (`hatchling`), optional `[gpio]` & `[dev]` extras | Not on PyPI; no `pyproject.toml`, `setup.py`, or `requirements.txt` (manual file copy + `sys.path.append`) | `c4002-python` — standard `pip` / venv workflow |
| **Transport Support** | UART (configurable `port`, default `/dev/serial0`) + optional digital `OUT` pin *(no I2C; hardware is UART + OUT only)* | UART (hardcoded `/dev/ttyAMA0`) + optional digital `OUT` pin (`OUT_PIN_MODE1/2/3`) *(no I2C)* | `c4002-python` for port flexibility; `DFRobot_C4002` for `OUT` pin mode helpers |
| **Hardware Support**[^1] | Raspberry Pi Zero W / 3 / 4 / 5, USB-to-UART TTL adapters | Raspberry Pi 3 marked "Work Well"; Pi 2 & Pi 4 marked "Untested" | `c4002-python` — broader hardware compatibility |
| **Operating System**[^2] | Linux, macOS, Windows (via USB-UART; `RPi.GPIO` optional) | Raspberry Pi OS with `RPi.GPIO` installed | `c4002-python` — cross-platform & CI-friendly |
| **Python Version**[^3] | Python 3.8, 3.9, 3.10, 3.11, 3.12 (CI-tested, type-annotated) | Python 2 marked "Work Well"; Python 3 marked "Untested" | `c4002-python` — verified modern Python 3 support |
| **UART Framing & Resync** | Sliding byte-by-byte header sync (`FA F5 AA A5`), length bounds (`14..128`), 16-bit LE checksum | Fixed 8-byte chunk reads (`read_reg(0, 8)`), no byte-by-byte resync | `c4002-python` — resilient to stream offsets |
| **CPU & I/O Efficiency** | Blocking `pyserial` `read()` with configurable `timeout` (near-0% idle CPU) | Tight 0.1 s polling loop on `inWaiting()` without sleep | `c4002-python` — avoids idle CPU spin on Pi Zero / edge devices |
| **API & Resource Lifecycle** | Typed `@dataclass` snapshots (`TelemetryData`, `CalibrationStatus`), `IntEnum`, context manager (`with`), `close()` + `GPIO.cleanup()`, offline `parse_packet()` | Stateful `ctypes.Structure` + class-level `_detect_result`, multiple getter calls per packet, no `close()` or context manager | `c4002-python` — ergonomic, instance-isolated Python API |
| **Protocol Command Coverage** | 14 public methods (telemetry, calibration, report period, detect range, disappear delay, LED controls) | 29 public methods (full command set including `factory_reset`, `restart`, `set_baudrate`, gate thresholds, sensitivity groups, and config read-back getters) | `DFRobot_C4002` — broader low-level command surface |
| **Write Verification** | Fire-and-forget writes (`_send_frame()` returns `None`) | Reads response packet and returns `True`/`False` | `DFRobot_C4002` — checks write acknowledgments *(subject to streaming notification races)* |
| **Tests, Linting & CI** | Offline unit tests (captured 32-byte real packet), Ruff lint, GitHub Actions matrix (3.8–3.12) | No unit tests, linter, or CI workflows | `c4002-python` — automated regression safety |
| **Examples & Docs** | 3 `argparse` scripts (`basic_monitor.py`, `auto_calibrate.py`, `minute_aggregator.py`), EN + JA READMEs | 5 Arduino-style `setup()`/`loop()` demos, EN + CN READMEs under `python/raspberrypi/` | `c4002-python` for CLI flags & aggregation; `DFRobot_C4002` for extra config demos |
| **License** | MIT | MIT | Comparable |

[^1]: `DFRobot_C4002.__init__(self, baud)` hardcodes `/dev/ttyAMA0` with no `port` parameter. On default Bluetooth-enabled Raspberry Pi Zero W, Pi 3, and Pi 4 setups, `/dev/ttyAMA0` is assigned to Bluetooth while the GPIO UART is `/dev/serial0` (`/dev/ttyS0`). USB-to-UART paths (`/dev/ttyUSB0`, `/dev/cu.*`, `COM*`) are also unreachable without editing the source.
[^2]: `DFRobot_C4002.py` imports `RPi.GPIO` unconditionally at the top of the module, which raises an import or runtime error on macOS, Windows, x86 Linux, CI runners, and Raspberry Pi 5 (without an `rpi-lgpio` shim) — even when the digital `OUT` pin is unused (`outpin=255`).
[^3]: The compatibility table in `DFRobot/DFRobot_C4002/python/raspberrypi/README.md` explicitly lists Python 2 as "Work Well" and Python 3 as "Untested" (and no type hints are present).

*For additional technical notes from an AI-assisted review of the official Python implementation, see [Notes on Potential Issues Observed in DFRobot C4002 (AI-Assisted Code Review)](#notes-on-potential-issues-observed-in-dfrobot-c4002-ai-assisted-code-review) at the end of this document.*

---

## Future Improvements

While `c4002-python` covers our day-to-day monitoring and calibration workflows, several areas are planned for future releases:

* **Expanded protocol coverage**: Expose methods for the remaining `CMD_*` constants already defined in `src/c4002/constants.py` (such as `factory_reset`, `restart`, `get_version`, `set_light_threshold`, `config_out_mode`, distance gate configuration/thresholds, resolution mode, and configuration read-back getters).
* **Optional write ACK verification**: Support waiting for and validating `FRAME_TYPE_WRITE_RESPOND` packets on configuration writes, and raise explicitly if a write is attempted while disconnected.
* **Modern `pyserial` buffer API**: Replace deprecated `ser.flushInput()` calls in `connect()` and `_send_frame()` with `ser.reset_input_buffer()`.
* **Cumulative packet read timeout**: Enforce `self.timeout` across the entire `read_packet()` call rather than only during 4-byte header synchronization.
* **Range parameter validation**: Validate `closest_cm <= farthest_cm` in `set_detect_range()`.
* **Installed CLI entry points**: Add `[project.scripts]` entries in `pyproject.toml` so monitor, calibration, and aggregator utilities are directly runnable after `pip install c4002-python`.
* **Broader unit test coverage**: Extend tests to cover `read_packet()` stream resynchronization/timeout handling and all write commands (beyond LED controls).

---

## References & Documentation

* [DFRobot C4002 Product Wiki (SEN0691)](https://wiki.dfrobot.com/sen0691)
* [DFRobot Official C4002 Repository (Arduino & Raspberry Pi)](https://github.com/DFRobot/DFRobot_C4002)

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Notes on Potential Issues Observed in DFRobot C4002 (AI-Assisted Code Review)

> [!NOTE]
> The notes below are neutral observations from an **AI-assisted static code review** of [`DFRobot/DFRobot_C4002`](https://github.com/DFRobot/DFRobot_C4002) (`python/raspberrypi/DFRobot_C4002.py`, as of **`v1.0.1`**, December 2026), cross-checked against its C++ reference (`src/DFRobot_C4002.cpp`). They are documented solely for transparency and reference — upstream behavior may have changed in later commits or releases, and no warranty is made regarding their current status.

* **Sensitivity group byte encoding (`set_sensitivity`, line 784)**: Encodes `sensitivity >> 8 & 0xFF` for threshold group constants (`0`–`3`), which evaluates to `0x00` regardless of the selected group (unlike `src/DFRobot_C4002.cpp`, which sends `(uint8_t)sensitivity`).
* **Light threshold scaling (`get_light_thresh`, line 827)**: Returns the raw 16-bit integer directly without multiplying by `0.1`, whereas `set_light_thresh()` multiplies by `10` and C++ `getLightThresh()` scales by `0.1`.
* **Version string length (`get_version_info`, lines 670–671)**: Iterates over `data_len` rather than `data_len - 4` (which is used in C++ `getVersioninfo()`), which can append 4 trailing bytes (such as checksum/padding bytes) to the returned version string.
* **`ConfigParams` LED attribute name mismatch (`ConfigParams` line 77 vs `get_all_config_params` line 892)**: The `ctypes.Structure` defines `cur_led_status`, while `get_all_config_params()` assigns `params.cur_led_state`, leaving the `cur_led_status` struct field at its zero default.
* **Framing alignment and short reads (`recv_pack`, lines 1106–1113)**: Reads fixed 8-byte chunks without sliding byte-by-byte to locate `FA F5 AA A5`; a 1-byte stream offset prevents frame alignment, partial `<8`-byte reads can trigger an `IndexError`, and `packlen < 8` is not guarded before computing `packlen - 8`.
* **Busy-wait polling (`read_reg`, lines 1175–1183)**: Polls `ser.inWaiting()` in a tight 0.1 s `while` loop without sleeping, which can drive high CPU usage during idle waits on low-power boards such as Raspberry Pi Zero W.
* **Shared class-level state (lines 176–180)**: `_detect_result = DetectResultStruct()` is defined on the class rather than per instance, meaning multiple `DFRobot_C4002` instances in the same process share telemetry state.
* **Minor observations**: `set_gate_thresh()` (line 476) assigns an unused local variable `gate_indux = 0x04` and compares integers with `is` (lines 364, 472); `examples/get_all_results/get_all_results.py` (line 117) checks `if c4002.set_target_disappear_delay:` without invoking the method; and `check_sum()` (line 1160) omits `& 0xFFFF` (inconsistent with `get_check_sum()`, though benign for short frames).
