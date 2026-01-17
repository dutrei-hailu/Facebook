Firebase integration steps for this project

1) Add Firebase config files (Android)
- Download `google-services.json` from your Firebase project (Project settings -> General -> Add app -> Android).
- Place it at `android/app/google-services.json`.
- Ensure your Android app package name in Firebase matches `applicationId` in `android/app/build.gradle.kts`.
- Add the Google Services plugin if not present:
  - In `android/build.gradle.kts` add the classpath for com.google.gms:google-services in the `dependencies` section (buildscript/plugins block depending on your Gradle setup).
  - In `android/app/build.gradle.kts` apply the plugin by adding `id("com.google.gms.google-services")` to the plugins block (or the legacy `apply` if using Groovy).

2) Add Firebase config files (iOS)
- Download `GoogleService-Info.plist` from your Firebase project (Project settings -> iOS app) and add it to `ios/Runner` in Xcode (ensure it's included in the Runner target).

3) Web / FlutterFire CLI option
- For web or to get strongly-typed options, install and run the FlutterFire CLI:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

- The CLI will generate `lib/firebase_options.dart`. If you use it, replace `Firebase.initializeApp()` calls with `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)`.

4) Enable sign-in providers
- In the Firebase Console -> Authentication -> Sign-in method:
  - Enable "Email/Password".
  - Enable "Google" and configure the OAuth client IDs. For Android make sure the SHA-1 (and SHA-256) fingerprint for your app is added in the Firebase project settings.

5) Dependencies & get packages
- This repo already includes `firebase_core`, `firebase_auth`, and `google_sign_in` in `pubspec.yaml`. Run:

```bash
flutter pub get
```

6) Android Google Sign-In notes
- For Google Sign-In to work on Android, you must add your app's SHA-1 fingerprint to the Firebase project (available from `keytool` or from your Play Console if using a release key).
- If you encounter the "DEVELOPER_ERROR" when signing in, verify OAuth client configuration and SHA keys.

Additional: Generating SHA-1 / SHA-256 fingerprints
- Debug keystore (macOS / Linux):

```bash
keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore -storepass android -keypass android
```

- Release keystore (replace paths/passwords):

```bash
keytool -list -v -keystore /path/to/your-release-key.jks -alias your_alias
```

Copy the SHA-1 and SHA-256 values and add them in Firebase Console -> Project settings -> Your app -> Add fingerprint.

Generating `lib/firebase_options.dart`
- Preferred: run the FlutterFire CLI which auto-generates a properly formatted `lib/firebase_options.dart`:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

- Manual: I added a placeholder `lib/firebase_options.dart` (replace placeholders with your values) if you prefer to not use the CLI.

7) Run the app
- After adding the platform config files and running `flutter pub get`:

```bash
flutter run
```

8) Troubleshooting
- If Firebase initialization fails at runtime, check the device logs for missing config files or invalid bundle IDs.
- For web, ensure you initialize with `firebase_options.dart` or pass `FirebaseOptions` explicitly.

If you want, I can:
- Add sample `lib/firebase_options.dart` placeholders for web (requires your Firebase credentials).
- Patch Gradle files automatically to apply the Google Services plugin (I can do this after you confirm you want me to modify Gradle files).

