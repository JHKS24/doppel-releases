<p align="center"><img src="assets/icon-256.png" width="128" alt="Doppel"></p>

<h1 align="center">Doppel</h1>

<p align="center"><b>Your Galaxy, on your Mac</b></p>

<p align="center">
  <a href="https://github.com/JHKS24/doppel-releases/releases/latest"><b>Download</b></a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/">Website</a> &nbsp;|&nbsp;
  <a href="https://jhks24.github.io/doppel-releases/releases.html">Release notes</a> &nbsp;|&nbsp;
  <a href="README.md">한국어</a>
</p>

## What Doppel is

An iPhone shares messages, notifications, copied text and photos with a Mac. A Galaxy phone does not. Doppel is a Mac app and an Android app that fill that gap.

Install both apps once and connect them, and you can do this on your Mac without picking up the phone:

- Open phone apps in a Mac window and use them with the trackpad and keyboard.
- Read and reply to phone notifications and messages. Paste a verification code with one copy button.
- The assistant Dopp finds appointments and deadlines in phone notifications, adds them to Reminders, and gathers the notifications that are looking for you at the top (beta).
- Copy text and images on the Mac and paste them on the phone, and the other way round.
- Get photos and files from the phone.
- Answer and place calls on the Mac (beta).

The Mac and phone connect directly over USB or the same Wi-Fi. No account, server or VPN is needed.

## Requirements

| Device | Requirement |
|---|---|
| Mac | macOS 14 or later, Apple Silicon (M1 or later) |
| Android phone | Android 10 or later, 64-bit ARM. Tested most on Galaxy phones |
| Connection | A USB cable, or the Mac and phone on the same Wi-Fi |

## Install

Download both files from **Assets** at the bottom of the [latest release](https://github.com/JHKS24/doppel-releases/releases/latest).

1. **Mac**: open `Doppel-<version>.dmg`, move Doppel to Applications and open it. If a warning appears and it does not open, close the warning and click **Open Anyway** near the bottom of System Settings → **Privacy & Security**. macOS blocks it once because Apple has not checked the app. When it opens, allow **notifications** and **local network** access. The local network is used to find the phone on the same Wi-Fi.
2. **Phone**: open the [download section of the website](https://jhks24.github.io/doppel-releases/#download) in the phone's browser, or scan the site's QR code with the phone, then download and install `Doppel-<version>.apk`.
3. In the Doppel app on the phone, tap **Turn on all and request permissions**. It asks for notification access, messages, phone and photos in turn.
4. If a "Restricted setting" window appears, close it and open the app info. Tap **Allow restricted settings** in the ⋮ menu at the top right and turn the switch on again. Android does this once for apps installed from an APK.

## Connect

The Mac app guides you step by step. In short:

**Turn on Developer options first**: on the phone, open Settings → About phone → Software information and tap **Build number** seven times. Skip this if it is already on.

**Wireless (Android 11 or later)**

1. Put the Mac and phone on the same Wi-Fi.
2. On the phone, turn on Settings → Developer options → **Wireless debugging**.
3. In Wireless debugging, tap **Pair device with pairing code** and enter the 6-digit code on your Mac.

**USB (Android 10 connects this way the first time)**

1. On the phone, turn on Settings → Developer options → **USB debugging**.
2. Connect the phone to the Mac with a cable and tap **Allow** on the phone.

Once connected, Doppel reconnects by itself when the Mac wakes from sleep. The Doppel icon in the menu bar shows the connection, phone battery, and counts of notifications, messages and missed calls.

## How to use it

| To | Do this |
|---|---|
| Use a phone app on the Mac | Click a phone app in the Mac app's Apps view and it opens in a Mac window. Switch the Mac input language and the phone keyboard follows |
| Hide the phone screen | Turn on screen hiding in the phone window: the phone goes black and touch is blocked. Drag the circle on the phone all the way right or press the power button to stop |
| Tidy notifications | Clear an app's notifications on the Mac and they go from the phone too. Set a keyword rule and notifications that pile up, like reward points, are removed on both |
| Have notifications looked after (beta) | Turn on **Look after notifications for me** in Doppel Settings > Dopp on the Mac. Appointments and deadlines go to Reminders, and the phone alerts you an hour before (at 9 in the morning when there is only a date). What it reads is sorted by kind under **Dopp Notifications** in the View menu. Write your names and important people in **What Dopp should know** and the notifications looking for you show at the top in color. Needs macOS 26 or later and Apple Intelligence |
| Move the clipboard | On the Mac use **Send clipboard** in the menu bar; on the phone use **Send** and **Get** in the Doppel notification. Turn on automatic sharing to move every copy |
| Paste a verification code | When a code message arrives, a copy button appears on the Mac |
| Get photos and files | Pick phone photos and files in the Mac app. They are saved unchanged in Downloads/Doppel and resume after a dropped connection |
| Messages | Read and send SMS and MMS on the Mac, with attachments and dual SIM |
| Calls (beta) | Pair the phone and Mac over Bluetooth to answer on the Mac and call from contacts and recents. With wireless earbuds connected to the phone, answer on the phone or earbuds |
| Use a banking app | Banking apps do not open while debugging is on. Tap **Wireless debugging** and **USB debugging** in the phone's Doppel notification to turn them off, and tap again when done |

Also: phone audio through the Mac speakers, screenshots from the phone window saved on the Mac, the phone's Do Not Disturb, skipping and pausing music, ringing the phone from the Mac (and the Mac from the phone once allowed), start at login, Korean and English.

## Updates

The Mac app asks before installing a new version. You can also check yourself with **Check for Updates** in the menu bar or Settings.

- **Stable** channel: releases only.
- **Latest** channel: also gets prereleases to try first.

See what changed in each version in the [release notes](https://jhks24.github.io/doppel-releases/releases.html).

## Connection and privacy

- The Mac and phone connect directly over USB or the same Wi-Fi. Your content does not pass through another server.
- Connecting across different networks needs extra setup. End-to-end encryption keeps the relay server from reading the contents.
- Looking after notifications reads them only with Apple Intelligence on your Mac. Notification text is not sent to another server.
- Diagnostic logs never record phone numbers, message text or keys.

## FAQ

**What stops while debugging is off?**
The phone screen, screen hiding and automatic detection of copying on the phone. Notifications, messages, files and clipboard sending keep working.

**Do I have to allow contacts?**
No. Contacts are only used to show names in notifications and messages.

**Verification codes show up hidden on the Mac**
From Android 15, the phone passes notifications with a verification code only to apps you allow. With the phone connected by USB or on the same Wi-Fi, open Doppel Settings > Notifications on the Mac and click **Allow** next to **Receive Verification Codes** once. If only the Mac hides it, turn off **Hide Sensitive Notification Content** on the same screen.

**Something went wrong?**
The [bug report form on the website](https://jhks24.github.io/doppel-releases/#bug) puts the details together for you to copy.

## Source and license

Doppel is released under GPL-3.0-or-later. The source is at [JHKS24/Doppel](https://github.com/JHKS24/Doppel).
