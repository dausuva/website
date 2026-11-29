---
title: "AppId: build placeholder apps and inspect installed apps on Android"
description: "AppId builds tiny placeholder apps that replace an app you chose to remove, and lists installed apps with their App IDs, screen time and storage. No account, no ads, no analytics, no Internet permission."
url: "/appid/"
translationKey: "appid"
---
AppId helps you replace an app you chose to remove with a small placeholder that reminds you why, and what you will do instead. It also lists the apps installed on your Android phone with their application IDs.

{{< appid-status >}}

## What it does

- **Replacement reminder:** choose an installed app, write your reason and your next action. AppId asks Termux to build a small signed placeholder with a launcher icon from the app's first letter.
- **Setup and build progress:** dependency checks, live build stages and a scrollable Termux console, so you can see what is happening.
- **APK library:** AppId keeps the latest placeholder for each app. Install it again, copy its App ID or delete it.
- **Installed apps:** search and sort by name, App ID, today's screen time or occupied storage, copy IDs and open Android's App info.

Screen time and storage appear only if you grant Android Usage Access, and are processed on the phone.

## Private by design

- No account, ads, analytics SDK or developer-run backend.
- AppId declares no Internet permission and does not upload anything.
- Android's own confirmation screens stay in control: AppId never installs or uninstalls an app silently.
- Logs, APKs and preferences stay in the app's private storage, and you can delete them from the app.

## Requirements

Android 7.0 (API 24) or later. Building placeholders needs a compatible F-Droid or official GitHub build of Termux; the installed-apps view works without it. Storage statistics need Android 8 or later.

## Availability

AppId is available on Google Play and as open source under the Mozilla Public License 2.0. Questions are welcome at {{< contact >}}.
