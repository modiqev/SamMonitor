# Sam Monitor

An offline Android telemetry app built with Kotlin and Jetpack Compose. It reads battery, storage, memory and network from the device itself, shows them on one screen and in home-screen widgets, and never sends anything anywhere: no accounts, no analytics, no network calls except the update check you ask for.

Package: `com.sammonitor.app` · Current version: `0.5.0-beta.12` (`versionCode` 10012, labelled "V 0.5 (Beta)")

## What it does

**Battery** — percentage, charging state, voltage, temperature, wattage and current, with the power direction written in words. Wattage can be estimated from voltage × current or read as measured. A weak cable no longer blanks the reading. History chart, power comparison over a session, and an alert when the battery drops below a level you set.

**Memory** — used and free RAM with the percentage Android itself counts, memory pressure in words, a per-app list sorted by what is using the most, and a session history chart. Optional Shizuku access adds deeper per-app detail and shows a clear state when it is not connected.

**Storage** — total, used and free from the device, then per-app code, data and cache, a ranked list of the biggest apps, and a split into apps, images, video, audio and documents. The Usage Access screen says what the permission enables and what it never does. One tap opens that app's storage settings in Android.

**Network** — today's mobile and Wi-Fi usage counted from local midnight rather than from when the app started, a monthly plan with your cycle start day, a warning threshold, history by day/week/month, per-app usage, a live rate in the notification, and an alert when the plan is nearly used up.

**Home and widgets** — one status strip and four summary rows on the home screen, seven pinnable widgets (battery, waveform, storage, apps, files, memory, network), and Android 17 cards for battery, storage, memory and network. Every widget opens its screen when tapped.

## Settings

The settings screen is one page with three cards and 20 rows:

| Card | Rows |
| --- | --- |
| Look | Mode · Theme · App icon · Overlay transparency · Language · Digits · Percentage |
| Monitoring | Battery · Battery source · Memory · RAM interval · Storage · Network · Notifications |
| App | Widgets · Version/Build/Channel · Update status · What's new · About & credits · Diagnostic logs |

Every choice opens a bottom sheet rather than a row of buttons. Storage units are fixed to decimal, so there is no row for them.

## Performance

The app is event-driven. Battery updates arrive as system broadcasts; memory, storage and network read on their own intervals and only while something is actually watching, so a closed app does not pulse in the background. Widgets read the last published snapshot instead of starting the app. The New Year snow is drawn as one moving image rather than 88 sprites per frame.

A frame timer records p50, p95 and the count of frames over 16 ms and 33 ms, and writes a summary to the diagnostic log every 30 seconds. Use it to compare before and after rather than judging by eye.

## Themes and language

Four themes — Graphite, Dusk, Ramadan and New Year — each with a light and a dark side, seasonal snow on the New Year theme, One UI style glass on the panels and navigation bar, and a launcher icon that follows the theme. Arabic and English, following the phone or fixed by you, with Western or Arabic-Indic digits everywhere including widgets and notifications.

## Updates

Two channels, both read from a JSON manifest in this repository:

- `beta.json` — the beta channel.
- `stable.json` — the stable channel. Empty until something is published there.

Each manifest has this shape:

```json
{
  "channel": "beta",
  "version": "0.5.0-beta.12",
  "publishedAt": "2026-12-25",
  "notes": "…",
  "apkUrl": "https://…/SamMonitor-0.5.0-beta.12.apk",
  "sha256": "64 hex characters",
  "sizeBytes": 0,
  "minimumSupported": ""
}
```

How the app reads it:

- An **empty `version`** means nothing is published on that channel. The app says so and offers nothing. That is why `stable.json` ships empty.
- An **empty `apkUrl`** means the version is advertised but the APK is not uploaded yet. The app also treats that as "not published", so a manifest can be committed before the build exists.
- `sha256` must be the full 64 characters. The downloaded file is checked against it before anything is installed.
- `sizeBytes` is used to check free space before downloading.
- `minimumSupported` is an optional version floor.

To update: open Settings → App → Update status, check, download, install. Android will ask you to allow installing from this app the first time.

## Install

Debug builds sign with `debug.keystore` (`debugConfig`). Release builds need `KEYSTORE_PATH` (or `my-upload-key.jks`), `STORE_PASSWORD` and `KEY_PASSWORD` in the environment. Build in Android Studio by opening the project and syncing Gradle, or run:

```
./gradlew :app:assembleDebug
```

No API keys, cloud accounts or external secrets are required. All sensor, storage and Shizuku memory checks run locally on-device.

## Known issues

Carried here so this file and the release notes cannot disagree.

- Frame p95 is still above 33 ms on a mid-range device under a heavy wallpaper. Open; targeted for a coming update.
- The first per-app storage scan after a cold start is slow. Improved, still being measured.
- Two recovery passes could run on a single launch (`app_launch` and `BOOT_COMPLETED`). Fixed, under test.
- The navigation bar showed through behind bottom sheets. Fixed, under test.
- A long subtitle was truncated on the Overlay transparency row. Fixed, under test.
- Bottom sheet rows were taller than they needed to be. Fixed, under test.
- Card surfaces were hard to see against bright wallpapers. Fixed, under test.
- The settings screen was too long to scroll comfortably. Restructured, under test.
- The diagnostic report did not say which component produced a line, or which operation was running when a frame stuttered. Fixed, under test.

## Licence

See `LICENSE`. Personal use on your own devices; no redistribution, no stores, no modification, no reverse engineering. Provided with no warranty. Sam Monitor is a monitoring tool, not a diagnostic instrument.

## Credits

Built with:

- Haze 2.2.0 — Chris Banes — Apache-2.0 — github.com/chrisbanes/haze
- Phosphor Icons — MIT — github.com/phosphor-icons/core
- Shizuku 13.1.5 — Rikka — Apache-2.0 — github.com/RikkaApps/Shizuku
- Jetpack Compose 2024.09.00, AndroidX Core, Activity, Lifecycle, Navigation, DataStore — Google — Apache-2.0 — github.com/androidx/androidx
- Kotlin 2.4.21, kotlinx.coroutines 1.10.2 — JetBrains — Apache-2.0 — github.com/JetBrains/kotlin
- Robolectric 4.16.1 — MIT, JUnit 4.13.2 — EPL-1.0 (tests)

Typefaces:

- IBM Plex Sans Arabic — IBM — SIL OFL 1.1
- JetBrains Mono — JetBrains — SIL OFL 1.1
- Space Grotesk — Florian Karsten — SIL OFL 1.1
- Plus Jakarta Sans — Tokotype — SIL OFL 1.1
