# Mera Khata — Udhar Bahi Khata (Android)

Khata Book jaisa offline app: customers/suppliers ka udhar–jama hisaab, WhatsApp reminder,
cashbook (rokad bahi), reports, CSV export, backup/restore, PIN lock, Hindi/English.
Saara data phone mein hi rehta hai (internet ki zaroorat nahi).

## APK kaise banayein (Option 1 — GitHub, bina kuch install kiye)
1. github.com par free account banayein → **New repository** (naam: `mera-khata`).
2. **Add file → Upload files** → is ZIP ke andar ki saari files/folders drag karke upload karein
   (`.github` folder bhi zaroori hai) → **Commit changes**.
3. Repository mein **Actions** tab kholiye → "Build Mera Khata APK" automatically chalega (~5 min).
4. Green ✓ aane par run kholiye → neeche **Artifacts → MeraKhata-APK** download karein.
5. ZIP kholke `MeraKhata.apk` phone mein bhejiye → install karein
   (phone poochega "Install unknown apps" — allow karein).

Note: Agar `.github` folder upload na ho (hidden folder), to GitHub par **Add file → Create new file**,
naam `.github/workflows/build-apk.yml` likhein aur is project ki wahi file ka content paste karein.

## Option 2 — Android Studio
Project folder Android Studio mein **Open** karein → **Build → Build App Bundle(s)/APK(s) → Build APK(s)**.

## App ka design badalna
Poora app `app/src/main/assets/index.html` mein hai (HTML/JS). Isse badal ke dobara build karein.

## Play Store ke liye
Abhi APK debug key se sign hai (direct install ke liye theek). Play Store par daalne ke liye
apna keystore banakar `app/build.gradle` mein `signingConfig` badlein.
