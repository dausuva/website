---
title: "Matrix: Network Inspector for Android"
description: "Matrix shows the Wi-Fi, Bluetooth, cellular, IP, DNS and device details Android makes available to ordinary apps. No account, no ads, no analytics."
url: "/matrix/"
companyHeader: true
translationKey: "matrix"
software: {"type": "MobileApplication", "name": "Matrix", "category": "UtilitiesApplication", "operatingSystem": "Android 8.0 or later", "price": "0", "installUrl": "https://play.google.com/store/apps/details?id=com.focsd.matrix", "downloadUrl": "https://play.google.com/store/apps/details?id=com.focsd.matrix"}
faq: [{"q": "Is Matrix free?", "a": "Yes. Matrix is free on Google Play, with no ads and no in-app purchases."}, {"q": "Does Matrix send my network details anywhere?", "a": "No. Results are shown on your device and are not stored by Matrix. The only action that contacts an outside service is the public IP check (ipify, over HTTPS), and only after you tap Check public IP."}, {"q": "Why can't Matrix show saved Wi-Fi passwords or the IMEI?", "a": "Android withholds them from ordinary apps, including factory Wi-Fi and Bluetooth MAC addresses and other apps' traffic. Matrix does not try to get around that, and says so plainly instead of inventing a value."}, {"q": "Why does Matrix ask for location permission?", "a": "Android requires precise location permission and system location for Wi-Fi names, scans and cell observations. The permission is optional, explained in the app first, and the rest of the app works without it."}, {"q": "Which Android versions does it support?", "a": "Android 8.0 (API 26) or later. What appears depends on your Android version, hardware, network, carrier and the permissions you grant."}]
---
Matrix is a local-first diagnostics app for Android. It shows the network and radio information that a normal Android app is allowed to inspect, and says so plainly when Android withholds something instead of inventing a value.

{{< matrix-status >}}

**Free on Google Play.** Reach for it when Wi-Fi is slow, a network will not connect, or you want to know what your phone is really connected to: its addresses, DNS servers, signal and nearby networks, in one place.

## What it shows

- **Overview:** the active connection, its transports (Wi-Fi, cellular, Ethernet, VPN), validation and captive-portal state, metering, private IP addresses and DNS servers. A public IPv4 and IPv6 check runs only when you ask for it.
- **Networks:** the active network and every network Android can see, with routes, proxy, bandwidth estimates and network interfaces (addresses, MTU, flags and the hardware addresses Android exposes).
- **Nearby:** the connected Wi-Fi network, an on-demand Wi-Fi scan, paired Bluetooth devices, Classic and Bluetooth Low Energy discovery, and SIM and cell signal information where Android allows it.
- **Device:** manufacturer, model, Android version, security patch level, supported ABIs and network hardware features, with a short explanation of Android's privacy limits.

The app follows the system light and dark theme, uses dynamic color on Android 12 and later, and adapts to narrow screens and large text.

## Private by design

- No account, ads, analytics, tracking or developer-run backend.
- Results are shown on your device and are not stored by Matrix.
- The public IP check is the only action that contacts an outside service (ipify, over HTTPS), and only after you tap **Check public IP**.
- Permissions are optional, explained in the app before Android asks, and can be declined without blocking the rest of the app.
- Matrix does not ask for background location, phone numbers, contacts, SMS, call logs, IMEI, a VPN service or accessibility access.

## What Android does not allow

Modern Android restricts factory Wi-Fi and Bluetooth MAC addresses, saved Wi-Fi passwords, other apps' traffic and device identifiers such as the IMEI. Matrix does not try to get around that. Wi-Fi names, scans and cell observations also need precise location permission and system location turned on.

## Requirements

Android 8.0 (API 26) or later. Which details appear depends on your Android version, hardware, network, carrier and the permissions you grant.

## Questions

{{< faq >}}

## Availability

Matrix is **free** on Google Play. Questions are welcome at {{< contact >}}.
