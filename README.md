<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&section=header&color=0%3A0F172A%2C100%3A2563EB&text=WideQR&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=A%20QR%20scanner%20that%20checks%20the%20camera%20hardware%20behind%20the%20lens.&descAlignY=60&animation=fadeIn" alt="WideQR banner">
</p>
<p align="center">
  <a href="https://github.com/Vvixek-Personal/WideQR"><img src="https://img.shields.io/github/stars/Vvixek-Personal/WideQR?style=flat-square&logo=github&label=stars" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/commit-activity/m/Vvixek-Personal/WideQR?style=flat-square&logo=git&label=commit%20activity" alt="Monthly commit activity">
  <img src="https://img.shields.io/github/last-commit/Vvixek-Personal/WideQR?style=flat-square&logo=github&label=last%20updated" alt="Last commit">
  <a href="https://github.com/Vvixek-Personal/WideQR">Repository</a> · <a href="https://github.com/Vvixek-Personal/WideQR/issues">Issues and feedback</a>
</p>

<div align="center">

# WideQR

### A QR scanner that checks the camera hardware behind the lens.

**Vivek Singh · Glow Labs**

</div>

---

## Overview

WideQR is a native Android QR scanner built with Kotlin and Jetpack Compose. Its distinguishing feature is camera inspection: it queries Android Camera2 characteristics and physical camera IDs rather than assuming that a software zoom value represents a real ultra-wide lens.

The app reports what the device exposes through Android's public camera APIs. Physical camera availability and behavior vary by manufacturer and device.

## Features

- **Camera discovery:** inspect public camera IDs and physical sub-cameras exposed by logical multi-camera devices.
- **Ultra-wide verification:** evaluate camera characteristics such as focal length and sensor dimensions.
- **Live scanning:** decode QR codes from the camera feed using ML Kit.
- **Gallery scanning:** select an image from the device and scan its QR content.
- **UPI parsing:** recognize UPI payment payloads and display available payment fields.
- **Link inspection:** inspect scanned web links before opening them.
- **Safer link handling:** the safe-link handler limits browser opening to HTTP and HTTPS URLs.
- **Diagnostics:** review camera inspection and verification information.

## Technology

| Area | Stack |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose · Material 3 |
| Camera access | Camera2 |
| QR decoding | Google ML Kit |
| Build | Gradle Kotlin DSL · Android Gradle Plugin |
| Integrations | Kotlin serialization · Firebase/Google Services configuration |

## Build and run

### Requirements

- Android Studio with the Android SDK required by the project.
- JDK 17 or a compatible JDK for the configured Android Gradle Plugin.
- An Android device or emulator with camera access.

~~~bash
git clone https://github.com/Vvixek-Personal/WideQR.git
cd WideQR
~~~

The repository does not currently include Gradle wrapper scripts. Open the project in Android Studio, sync Gradle, install the requested SDK components and run the app module on a device or emulator.

## Permissions and privacy

Camera permission is required for live scanning. Gallery scanning uses the Android media/file access flow available on the device. Review the permission prompts and grant access only when needed.

A device may not expose a physical ultra-wide camera through Camera2, even when its camera app advertises an ultra-wide mode. WideQR cannot create hardware that the device does not expose.

Scanned QR codes may contain payment details or private URLs. Inspect the decoded content before opening a link or acting on a payment payload.

## Project status

WideQR is under development. The current source is the reference for supported scanner flows and device compatibility.

---

## Connect with me

- **Developer:** Vivek Singh
- **Studio:** Glow Labs
- **GitHub:** [@Vvixek-Personal](https://github.com/Vvixek-Personal)
- **Project:** [WideQR](https://github.com/Vvixek-Personal/WideQR)

_No LICENSE file is currently included in this repository._

