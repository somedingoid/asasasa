# Fisch External Assistant — Windows x64

A screen-only, external Fisch desktop assistant. The planned release is a single-file Windows x64 executable built by GitHub Actions; Python is not required on the user's PC.

## Rod UI references inspected

Seven screenshots in this repository were opened and visually inspected:

| Image | What it shows |
|---|---|
| [Screenshot 2026-12-12 132037.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20132037.png) | Red spider/web-themed HUD, used as the approximate Webweaver custom-UI reference. |
| [Screenshot 2026-12-12 143215.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20143215.png) | Standard dark rail, white arrow bar, thin central marker. |
| [Screenshot 2026-12-12 143743.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20143743.png) | Standard rail and off-centre translucent bar/marker state. |
| [Screenshot 2026-12-12 190649.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20190649.png) | Doomsekkar purple/green rail, pumpkins and progress gradient. |
| [Screenshot 2026-12-12 191026.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191026.png) | Doomsekkar shifted bar and marker state. |
| [Screenshot 2026-12-12 191300.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191300.png) | Blade of Glorp lime slider and dark rail. |
| [Screenshot 2026-12-12 191428.png](https://github.com/somedingoid/asasasa/blob/main/Screenshot%202026-12-12%20191428.png) | Lullaby moon/metronome/pastel timing HUD. |

The Webweaver red palette is explicitly approximate. The implementation keeps marker, bar, track and decorative web/spider colors separate and relies on live track geometry and calibration before control.

## Bellona's Waraxe

Bellona's Waraxe uses two copies of the standard reeling UI, not a custom color theme: left panel = left mouse button; right panel = right mouse button. Each panel is tracked independently.

## Build the EXE without Python on your PC

The GitHub-hosted Windows workflow expects the prepared project archive named `FischExternalAssistant_WindowsBuild.zip` to be in this repository's root.

1. Upload `FischExternalAssistant_WindowsBuild.zip` to the repository root using **Add file → Upload files** and commit it.
2. The upload triggers **Build Fisch External Assistant (Windows x64)** automatically.
3. Open the repository's **Actions** tab, select the successful run and download `FischExternalAssistant-Windows-x64`.
4. Extract the artifact and run `FischExternalAssistant.exe`.

The workflow installs Python and dependencies only on GitHub's Windows runner, runs compilation and offline tests, builds the one-file EXE, runs the packaged smoke test and uploads the executable plus SHA-256.

## Important limitations

- This repository currently contains the screenshot references and build instructions. The application source archive must be uploaded before a Windows build can run.
- The executable will be unsigned; SmartScreen may show an unknown-publisher warning.
- Tesseract OCR is an optional separate native install for OCR-based Shake prompts.
- Offline tests do not prove live Fisch compatibility. Use F2 to inspect your actual HUD and verify it before enabling automation.
- The application is external-only: screen capture and standard OS input. No Roblox process attachment, memory reading or injection.
