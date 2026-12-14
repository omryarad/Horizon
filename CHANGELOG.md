# Changelog

All notable changes to Horizon (with a Hebrew summary from 1.3.2). The Android `versionCode` only ever increases (1.3.2 = 150); 1.3.1 and 1.4.0 were local test builds and were never published.

## 1.3.2 — 2026-12 (beta)
**A calm screensaver, and updates switched on.**
- Screensaver videos reviewed one by one (picture and sound): clips with logos, captions, titles, music, narration, drone noise or wind on the microphone are gone or play silently. Some clips keep soft nature sound (water, waves, birds), loudness-balanced between clips, fading in over two seconds and out at the end.
- Screensaver sound: on/off, its own volume (0–100, does not change the TV volume), and automatic silence while anything else is playing (music, a video app); it fades back in when that stops. "Only videos with nature sound" option.
- Tested as the system screensaver (instead of Google Backdrop), not only inside Horizon.
- Steadier screensaver: one video decoder, the next item prepared ahead, a still image under every video (no black screens), local files first, works offline from the cache or an offline pack, recovers from stalled playback.
- Settings backup: save to a file or USB, restore from a file, a link or another streamer; a copy of the previous settings is kept so you can switch back.
- Updates are live: this is the first release published on GitHub, so Horizon 1.3.0 and later can update themselves from Settings › Updates and transfer.

<div dir="rtl">

**שומר מסך רגוע, והעדכונים פועלים.** כל סרטוני שומר המסך נבדקו אחד אחד (תמונה וצליל): סרטונים עם לוגואים, כתוביות, כותרות, מוזיקה, קריינות, רעש רחפן או רוח במיקרופון הוסרו או מתנגנים בלי קול. בחלק מהסרטונים נשארו צלילי טבע עדינים (מים, גלים, ציפורים), עם איזון עוצמה בין הסרטונים, כניסה הדרגתית של שתי שניות ויציאה הדרגתית. לצליל יש הפעלה וכיבוי, עוצמה נפרדת (בלי לשנות את עוצמת הטלוויזיה) והשתקה אוטומטית כשמשהו אחר מתנגן. Horizon יכול לשמש כשומר המסך של המערכת. שומר מסך יציב יותר: מפענח וידאו אחד, תמונה מתחת לכל סרטון (בלי מסך שחור), עבודה גם בלי אינטרנט. גיבוי הגדרות לקובץ או ל־USB ושחזור מקובץ, מקישור או מסטרימר אחר. זו הגרסה הראשונה שפורסמה ב־GitHub, ולכן Horizon 1.3.0 ואילך יכול להתעדכן מתוך הגדרות › עדכונים והעברה.

</div>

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
