# Privacy Policy — GymWorkout

**Effective date:** May 10, 2025  
**Developer:** Fit_Krakow  
**App name:** GymWorkout  
**Package:** `com.fit_krakow.gymworkout`  
**Contact:** [@fitapp.fitness](https://www.instagram.com/fitapp.fitness/) on Instagram

---

## 1. Overview

GymWorkout is a strength training tracker application for Android. This Privacy Policy describes how the app handles your information. The short version: **we collect nothing. All your data stays on your device.**

---

## 2. Information We Do NOT Collect

GymWorkout does not collect, transmit, store externally, or share any of the following:

- Personal identification information (name, email, phone number, date of birth)
- Location data (GPS or network-based)
- Device identifiers (IMEI, advertising ID, hardware identifiers)
- Health or fitness data beyond what you manually enter
- Usage analytics or crash reports
- Financial or payment information
- Photos, camera, or microphone data
- Contacts or calendar data

---

## 3. Data Stored Locally on Your Device

GymWorkout stores the following data **exclusively on your device** in a local SQLite database (managed by Android Room):

| Data type | Purpose |
|---|---|
| Exercise library (208 exercises) | Pre-loaded from bundled assets; never sent anywhere |
| Workout sessions and logged sets | Your training history |
| Training plans you create | Your custom workout programs |
| Personal records | Calculated automatically from your logged sets |
| App settings (language, weight unit, rest timer, 1RM formula) | Stored in local preferences (DataStore) |

This data is **never uploaded, synchronized, or transmitted** to any server, cloud service, or third party.

---

## 4. Internet Access

GymWorkout **does not require and does not use an internet connection** for any feature. The app does not make any network requests. There are no remote APIs, no telemetry endpoints, and no background sync services.

---

## 5. Third-Party SDKs and Services

GymWorkout does not integrate any third-party SDKs that collect user data, including but not limited to:

- Analytics platforms (Firebase Analytics, Mixpanel, Amplitude)
- Advertising networks (AdMob, Meta Audience Network)
- Crash reporting services (Crashlytics, Sentry)
- Social login (Google Sign-In, Facebook Login)

The app uses only open-source Android libraries for UI and local data persistence (Jetpack Compose, Room, Hilt, DataStore). None of these libraries transmit data.

---

## 6. Permissions

GymWorkout requests no Android permissions. It does not access:

- Camera or microphone
- Location
- Contacts or calendar
- Storage (external)
- Network (no `INTERNET` permission declared)

---

## 7. Children's Privacy

GymWorkout does not knowingly collect any information from anyone, including children under the age of 13. Because the app collects no data whatsoever, it is safe for users of all ages.

---

## 8. Data Deletion

Because all data is stored locally on your device, you are in complete control:

- **Delete individual workouts** — use the delete button inside the History screen
- **Delete all app data** — go to Android Settings → Apps → GymWorkout → Storage → Clear Data
- **Delete all app data permanently** — uninstall the app; all local data is removed by Android automatically

We have no copies of your data and cannot restore it after deletion.

---

## 9. Data Security

Your workout data is stored in a standard SQLite database within the app's private storage on your device. This storage is sandboxed by Android and is not accessible to other applications. No additional encryption is applied, consistent with standard Android app development practice for non-sensitive local data.

---

## 10. Changes to This Policy

If we ever change this policy — for example, if a future version of the app introduces a feature that processes data differently — we will update the effective date at the top of this document and notify users through the app update description on Google Play.

We will never introduce data collection without prominently disclosing it and, where required by law, obtaining your explicit consent.

---

## 11. Contact

If you have any questions about this Privacy Policy or the GymWorkout app, you can reach us via Instagram:

**[@fitapp.fitness](https://www.instagram.com/fitapp.fitness/)**

---

*© 2025 Fit_Krakow. All rights reserved.*
