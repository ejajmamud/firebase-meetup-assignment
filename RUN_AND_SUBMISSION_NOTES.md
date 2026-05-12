# Firebase Meetup Assignment

Student: Md Ejaj Mahmud

This folder contains the completed Flutter Firebase meetup app for the assignment codelab. It includes:

- Firebase initialization through `lib/firebase_options.dart`
- Email/password authentication UI
- RSVP sign-in/profile flow
- Guestbook message write support
- Realtime guestbook message reading
- Attendee yes/no tracking and attendee count
- Firestore rules in `firestore.rules`

## Verified Locally

The project was adjusted to work with the installed local SDK:

- Flutter 3.10.0
- Dart 3.0.0
- Firebase project: `firebase-meetup-ejaj-2026`
- Firebase Auth: Email/Password provider enabled
- Cloud Firestore: default database created in `asia-southeast1`

Checks completed:

```powershell
flutter pub get
flutter analyze
flutter test
firebase deploy --only auth
firebase deploy --only firestore:rules
```

Result:

- `flutter analyze`: No issues found
- `flutter test`: All tests passed
- Firebase Auth signup: Verified
- Firestore guestbook write with authenticated user: Verified
- Firestore attendee RSVP write with authenticated user: Verified

## Firebase Project Setup

The live local app was tested against Firebase project `firebase-meetup-ejaj-2026`.
Firebase API keys are intentionally not committed to the public repository.

Configured files:

- `lib/firebase_options.dart` reads Firebase values from `--dart-define`
- `android/app/google-services.example.json` shows the Android config shape
- `android/app/google-services.json` is local-only and ignored by Git
- `.firebaserc`
- `firebase.json`
- `firestore.rules`

If the emulator previously showed:

```text
[core/no-app] No Firebase App '[DEFAULT]' has been created
```

restart the app after pulling these Firebase config changes.

Run the app:

```powershell
flutter run `
  --dart-define=FIREBASE_PROJECT_ID=your-project-id `
  --dart-define=FIREBASE_MESSAGING_SENDER_ID=your-sender-id `
  --dart-define=FIREBASE_STORAGE_BUCKET=your-storage-bucket `
  --dart-define=FIREBASE_WEB_API_KEY=your-web-api-key `
  --dart-define=FIREBASE_WEB_APP_ID=your-web-app-id `
  --dart-define=FIREBASE_AUTH_DOMAIN=your-auth-domain `
  --dart-define=FIREBASE_MEASUREMENT_ID=your-measurement-id `
  --dart-define=FIREBASE_ANDROID_API_KEY=your-android-api-key `
  --dart-define=FIREBASE_ANDROID_APP_ID=your-android-app-id
```

For Android builds, keep the real `android/app/google-services.json` locally or
regenerate it with FlutterFire/Firebase tooling. Do not commit it to Git.

## Submission Evidence To Capture

After Firebase is configured, capture screenshots showing:

- Home page before sign-in with RSVP button
- Register/sign-in screen
- Home page after sign-in with Logout/Profile buttons
- YES/NO RSVP selection and attendee count
- Guestbook message entry and displayed realtime messages
- Firebase Console Authentication user
- Firestore `guestbook` collection
- Firestore `attendees` collection
- Firestore rules screen
