# BeachBluenoserApp

A simple Android application to browse Nova Scotia beaches, view daily beach conditions, filter by attributes (sandy/rocky, wheelchair accessibility, floating wheelchair), and save favorite beaches. The app uses Firebase Firestore for beach and survey data and Firebase Authentication for user profiles and favorites.

This README replaces the generic template with concrete, minimal setup and usage information for this Android project.

## Features

- Browse beaches with images and daily condition summaries (capacity, visual water conditions, parking).
- Filter beaches by type (Rocky / Sandy), wheelchair accessibility, floating wheelchair support, and capacity/parking.
- Save and view favorite beaches per user (uses Firestore array field `favBeaches`).
- Firebase Cloud Messaging subscription to `warnings` topic for push notifications.
- Daily survey / reset mechanism using a `survey` collection in Firestore.

## Key Firestore collections and documents used by the app

- `beach` — documents for each beach (fields: name, image, sandyOrRocky, wheelchairAccessible, floatingWheelchair, beachCapacityTextForTheDay, beachVisualWaveConditionsTextForTheDay, beachParkingConForDay, etc.).
- `survey` — used for daily survey/reset. The app checks for today's document id (formatted `dd-MMM-yyyy`) and will reset per-beach fields when missing.
- `BBUSERSTABLE-PROD` — user documents keyed by Firebase UID. Uses an array field `favBeaches` to store favorite beach names.

(These collection names and fields are referenced directly in the app source: MainActivity.java, beachLanding.java, AddFavBeach.java.)

## Prerequisites

- Android Studio (recommended latest stable) with Android SDK.
- A Firebase project with Firestore and Authentication enabled.
- Add `google-services.json` to the app module (app/) when you configure Firebase for the Android app.
- Internet access on device/emulator.

## Required Android permissions and behavior

- INTERNET (for Firestore / network requests).
- The app requests POST_NOTIFICATIONS at runtime based on a Build.VERSION_CODES.S check in code (the runtime permission check is present in MainActivity).

## Quick setup and run

1. Clone the repository:

```
git clone https://github.com/SoumyaPurani/BeachBluenoser.git
cd BeachBluenoser
```

2. Open the project in Android Studio (Open -> select the project folder).

3. Configure Firebase:
   - Create a Firebase project and register an Android app (use your app package name com.example.beachbluenoser).
   - Download `google-services.json` and place it in app/.
   - Enable Firestore and Authentication (Email sign-in or other providers you prefer).

4. Ensure dependencies sync (Gradle sync).

5. Run the app on an emulator or device.

Note: The app expects some Firestore documents/collections. For full functionality seed at least:
- A `beach` collection with beach documents containing a `name` and optionally `image`, `sandyOrRocky`, `wheelchairAccessible`, `floatingWheelchair`, and daily fields like `beachCapacityTextForTheDay` and `beachVisualWaveConditionsTextForTheDay`.
- Optionally create a `survey` document for today's date (formatted `dd-MMM-yyyy`) to avoid automatic reset behavior.

## Usage

- The main screen lists beaches and allows filtering via multi-select (beach type) and capacity dropdown.
- Toggle favorites to show only the user's saved beaches (requires authentication and entries under `BBUSERSTABLE-PROD/<UID>/favBeaches`).
- Tap Login/Profile to sign in or view profile.

## Notes for developers

- Important source files to inspect:
  - app/src/main/java/com/example/beachbluenoser/MainActivity.java
  - app/src/main/java/com/example/beachbluenoser/beachLanding.java
  - app/src/main/java/com/example/beachbluenoser/AddFavBeach.java

- The app subscribes to a Firebase Messaging topic `warnings` and logs/requests notification token on startup.
- Firestore document access is done directly from activities; you may want to centralize database access for cleaner testing and reuse.

## Troubleshooting

- If the app shows "No data today!" messages, check `survey` collection for today's document id (date format `dd-MMM-yyyy`).
- If favorites do not appear, ensure the authenticated user has a document in `BBUSERSTABLE-PROD` with an array field `favBeaches`.
