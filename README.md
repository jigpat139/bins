# What's in your Storage?

Track what's inside your storage bins. Stick an NFC tag or a QR label on each bin; tap or scan it and that bin's
contents open on your phone, where you can add, edit, count and remove items. Bins sync across all your phones.

- **Android:** a real app with built-in NFC tag writing and reading, barcode/QR scanner, works offline.
- **iPhone:** the same app as a website you add to the home screen. Tapping a tag or scanning a QR label opens it.

## One-time setup

### 1. Let GitHub build everything (2 minutes)
1. In this repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. **Actions** tab → "Build app and website" → **Run workflow** (or just push any change).
3. After ~5 minutes you get:
   - the website: `https://YOUR-USERNAME.github.io/bins/`
   - the Android app: **Releases → latest → whats-in-your-bin.apk**

### 2. Turn on syncing (Supabase, free, ~10 minutes)
1. Create a project at supabase.com.
2. **SQL Editor → New query** → paste `web/setup.sql` → **Run**.
3. **Authentication → Users → Add user** for each person (email + password, tick "Auto confirm").
4. **Authentication → Sign In / Providers** → turn off "Allow new users to sign up".
5. **Project Settings → API**: you'll need the **Project URL** and the **anon public** key.
   Either paste them into each phone (⋯ menu → Share bins across phones), or put them in `web/config.js`
   once so every phone gets them automatically.

### 3. Photos in Google Drive (optional, ~15 minutes, one time)
Every bin and item can have photos (📷 buttons). They're always saved on the phone first; connect Google Drive to
back them up to a **"What's in your Bin — photos"** folder and show them on your other phones. Each file is named
like `Tent — in Garage camping (Garage, top shelf).jpg`, so searching Drive also tells you where things are.

1. Go to console.cloud.google.com → create a project (e.g. "Whats in your Bin").
2. **APIs & Services → Library** → search **Google Drive API** → **Enable**.
3. **APIs & Services → OAuth consent screen** (Google Auth Platform) → Get started → app name "What's in your Storage?",
   your email → Audience **External** → finish. Under **Audience → Test users** add your Gmail (and family members').
4. **Clients → Create client**:
   - **Android**: package name `app.bins.tracker`, SHA-1 `1E:BA:E1:F4:B8:04:B8:F4:D5:EA:01:77:2F:49:BE:99:C9:08:AC:AE`.
     That's all the Android app needs.
   - **Web application** (for iPhone/website): Authorized JavaScript origins `https://jigpat139.github.io`.
     Copy its **Client ID** into `web/config.js` as `googleClientId`. Until it's there, the website hides the
     Google Drive panel.
5. In the app: ⋯ → **Connect Google Drive**.

Photos are uploaded as "anyone with the link can view" so phones signed in to other Google accounts can show them.
The links are long random ids and aren't listed anywhere public.

### 4. Phones
- **Android:** open the website on the phone and tap ⋯ → *Get the Android app* (or download the APK from Releases),
  allow "install unknown apps" for your browser, install, open, ⋯ → sign in.
- **iPhone:** open the website in Safari → Share → *Add to Home Screen*, open it, ⋯ → sign in.

## Using it
- **New bin:** ＋ New bin. Add items; type `screws x20` to add 20 at once.
- **NFC tag:** open the bin → *Write to NFC tag* → hold the tag to the back of the phone (Android app).
  On iPhone use *Copy link* and write it with the free NFC Tools app.
- **QR label:** open the bin → *Show / print QR label* (print from a computer: ⋯ → print labels for all bins).
- **Existing barcode or tag:** scan it with 📷 (or tap an old tag in the Android app) and link it to a bin.
- **Find something:** type in the search box on the home screen.
- **Add lots at once:** `tent, headlamp x2, 4 batteries`, or tap 🎤 and say them (where the phone supports it).
- **Take it out / put back:** open an item → *Take it out* (who has it?). Home shows everything that's out.
- **Expiry, low stock, value:** set them on an item; home shows *expiring soon* and *running low* alerts.
- **Check contents:** More → *Check contents* to tick off what's really there and deal with what's missing.
- **Organise:** bin icons and colours, ★ favourites, filter by place, sort, categories, history of changes.
- **Spreadsheet:** ⋯ → *Spreadsheet (CSV)* → Export or Import. Import matches columns by name (Bin, Location, Item, Qty, Category…), adds new bins/items and updates existing ones; *Download a blank template* to start.
- **Share / print:** More → *Share the list* or *Print contents sheet*; ⋯ → *Export spreadsheet (CSV)*; tap *Stats* on home.

## Changing the app
- Everything the app does is in `web/index.html` (plain HTML/JS, no build step). Edit it, push, and both the
  website and the Android app rebuild automatically.
- Android-only NFC code: `android/app/src/main/java/app/bins/tracker/NfcBinPlugin.java`.
- The Android app is signed with a private key kept in the repository secret `ANDROID_SIGNING` (`password:base64 of
  the .p12`). Without it the website still builds and the Android build is skipped. Never commit a key.
- Builds up to app-12 used an older key that was public. They can't be updated in place: export a backup, uninstall,
  install the new build, then restore.
- The app asks for a buyer code once per phone. Codes come from polyscale3d.com (order email, or its owner page).

Libraries: Capacitor 8 (MIT), supabase-js 2.117.3 (MIT), html5-qrcode 2.3.8 (Apache-2.0), qrcode-generator 1.4.4 (MIT).
