<div align="center">
  <img src="assets/banner.svg" width="100%" alt="QRBuddy for Android — From one link to a full sheet of codes.">
  <p>Design static QR codes, scan from your camera or gallery, and turn a CSV into printable labels.</p>
  <a href="https://github.com/dhairyabawa21/QRBuddy/releases/download/v1.1.0/QRBuddy-v1.1.0.apk"><img src="assets/download.svg" width="260" alt="Download QRBuddy v1.1.0 APK for Android"></a>
  <p>13.57 MiB · Android 8.0 or later</p>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-137c68?logo=android&amp;logoColor=white">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/dhairyabawa21/QRBuddy?color=7847D8">
  <img alt="APK downloads across releases" src="https://img.shields.io/github/downloads/dhairyabawa21/QRBuddy/total?fileNameFilter=*.apk&amp;label=APK%20downloads&amp;color=087f94">
  <p><a href="https://github.com/dhairyabawa21/QRBuddy/releases/latest">Latest release</a> · <a href="CHANGELOG.md">Changelog</a> · <a href="https://github.com/dhairyabawa21/QRBuddy/issues">Report an issue</a></p>
</div>

## Create your first QR code

| Home | Design Studio | Batch generator |
|:---:|:---:|:---:|
| [![Home screen with shortcuts to create and scan codes](assets/home.webp)](assets/home.webp) | [![Studio with website, text and Wi-Fi modes](assets/studio.webp)](assets/studio.webp) | [![Batch generator with CSV import and colour palettes](assets/batch.webp)](assets/batch.webp) |

**For one link**, paste a URL on Home, tap **Open QR Studio**, add an optional label and tap **Generate**. The code stores your link directly. It has no built-in expiry, but the destination still needs to stay online.

**For a whole set**, open **Batch** and enter one URL per line or import a CSV with name and URL pairs. Choose a palette, generate the codes and export a ZIP or printable sheet. Scan a sample at its final size before printing the full set.

## Beyond links

| Task | How QRBuddy helps |
| --- | --- |
| Share Wi-Fi or text | Switch QR mode in Studio to encode network details or plain text. Only share a Wi-Fi code with people you trust. |
| Scan a payment code | Scan with the camera or choose an image from your gallery. Open a recognised UPI code in a compatible payment app and check the recipient and amount before approving. |
| Prepare artwork | Design a poster, export a scalable SVG or choose a PNG resolution up to 4096 × 4096. |
| Reuse a design | Save a preset or version. Search your local collection by name, URL, tag or style, and organise codes into folders and favourites. |

<details>
<summary><strong>More screenshots</strong> · Light mode, saved codes, settings and feedback</summary>

| Light mode | Collection | Export settings | Feedback |
|:---:|:---:|:---:|:---:|
| [![Light theme](assets/light.webp)](assets/light.webp) | [![Saved codes and folders](assets/collection.webp)](assets/collection.webp) | [![Theme, history and export options](assets/settings.webp)](assets/settings.webp) | [![Feedback and developer information](assets/feedback.webp)](assets/feedback.webp) |

</details>

## Install or update

1. Download [QRBuddy v1.1.0](https://github.com/dhairyabawa21/QRBuddy/releases/download/v1.1.0/QRBuddy-v1.1.0.apk) on your Android device. The source archives on GitHub contain repository files only.
2. Open the APK. If prompted, allow installation from the browser or file manager you used, then tap **Install**. You can turn that permission off afterwards.
3. Open QRBuddy. Grant camera access when you want to scan a code.

For updates, install the new APK over the existing app. If Android reports a signature conflict, check the download source before proceeding. Uninstalling can erase saved data.

## Check your download

The Android package ID is `com.dhairyabawa.qrbuddy`. On Windows, open PowerShell in the download folder and run

```powershell
Get-FileHash .\QRBuddy-v1.1.0.apk -Algorithm SHA256
```

The result should match this SHA-256 value, ignoring letter case.

```text
bb8e3fb82cb6d9c2fa6164d90771fe43bd01328f5e260bb9038fbe3d1de56205
```

## Built with

QRBuddy uses Jetpack Compose for the interface, CameraX for camera access, ZXing for QR processing and Room for local storage. See **Settings → Open-Source Licenses** for library details.

## Feedback

Include your Android version, QRBuddy version and steps to reproduce the issue. Remove personal details, QR codes and payment information from screenshots before posting.

Developed by [Dhairya Bawa](https://github.com/dhairyabawa21). This repository distributes Android builds and documentation. The app source is private.
