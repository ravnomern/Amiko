# Amiko Control

A mobile-first, dark dashboard for tracking an AIMIKO / Amiko U2 Pro Premium electric scooter.

## What is included

- Scooter overview with editable voltage, battery percentage, odometer and controller mode.
- Ride log with distance, duration and notes.
- Maintenance log with due dates / odometer reminders.
- Fault log for symptoms, checks and resolution notes.
- Local-first storage: entries stay in this browser on this device.
- Installable PWA shell with offline caching.

## Run locally

Open `index.html` in a browser, or serve this folder with any static web server. For PWA installation and service-worker support, use HTTPS or localhost.

## Deploy with GitHub Pages

1. Open **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and `/(root)`, then Save.
4. Open the published URL on Android Chrome and choose **Install app** / **Add to Home screen**.

## Scooter profile defaults

- Model: Amiko U2 Pro Premium
- Battery: LiFePO4, 60 V, 45 Ah
- Motor: 3000 W
- Controller: 100 A (selectable profile: 60 / 80 / 100 A)

These are editable profile details, not a live connection to the scooter. This version does not read the BMS or controller. All readings are entered manually.

**Important voltage note:** the scooter display was reported to show 63.0 V at full charge, while the charger label says 69.35 V. These values appear inconsistent for a 60 V LiFePO4 system. Do not use this app to set charging cutoffs or infer safe voltage limits. Confirm battery series configuration, BMS specifications and charger compatibility with the manufacturer or a qualified technician before changing charging equipment or settings.

## Privacy

The app does not send telemetry to a server. Data is stored in the browser's local storage. Clearing browser data can erase records; export/backup is not included in this starter version.
