# Sam Monitor

A system monitor for one phone, made for people who want to see what the device is actually doing. Battery, storage, memory and network, live on the screen, in the notification shade and on the home screen widget.

Everything is read on the device. No account, no cloud, no analytics.

## What it does

Battery: level, health, charge cycles, first use, temperature, voltage, current and computed power, plus charge sessions and a history chart.

Storage: what is using the space, split by apps, photos, system and free, with a live meter.

Memory: total, used, cached, ZRAM and swap, memory pressure, and a per-app list of what is holding the most.

Network: today and this billing cycle for Wi-Fi and mobile, a per-app breakdown, and a history by day.

Every metric can also appear as a Live Notification, on the Now Bar, and in a home screen widget.

## Themes

Graphite and Dusk come in light and dark, and follow the phone when you choose System.

Ramadan and New Year are dark only, because they carry their own decorations: gold stars and a crescent for Ramadan, snow and fireworks for New Year.

Charging, power save and critical states keep the same colours in every theme, so a warning always looks like a warning.

## Languages

English and Arabic, complete in both directions. The interface mirrors for Arabic, numbers follow your choice of digits, and one typeface covers both scripts.

## Install

Download the latest APK from the Releases page and open it. Android 7.0 or newer.

The app is a beta. Releases are published on the Beta channel; a Stable channel exists in Settings but nothing has been published to it yet.

Shizuku is optional. Without it the app still reads everything Android exposes publicly; with it, the memory readings go deeper.

## Updates

The app checks this file for a new build:

https://raw.githubusercontent.com/modiqev/SamMonitor/main/update.json

Settings, then Check for updates. The check is manual by design: nothing polls in the background and nothing is downloaded without you tapping it.

To publish a build:

1. Build the APK and name it sam-monitor-v1.0-beta.N-VERSIONCODE.apk
2. Create a release tagged v1.0-beta.N and attach the APK
3. Put the release URL in apkUrl and the file's SHA-256 in sha256 inside update.json
4. Bump version and beta in the same commit

The version code is version * 10000 + beta, so 1.0 beta 8 is 10008. The app refuses to install a download whose checksum does not match the manifest.

## Build it yourself

Open the project in Android Studio and sync Gradle, or from the project root:

./gradlew :app:assembleDebug

Debug builds sign with the bundled debug keystore. Release builds read KEYSTORE_PATH, STORE_PASSWORD and KEY_PASSWORD from the environment.

No API keys, no cloud accounts and no external services are required to build or run it.

## What it is built on

Jetpack Compose for the interface, Phosphor for the icons, Haze for the glass behind the navigation bar, Shizuku for the deeper readings, Kotlin Coroutines for the sampling, AndroidX for the plumbing, Vico for the charts, Kamel for app icons, Timber for logs, and LeakCanary in debug builds only.

Each of these is open source work given away for free. The About screen in the app lists them with their authors and licences.

## Privacy

The app talks to the network twice: to fetch update.json when you ask it to check for updates, and to fetch this README when you open it in the app. Nothing else leaves the phone. There are no accounts, no identifiers and no telemetry.

## Licence

See the LICENSE file in this repository.
