# Domain Uptime Check

An Android app that shows whether your websites and subdomains are up, for example after network maintenance.

## Download

**[⬇ Download version 1.3](https://github.com/unleasher82-glitch/domain-uptime-check/releases/latest/download/domain-uptime-check.apk)** (Android 8.0 or newer, about 12 MB)

1. Open the link on your Android phone.
2. Open the downloaded file. If Android asks, allow installs from your browser.
3. Open the app. It starts with two sample hosts, which you can remove. Tap **+** to add your own, or **Discover** to find a domain's subdomains.

To update, download the latest version and install it over the old one. Your host list is kept.

### iPhone

An iPhone version is on the way, but there's nothing to download yet. iPhones only install apps from
the App Store or Apple's TestFlight beta service, not from a download link like the Android file above.
A TestFlight link will be added here when it's ready.

## What it does

- Checks each host over HTTPS and shows its status, response time, or why it's down
- Refreshes automatically while the app is open
- Can check about every 15 minutes in the background, with one alert when a host goes down and another when it's back up
- Finds subdomains using public certificate logs (crt.sh) and common DNS names

Only scan and monitor domains you're authorized to test.

## Privacy

There is no account, advertising or analytics. Your host list is stored on your phone. The app connects
only to the hosts you monitor (and anywhere they redirect), your normal DNS service, and crt.sh when you run a scan.

## Verify the download

Each [release](https://github.com/unleasher82-glitch/domain-uptime-check/releases) lists the file's SHA-256 checksum. The signing certificate's SHA-256 fingerprint is:

```
96d25ac6c8c2d568f60b4527394ef018b1f9aa52bf000634be5d73200036e7ee
```

This repository holds the downloads only, not the source code.
