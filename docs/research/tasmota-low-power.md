# Adding low-power support to Tasmota on the ESP32-C6

Research date: 2026-11-23. Source reading plus a search of upstream issues,
done in one pass and not double-checked. **Nothing was built or measured.**
Section "Shape of an upstreamable change" is an inferred design.

Source references are to these trees:

* `T/` is arendst/Tasmota, branch `development`, commit `016be63`
  (2026-11-22), version 16.0.0.7.
* `FW/` is the Arduino framework that commit pulls:
  <https://github.com/tasmota/arduino-esp32/releases/download/v3.3.12-3/framework-arduinoespressif32.tar.xz>
* `PLAT/` is the platform package:
  <https://github.com/tasmota/platform-espressif32/releases/download/2026.11.51/platform-espressif32.zip>
* `IDF/` is ESP-IDF v5.5.5.

See [espressif-sleep-and-tasmota.md](espressif-sleep-and-tasmota.md) for
the background this builds on.

## Summary

* **The framework is new enough.** Tasmota development and v16.0.0 build
  against ESP-IDF 5.5.5, which has `uart_wakeup_setup()` and the C6's
  FIFO-threshold wake mode.
* **Nobody has proposed ESP-IDF power management to Tasmota before.**
  There is no recorded acceptance or rejection, and no maintainer statement
  on automatic light sleep.
* **Three things shape the work:**
  1. `CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP` must stay off. IDF
     docs (`IDF/docs/.../sleep_modes.rst:408`): "In Light-sleep mode,
     setting Kconfig option CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP
     will invalidate UART wakeup."
  2. The UART clock is already the crystal on the C6, so no clock change
     is needed.
  3. Tasmota's sleep loop wakes every millisecond, so turning power
     management on in the SDK configuration alone will never produce light
     sleep. The loop itself must change.
* **The known risks are in ESP-IDF 5.5.x, not Tasmota:** ESPHome users
  report a crash and an assert with automatic light sleep on this IDF line.

## Versions

| | Platform | Arduino core | ESP-IDF | Source |
|---|---|---|---|---|
| development | 2026.11.51 | 3.3.12-3 | 5.5.5 | `T/platformio_tasmota32.ini:105`; `FW/tools/esp32-arduino-libs/versions.txt`: "esp-idf: release/v5.5_gcc153 e9beae0f" |
| v16.0.0 (latest release, 2026-10-16) | 2026.09.50 | 3.3.12 | 5.5.5 | release title only: "Platform 2026.09.50 Tasmota Arduino Core 3.3.12 based on IDF 5.5.5" <https://github.com/tasmota/platform-espressif32/releases> |

* `driver/uart_wakeup.h` is present in the C6 libraries and declares
  `uart_wakeup_setup()`.
* `FW/tools/esp32-arduino-libs/esp32c6/sdkconfig`:
  `CONFIG_SOC_UART_WAKEUP_SUPPORT_FIFO_THRESH_MODE=y` (line 342),
  `CONFIG_SOC_UART_FIFO_LEN=128` (line 330),
  `# CONFIG_PM_ENABLE is not set` (line 1653), `CONFIG_FREERTOS_HZ=1000`
  (line 1913).
* `[env:tasmota32c6]` (`T/platformio_tasmota_env32.ini:467-474`) uses the
  prebuilt libraries; it has no `custom_sdkconfig`.

## Upstream history

Searches of arendst/Tasmota issues, pull requests and discussions for
`esp_pm_configure`, `CONFIG_PM_ENABLE`, `tickless`, `automatic light
sleep`, `esp_wifi_set_ps`, `listen interval` and `uart wakeup` returned
nothing. The closest related items:

* PR 12565 (merged 2021): "Add `SetOption127 1` ... to force Wifi in
  no-sleep mode ... Forcing no-sleep solves some Web UI slowness or some
  wifi drops." <https://github.com/arendst/Tasmota/pull/12565>
* PR 23117 (merged 2025-03): "reduces power consumption by enabling WiFi
  sleep." <https://github.com/arendst/Tasmota/pull/23117>
* Discussion 23096: a user reports C3 energy "may be significantly reduced
  (up to -48%)" with modem sleep, then main-loop stalls. Jason2866: "If
  SO127 1 fixes the problem just do this. Honestly there is a very very low
  chance to find the culprit since the wifi stack is closed source."
  <https://github.com/arendst/Tasmota/discussions/23096>
* PR 25111 (merged 2026-10): `HwDump` already prints the power-management
  state. Its framing is a model for an optional feature: "This feature is
  optional and is not meant to be included in regular builds ... Enabled
  with `#define USE_HWDUMP`". <https://github.com/arendst/Tasmota/pull/25111>
* `T/CONTRIBUTING.md` rule 7: "Feature requests or changes that are meant
  to address a very specific/limited use case, especially if at the expense
  of increased code complexity, may be denied, or may be required to be
  redesigned, generalized, or simplified." Rule 4 asks for new
  functionality in its own `.ino` file.

The upstream Arduino core has not shipped power management either. Issue
6563 (open since 2022): "While it is possible to reduce current consumption
with ESP-IDF, this option is not accessible to Arduino users."
<https://github.com/espressif/arduino-esp32/issues/6563>

## What stops the chip sleeping

| What | Where | Effect |
|---|---|---|
| `SleepDelay()` is a loop of `delay(1)` that also polls `Serial.available()` and calls `FUNC_SLEEP_LOOP` drivers | `T/tasmota/tasmota.ino:813-826` | **Blocker.** The task wakes every tick; tickless idle needs at least 2 idle ticks (default 3, `IDF/components/freertos/Kconfig:336-348`) |
| `delay()` is `vTaskDelay()` | `FW/cores/esp32/esp32-hal-misc.c:212-214` | One long `delay()` would allow sleep |
| `Sleep` accepts 0–250 | `T/tasmota/tasmota_support/support_command.ino:1331` | Longest loop period is 250 ms |
| Button and switch polling uses a 10 ms (or 2 ms) timer | `support_button_v4.ino:249-254`, `support_switch_v4.ino:272-274` | **Blocker if a button or switch is configured** |
| 50/100/250/1000 ms slots; MQTT client loop in the 50 ms slot | `tasmota.ino:851-880`, `xdrv_02_9_mqtt.ino:2514` | Periodic wakes |
| One-second RTC ticker | `support_rtc.ino:575` | 1 Hz wake |
| Web server and TCP bridge are served once per loop | `xdrv_01_9_webserver.ino:4783`, `xdrv_41_tcp_bridge.ino:310` | Latency equals the loop period |

## Serial path

* The TCP bridge reads through `TasmotaSerial`, Arduino `HardwareSerial`
  and the IDF UART driver (`xdrv_41_tcp_bridge.ino:112-125`,
  `FW/cores/esp32/esp32-hal-uart.c:1521`).
* It hooks only `FUNC_LOOP`, so the UART is drained once per loop period.
  Its buffer is 255 bytes (`xdrv_41_tcp_bridge.ino:29`).
* The place to add wake setup is `TasmotaSerial::Esp32Begin()`
  (`T/lib/default/TasmotaSerial-3.7.0/src/TasmotaSerial.cpp:180-214`),
  which already calls IDF UART functions directly.
* The clock is already the crystal: "there is an issue when returning from
  light sleep with the C6 and H2: the uart baud rate is not restored
  therefore, uart clock source will set to XTAL for all SoC that support
  it" (`FW/cores/esp32/esp32-hal-uart.c:1499-1503`).
* **Invert:** `TasmotaSerial` has one `invert` flag that inverts receive
  and transmit together. `HardwareSerial` has separate `setRxInvert` and
  `setTxInvert` (`HardwareSerial.h:369-370`), not exposed by
  `TasmotaSerial`. The TCP bridge has no invert option at all.
* **Buffer arithmetic (inferred):** 9600 baud is 960 bytes a second, so
  the 128-byte FIFO fills in about 133 ms and the UART interrupt does not
  run during light sleep. The wake threshold must be well below 128 and
  the loop must drain promptly on wake. `Sleep 250` with no early wake
  would overflow.

## Wi-Fi settings

* On ESP32 every sleep setting collapses to `WiFi.setSleep(true/false)`,
  which is `WIFI_PS_MIN_MODEM`
  (`T/lib/default/WiFiHelper/src/WiFiHelper_ESP32.cpp:159-162`,
  `FW/libraries/WiFi/src/WiFiGeneric.cpp:770-771`). `WIFI_PS_MAX_MODEM`
  is never used and the listen interval is never set.
* `WifiPower` reaches `WiFi.setTxPower()` (`WiFiHelper_ESP32.cpp:238-258`).

## `custom_sdkconfig`

`PLAT/README.md:27-30`: "Adding the option `custom_sdkconfig` in an `[env]`
will compile the Arduino libraries using the sdkconfig settings from the
framework and adds the changes specified in `custom_sdkconfig`." It
triggers a local rebuild of the IDF libraries, cached by a hash of the
options. Tasmota already uses it for several environments.

| Option | Current C6 value | Note |
|---|---|---|
| `CONFIG_PM_ENABLE` | not set | needed |
| `CONFIG_FREERTOS_USE_TICKLESS_IDLE` | absent | needed; "also known as 'automatic light sleep'" |
| `CONFIG_ESP_WIFI_SLP_DEFAULT_MIN_ACTIVE_TIME` | 50 | range 8–60 ms |
| `CONFIG_ESP_WIFI_SLP_DEFAULT_WAIT_BROADCAST_DATA_TIME` | 15 | range 10–30 ms |
| `CONFIG_ESP_PHY_MAC_BB_PD` | absent | needs tickless idle; about 4 KB RAM |
| `CONFIG_PM_POWER_DOWN_PERIPHERAL_IN_LIGHT_SLEEP` | not set | **keep off** |
| `CONFIG_PM_SLP_IRAM_OPT`, `CONFIG_ESP_WIFI_SLP_IRAM_OPT`, `CONFIG_PM_POWER_DOWN_CPU_IN_LIGHT_SLEEP` | already y | |

## Measurements and reports from elsewhere

* Espressif, pure ESP-IDF, C6 station idle: automatic light sleep 0.919 mA
  (DTIM1), 0.368 mA (DTIM3), 0.172 mA (DTIM10).
  <https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32c6/api-guides/low-power-mode/low-power-mode-wifi.html>
  This excludes the crystal and UART clocks kept running in sleep, and
  Tasmota's periodic wakes.
* **No published measurement was found** of a C6 or C3 with Wi-Fi
  associated in automatic light sleep under Arduino, Tasmota or ESPHome,
  nor any report of FIFO-threshold UART wake with Wi-Fi connected.
* ESPHome added a power-management component (PR 12325, merged
  2026-10-12, <https://github.com/esphome/esphome/pull/12325>). Problems
  reported there that apply here:
  * A contributor: "Once esphome moves to IDF 6.x the UART log crash is
    resolved when using sleep without peripheral power down on variants
    with top_PD." That is this project's configuration. No root cause
    found.
  * Issue 21890: an S3 on IDF 5.5.x aborted in `vTaskStepTick`; the
    upstream fix exists only from IDF 6.0.1.
    <https://github.com/esphome/esphome/issues/21890>
  * Issue 23038: a 9600 baud UART on a C3 lost frames under power
    management. <https://github.com/esphome/esphome/issues/23038>
  * A connected USB host blocks light sleep on chips with USB
    Serial/JTAG. Tasmota's `esp32c6` board uses the USB console;
    `esp32c6ser` is the UART-console variant.

## Shape of an upstreamable change (inferred, untested)

1. A new build environment (for example `tasmota32c6-lowpower`) with
   `-DUSE_ESP32_PM` and the `custom_sdkconfig` lines above. Stock binaries
   are untouched.
2. A new driver file that calls `esp_pm_configure()` and adds one runtime
   switch, default off. It holds the chip awake during firmware update,
   access-point mode and web sessions.
3. In `SleepDelay()`, under the define and when enabled, one blocking wait
   (for example `ulTaskNotifyTake()` with a timeout) instead of the
   `delay(1)` loop.
4. In `TasmotaSerial`, an optional method that calls `uart_wakeup_setup()`
   with `UART_WK_MODE_FIFO_THRESH` and `esp_sleep_enable_uart_wakeup()`,
   plus a receive callback that ends step 3's wait early.
5. In the TCP bridge: call step 4's method, add an invert option, and add
   a batch interval and larger buffer.
6. Optionally, in a second change: `WIFI_PS_MAX_MODEM` and a listen
   interval behind the same switch.
7. Documentation.

Features that would not work in such a build: buttons and switches (their
timers prevent sleep), Berry `fast_loop` and other drivers that rely on the
1 ms poll, the USB console while a host is attached, other UARTs without
wake setup, and clock-gated peripherals (I2C, PWM fades, LED strips, ADC).
The web interface and MQTT respond more slowly.

## Not verified

1. Whether automatic light sleep engages at all in a Tasmota C6 build.
2. Any current figure for Tasmota on the C6 with Wi-Fi and UART wake.
3. The ESPHome-reported UART crash and tick assert on IDF 5.5.x, and
   whether they affect the C6.
4. Whether bytes are lost around wake in FIFO-threshold mode.
5. That a build with `CONFIG_PM_ENABLE` compiles and links for the C6.
6. The maintainers' view of such a change; the Tasmota Discord was not
   searched.
7. How the Arduino UART event queue behaves across light sleep.
8. The Espressif table and ESPHome documentation quotes came through a
   summarising fetch, not the raw pages.
