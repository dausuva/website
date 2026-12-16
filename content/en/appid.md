---
title: "AppId: build placeholder apps and inspect installed apps on Android"
description: "AppId builds tiny placeholder apps that replace an app you chose to remove, and lists installed apps with their App IDs, screen time and storage. No account, no ads, no analytics, no Internet permission."
url: "/appid/"
htmlTitle: "AppId: replace apps with reminders, list App IDs | Dausuva"
companyHeader: true
translationKey: "appid"
software: {"type": "MobileApplication", "name": "AppId", "category": "UtilitiesApplication", "operatingSystem": "Android 7.0 or later", "price": "0", "installUrl": "https://play.google.com/store/apps/details?id=com.focsd.appid", "downloadUrl": "https://play.google.com/store/apps/details?id=com.focsd.appid"}
faq: [{"q": "Is AppId free?", "a": "Yes. AppId is free on Google Play, with no ads, and it is open source under the Mozilla Public License 2.0."}, {"q": "Does AppId uninstall apps for me?", "a": "No. AppId never installs or uninstalls an app silently. Android's own confirmation screens stay in control."}, {"q": "What is Termux for?", "a": "Building the placeholder apps. AppId asks Termux to build a small signed placeholder, which needs a compatible F-Droid or official GitHub build of Termux. The installed-apps view works without it."}, {"q": "Does AppId send anything over the Internet?", "a": "No. AppId declares no Internet permission and does not upload anything. Logs, APKs and preferences stay in the app's private storage, and you can delete them from the app."}, {"q": "Which Android versions does it support?", "a": "Android 7.0 (API 24) or later. Storage statistics need Android 8 or later, and screen time and storage appear only if you grant Android Usage Access."}]
---
AppId helps you replace an app you chose to remove with a small placeholder that reminds you why, and what you will do instead. It also lists the apps installed on your Android phone with their application IDs.

{{< appid-status >}}

**Free on Google Play.** It is for people who keep deleting an app and reinstalling it: the placeholder stays where the icon was and reminds you why you removed it and what you will do instead.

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

## Questions

{{< faq >}}

## Availability

AppId is **free** on Google Play and as open source under the Mozilla Public License 2.0. Questions are welcome at {{< contact >}}.
