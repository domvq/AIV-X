# AIV X on Google Play: setup guide (no Android Studio needed)

The Android app is the same Capacitor shell as the iPhone app: it loads aiv-x.com and adds native Google sign-in,
push notifications, haptics, the Android back button, and an offline screen. GitHub Actions builds a signed
`.aab` (the file Google Play wants) in the cloud.

Package name: `com.aiverse.aivx` (same as the iPhone bundle ID). It can never change after the first upload.
Target: Android 16 (API level 36), which is what Google Play requires for new apps.

---

## 1. Upload key (already made for you)

`AIVX-android-upload-key.zip` holds `aivx-upload.jks` and a text file with its password and base64 text.
Keep both private and backed up. Don't put them in the repo (`mobile/.gitignore` blocks them).
Google Play re-signs your app with its own key (Play App Signing), so if you ever lose this upload key,
Google can reset it.

## 2. Firebase (console.firebase.google.com > project aiv-x-21aba)

1. **Project settings > General > Add app > Android**. Package name `com.aiverse.aivx`, nickname `AIV X Android`.
   In "Debug signing certificate SHA-1", paste the **SHA-1 from the upload key text file**. Register the app.
2. Still in Project settings, open the new Android app > **Add fingerprint** and add the upload key's **SHA-256** too.
3. Later, after your first upload (step 5), add Google Play's own key here as well: Play Console >
   **Test and release > App integrity > App signing** shows an "App signing key certificate" SHA-1 and SHA-256.
   **Google sign-in in the store version only works once these are added.** Download `google-services.json` again afterwards.
4. Download **google-services.json**. Open it in Notepad and check it has `"client_type": 3` somewhere (that's the
   web client Google sign-in needs). If not, check Google is on in Authentication > Sign-in method and download again.
5. Push notifications need nothing else on Android. Firebase Cloud Messaging works with just `google-services.json`.

## 3. GitHub secrets (github.com/domvq/AIV-X > Settings > Secrets and variables > Actions > New repository secret)

| Secret | What to paste |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | the long base64 line from the upload key text file |
| `ANDROID_KEYSTORE_PASSWORD` | the password from the same file |
| `ANDROID_KEY_ALIAS` | `upload` |
| `GOOGLE_SERVICES_JSON` | open `google-services.json` in Notepad and paste everything |

When you add Play's key fingerprints in step 2.3, update `GOOGLE_SERVICES_JSON` with the new download.

## 4. Build the .aab

GitHub > **Actions > Android app > Run workflow**. Set the version (start with `1.0.0`), leave "Upload" off.
A run takes about 8-15 minutes. Open the finished run and download **aivx-android-aab** at the bottom.
Unzip it to get `AIVX-1.0.0-<number>.aab`. Each run gets a higher version code automatically.

## 5. Google Play Console (play.google.com/console)

1. **Create app**: name `AIV X`, default language English (United States), App, Free. Accept the declarations.
2. **Test and release > Testing > Closed testing > Create track** (or use "Alpha"). Create a new release, let Google
   manage the app signing key (Play App Signing, the default), and upload the `.aab`. Release notes: what's new.
3. Go back to Firebase step 2.3 and add Play's app signing fingerprints.
4. Fill in everything under **Grow users > Store presence** and **Policy and programs > App content** (list below),
   then send the release for review.

**If your developer account is a personal account made after November 13, 2023:** you must run that closed test with
at least 12 testers who stay opted in for 14 days in a row before you can apply for production. Invite 15-25 people
(friends, classmates, EMS coworkers) so a few dropping out doesn't reset the clock, and ask them to actually use the app.
Internal testing doesn't count toward this. After the 14 days: Dashboard > **Apply for production**.

## 6. App content and store listing checklist

- [ ] **Privacy policy:** `https://aiv-x.com/privacy.html`. Add push notifications and the AI providers listed in
      `AI_PROVIDERS` in `index.html`, the same as for Apple.
- [ ] **Account deletion:** in-app (Settings > Delete account) and the web URL `https://aiv-x.com/delete-account.html`.
- [ ] **Data safety:** collected and linked to the user: name, email, phone (if they use it), user IDs, device ID
      (push token), messages, photos, audio, files, app interactions. Encrypted in transit: yes. Users can request
      deletion: yes. Shared with: the AI service providers that process messages.
- [ ] **App access:** "All or some functionality is restricted". Give a working email + password test account.
- [ ] **Ads:** no ads (unless you add some).
- [ ] **Content rating:** answer the IARC questionnaire honestly (open-ended AI chat, user-generated content).
- [ ] **Target audience:** 18+ (matches your Terms).
- [ ] **Generative AI apps policy:** AI answers now have a **Report** (flag) button. Reports from signed-in users are
      saved in Firestore at `users/{uid}/reports`; guests get an email draft to team@aiverse.it.com. Check these regularly.
- [ ] **Payments:** the app hides AIV Pro upgrades (`NO_PAY`), so there's no Google Play Billing to set up yet.
      Selling AIV Pro inside the Android app later needs Google Play Billing.
- [ ] **Store listing:** short description (80 characters), full description, 512 x 512 icon (`play-icon-512.png`),
      1024 x 500 feature graphic, and at least 2 phone screenshots (1080 x 1920 or larger, 9:16).
      Show real features: chat, Build, the AI Verse apps. Don't name ChatGPT or Grok in the title or short description.
- [ ] **Category:** Productivity. Contact email: `team@aiverse.it.com`. Website: `https://aiv-x.com`.

## 7. Automatic uploads later (optional)

After the first manual upload, the workflow can upload new builds for you:
1. Google Cloud console > IAM > Service accounts > create one, then Keys > Add key > JSON.
2. Play Console > **Users and permissions > Invite new user** > the service account's email, with "Release apps to
   testing tracks" (and production, if you want) for AIV X.
3. Add the JSON file's full text as the `PLAY_SERVICE_ACCOUNT_JSON` secret.
4. Run the workflow with **Upload to Google Play** on. It uploads as a draft on the track you pick; roll it out in Play Console.

## Notifications

Android phones that turn notifications on join the topics **`all`** and **`android`** (iPhones join `all` and `ios`).
Send from Firebase console > Messaging the same way as for iPhone. Data keys `app` and `url` work the same.

## What's where

| File | What it does |
|---|---|
| `mobile/android/` | the Android project (made by `npx cap add android`) |
| `mobile/android/app/build.gradle` | version from the workflow, signing from secrets |
| `mobile/android/variables.gradle` | SDK levels (target 36), native Google sign-in on |
| `mobile/android/app/src/main/AndroidManifest.xml` | permissions, notification icon and channel |
| `mobile/android/app/src/main/java/com/aiverse/aivx/MainActivity.java` | creates the notification channel |
| `.github/workflows/android.yml` | cloud build > signed `.aab`, optional upload to Play |
| `index.html` (search `PLATFORM`) | iOS vs Android differences, Android back button |
