# 💊 MedicAlly

**A medicine-reminder mobile app paired with an automatic medicine dispenser.**

MedicAlly is a research project made of two parts:

1. **Hardware:** an automatic medicine dispenser that releases the right dose at the scheduled time.
2. **Mobile app (this repo):** a Flutter app for setting up the dispenser, adding medicines and dosing schedules, and reminding users to take them.

<p align="center">
  <img width="260" alt="MedicAlly welcome screen" src="https://github.com/user-attachments/assets/2eb202c8-9144-46e4-8c0b-79f079d740a4" />
  &nbsp;&nbsp;
  <img width="260" alt="MedicAlly home screen" src="https://github.com/user-attachments/assets/73193410-1491-4414-8b4e-589a2276e80b" />
</p>

## Features

- **Accounts:** sign up and log in with Firebase Authentication, phone-number OTP verification, and a forgot-password flow
- **Dispenser setup:** a guided, step-by-step flow to find and connect the ESP-based dispenser
- **Medicines & schedules:** add medicines and dosing schedules, stored per user in Cloud Firestore
- **Reminders:** scheduled local notifications with time-zone handling
- **Dashboard:** today's doses plus a calendar timeline of upcoming intake
- Light and dark splash screens and an animated, polished UI

## Tech stack

| Area | Tools |
| --- | --- |
| App | Flutter, Dart |
| State & routing | GetX, Provider, go_router |
| Backend | Firebase Auth, Cloud Firestore |
| Notifications | flutter_local_notifications, flutter_timezone |
| UI | flutter_staggered_animations, calendar_timeline, Material Symbols |

## Project structure

```
lib/
├── main.dart
├── providers/          # app-wide state (e.g. add-medicine form)
├── services/           # notification scheduling
└── src/
    ├── features/
    │   ├── authentication/   # welcome, login, sign-up, OTP, forgot password
    │   └── core/             # dashboard, medicines, schedules, profile, dispenser setup
    ├── repository/      # Firebase auth & data access
    ├── common_widgets/
    ├── constants/
    └── utils/
```

## Getting started

```bash
flutter pub get
flutter run
```

The app expects a Firebase project. To use your own, run `flutterfire configure`. It regenerates `lib/firebase_options.dart` and the platform config files.

## App Images
### Welcome Page
<img width="1080" height="2246" alt="Screenshot_20230521-230556_MedicAlly" src="https://github.com/user-attachments/assets/2eb202c8-9144-46e4-8c0b-79f079d740a4" />

### Home Page
<img width="1080" height="2246" alt="Screenshot_20230521-230409_MedicAlly" src="https://github.com/user-attachments/assets/73193410-1491-4414-8b4e-589a2276e80b" />
