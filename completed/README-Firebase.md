# Firebase setup

This project is already pointed at Firebase project `book-tracker-59c2a` through `GoogleService-Info.plist`. The Xcode target links Firebase Auth, Firebase Core, and Cloud Firestore through Swift Package Manager.

Before using accounts, enable **Email/Password** under Firebase Authentication → Sign-in method and create a **Cloud Firestore** database. Publish the included `firestore.rules` rules to the database. Those rules restrict each profile and private library document to its matching authenticated UID.

The app stores profile fields at `users/{uid}` and the user's encoded library at `users/{uid}/private/library`. The library includes books, status history, reading sessions, notes, shelves, goals, and preferences. No Google or Apple social sign-in buttons are shown because those providers need additional provider credentials and URL scheme setup.

## Signup troubleshooting

The signup screen now reports the Firebase error domain and code, and writes stage-specific diagnostics to the Xcode console while filtering common credential fields. If Authentication account creation itself fails, verify in Firebase Console that Email/Password is enabled, that the iOS app's registered bundle ID exactly matches `com.sem3.Book-Tracker`, and that the API key in `GoogleService-Info.plist` is valid for the Firebase project. If account creation succeeds but Firestore profile setup fails, create the Firestore database and publish `firestore.rules`. A Firestore/profile failure no longer reports the already-created Authentication account as a failed signup.
