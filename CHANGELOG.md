# Changelog

All notable changes to Horizon. Versions follow `major.minor.patch`; the Android `versionCode` is `major*100 + minor*10 + patch`.

## 1.3.0 — 2026-12 (beta)
**Install, update and move without a computer.**
- In-app updates from GitHub Releases: version and changes shown, download verified (exact size, SHA-256, same package and signing key, newer version), Android's own install confirmation. Daily check, can be turned off. Never installs on its own.
- Send settings to another streamer on the home network with a 4-digit code (no account, no server); import from an `https` link; confirmation before anything is replaced. Backups from 1.0 and later import.
- Setup screen: "Allow restricted settings" guide for Android 13+, optional ad blocking with its limits explained, Updates and transfer.
- Remove Horizon from its settings: gives Home back to the original launcher and opens Uninstall.
- Device profiles: GoTV (tested on GO710FR), Chromecast with Google TV HD/4K and other Android TV (expected to work). GoTV button mappings apply only to GoTV remotes. Low-memory devices start with a gradient wallpaper.
- Backups no longer carry the NextDNS field.
- Credits screen states how photos are modified (cropped, scaled, blurred, darkened).

## 1.2.1 — 2026-12
- Remote settings: choosing a shortcut after learning a button now keeps focus in the dialog (arrows, OK, BACK), and focus returns to where you were.
- Remotes & accessories: opens through Android settings (the direct screens need permissions Horizon does not hold); the GoTV pairing wizard explains that it closes while a GoTV remote is connected.
- Removed the unused `WRITE_SECURE_SETTINGS` permission; the ad-blocking page shows status only.

## 1.2.0 — 2026-12
- Live app moving with auto-scroll, OK saves, BACK cancels.
- Panels keep a back stack; BACK returns to the previous panel and the item you came from.
- Text-free screensaver, credits on their own screen.
- Landscape photo wallpapers (pre-blurred and dimmed, cached), auto-change, adjustable dim and blur.
- Heebo typeface, glass panels, icon or banner per app.
- Learning vendor buttons (Prime Video, JioCinema…) no longer opens the original app.
- System settings map (network, display and sound, HDMI-CEC, apps, storage, accessibility, about, system update…).
- Offer to make Horizon the Home again when opened from the original launcher.
- Export copy in `Download/Horizon`; Windows install script.

## 1.1.0 — 2026-12
- Remote Control Manager merged into Horizon (one app, one accessibility service).
- Setup wizard, GoTV detection, settings export/import including remote mappings.
- Optional SmartTube install from F-Droid with pinned checksum and signer.
- Wikimedia Commons photo and video screensaver.
- Original Home controls: open once, restore permanently, use Horizon.

## 1.0.1 — 2026-12
- Horizon comes back to the front after it is updated.

## 1.0 — 2026-12
- First release: tvOS-style home screen, folders, favorites, hidden apps, Control Center, screensaver, Hebrew/English.
