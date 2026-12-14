# Supported devices

| Device | Status | Notes |
|---|---|---|
| **GoTV GO710FR** (Android 14) | ✅ **Tested** (three streamers) | All features, including GoTV remote buttons (MyStream, YouTube, Netflix, Prime Video, JioCinema…) and the GoTV remote pairing screen |
| Other GoTV / SDT streamers | 🟡 Expected | Same remote and vendor key handler; GoTV mappings apply automatically. Not tested |
| Chromecast with Google TV 4K | 🟡 Expected | Generic profile: no button mappings until you learn them; the YouTube/Netflix buttons keep Google's behavior. Not tested |
| Chromecast with Google TV HD | 🟡 Expected | As above; 1.5 GB RAM, starts with a plain wallpaper (photos can be turned on). Not tested |
| Other Android TV / Google TV, Android 8+, ARM | 🟡 Expected | Generic profile. Settings shortcuts appear only when the screen exists on the device. Not tested |
| x86 Android TV boxes, phones, tablets | ❌ Not supported | Horizon is built for ARM TV devices |

**Tested** means checked on real hardware for this release. **Expected** means the same Android TV building blocks are present but nobody has confirmed it yet: please open an issue with what works and what does not.

How Horizon adapts: it detects the GoTV remote by its key handler (`com.sdt.globalkey`), Chromecast by its model name, and shows a system settings shortcut only if that screen exists and opens without extra permissions. GoTV button mappings are never applied on other devices.

<div dir="rtl">

**בעברית:** ✅ נבדק בפועל: GoTV GO710FR. 🟡 צפוי לעבוד (לא נבדק): סטרימרים אחרים של GoTV, ‏Chromecast with Google TV ‏(HD ו־4K) ומכשירי Android TV אחרים עם Android 8 ומעלה ומעבד ARM. מיפויי GoTV לא מופעלים במכשירים אחרים.

</div>
