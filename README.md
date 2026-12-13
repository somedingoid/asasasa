# Fisch External Assistant — v6 paired desktop + mobile

This repository contains the project’s visual references and hosted build workflows. The release source archive builds a standalone Windows x64 desktop assistant and an Android observation-only companion.

## Rod UI references

The project separates active control geometry (upper rail, fish marker and movable bar) from the lower progress meter, which is telemetry only. Rod-specific profiles include Bellona's Waraxe (two independently controlled lanes), Webweaver, Blade of Glorp, Doomsekkar, Santa's Wishkeeper, Verdant Oath, Lullaby, Luminescent Oath and Milk Rod. Ambiguous layouts are expected to fail closed; Verdant Oath and Milk Rod remain observation-only pending validated control semantics.

## Build the Windows EXE and Android APK

1. Download the v6 source archive and its SHA-256 file from the ChatGPT conversation.
2. Upload the archive to this repository's root as `FischExternalAssistant.zip`; upload its checksum alongside it as `FischExternalAssistant.zip.sha256.txt`. Commit both to `main`.
3. The **Build Fisch External Assistant (Windows x64)** and **Build Fisch External Assistant Android companion APK** workflows start from that archive.
4. Confirm the Windows workflow has passed its 122 offline tests, compilation and packaged smoke test. Confirm the Android workflow has passed APK ZIP integrity, package metadata and APK signature verification.
5. Download `FischExternalAssistant-Windows-x64` and `FischExternalAssistant-Android-APK-v6` from the respective Actions run artifacts.

The Windows workflow creates a one-file unsigned EXE; Windows SmartScreen may show an unknown-publisher warning. The Android workflow creates a debug-key-signed APK for direct sideloading and testing; it is not a Play Store production-signed release.

## Mobile scope

The Android APK is an offline WebView shell around the same mobile dashboard. It imports desktop Test Debug `summary.json`, `samples.csv` and `timeline.gif` files locally. It is observation-only: it does not capture gameplay, send touch/keyboard input, control the game, train ML models or write settings back to desktop. The PWA version can also be hosted over HTTPS and installed from Android Chrome.

## Controller and safety notes

PD remains the default controller. ML stays opt-in until it has recorded examples and passed independent-session validation. The lower reel progress meter is never used as control geometry. Enter is Shake-only; no Enter presses are sent while waiting. Bellona lanes are independent. Focus guards must keep the macro from stealing focus or moving the user's pointer, and stop must release only inputs owned by the assistant.

## Limitations

- Offline tests do not prove live Fisch compatibility. Review the F2 preview and use Test Debug exports on the actual rod/enchant before enabling automation.
- The eight latest rod recordings are sampled evidence, not an exhaustive frame-by-frame proof for every encounter.
- Tesseract OCR is optional and must be installed separately for OCR-based Shake prompt recognition.
- The mobile companion is not a mobile fishing macro; it is a session review dashboard.
