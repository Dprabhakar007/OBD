# OBD ProScan v1.1 — Android scanner for ELM327 Bluetooth adapters

Android app (Kotlin + Jetpack Compose) for the **Super Mini ELM327 V2.1 Bluetooth** OBD-II adapter.
It works on any petrol/diesel car with an OBD-II / EOBD / IOBD port (most cars sold in India since around 2013, and all BS-VI cars).

## What's new in v1.1
- **Turbo boost gauge**: boost = manifold pressure − barometric pressure (kPa, or psi in imperial). It is on the default dashboard.
- **Fuel economy for cars without a MAF sensor** (e.g. Hyundai Venue 1.0 T-GDi): air flow is estimated from MAP, RPM, intake temperature and engine size (the speed-density method). New calculated values for live data, gauges and graphs: Boost, MAF calc, Fuel L/h, km/L, L/100 km.
- **Engine presets** in Settings (Venue 1.0 Turbo = 0.998 L, 85 % efficiency), plus manual engine size and volumetric efficiency.
- **Calibrate with fill-up** on the Trip screen: enter the litres from a full-to-full fill and the app tunes efficiency to your car.
- Default dashboard: RPM, Speed, Coolant, Boost, km/L, ECU voltage (tap ⟳ on the dashboard to load it).

## Features

| Area | What it does |
|---|---|
| Connection | Lists paired adapters, scans for new ones, tries 3 Bluetooth socket methods (needed for cheap clones), auto-detects the protocol (CAN, KWP2000, ISO 9141, J1850), shows battery voltage |
| Diagnose | Reads stored, pending and permanent trouble codes with descriptions and priority, clears codes (asks to confirm first), searches the web for fixes |
| Freeze frame | Engine conditions recorded when the fault was logged |
| I/M readiness | Emission monitors (catalyst, O2, EVAP, EGR, misfire…), check-engine light status, PUC "ready / not ready" verdict, distance/time since codes were cleared |
| Dashboard | 6 round gauges you can change by tapping them (RPM, speed, coolant, load, throttle, voltage by default) |
| Live data | Every PID the ECU supports (109 parameters defined), filtered by category |
| Graphs | Up to 6 live charts with min/avg/max |
| O2 sensors | Narrow-band and wide-band lambda sensors and fuel trims |
| Mode 06 | On-board self-test results with pass/fail limits (CAN cars) |
| Vehicle info | VIN with decoding (maker, region, model year; includes Indian makers like Maruti, Tata, Mahindra, Hyundai, Honda, Toyota), calibration IDs, CVN, ECU name, OBD standard, fuel type |
| Performance | 0-60, 0-100, 60-100 km/h timers and 100-0 braking (mph when imperial units are on) |
| Trip & fuel | Live L/100 km and km/L, fuel used, trip cost in ₹ (uses the fuel-rate PID, or MAF plus your fuel type) |
| Data logger | Records chosen PIDs to CSV for Excel; share or delete logs |
| Health report | Full scan saved as an HTML report you can share on WhatsApp or e-mail, or print to PDF |
| Code library | Offline search of about 380 common generic codes; other codes get a system description |
| Terminal | Send raw AT / OBD commands, with quick buttons |
| Demo mode | Built-in car simulator, so every screen can be tried without a car |
| Settings | Metric/imperial, protocol, timeout, fast polling, keep screen on, fuel type and price |

### Limits of a generic ELM327 (no app can get past these)
ABS, airbag (SRS), body/BCM, TPMS, key programming, service-light resets, DPF regeneration and other two-way tests use each manufacturer's own protocols. Full AnyScan/professional tools add those per brand. This app reads the standard emissions/engine data that every OBD-II car must provide. Some **V2.1 clones** have buggy firmware and may not support every command; a v1.5 PIC18F25K80 adapter is more reliable.

## Get the APK (no Android Studio needed)
1. Create a **private** GitHub repository (for example `OBDProScan`) and upload the contents of this folder, keeping the `.github` folder.
2. Open the **Actions** tab, and the **Build APK** workflow runs on its own (or click *Run workflow*).
3. After about 5 minutes, open the finished run, then download **OBDProScan-v1.1-debug** under *Artifacts*. Unzip it to get `app-debug.apk`.
4. Copy the APK to the phone, open it and allow "Install unknown apps".

Or with Android Studio: *File → Open* this folder, then *Run*.

## Using it
1. Plug the adapter into the OBD port (usually under the dashboard, to the right of the steering column).
2. Turn the ignition ON (or start the engine).
3. In Android Bluetooth settings, pair **OBDII** using PIN **1234** (or 0000 / 6789).
4. Open the app, allow *Nearby devices*, tap **Connect**, then choose the adapter.
5. The first connection can take up to 15 s while the protocol is detected.

Clear codes only with the engine OFF and the ignition ON, and only after the fault is fixed. Clearing also resets readiness monitors.

## Project layout
```
app/src/main/java/com/obdproscan/
  core/   Protocol engine, pure Kotlin (PID formulas, parser, DTC library, VIN decoder, simulator)
  bt/     Bluetooth SPP transport
  data/   Connection manager, polling, logging, trip computer, settings, reports
  ui/     Compose screens
```
