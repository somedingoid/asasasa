# Fisch External Assistant — Windows x64

This is the user's project repository and visual-reference gallery for a standalone external Fisch desktop assistant. The intended deliverable is a single-file Windows x64 executable; no Python installation is required on the user's PC.

## Rod UI screenshots inspected

All seven screenshots below were opened and visually inspected. They are used as reference evidence for detection and calibration.

| Screenshot | Observed UI |
|---|---|
| [132037](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20132037.png) | Red spider/web-themed HUD, used as approximate Webweaver reference. |
| [143215](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20143215.png) | Standard dark track, white arrow slider and central marker. |
| [143743](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20143743.png) | Standard track with off-centre slider/marker. |
| [190649](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20190649.png) | Doomsekkar purple/green pumpkin rail and progress gradient. |
| [191026](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191026.png) | Doomsekkar shifted bar and marker state. |
| [191300](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191300.png) | Blade of Glorp lime slider on a dark rail. |
| [191428](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191428.png) | Lullaby moon/metronome/pastel timing HUD. |

Webweaver's red palette is a visual estimate rather than a calibrated pixel sample. The application separates control elements (track, slider, marker) from decorative web/spider artwork and requires live geometry validation before actuation.

## Bellona's Waraxe

Bellona uses two independent copies of the ordinary reeling interface, not a special palette: left panel uses left mouse button; right panel uses right mouse button. Each panel must be detected and validated independently.

## Build the EXE without Python on your PC

1. Download `FischExternalAssistant_WindowsBuild.zip` and its `.sha256.txt` checksum from the ChatGPT conversation.
2. In this repository, select **Add file → Upload files**, upload both files into the repository root, and commit them to `main`. The workflow trigger is the ZIP upload.
3. The **Build Fisch External Assistant (Windows x64)** workflow starts automatically and first verifies the archive checksum.
4. Open the **Actions** tab, select the run, and wait for the build, 81 offline tests, and packaged smoke test to succeed.
5. Download the artifact named `FischExternalAssistant-Windows-x64`, extract it, and run `FischExternalAssistant.exe`.

The hosted Windows runner installs Python and pinned dependencies, runs compilation and offline tests, builds the one-file EXE, smoke-tests the frozen executable and uploads the EXE plus SHA-256. Python is not needed on your own computer.

## Input cadence and personal learning

The default reeling policy is event-driven PD/ML, not rapid PWM clicking: hysteresis is 0.58/0.42 and ordinary input-state edges are separated by at least 120 ms. The button stays held continuously between decisions; stop/invalid-vision releases are immediate. PWM is disabled by default.

The editable rod selector supports named profiles and creates a separate neutral profile for other rod names. Generic detection is screen-geometry based; specialized passive detectors are only enabled where reference mechanics and visual evidence exist. F4 records manual gameplay per rod/enchant and the local trainer requires independent-session validation before ML is accepted. Otherwise it falls back to PD.

## Important limitations

- The source/build ZIP must be uploaded to the repository root before the workflow can run.
- The EXE is unsigned; Windows SmartScreen may show an unknown-publisher warning.
- Tesseract OCR is a separate optional native installation for OCR-based Shake prompt recognition.
- Offline tests do not prove live Fisch compatibility. Inspect the F2 preview and desired rod layouts before enabling automation.
- The app uses external screen capture and normal OS-level input only; it does not attach to Roblox, read process memory or inject code.
