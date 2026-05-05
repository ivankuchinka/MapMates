<div align="center">

<img src="screenshots/splash.svg" alt="MapMates Logo" width="220"/>

# MapMates

### *Your spots. Your crew.*

**A location-based social networking app that lets you discover, share, and explore meaningful places together with your friends and groups.**

![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Android](https://img.shields.io/badge/Android-SDK_36-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

<br/>

[⬇ Download APK (22.86 MB)](MapMates.apk)

> Requires Android 7.0 (API 24) or higher. Enable **Install from unknown sources** in your device settings before installing.

</div>

---

## Screenshots

<div align="center">

| Login | Groups | Create Group | Edit Group | Profile |
|:---:|:---:|:---:|:---:|:---:|
| <img src="screenshots/login.jpg" width="160"/> | <img src="screenshots/groups.jpg" width="160"/> | <img src="screenshots/create_group.jpg" width="160"/> | <img src="screenshots/edit_group.jpg" width="160"/> | <img src="screenshots/profile.jpg" width="160"/> |

</div>

---

## What is MapMates?

MapMates is a full-stack mobile application designed around the idea that **places are better when shared**. Create private or public groups, drop custom map marks at meaningful locations, and let your crew discover them — all in real time.

Whether you're planning a trip, exploring a city, or just sharing your favourite hidden spots, MapMates keeps everyone on the same map.

---

## Key Features

- **Interactive Map** — Browse and drop custom marks on a Google Maps-powered map view.
- **Groups** — Create public or private groups, invite friends, and share location marks collectively.
- **Real-time Updates** — WebSocket-powered live syncing so your group always sees the latest.
- **Friend System** — Add friends and see their shared spots.
- **User Profiles** — Custom avatars, city/country info, and member history.
- **Push Notifications** — Firebase Cloud Messaging keeps you in the loop even when the app is closed.
- **Google Sign-In** — One-tap authentication alongside classic email/password login.

---

## Shake to Share

> One of the most fun features of MapMates — **shake your phone to instantly open the nearby share sheet**.

No menus, no tapping through screens. Just pick up your phone, give it a shake, and the app detects the motion via the accelerometer sensor and brings up the share interface in under a second. Great for spontaneously sharing your current location with someone standing right next to you.

*Implemented via Android's `SensorManager` with a custom `ShakeDetector` that listens on the accelerometer, calculates acceleration magnitude across all three axes, and fires the share action when it crosses the threshold — with a 1-second debounce to prevent accidental double-triggers.*

---

## Offline-First Architecture

Poor signal? No problem. MapMates is built to keep working even when your connection drops.

- **Local SQLite database** (via Room) caches all your groups, marks, messages, comments, and user data — 11 entities kept in sync locally.
- **WorkManager** runs a background sync job every 15 minutes when connectivity is available, pulling fresh data from the server.
- **Image caching** stores downloaded group and profile photos locally so the UI always looks great.
- **DataStore** persists user preferences and session data across restarts.

The result: you can browse your marks and groups completely offline. The app syncs automatically the moment the connection returns.

---

## Tech Stack

### Backend

| Layer | Technology |
|---|---|
| Language | Kotlin 2.1.21 |
| Framework | Spring Boot 3.4.3 |
| Database | PostgreSQL 15 |
| ORM | Spring Data JPA (Hibernate) |
| Security | Spring Security + JWT (JJWT 0.12.6) |
| Auth | Email/password + Google OAuth2 |
| Real-time | Spring WebSocket |
| Push | Firebase Admin SDK 9.2.0 |
| API Docs | SpringDoc OpenAPI 2.8.5 (Swagger UI) |
| Runtime | Java 17 |

### Frontend (Android)

| Layer | Technology |
|---|---|
| Language | Kotlin 2.1.20 |
| UI | Jetpack Compose + Material3 |
| Architecture | MVVM + Hilt DI |
| Navigation | Compose Navigation 2.9.7 |
| Network | Retrofit 2.9.0 + OkHttp 4.12.0 |
| Serialization | Kotlin Serialization 1.7.3 |
| Local DB | Room 2.7.1 (SQLite) |
| Background | WorkManager 2.10.0 |
| Maps | Google Maps Compose 4.3.3 |
| Location | Play Services Location 21.3.0 |
| Images | Coil 2.7.0 |
| Auth | Play Services Auth 21.0.0 |
| Notifications | Firebase BOM 33.7.0 |
| QR / Barcode | ML Kit 17.3.0 + ZXing 3.5.3 |
| Camera | AndroidX Camera 1.3.4 |
| Preferences | DataStore 1.1.3 |

---

## Project Structure

```
ZMABT/
├── BackEnd/
│   └── zmabt_backend/MapMates/
│       └── src/main/kotlin/com/example/mapmates/
│           ├── config/        # JWT, OAuth2, WebSocket, CORS
│           ├── controller/    # REST endpoints
│           ├── service/       # Business logic
│           ├── model/         # JPA entities
│           ├── repository/    # Spring Data JPA
│           ├── dto/           # Request/Response objects
│           └── exception/     # Custom exceptions
└── FrontEnd/
    └── zmabt_frontend/
        └── app/src/main/java/com/example/mapmates/
            ├── view/          # Compose screens
            ├── viewmodel/     # ViewModels
            ├── model/
            │   ├── dto/       # Retrofit models
            │   ├── local/     # Room entities & DAOs
            │   └── worker/    # WorkManager sync tasks
            └── ui/            # Shared components & theme
```

---

## How to Launch

### Prerequisites

- **JDK 17+**
- **PostgreSQL 15** running locally on port `5432`
- **Android Studio** (Hedgehog or newer) with an emulator or physical device (Android 7.0+)
- **Google Maps API Key** (set in `app/src/main/AndroidManifest.xml`)

---

### 1. Start the Backend

```bash
# Navigate to the backend directory
cd BackEnd/zmabt_backend/MapMates

# Make sure PostgreSQL has a database named "mapmates"
# then run:
./gradlew bootRun
```

The REST API starts on **http://localhost:8080**.
Swagger UI is available at **http://localhost:8080/swagger-ui.html**.

> Configure the database URL, username, and password in  
> `src/main/resources/application.properties` before the first run.

---

### 2. Launch the Android App

```bash
# Navigate to the frontend directory
cd FrontEnd/zmabt_frontend

# Build and install on a running emulator or connected device
./gradlew installDebug
```

The app targets the backend at `http://10.0.2.2:8080/` — the standard Android emulator loopback address for your host machine's `localhost`.

> For a physical device, update the base URL in the network configuration to your machine's local IP address.

---

### Quick command reference

| Task | Command |
|---|---|
| Backend build | `./gradlew build` |
| Backend run | `./gradlew bootRun` |
| Backend tests | `./gradlew test` |
| Android debug APK | `./gradlew assembleDebug` |
| Android install | `./gradlew installDebug` |
| Android unit tests | `./gradlew test` |
| Android UI tests | `./gradlew connectedAndroidTest` |

---

<div align="center">

Made with Kotlin, caffeine, and a love for maps.

</div>
