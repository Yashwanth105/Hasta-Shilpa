<h1 align="center">
  <br>
  Hasta-Shilpa
  <br>
</h1>

<h4 align="center">A comprehensive digital companion empowering artisans with modern tools, trends, and marketplace access.</h4>

<p align="center">
  <a href="#key-features">Key Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#firebase-setup">Firebase Setup</a>
</p>

---

## 🌟 About

**Hasta-Shilpa** (meaning Hand-Craft) is an innovative Android application tailored specifically for local artisans and craftspeople. It bridges the gap between traditional craftsmanship and modern digital commerce, providing tools to track materials, explore design blueprints, suggest fair pricing, and list products directly on a digital marketplace.

## ✨ Key Features

* **🔐 Authentication:** Secure Login and Registration system for artisans.
* **📈 Design Trends:** Stay updated with the latest market demands and popular handicraft styles.
* **📝 Material Tracker:** Keep a detailed inventory of raw materials, costs, and stock levels.
* **📐 Blueprint Browsing:** Explore traditional and modern design blueprints for inspiration.
* **💰 Price Suggester:** Intelligent pricing recommendations based on material costs and market trends.
* **🛒 Marketplace:** A dedicated space to showcase and sell finished handcrafted products to buyers.

## 🛠 Tech Stack

- **Language:** Kotlin
- **UI Toolkit:** XML Layouts & Material Design Components
- **Database:** Room Persistence Library
- **Image Loading:** Glide
- **Backend/Auth:** Firebase Authentication

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Java Development Kit (JDK) 17 or 21
- Android Studio

### Build Instructions

Use the included Gradle wrapper from the project root to build the app:

```powershell
# Build debug APK
.\gradlew.bat assembleDebug

# Run Lint checks
.\gradlew.bat lintDebug

# Run Unit Tests
.\gradlew.bat testDebugUnitTest
```

The generated debug APK will be available at:
`app/build/outputs/apk/debug/app-debug.apk`

## 🔥 Firebase Setup

The application uses Firebase for authentication and other backend services. To ensure security, Firebase configuration files are **not** included in the repository.

1. Create a new project in the [Firebase Console](https://console.firebase.google.com/).
2. Add an Android app to the project with the package name `com.hastashilpa.app`.
3. Download the `google-services.json` file.
4. Place the downloaded file in the following directory:

```text
app/google-services.json
```

> **Warning:** Never commit your real `google-services.json` or any sensitive API keys to public version control.

---

<p align="center">
  Crafted with ❤️ for Artisans.
</p>
