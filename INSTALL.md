# Installing Horizon

- [On the streamer, no computer](#on-the-streamer-no-computer) (recommended)
- [The setup screen](#the-setup-screen)
- [Android 13+: "Allow restricted settings"](#android-13-allow-restricted-settings)
- [Ad blocking (optional)](#ad-blocking-optional)
- [With a computer (Mac, Windows, Linux)](#with-a-computer)
- [Horizon as the screensaver](#horizon-as-the-screensaver)
- [Updating](#updating) · [Moving to another streamer](#moving-to-another-streamer) · [Removing Horizon](#removing-horizon)
- [For AI agents](#for-ai-agents)
- [בעברית](#התקנה-בעברית)

## On the streamer, no computer

1. On the streamer open **Google Play**, search **Downloader** (by AFTVnews) and install it.
2. Open Downloader and type the address:
   ```
   https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk
   ```
3. Android asks to allow Downloader to install apps: **Settings** opens; turn on **Allow from this source**, then press BACK.
4. Press **Install**, then **Open**. Horizon's setup screen opens.
5. Optional: delete the downloaded file in Downloader, and turn "Allow from this source" off again for Downloader.

Other ways to get the file onto the streamer: a USB stick with a file manager, or "Send files to TV". Check the file against `SHA256SUMS.txt` on the release page if you can.

## The setup screen

Every step shows its state and opens the system screen where **you** approve it. Nothing changes silently.

| Step | What you do | Computer needed? |
|---|---|---|
| Language | Hebrew / English | No |
| Device check | Shows the model and whether it was tested | No |
| Remote buttons | Settings › Accessibility › Horizon remote buttons › On. Horizon reads key presses only, never screen content | No (Android 13+: see below) |
| Horizon as Home | Android asks which app is Home | No |
| SmartTube (optional) | Allow Horizon to install apps, then confirm Android's install screen | No |
| Ad blocking (optional) | See below | One command, or the router |
| Updates and transfer | Copy settings from another streamer, check for updates | No |

## Android 13+: "Allow restricted settings"

Android protects apps installed from a file. If the Horizon switch in Accessibility is grey:

1. Try to turn it on once and close the message.
2. Setup screen › **Switch is grey? Allow restricted settings** (opens Horizon's app info).
3. Open the menu (⋮ at the top, or scroll to the end) and choose **Allow restricted settings**. Confirm.
4. Go back to Accessibility and turn Horizon on.

Updates installed from inside Horizon keep this permission.

## Ad blocking (optional)

Horizon can show, but not change, the streamer's Private DNS. It does not hold the permission to change network settings, on purpose.

- **What it does:** AdGuard DNS blocks ad and tracker addresses for the whole streamer.
- **What it does not do:** it does not block ads inside YouTube (use SmartTube) or ads served from the same address as the video; a few apps may misbehave; it does not protect other devices.
- **Streamer with a Private DNS screen** (Settings › Network › Private DNS): choose "Private DNS provider hostname" and type `dns.adguard-dns.com`.
- **Streamer without one (e.g. GO710FR):** one command from a computer, with the undo printed first:
  ```sh
  ./horizon-install.sh dns-on      # Windows: horizon-install.ps1 dns-on
  ./horizon-install.sh dns-off     # undo
  ./horizon-install.sh dns-status
  ```
- **Or the router:** set its DNS to AdGuard DNS (affects every device at home).
- **Or skip it.**

## With a computer

Needs Android platform-tools (`adb`). On the streamer: Settings › Device Preferences › About › press **Build** 7 times, then Developer options › **Network debugging** on. Note the address it shows.

Mac / Linux:
```sh
adb connect <streamer-address>:5555
./horizon-install.sh install       # checks model, ABI and SHA-256, installs with -r, never -g
./horizon-install.sh keys-on       # optional: remote buttons, asks first and prints the undo
./horizon-install.sh import horizon-backup.json   # optional
```
Windows (PowerShell):
```powershell
adb connect <streamer-address>:5555
powershell -ExecutionPolicy Bypass -File horizon-install.ps1 install
```
Turn Network debugging off again when you are done.

## Horizon as the screensaver

With the remote only: Android **Settings › Device Preferences › Screen saver › Screen saver › Horizon landscapes**. "When to start" sets the idle time; "Start now" shows it at once. If your streamer still shows Google Backdrop (Ambient mode), this is where you switch. To go back, choose the original screensaver on the same screen.

Horizon's own settings (Horizon › Settings): photos or videos, category, clock, **nature sound** on/off, its volume (does not change the TV volume), "Mute during other playback", "Only videos with nature sound", and an offline pack for streamers with a weak connection. A video app that is playing keeps the screensaver away; that is up to the app, as on every Android TV.

## Updating

Horizon › Settings › **Updates and transfer** › Check for updates › Download and install. Works from Horizon 1.3.0 on, with developer options and network debugging off. Horizon downloads the new version from this repository's releases, checks its SHA-256 and that it is signed with the same key, and then Android asks you to confirm. Your layout, wallpapers, remote mappings and settings stay. A daily check is on by default and can be turned off on the same screen. Horizon never installs anything on its own.

## Moving to another streamer

Both streamers on the same home network: on the old one **Send my settings** (shows a 4-digit code), on the new one **Receive settings**, pick the streamer, type the code, confirm. Or import from an `https` link to a backup file. Backups hold the layout, folders, hidden apps, wallpaper, language and remote mappings; never accounts, passwords or network settings.

## Removing Horizon

Horizon › Settings › Home screen › **Remove Horizon** (press twice): HOME goes back to the original launcher and Android's app info opens; press **Uninstall**. Nothing else on the streamer changes. If you turned ad blocking on, run `dns-off` (or undo the router setting). SmartTube stays installed unless you remove it.

With a computer: `./horizon-install.sh uninstall`.

## For AI agents

Rules for an agent installing Horizon for a user:

1. Never root, unlock the bootloader, flash firmware, or disable/uninstall system apps or the original launcher.
2. Run `adb devices -l` first; act only on the device the user named. Do not store serials or IP addresses in files.
3. Download only from `https://github.com/omryarad/Horizon/releases`. Verify `SHA256SUMS.txt` and the signing certificate SHA-256 in [SECURITY.md](SECURITY.md) (`apksigner verify --print-certs`).
4. Install with `adb install --user 0 -r Horizon.apk`. Never `-g`, never grant permissions on the user's behalf.
5. Accessibility (`keys-on`), Private DNS (`dns-on`) and Home are system changes: ask the user for each, and print the undo command first (the scripts do this).
6. Before and after: check `adb shell cmd role get-role-holders android.app.role.HOME` and report it.
7. Leave the user's settings alone; to move them, use the in-app transfer or `export`/`import`.

---

<div dir="rtl">

## התקנה בעברית

### בסטרימר, בלי מחשב
1. ב־Google Play בסטרימר מחפשים **Downloader** (של AFTVnews) ומתקינים.
2. פותחים את Downloader ומקלידים את הכתובת: `https://github.com/omryarad/Horizon/releases/latest/download/Horizon.apk`
3. Android יבקש לאשר ל־Downloader להתקין אפליקציות: מפעילים **אישור מהמקור הזה** וחוזרים עם BACK.
4. לוחצים **התקנה** ואז **פתיחה**. מסך ההגדרה של Horizon נפתח.
5. רשות: מוחקים את הקובץ ב־Downloader ומכבים שוב את האישור.

### מסך ההגדרה
כל שלב מציג את מצבו ופותח את מסך המערכת שבו **אתם** מאשרים: שפה, בדיקת מכשיר, כפתורי השלט (נגישות), Horizon כמסך הבית, SmartTube (רשות), חסימת פרסומות (רשות), עדכונים והעברה.

### "אישור הגדרות מוגבלות" (Android 13 ומעלה)
אם המתג של Horizon בנגישות אפור: מנסים להפעיל פעם אחת וסוגרים את ההודעה; במסך ההגדרה לוחצים **המתג אפור? אישור הגדרות מוגבלות**; בתפריט (⋮ למעלה או בסוף הדף) בוחרים **אישור הגדרות מוגבלות** ומאשרים; חוזרים לנגישות ומפעילים.

### חסימת פרסומות (רשות)
Horizon מציג את מצב ה־DNS אבל לא משנה אותו. AdGuard DNS חוסם כתובות של פרסומות ומעקב לכל הסטרימר, אבל לא את הפרסומות בתוך YouTube (לזה יש SmartTube). בסטרימר בלי מסך Private DNS (כמו GO710FR) ההפעלה היא פקודה אחת ממחשב: `horizon-install.sh dns-on`, והביטול `dns-off`. אפשר גם בנתב, או לוותר.

### Horizon כשומר המסך
עם השלט בלבד: הגדרות Android › העדפות מכשיר › שומר מסך › שומר מסך › **נופי Horizon**. "מתי להתחיל" קובע את זמן ההמתנה, ו"התחל עכשיו" מציג מיד. אם עדיין מוגדר Google Backdrop, זה המקום להחליף. לחזרה בוחרים את שומר המסך המקורי באותו מסך. בהגדרות Horizon: תמונות או סרטונים, שעון, **צלילי טבע** (הפעלה וכיבוי), עוצמה נפרדת (לא משנה את עוצמת הטלוויזיה), השתקה אוטומטית בזמן ניגון אחר, ו"רק סרטונים עם צלילי טבע".

### עדכון
Horizon › הגדרות › **עדכונים והעברה** › בדיקת עדכונים › הורדה והתקנה. עובד מ־Horizon 1.3.0 ואילך, גם כשמצב המפתחים וניפוי הבאגים ברשת כבויים. העדכון נבדק (סכום ביקורת ומפתח חתימה) ומותקן רק אחרי אישור שלכם. ההגדרות נשמרות.

### העברה לסטרימר אחר
שני הסטרימרים באותה רשת: בישן **שליחת ההגדרות שלי** (מוצג קוד בן 4 ספרות), בחדש **קבלת הגדרות**, בוחרים, מקלידים את הקוד ומאשרים.

### הסרה
Horizon › הגדרות › מסך הבית › **הסרת Horizon** (שתי לחיצות): HOME חוזר ל־Launcher המקורי ונפתח מסך פרטי האפליקציה, שבו לוחצים **הסרת התקנה**. אם הפעלתם חסימת פרסומות, מריצים `dns-off`.

</div>
