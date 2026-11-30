# Health Diary: setup from your phone

Everything below can be done in Chrome on your Android phone. The app works
on its own (saved on the phone) as soon as Part 1 is done. Parts 2–3 add sync
between your two phones and photo-to-calories.

## Part 1: Put the app online (GitHub Pages, free)

1. Unzip `health-diary-web.zip` on your phone (Files app → tap the zip → Extract).
2. Go to github.com and create a free account.
3. Tap **+ → New repository**. Name it `health-diary` and set it to **Public**.
   (Only the app's code goes here. Your health data is never stored in GitHub.)
4. In the new repository tap **Add file → Upload files**, select ALL the files
   from the unzipped folder (index.html, sw.js, manifest.webmanifest, the icon
   PNG files), then tap **Commit changes**.
   Tip: use Chrome's "Desktop site" option if the upload button is hard to find.
5. Open **Settings → Pages**. Under *Branch*, choose `main` and `/ (root)`, then **Save**.
6. After a minute your app is live at:
   `https://YOUR-GITHUB-NAME.github.io/health-diary/`
7. Open that link in Chrome → menu (⋮) → **Install app** (or "Add to Home screen").
   Do the same on Shahana's phone.

## Part 2: Sync and Google sign-in (Firebase, free)

1. Open console.firebase.google.com → **Create a project** → name it `Health Diary`.
   You can switch Google Analytics off.
2. On the project home page tap the **Web** icon `</>` to add a web app.
   Name it `Health Diary Web`. Firebase shows a `firebaseConfig = { … }` block.
   **Copy that whole block.**
3. **Build → Authentication → Get started → Google → Enable → Save.**
4. Still in Authentication: **Settings → Authorized domains → Add domain** and add
   `YOUR-GITHUB-NAME.github.io`
5. **Build → Firestore Database → Create database** → choose a location
   (for example `europe-west` or `asia-south1`) → start in **production mode**.
6. In Firestore open the **Rules** tab, delete everything, paste the contents of
   `firestore.rules`, put in your Gmail address and Shahana's, then **Publish**.
7. Open the app → **Me → Sync & photo AI → Firebase settings**, paste the config
   block, tap **Save Firebase settings**, then **Sign in with Google**.
   Shahana does the same on her phone with her own Gmail.

## Part 3: Photo-to-calories (Gemini, free tier)

1. In the Firebase console open **AI Logic** (under Build or AI) → **Get started**.
2. Choose **Gemini Developer API** (the free option) and finish the steps.
3. That's it. Tap the camera in the app and snap your plate.
   If Google changes model names later, update it in **Me → Firebase settings → Gemini model**.

## Medicine reminders

- Tap **Me → Medicines → Turn on notifications**. These arrive while the app
  is open or recently used.
- For alarms that never miss, tap **Add … to Google Calendar** once for each dose.
  Google Calendar then reminds you every day.

## Later: putting it on the Play Store

1. Open pwabuilder.com, paste your app link, and tap **Package for stores → Android**.
2. Download the package, then upload the `.aab` file to Play Console →
   **Testing → Internal testing**, and add your and Shahana's Gmail addresses.
3. Keep the `assetlinks.json` file PWABuilder gives you, and upload it to your
   GitHub repository inside a folder named `.well-known`. This removes the
   browser address bar from the Play Store app.

## Updating the app

When I send you a new version, upload the changed files to the same GitHub
repository (Add file → Upload files → Commit). Phones pick up the update the
next time the app opens with internet.
