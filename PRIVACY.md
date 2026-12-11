# Privacy

Horizon has no account, no analytics, no ads and no server of its own. It collects nothing about you.

## What stays on the streamer
Your layout, folders, hidden apps, wallpaper and screensaver choices, language and remote mappings are stored in Horizon's private storage on the streamer. A backup file, if you export one, is saved in `Download/Horizon` on the streamer. Backups never contain accounts, passwords or network settings.

## Remote buttons (Accessibility)
Horizon's accessibility service receives key presses so it can run your mappings, and the name of the app in front so it can respect per-app rules. It cannot read screen content (`canRetrieveWindowContent=false`), and nothing it sees leaves the streamer.

## Network connections
| When | To | What is sent |
|---|---|---|
| Update check (daily, can be turned off; or when you press Check) | github.com | A normal web request for `update.json`. Nothing about you or your apps |
| Downloading an update you chose | github.com | A normal download request |
| Wallpapers and screensaver | upload.wikimedia.org, thumb.wikimedia.org | Normal image/video requests |
| SmartTube install, only if you choose it | f-droid.org | A normal download request |
| Importing from a link you typed | that address | A normal download request |
| Sending settings to another streamer | your home network only | The backup document, only to a streamer that enters the 4-digit code |

These servers see your IP address like any website does; Horizon adds no identifiers.

## Permissions
Internet and network state (the connections above), and "install apps" (SmartTube and Horizon updates, each confirmed by you on Android's own screen). No microphone, camera, location, contacts, storage or Bluetooth permission.

## Contact
Questions: open an issue in this repository.

---

<div dir="rtl">

# פרטיות

ל־Horizon אין חשבון, אין אנליטיקה, אין פרסומות ואין שרת משלו. הוא לא אוסף שום מידע עליך.

- **מה נשאר בסטרימר:** הסידור, התיקיות, האפליקציות המוסתרות, הרקע, שומר המסך, השפה ומיפויי השלט. קובץ גיבוי, אם ייצאת, נשמר ב־`Download/Horizon`. אין בו חשבונות, סיסמאות או הגדרות רשת.
- **כפתורי השלט (נגישות):** השירות מקבל רק לחיצות כפתורים ואת שם האפליקציה שבחזית. הוא לא יכול לקרוא את תוכן המסך, ושום דבר לא יוצא מהסטרימר.
- **חיבורי רשת:** GitHub (בדיקת עדכונים והורדתם), Wikimedia Commons (תמונות וסרטונים), F-Droid (רק אם בחרת להתקין SmartTube), כתובת שהקלדת לייבוא, והרשת הביתית בלבד בהעברת הגדרות לסטרימר אחר. לא נשלח שום מזהה.
- **הרשאות:** אינטרנט, מצב רשת, והתקנת אפליקציות (SmartTube ועדכוני Horizon, כל אחת באישורך במסך של Android). אין הרשאת מיקרופון, מצלמה, מיקום, אנשי קשר, אחסון או Bluetooth.

</div>
