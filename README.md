# Fisch External Assistant — Windows x64 build

This repository builds a standalone Windows x64 executable using a GitHub-hosted Windows runner. You do not need Python installed locally.

## Build

The `Build Windows executable` workflow runs automatically when the build workflow is added or updated on `main`. It also supports manual dispatch and version tags (`v*`).

1. Open the repository's **Actions** tab.
2. Select **Build Windows executable**.
3. Open the successful run and download the `FischExternalAssistant-Windows-x64` artifact.
4. Extract the artifact ZIP and run `FischExternalAssistant.exe`.

The source project is stored in `FischExternalAssistant_WindowsBuild.zip` in this repository. The workflow extracts it, installs pinned build dependencies on Windows, runs the offline test suite, builds the one-file application, smoke-tests the executable, calculates a SHA-256 hash, and uploads the EXE plus checksum.

## Important

- The executable is currently unsigned; Windows SmartScreen may show an unknown-publisher warning.
- Tesseract OCR is optional and must be installed separately for OCR-based Shake prompt detection.
- Offline tests do not prove live Roblox UI compatibility. Verify the F2 preview and all desired rod layouts before enabling automation.
- Bellona's Waraxe uses two standard reeling panels: left panel = left mouse button; right panel = right mouse button.
- The project is external-only: screen capture and OS-level input; no Roblox process attachment, memory reading, or injection.

See `BUILD_EXE_WITHOUT_PYTHON.md` inside the source archive for additional details.
