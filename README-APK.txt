WEDDING EXPENSE MANAGER — ANDROID APK PROJECT

This is an Android Studio / Gradle project that wraps your existing Wedding Expense Manager in a local Android WebView app.

BUILD APK USING GITHUB ACTIONS (NO ANDROID BUILD TOOLS NEEDED ON YOUR PHONE)
1. Download and extract this ZIP.
2. Create a GitHub repository and upload all files/folders in this project to the repository root.
3. Open the repository's Actions tab.
4. If prompted, enable GitHub Actions.
5. Select "Build Android APK" and press "Run workflow" (or push to main to trigger automatically).
6. Open the completed workflow run, find Artifacts, and download "Wedding-Expense-Manager-APK".
7. Extract the artifact ZIP on your Android phone and tap app-debug.apk to install. Allow Chrome/Files to install unknown apps if Android asks.

APP BEHAVIOR
- All app UI is bundled locally; it does not need a website or internet after installation.
- Vendor and payment data use WebView localStorage on the device.
- JSON backup import uses Android's file picker.
- JSON and CSV exports are saved in the app's Documents folder. A toast shows the saved path.
- This is a debug APK for personal use. It is not a Play Store release or a production-signed APK.

IMPORTANT DATA MIGRATION
Before switching, export a JSON backup from your existing HTML app. After installing this APK, use Import backup in the app to restore it. Browser storage does not automatically transfer into an Android app's private WebView storage.

SECURITY / PRIVACY
The app asks for no internet permission and stores records locally. Keep exported backups somewhere safe. Uninstalling the app or clearing its app data can erase locally stored records.
