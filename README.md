# Attendance Register - APK build

1. Upload everything in this folder (including `.github`, `www`, `assets`, `package.json`, `capacitor.config.json`) to a GitHub repo, branch `main`.
2. Actions tab -> "Build APK" runs automatically (or Run workflow).
3. After ~5-8 minutes: open the run -> Artifacts -> download `attendance-register-apk` -> extract `app-debug.apk`.
4. Install on the phone (allow "Install unknown apps") and allow Camera.
5. First time you open Workers / Report / Backup, the app asks you to set a 4-digit owner PIN.

Changing the app later: replace `www/index.html` and push. To change the icon: replace the 3 PNGs in `assets/` (1024x1024).
