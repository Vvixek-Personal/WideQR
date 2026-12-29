<!-- GLOW-LABS-README-HERO:START -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&section=header&color=0%3A0F172A%2C100%3A2563EB&text=WideQR&fontSize=54&fontColor=FFFFFF&fontAlignY=36&desc=Real%20camera%20hardware.%20Fast%20QR%20scanning.&descAlignY=60&animation=fadeIn" alt="WideQR banner" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/WideQR"><img src="https://img.shields.io/github/stars/Vvixek-Personal/WideQR?style=for-the-badge&logo=github&label=stars" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/github/commit-activity/t/Vvixek-Personal/WideQR?style=for-the-badge&logo=git&label=commit%20activity" alt="Commit activity" />
  <img src="https://img.shields.io/github/forks/Vvixek-Personal/WideQR?style=for-the-badge&logo=github&label=forks" alt="Forks" />
  <img src="https://img.shields.io/github/issues/Vvixek-Personal/WideQR?style=for-the-badge&logo=github&label=issues" alt="Open issues" />
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/WideQR/main?style=for-the-badge&logo=github&label=last%20commit" alt="Last commit" />
  <img src="https://img.shields.io/github/contributors/Vvixek-Personal/WideQR?style=for-the-badge&logo=github&label=contributors" alt="Contributors" />
  <img src="https://img.shields.io/github/repo-size/Vvixek-Personal/WideQR?style=for-the-badge&label=repository%20size" alt="Repository size" />
  <img src="https://img.shields.io/github/languages/top/Vvixek-Personal/WideQR?style=for-the-badge&label=primary%20language" alt="Primary language" />
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/WideQR"><img src="https://img.shields.io/badge/EXPLORE-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Explore repository" /></a>
  <a href="https://github.com/Vvixek-Personal/WideQR/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>
  <a href="https://github.com/Vvixek-Personal/WideQR/releases"><img src="https://img.shields.io/badge/VIEW-RELEASES-238636?style=for-the-badge&logo=github&logoColor=white" alt="View releases" /></a>
</p>
<p align="center"><strong>Vivek Singh · Glow Labs</strong> &nbsp; <img src="https://img.shields.io/badge/DOCS-26%20DEC%202026-64748B?style=flat-square" alt="Documentation refreshed 26 December 2026" /></p>
<!-- GLOW-LABS-README-HERO:END -->

<div align="center">

# WideQR

### A QR scanner that checks the actual camera hardware behind the lens.

A native Android scanner focused on physical ultra-wide camera discovery, efficient QR decoding and clear scan results.

<br/>

<img src="https://img.shields.io/badge/ANDROID-NATIVE-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
<img src="https://img.shields.io/badge/KOTLIN-ANDROID-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/CAMERA2-HARDWARE-59666C?style=for-the-badge" alt="Camera2" />
<img src="https://img.shields.io/badge/ML_KIT-QR_SCANNING-4285F4?style=for-the-badge" alt="ML Kit" />

<br/><br/>

<a href="https://github.com/Vvixek-Personal/WideQR"><img src="https://img.shields.io/badge/VIEW-REPOSITORY-161B22?style=for-the-badge&logo=github&logoColor=white" alt="View repository" /></a>
<a href="https://github.com/Vvixek-Personal/WideQR/issues"><img src="https://img.shields.io/badge/REPORT-AN_ISSUE-E5322D?style=for-the-badge" alt="Report an issue" /></a>

<br/><br/>

**Created by Vivek Singh · Glow Labs**

</div>

---

## Overview

WideQR is a native Android QR scanner built with Kotlin and Jetpack Compose. Its distinguishing part is the camera inspection layer: it queries Android Camera2 characteristics, examines logical multi-camera devices and checks available physical camera IDs instead of assuming that a software zoom setting is a real ultra-wide lens.

The app reports what the device exposes through Android's public camera APIs. Hardware behavior and the availability of an ultra-wide physical camera vary by manufacturer and device.

## Current feature set

- **Camera discovery:** inspect public camera IDs and physical sub-cameras exposed by logical multi-camera devices.
- **Ultra-wide verification:** evaluate camera characteristics such as focal length, sensor dimensions and hardware information before choosing a lens.
- **Live QR scanning:** decode QR codes from the camera feed using ML Kit.
- **Gallery scanning:** submit an image from the device to the QR decoder.
- **UPI parsing:** recognize UPI payment payloads and surface fields such as payee, amount, currency and note.
- **Link inspection:** inspect scanned links before opening them.
- **Safer link opening:** only allow HTTP and HTTPS web links through the browser chooser; unsupported schemes are blocked by the safe-link handler.
- **Camera diagnostics:** show the camera inspection report and the access/verification state.

## How the ultra-wide check works

1. The app queries Android's CameraManager for the device's camera IDs.
2. It inspects the camera characteristics available through Camera2.
3. For logical multi-camera devices, it examines the physical camera IDs exposed by the logical camera.
4. It compares the reported optical characteristics and evaluates candidate cameras.
5. It selects a suitable preview and analysis size for the chosen camera when scanning.

A device that does not expose its physical ultra-wide lens through Android's camera APIs may not be selectable by this app. WideQR does not turn a regular camera into a true ultra-wide lens through digital zoom.

## Technology

| Area | Technology |
| --- | --- |
| Language | Kotlin |
| UI | Jetpack Compose and Material 3 |
| Camera hardware | Android Camera2 |
| QR decoding | Google ML Kit Barcode Scanning |
| Async work | Kotlin Coroutines and Flow |
| Preferences | DataStore |
| Navigation | Navigation Compose |
| Tests | JUnit, Robolectric, Compose UI and Android instrumentation |

## Requirements

- Android Studio and Android SDK Platform 36.
- JDK 17 or a compatible newer Android Studio JDK.
- Android 7.0 (API 24) or newer.
- A device with a back camera for live scanning.
- A physical ultra-wide camera exposed to Android Camera2 for the dedicated ultra-wide path.

The project declares minimum SDK 24 and target SDK 36.

## Build and test

~~~bash
git clone https://github.com/Vvixek-Personal/WideQR.git
cd WideQR
./gradlew assembleDebug
~~~

On Windows, use:

~~~bat
gradlew.bat assembleDebug
~~~

Run local unit tests with:

~~~bash
./gradlew testDebugUnitTest
~~~

The debug APK is normally generated under <code>app/build/outputs/apk/debug/</code>.

## Permissions and privacy

WideQR requests camera permission for live scanning. The manifest also declares network access for link-related behavior and app-link handling. A scanned website or payment URI should be reviewed before leaving the app and opening another application.

QR codes can contain untrusted links or payment instructions. Verify the merchant, recipient and amount in your payment application before confirming a transaction. A scan result is not proof that a link or payment request is trustworthy.

## Project structure

~~~text
app/src/main/java/com/example/
├── camera/     # Camera discovery, inspection and physical lens selection
├── links/      # Link inspection, redirect handling and safe opening
├── models/     # Camera and scan result models
├── scanner/    # ML Kit QR decoding and scan processing
├── settings/   # Theme and preference storage
├── ui/         # Scanner, result, settings and diagnostics screens
└── upi/        # UPI URI parsing and intent handling
~~~

## Latest published Android build

The latest published GitHub release is **v1.0.1**. Download the APK directly: [WideQR-v1.0.1.apk](https://github.com/Vvixek-Personal/WideQR/releases/download/v1.0.1/WideQR-v1.0.1.apk) · [View release notes and history](https://github.com/Vvixek-Personal/WideQR/releases).

This is a CI-generated **debug APK for testing**, not a production-signed Play Store build. Verify the package ID, version code and signing certificate before installing it over an existing app.



## Builds and releases

The scheduled Android APK publishing workflow has been removed. Pushes and pull requests do not automatically create or publish a GitHub Release. Previously published releases and their APK assets are unchanged and remain available from the [release history](https://github.com/Vvixek-Personal/WideQR/releases).

For local testing, build the debug variant from Android Studio or use the repository's Gradle wrapper if available. The debug APK is intended for testing, not as a production-signed update. To distribute a new version, create a release-signed APK with a persistent signing key, verify the APK signature and version code, and publish it manually through GitHub Releases. Keep the same signing certificate for in-place Android updates.

## License

No LICENSE file is currently present. All rights remain with the respective copyright holder unless a license is added.

## Maintainer & project links

> **Documentation refreshed:** 26 December 2026. This README was checked against the current `main` branch; use the linked Releases page to confirm which packaged builds are published.

Maintained by **Vivek Singh** · **Glow Labs**.

- **Repository:** [WideQR](https://github.com/Vvixek-Personal/WideQR)
- **Issues and feedback:** [Open an issue](https://github.com/Vvixek-Personal/WideQR/issues)
- **Releases:** [View all releases](https://github.com/Vvixek-Personal/WideQR/releases)
- **GitHub profile:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)

© 2026 Vivek Singh · Glow Labs.

## Connect with me

- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Studio:** Glow Labs

---

## Additional project notes


## QR workflow and reliability notes

### Recommended usage

Choose the intended QR action, provide the content or source supported by that action, review the generated or decoded result, and test the code with a separate camera/scanner before sharing it. A QR image can look correct while still containing an unintended URL or payload, so verify the actual encoded content.

### Input and output checks

Test short and long payloads, URL encoding, Unicode text, whitespace, and invalid or empty input. When exporting an image, verify that the quiet zone, contrast and resolution are sufficient for scanning. Avoid placing decorative elements over the data modules unless the output is tested with multiple scanners.

### Security and privacy

Treat QR codes as links or data containers, not as proof that a destination is safe. Inspect decoded URLs before opening them, and do not encode passwords, access tokens or other secrets in publicly shared codes.
