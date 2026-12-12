# Fisch External Assistant — Windows x64 build

This repository is being prepared to produce a standalone Windows x64 executable on a GitHub-hosted Windows runner. You do not need Python installed locally.

## Current repository status

The repository currently contains this setup note only. The full source project and Windows build workflow have **not yet been uploaded here**, so there is not an EXE or a successful Actions artifact available from this repository yet.

The prepared source package is available in the accompanying ChatGPT conversation as `FischExternalAssistant_WindowsBuild.zip`. Upload/extract that package into this repository (preserving its folder structure), including `.github/workflows/build-windows.yml`, then commit the files. The workflow will install pinned build dependencies on a Windows runner, run the offline tests, build the one-file application, smoke-test it, calculate a SHA-256 hash, and upload the EXE plus checksum as a GitHub Actions artifact.

## After the source is uploaded

1. Open the repository's **Actions** tab.
2. Select **Build Windows executable** and run it, or push a version tag beginning with `v`.
3. Open the successful run and download `FischExternalAssistant-Windows-x64`.
4. Extract the artifact ZIP and run `FischExternalAssistant.exe`.

## Important

- The executable will be unsigned; Windows SmartScreen may show an unknown-publisher warning.
- Tesseract OCR is optional and must be installed separately for OCR-based Shake prompt detection.
- Offline tests do not prove live Roblox UI compatibility. Verify the F2 preview and desired rod layouts before enabling automation.
- Bellona's Waraxe uses two standard reeling panels: left panel = left mouse button; right panel = right mouse button.
- The project is external-only: screen capture and OS-level input; no Roblox process attachment, memory reading, or injection.
