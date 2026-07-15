<div align="center">

# 📍 Location App

### Real-time location sharing between two Android applications

<img src="https://img.shields.io/badge/Type-Practice%20Project-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/Android-Java-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/Firebase-Realtime%20Database-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/Google-Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" />

</div>

---

## 📖 About

**Location App** is a small practice project that demonstrates real-time location sharing between two native Android applications.

The repository contains two separate apps:

- **SendLocation1** — reads the device's GPS coordinates and sends them to Firebase Realtime Database.
- **GetLocation** — listens for Firebase updates and displays the latest location as a moving marker on Google Maps.

When the sender device changes its position, a new latitude and longitude pair is written to Firebase. The receiver app detects the update and moves the map marker to the latest location.

---

## 🔄 How It Works

```mermaid
flowchart TD
    A["📱 Sender device"]
    B["📍 SendLocation1"]
    C["🔥 Firebase Realtime Database"]
    D["🗺️ GetLocation"]
    E["📌 Google Maps marker"]

    A -->|"GPS updates"| B
    B -->|"Latitude and longitude"| C
    C -->|"Real-time listener"| D
    D -->|"Update position"| E
```

### Location data structure

Each location update is stored under the `locations` node:

```text
locations
├── generated-location-id-1
│   ├── latitude: 40.4093
│   └── longitude: 49.8671
│
└── generated-location-id-2
    ├── latitude: 40.4095
    └── longitude: 49.8674
```

---

## 📱 Applications

### SendLocation1

The sender application:

- Requests precise location permission at runtime
- Uses Android `LocationManager`
- Receives updates from the GPS provider
- Extracts latitude and longitude
- Creates a `LocationData` object
- Pushes every location update to Firebase Realtime Database

The data is written to:

```text
locations/{generatedId}
```

### GetLocation

The receiver application:

- Connects to the same Firebase Realtime Database
- Listens to the `locations` node using `ValueEventListener`
- Reads the latest stored coordinates
- Displays the position on Google Maps
- Moves the existing marker when new data arrives
- Moves the map camera to the latest position

---

## 🛠️ Built With

- Java
- Android SDK
- Firebase Realtime Database `20.3.0`
- Google Maps SDK for Android
- Android `LocationManager`
- Gradle
- ConstraintLayout

---

## 📁 Project Structure

```text
Location-App/
├── SendLocation1/
│   ├── app/src/main/java/vistula/xy/sendlocation1/
│   │   ├── MainActivity.java
│   │   └── LocationData.java
│   ├── app/src/main/res/
│   ├── app/src/main/AndroidManifest.xml
│   ├── app/google-services.json
│   └── app/build.gradle
│
└── GetLocation/
    ├── app/src/main/java/vistula/xy/getlocation/
    │   ├── MainActivity.java
    │   └── LocationData.java
    ├── app/src/main/res/
    ├── app/src/main/AndroidManifest.xml
    ├── app/google-services.json
    └── app/build.gradle
```

---

## 🚀 Getting Started

### Requirements

- Android Studio
- JDK 17
- Android SDK 34
- Firebase project
- Firebase Realtime Database
- Google Maps API key
- Two Android devices or emulators

> Both applications currently use `minSdk 34`, so they require Android 14 or newer.

### 1. Clone the repository

```bash
git clone https://github.com/developer2507/Location-App.git
cd Location-App
```

### 2. Create a Firebase project

1. Open the [Firebase Console](https://console.firebase.google.com/).
2. Create a new project.
3. Enable **Realtime Database**.
4. Add two Android applications using these package names:

```text
vistula.xy.sendlocation1
vistula.xy.getlocation
```

5. Download a separate `google-services.json` for each application.
6. Place the configuration files here:

```text
SendLocation1/app/google-services.json
GetLocation/app/google-services.json
```

Both applications must use the same Firebase project and Realtime Database.

### 3. Configure Firebase Realtime Database

Configure the database rules so that both applications can access the `locations` node.

Do not use unrestricted public rules in a real application because location data is sensitive.

### 4. Configure Google Maps

1. Open Google Cloud Console.
2. Enable **Maps SDK for Android**.
3. Create a new API key.
4. Restrict the key using the Android package name and SHA-1 certificate.
5. Open:

```text
GetLocation/app/src/main/AndroidManifest.xml
```

6. Add your key:

```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_GOOGLE_MAPS_API_KEY" />
```

### 5. Run SendLocation1

1. Open the `SendLocation1` directory in Android Studio.
2. Wait for Gradle synchronization.
3. Connect an Android device with GPS enabled.
4. Run the application.
5. Allow precise location access.

The app will start sending coordinates to Firebase.

### 6. Run GetLocation

1. Open the `GetLocation` directory in another Android Studio window.
2. Wait for Gradle synchronization.
3. Run the app on another device or emulator.
4. The marker should appear on Google Maps.
5. When the sender changes location, the marker should move automatically.

---

## 🔥 Firebase Data Flow

The sender creates a new record using:

```java
myRef.push().setValue(locationData);
```

Firebase generates a unique ID for every location update.

The receiver listens for changes using:

```java
locationsRef.addValueEventListener(new ValueEventListener() {
    @Override
    public void onDataChange(DataSnapshot dataSnapshot) {
        // Read the latest location
        // Update the Google Maps marker
    }
});
```

Every database update triggers the listener and refreshes the marker position.

---

## 🔐 Required Permissions

Both applications declare location permissions:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

`SendLocation1` also requests precise location permission at runtime before starting GPS updates.

---

## 🎯 Project Purpose

This project was created to practice:

- Native Android development with Java
- Runtime location permissions
- Receiving GPS updates
- Firebase Realtime Database integration
- Real-time data synchronization
- Sharing data between two Android applications
- Google Maps integration
- Updating map markers dynamically

---

## 📝 Notes

- This is a learning project and is not intended for production use.
- The project handles one shared stream of location records.
- There is no separation between different users or devices.
- Every GPS update creates a new Firebase database record.
- The receiver reads all location records and uses the latest one.
- The sender requests updates with no minimum time or distance.
- Frequent GPS updates may consume battery and generate many Firebase writes.
- Background tracking is not implemented.
- Authentication is not implemented.

---

## 🔒 Security Notice

The repository currently contains Firebase configuration files and a Google Maps API key.

Before using the project again:

- Replace the exposed Google Maps API key
- Restrict the new key by package name and SHA-1
- Configure secure Firebase Database rules
- Add Firebase Authentication if the project will be used by real users
- Do not expose real-time location data publicly

---

## 👨‍💻 Author

<div align="center">

### Anar Ismayilov

<a href="https://github.com/developer2507">
  <img src="https://img.shields.io/badge/GitHub-developer2507-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<a href="https://www.linkedin.com/in/anar-ismayilov/">
  <img src="https://img.shields.io/badge/LinkedIn-Anar%20Ismayilov-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

</div>

---

<div align="center">

**A simple practice project for learning real-time location sharing with Firebase.**

</div>
