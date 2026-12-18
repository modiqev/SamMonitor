# Sam Monitor

A system monitor for Android that measures what the device actually reports, and shows it
without decoration.

No account. No ads. No analytics. No background network activity.

This repository is the distribution page for the app. It holds the releases and the update
manifest. It does not hold the source code.

---

## What it does

**Battery** - level, charge and discharge power in watts, temperature, voltage, health, and a
7-day trend.

**Storage** - the `/data` partition, per-app sizes with cache broken out, and a split across
photos, video, audio, documents, apps and other.

**Memory** - physical RAM used and free, ZRAM, swap, and per-app memory usage.

**Network** - live download and upload speed, per-day history with per-app detail, and mobile
data plan tracking with a projection to the end of the cycle.

**History** - any past day, week, month or billing cycle, with that day's totals, transport
split, time-of-day distribution and per-app usage.

---

## Install

1. Open [Releases](../../releases) and download the latest `.apk`.
2. Open the file. Android will ask you to allow installing from this source the first time.
3. Install.

Requires Android 7.0 (API 24) or newer.

There is no Play Store listing. The APK is signed with a fixed key, so updates install over the
existing app and keep your settings.

---

## Permissions

| Permission | Why | Required? |
|---|---|---|
| Usage Access | Per-app storage and network breakdown | Optional - without it those rows read Unavailable |
| Notifications | The live monitor notification | Optional |
| Install unknown apps | Installing an update you approved | Only for in-app updates |
| Internet | The update check, and only when you tap it | - |

The app does not request location, contacts, camera, microphone, SMS, call logs or phone state.

---

## Privacy

- No telemetry, no crash reporting, no analytics, no advertising SDK.
- No account, no sign-in, no identifiers.
- Every measurement stays on the device. There is no server.
- The only request the app can make is the update check, and it sends nothing back.

---

## Updates

The app does not check for updates on its own. Open **Settings → About → Check for updates** and
it fetches [`update.json`](update.json) from this repository.

A version is two numbers: a **version** and a **beta** inside it. `1 beta 7` means version 1,
build 7.

A release is newer when its version is higher, or the version is the same and it is stable while
yours is a beta, or both are betas of the same version and its beta is higher. So `2 beta 1` is
newer than `1 beta 7`, and stable `2` is newer than `2 beta 10`.

Two channels: **Stable** offers only finished releases, **Beta** offers everything.

---

## Themes

The app ships with fixed, hand-built themes rather than an automatic colour system. Each theme
is a complete set of colours, and some come with their own launcher icon - Ramadan and Eid each
have one. Both are chosen inside the app: **Settings → Appearance → Theme** and
**Settings → Appearance → App Icon**.

---

## License

All rights reserved. The application is provided for personal use. Redistribution, republishing
or repackaging is not permitted. See [LICENSE](LICENSE).
