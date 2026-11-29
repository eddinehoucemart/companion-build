# Companion - Android app project

Not compiled or tested yet: this project builds the APK for you.

## Easiest way: build online with GitHub (nothing to install)
1. Create a free account on github.com and a new repository (private is fine).
2. Upload ALL files of this folder to it, including the hidden `.github` folder (drag and drop the folder contents).
3. Open the repository's **Actions** tab, choose **Build APK**, click **Run workflow**. It takes 5 to 10 minutes.
4. Open the finished run, download **companion-apk**, unzip it: you get `app-debug.apk`.
5. Send the file to the phone (Drive, USB, e-mail), open it, and allow "Install unknown apps" when Android asks.
6. First launch: allow the microphone and notifications. If reminders do not ring, allow "Alarms & reminders" for Companion in the phone's app settings.

## With Android Studio instead
Install Node 20, JDK 21 and Android Studio, then in this folder:
```
npm install
npx cap add android
bash scripts/patch-android.sh
npx cap sync android
npx cap open android      # then press Run in Android Studio
```

## Good to know
- This is a *debug* APK for testing. Google Play needs a signed release (AAB), a developer account, a privacy policy, and a justification for exact alarms.
- Change `appId` in `capacitor.config.json` to your own before publishing (for example `com.yourname.companion`).
- To edit the app, change `www/index.html` and rebuild.
