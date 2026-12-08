<p align="center"><img src="assets/icon-256.png" width="128" alt="Doppel"></p>

<h1 align="center">Doppel</h1>

<p align="center">Your Galaxy, on your Mac<br>Use your phone's screen, notifications, clipboard, photos and files on your Mac.</p>

<p align="center">
  <a href="https://github.com/JHKS24/doppel-releases/releases/latest"><b>Download</b></a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/">Website</a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/releases.html">Release notes</a> &nbsp;|&nbsp;
  <a href="README.md">한국어</a>
</p>

## Download

Get the files from Assets in the [latest release](https://github.com/JHKS24/doppel-releases/releases/latest).

| Device | File | Requirements |
|---|---|---|
| Mac | `Doppel-<version>.dmg` | macOS 14 or later, Apple Silicon |
| Android phone | `Doppel-<version>.apk` | Android 10 or later, 64-bit ARM. Tested most on Galaxy phones |

The Mac app asks before installing a new version, and you can also check yourself with **Check for Updates**. The `Stable` channel gets releases only; `Latest` also gets prereleases.

## Features

- **Phone screen**: open phone apps in a Mac window and use them with the trackpad and keyboard. Screen hiding keeps the phone screen black while you work.
- **Notifications**: view, reply to and clear phone notifications on your Mac. Keyword rules remove notifications that pile up, on both devices.
- **Clipboard**: move copied text and images between your Mac and phone. A copy button appears when a verification code arrives.
- **Photos and files**: browse recent photos and download phone files unchanged.
- **Messages**: read and send SMS and MMS on your Mac, with attachments and dual SIM.
- **Calls (beta)**: answer and place calls on your Mac. The phone and Mac must be paired over Bluetooth.
- Also: phone audio on the Mac, screenshots, Do Not Disturb, music controls, find each other, turning debugging off for banking apps, reconnecting after sleep, Korean and English.

## Connection and security

- Your Mac and phone connect directly over USB or the same Wi-Fi, without a server or an account.
- Connecting across different networks needs extra setup. End-to-end encryption keeps the relay server from reading the contents.
- Diagnostic logs never record phone numbers, message text or keys.

## First setup

1. Open the dmg on your Mac and move Doppel to Applications. On first launch, allow notifications and local network access.
2. Install the APK on your phone and tap **Turn on all and request permissions** in the Doppel app.
3. If a "Restricted setting" window appears, close it, open the app info, tap **Allow restricted settings** in the ⋮ menu at the top right and turn the switch on again. Android does this once for apps installed from an APK.
4. Connect over USB or Wi-Fi as the Mac app guides you.

Step-by-step help and the FAQ are on the [website](https://jhks24.github.io/doppel-releases/#start).

## Source and license

GPL-3.0-or-later. The source is at [JHKS24/Doppel](https://github.com/JHKS24/Doppel).
