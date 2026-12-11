<h1 align="center">Horizon</h1>

<p align="center">
  <b>A calm, tvOS-inspired home screen for Android TV streamers, with a remote button manager.</b><br>
  Hebrew and English, right-to-left done right. Private: no account, no analytics.
</p>

<p align="center">
  <a href="https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk"><b>⬇️ Download the latest Horizon (APK)</b></a><br>
  <sub>Android TV 8 or later · ARM streamers · signed · updates itself after you confirm</sub>
</p>

<p align="center">
  <a href="INSTALL.md">Installation</a> ·
  <a href="DEVICES.md">Supported devices</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="PRIVACY.md">Privacy</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="../../releases">All releases</a> ·
  <a href="#עברית">עברית</a>
</p>

> **Beta.** Horizon is tested on the GoTV GO710FR streamer. Other Android TV / Google TV devices are expected to work but are not tested yet; see [DEVICES.md](DEVICES.md).

## What it does

- **Home screen:** big 5:3 tiles with focus scale and shadow, folders, favorites, hidden apps, drag-free reordering with the remote (live preview, OK saves, BACK cancels).
- **Wallpapers and screensaver:** landscape photos and videos from Wikimedia Commons (mountains, sea, forests, desert, aerial, cities), blurred and dimmed to taste, or plain colors. Text-free screensaver; credits on their own screen.
- **Remote buttons:** map any learnable button to any app with press, double press and long press; digit sequences; per-app exclusions; digits pass through to live-TV apps. Unmapped buttons keep their original function.
- **Control Center:** network, wallpaper, screensaver, remote, ad-blocking status, original home screen, settings.
- **System settings map:** one place for every original Android TV and manufacturer settings screen, including remotes and accessories.
- **Leave and come back:** open the original launcher once or for good, and come back without a computer.
- **Updates:** checks GitHub (daily, can be turned off), verifies checksum and signing key, installs only after you confirm. Your layout and mappings stay.
- **Move to another streamer:** send settings over the home network with a 4-digit code, import from a link, or a backup file.
- **Optional:** SmartTube (ad-free YouTube) from F-Droid with pinned checksum and signer; AdGuard DNS guidance.

## Install

On the streamer, with no computer: install **Downloader** from Google Play, open it and type

```
https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk
```

Then follow the setup screen. Full steps, the computer route (Mac, Windows, Linux) and instructions for AI agents: **[INSTALL.md](INSTALL.md)**.

## Privacy

No account, no analytics, no ads. Horizon reads only which button you pressed (never screen content). Network use: GitHub (update check), Wikimedia Commons (photos), F-Droid (only if you install SmartTube), and your home network (only while you transfer settings). Details: [PRIVACY.md](PRIVACY.md).

## Known limitations

- Ad blocking by DNS needs one command from a computer (or a router setting) on streamers without a Private DNS screen; it does not block YouTube ads.
- On Android 13+, a sideloaded Horizon needs "Allow restricted settings" before the remote buttons can be turned on (the setup screen shows how).
- Builds are for ARM (armeabi-v7a); Android TV 8 or later.

---

<div dir="rtl">

## עברית

**Horizon** הוא מסך בית רגוע בהשראת tvOS לסטרימרים של Android TV, עם מנהל כפתורי שלט. עברית ואנגלית, RTL מלא, בלי חשבון ובלי איסוף נתונים.

**[⬇️ הורדת הגרסה העדכנית (APK)](https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk)**

> **בטא.** נבדק על הסטרימר GoTV GO710FR. מכשירי Android TV ו־Google TV אחרים צפויים לעבוד אבל עוד לא נבדקו ([DEVICES.md](DEVICES.md)).

### מה יש בו
- **מסך בית:** אריחים גדולים, תיקיות, מועדפים, הסתרת אפליקציות, הזזה עם השלט (תצוגה חיה, OK שומר, BACK מבטל).
- **רקעים ושומר מסך:** תמונות וסרטוני נוף מ־Wikimedia Commons, עם טשטוש והכהיה לבחירה, או צבעים. שומר מסך בלי טקסט; הקרדיטים במסך נפרד.
- **כפתורי השלט:** מיפוי כל כפתור לכל אפליקציה, בלחיצה, לחיצה כפולה או ארוכה; רצפי ספרות; החרגות; כפתור שלא מופה שומר על הפעולה המקורית.
- **מרכז בקרה ומפת הגדרות מערכת**, כולל שלטים ואביזרים.
- **יציאה למסך הבית המקורי וחזרה** בלי מחשב.
- **עדכונים:** בדיקה מול GitHub, אימות סכום ביקורת ומפתח חתימה, התקנה רק באישורך. הסידור והמיפויים נשמרים.
- **העברה לסטרימר אחר:** ברשת הביתית עם קוד של 4 ספרות, מקישור, או מקובץ גיבוי.

### התקנה
בסטרימר, בלי מחשב: מתקינים את **Downloader** מ־Google Play, פותחים ומקלידים את הכתובת:

<div dir="ltr">

```
https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk
```

</div>

ואז ממשיכים לפי מסך ההגדרה. כל השלבים, ההתקנה ממחשב, והוראות לסוכני AI: **[INSTALL.md](INSTALL.md)**.

### פרטיות
בלי חשבון, בלי אנליטיקה, בלי פרסומות. Horizon קורא רק איזה כפתור נלחץ, אף פעם לא את תוכן המסך. פרטים: [PRIVACY.md](PRIVACY.md).

</div>
