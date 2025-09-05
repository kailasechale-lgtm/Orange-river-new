Hotel Orange River - Android WebView App (Skeleton)

What this package contains:
- Android Studio project skeleton (app module)
- MainActivity loads local web app from: assets/www/index.html
- Simple placeholder adaptive icon (text O in circle)
- Package name: com.hotelorange.attendance
- App name: Hotel Orange River

How to produce a working APK (quick):
1) Install Android Studio on your computer.
2) Open this folder: HotelOrangeRiverApp in Android Studio.
3) IMPORTANT: Put your web app's production build (static files) into:
     app/src/main/assets/www/
   If the 'assets/www' folder doesn't exist, create it and copy all files (index.html, JS, CSS, assets).
   Note: The app expects index.html at that path and will load it offline.
4) Build > Build Bundle(s) / APK(s) > Build APK(s).
5) For testing use the debug APK. For publishing, create a release signing key and sign the APK.

Alternatively, use the included GitHub Actions workflow to auto-build a debug APK on GitHub Actions.
