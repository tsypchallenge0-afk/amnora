# Deployment and demonstration guide

This guide covers firmware setup, calibration, telemetry, and a demonstration workflow. Record only configurations and results that were actually completed.

## Current firmware configuration

| Area | Repository default | Required before deployment |
|---|---|---|
| Controller | PlatformIO ESP32 Arduino target named `ttgo-t-call-v1_4` | Check the board label and revision against its schematic |
| Modem | Integrated SIM800L control pins are assigned for the T-Call V1.4 reference | Confirm the exact V1.4 SIM800L board variant and antenna/SIM setup |
| I2C sensors | GPIO 21/22, shared with the board IP5306 power controller | Check bus voltage, pull-ups, device addresses, wiring length, and capacitance |
| HX711 channels | Disabled (`-1`) | Assign four exposed GPIOs after checking the actual board and harness |
| Buttons and outputs | Disabled (`-1`) except the reserved board LED | Assign SOS, cancel, vibration-driver, and buzzer-driver pins from the real wiring |
| Handle calibration | Both `counts_per_kg` factors are zero | Tare unloaded handles and calibrate each channel independently with known masses |
| Emergency destination | Non-routable placeholder | Copy `firmware/include/secrets.example.h` to ignored `firmware/include/secrets.h`; configure a controlled, consenting recipient locally |

Do not copy GPIO assignments from a different ESP32 board or T-Call revision. Never connect a motor directly to an ESP32 GPIO. The HX711 and load-cell assembly must be mechanically rated and installed so the measured force cannot bypass the cell.

## Firmware bring-up

1. Record the exact controller revision, sensor breakout models, power source, wiring, and GPIO map in the project notes.
2. Inspect the T-Call and sensor breakout documentation. Resolve the shared I2C bus and power requirements before connecting all modules.
3. Set the selected GPIOs in `firmware/include/pins.h`. Keep unavailable channels at `-1`.
4. Set each calibrated load factor and only the task-specific reminder thresholds in `firmware/include/config.h`.
5. Keep real phone numbers and SIM credentials out of public commits. Use a controlled recipient for an authorized SMS demonstration.
6. Build and upload using the `ttgo-t-call-v1_4` PlatformIO environment. Record the build result, board revision, and firmware commit used for the demonstration.
7. Open the serial monitor at 115200 baud. Use `?` for commands, `c` for stable neutral-posture calibration, and `z` with unloaded configured handles for tare.
8. Check that unavailable or uncalibrated channels report `null` rather than plausible-looking measurements. Verify each physical sensor, cue, button, and modem path separately before an integrated demonstration.

From the `firmware/` directory, the equivalent PlatformIO CLI commands are:

```sh
pio run -e ttgo-t-call-v1_4
pio run -e ttgo-t-call-v1_4 -t upload
pio device monitor -b 115200
```

Select the correct serial port when more than one device is connected. Keep the USB cable attached for the engineering serial monitor; it is not a required worker-facing display.

## Serial telemetry

The firmware emits one JSON object approximately every 500 ms. Numeric channels are `null` when invalid or unavailable. The object includes elapsed milliseconds, relative trunk angle, left/right handle estimates and raw counts, ambient temperature and humidity, pulse estimate, posture dwell and alert flags, neutral/tare calibration states, SOS state and attempt count, and per-channel sensor health/calibration flags. `max30102_initialized` means the sensor initialized; a non-null `pulse_bpm` is the separate indicator that the pulse-quality gates currently pass.

The SOS states are `idle`, `cancel_window`, `modem_check`, `submitting`, `retry_wait`, `submitted`, and `failed`. `submitted` means the modem/network returned a submission response; it does not confirm delivery to a handset or a human response. A retry after an ambiguous timeout can produce a duplicate SMS.

## Demonstration flow

Adapt this outline to the hardware that is actually connected. Do not show simulated values as physical measurements.

| Step | Demonstration |
|---|---|
| 1 | Introduce the agricultural-work problem and show the assembled wearable and instrumented handle |
| 2 | Show the controller, sensor placement, and the force path through the load cell |
| 3 | Show live serial telemetry; demonstrate posture calibration and, if connected, an unloaded/known-load channel |
| 4 | Show a local alert or explain the cue using the connected actuator |
| 5 | Demonstrate the SOS cancel window, then a controlled SMS submission if network and recipient are available |
| 6 | State one limitation and the next engineering step |

If a feature is not connected or was not demonstrated, identify it as such in narration and captions. Avoid presenting sensor values as accuracy results without a reference measurement.

## Deployment record to complete

Add the actual board revision and GPIO map, configured sensor inventory, calibration references and factors, build/deployment record, and photographs or a wiring image. Report measured results with their reference instrument, conditions, sample count, and method. Do not invent accuracy, battery life, network coverage, SMS delivery, or user feedback.
