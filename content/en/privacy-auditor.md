---
title: "Privacy Auditor: app and device privacy review for Android"
description: "Privacy Auditor reviews installed apps, their permissions, special access and device security settings on your phone. Audits run on the device. No account, no ads, no analytics, no Internet permission."
url: "/privacy-auditor/"
htmlTitle: "Privacy Auditor: Android app permissions review | Dausuva"
companyHeader: true
translationKey: "privacy-auditor"
software: {"type": "MobileApplication", "name": "Privacy Auditor", "category": "SecurityApplication", "operatingSystem": "Android 7.0 or later", "price": "0", "installUrl": "https://play.google.com/store/apps/details?id=com.focsd.privacy.audit", "downloadUrl": "https://play.google.com/store/apps/details?id=com.focsd.privacy.audit"}
faq: [{"q": "Is Privacy Auditor free?", "a": "Yes. It is free on Google Play, with no ads and no in-app purchases."}, {"q": "Does it upload my app list or audit results?", "a": "No. Privacy Auditor declares no Internet permission and does not upload audit results. Results stay in the app's private storage, and a report leaves the phone only when you choose Android's Share action."}, {"q": "Can it tell me my phone is hacked?", "a": "No. The exposure score helps you choose what to review first. It is not proof that a phone is compromised or safe, and the app does not root the phone, intercept network traffic or install certificates."}, {"q": "What does it read?", "a": "The list of installed apps, the permissions they request, special access such as accessibility services and device administrators, and device security settings. It does not read your messages, contacts, photos, passwords or the contents of other apps."}, {"q": "Which Android versions does it support?", "a": "Android 7.0 (API 24) or later. Results depend on your Android version, phone maker and what Android makes available to ordinary apps."}]
---
Privacy Auditor helps you see what the apps on your Android phone can access, and which security settings deserve a second look. It says plainly when Android does not expose something, instead of guessing.

{{< privacy-auditor-status >}}

**Free on Google Play.** Use it when you want to know which apps can see your location, microphone or notifications, or which settings leave your phone more exposed than it needs to be, without sending that list to anyone.

## What it reviews

- **Installed apps:** the app inventory, package details, and the permissions each app requests and has been granted.
- **Special access:** accessibility services, notification listeners, device administrators, usage access, drawing over other apps, broad file access and installing unknown apps, where Android shows the state.
- **Device posture:** secure screen lock, security patch age, USB debugging and developer settings, Private DNS and VPN state.
- **Known tracker signatures:** a small, explainable catalogue of analytics and tracking SDKs found inside the code of apps you installed yourself.
- **What to do next:** each finding explains why it matters and opens the matching Android Settings page, so you decide what to change.

An exposure score helps you choose what to review first. It is not proof that a phone is compromised or safe.

## Private by design

- No account, ads, analytics SDK or developer-run backend.
- Privacy Auditor declares no Internet permission and does not upload audit results.
- Results stay in the app's private storage. A report leaves the phone only when you choose Android's Share action.
- It does not read your messages, contacts, photos, passwords or the contents of other apps.
- Before the first scan, the app explains why it needs to see every installed app, and you can decline and keep using it.

## What it cannot do

Results depend on your Android version, phone maker and what Android makes available to ordinary apps. Privacy Auditor does not root the phone, intercept network traffic or install certificates. An optional ADB deep-audit tool for a computer can add evidence the app cannot read itself, and only if you run it and import its file.

## Requirements

Android 7.0 (API 24) or later.

## Questions

{{< faq >}}

## Availability

Privacy Auditor is **free** on Google Play. Questions are welcome at {{< contact >}}.
