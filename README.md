# Flutter Messaging App (Flash Chat)

A group chat app built with Flutter and Firebase. Users register or log in with an email and password, then send and receive messages in a shared chat that updates in real time.

> Course project: I built this while working through The App Brewery's Flutter course, starting from their Flash Chat starter project. The logo and base project files come from the course.

## Features

- Email and password registration and login with Firebase Authentication
- Live message feed from Cloud Firestore, ordered by server timestamp
- Message bubbles that change side and color depending on who sent them
- Empty messages are ignored
- Animated welcome screen with a shared logo transition into the login and registration screens

## How it works

| File | What it does |
| --- | --- |
| `lib/main.dart` | Starts Firebase and defines the app's four routes |
| `lib/screens/welcome_screen.dart` | Animated landing screen |
| `lib/screens/registration_screen.dart` | Creates an account |
| `lib/screens/login_screen.dart` | Signs in an existing user |
| `lib/screens/chat_screen.dart` | Listens to the `messages` collection with a `StreamBuilder` and sends new messages |

Each message is stored in Firestore with its text, the sender's email and a server timestamp.

## Built with

Flutter, Dart, Firebase Authentication, Cloud Firestore

## Running it

1. Install [Flutter](https://docs.flutter.dev/get-started/install).
2. Create a Firebase project, turn on email and password sign-in, and create a Firestore database.
3. Add your own Firebase config files: `ios/Runner/GoogleService-Info.plist` for iOS and `android/app/google-services.json` for Android. They are left out of this repository on purpose.
4. Run:

```bash
flutter pub get
flutter run
```

## Known issues and next steps

- The close button on the chat screen does not sign the user out yet
- The loading spinner stays on screen after a failed login
- Show login and registration errors to the user instead of only printing them
- Add automated tests
