# buckwheat-releases

<div align="center">

<img src="screenshots/logo.svg" alt="Buckwheat Logo" width="280" />

### Mindful daily budgeting, shared group ledgers, and effortless expense tracking for Android.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-10%2B%20(API%2029%2B)-3DDC84?logo=android&logoColor=white)](app/build.gradle.kts)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-36-3DDC84)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.0-7F52FF?logo=kotlin&logoColor=white)](app/build.gradle.kts)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](app/build.gradle.kts)
[![Release](https://img.shields.io/github/v/release/h1r4Ik/buckwheat-releases?include_prereleases&label=Release)](https://github.com/h1r4Ik/buckwheat-releases/releases)

[Features](#-key-features) • [Screenshots](#-screenshots) • [Tech Stack](#-tech-stack--architecture) • [Build from Source](#-getting-started) • [CI/CD](#-cicd--releases) • [Privacy](#-privacy--permissions) • [License](#-license)

</div>

---

## 📖 Overview

**Buckwheat** is a Material 3 Android personal finance and group expense app built around a simple principle: *writing down each spending sobers the mind and shows you how much you can comfortably spend today.*

Set a total budget and a target date, and Buckwheat automatically calculates your **daily spending allowance**. Beyond solo budgeting, this repository extends Buckwheat with **shared group ledgers** (with QR invites and split balances), a visual **Savings Jar** with auto-sweep, **SMS transaction auto-detection**, **AI-powered message parsing** (Gemini, Groq, OpenAI, OpenRouter, Ollama), **receipt scanning**, **4 Jetpack Glance home screen widgets**, and deep **Material You / AMOLED theming**.

---

## 📱 Screenshots

### Core Budgeting, History & Savings Jar

<p align="center">
  <img src="screenshots/app/home-keypad.jpg" alt="Home Keypad & Daily Budget Pill" width="21%" />
  <img src="screenshots/app/budget-overview.jpg" alt="Budget Overview" width="21%" />
  <img src="screenshots/app/history-feed.jpg" alt="Transaction History Feed" width="21%" />
  <img src="screenshots/app/savings-jar.jpg" alt="Savings Jar" width="21%" />
</p>

| Home & Quick Entry | Budget Overview | History Feed | Savings Jar |
| :--- | :--- | :--- | :--- |
| Fast custom keypad for **Spend** & **Earn** with live **Left / For today / Spent** pill. | Track % of budget spent, days remaining, currency, and CSV export. | Chronological daily feed with member attribution, tags, and day totals. | Visual coin jar with **Auto-sweep leftover** (Daily or Monthly) and one-tap **Empty to Budget**. |

### Analytics, Shared Ledgers & Smart Budget Rules

<p align="center">
  <img src="screenshots/app/analytics.jpg" alt="Analytics & Shared Group Breakdown" width="21%" />
  <img src="screenshots/app/shared-group-qr.jpg" alt="Shared Group QR Invite" width="21%" />
  <img src="screenshots/app/profile-accounts.jpg" alt="Profile & Spending Spaces" width="21%" />
  <img src="screenshots/app/residue-distribution.jpg" alt="Residue Distribution Options" width="21%" />
</p>

| Rich Analytics | Shared Groups & QR Invites | Personal & Shared Spaces | Residue Distribution |
| :--- | :--- | :--- | :--- |
| Spending calendar, category donut chart, min/max cards, daily limit curve, and member splits. | Invite members via **QR code** or `buckwheat://join` deep link, configure equal splits & daily limits. | Switch seamlessly between **Personal ledgers** and **Shared group ledgers** synced via Firebase. | Choose how leftover daily budget is handled: *Always ask*, *Distribute*, *Add to today*, or *Sweep into Savings Jar*. |

### Settings & Deep Personalization

<p align="center">
  <img src="screenshots/app/settings.jpg" alt="Settings Screen" width="22%" />
  <img src="screenshots/app/appearance.jpg" alt="Appearance & Theme Customization" width="22%" />
</p>

| Settings Hub | Appearance & Interface Tweaks |
| :--- | :--- |
| Manage preferences, default budget pill, in-app GitHub updates, SMS auto-detect, LLM parser, widgets, and accounts. | System / Light / Dark / **AMOLED (Pure Black)**, Material You, 9 color themes, corner roundness, expressive animations, and dynamic app icons. |

---

## ✨ Key Features

### 💰 Daily Budgeting & Savings Jar
- **Dynamic Daily Allowance**: Automatically divides your remaining budget across the days left in your period.
- **Flexible Residue Handling**: Decide at the end of each day whether to distribute unspent funds across remaining days, roll them into today's budget, or sweep them into your Savings Jar.
- **Visual Savings Jar**: Interactive coin jar with daily/monthly auto-sweep and instant transfer back to your active budget.
- **Multi-Currency Support**: Full world currency picker plus custom currency definitions.

### 👥 Shared Groups & Multi-Space Ledgers
- **Personal & Group Spaces**: Keep personal, home, work, or trip budgets in separate ledgers.
- **Real-Time Sync**: Backed by **Firebase Authentication** (Google Credential Manager) and **Cloud Firestore**.
- **QR & Deep-Link Invites**: Join or invite others via scanned QR codes or `buckwheat://join` links.
- **Group Analytics & Settlements**: Track spending by member, configure group daily limits, and view equal-split settlement balances.

### 🤖 Smart Capture & AI Parsing
- **Transaction Auto-Detect**: Optional background SMS listener (`RECEIVE_SMS` / `READ_SMS`) with quick-add notifications.
- **LLM Smart Message Parsing**: Configurable AI transaction parser supporting **Gemini**, **Groq**, **OpenAI**, **OpenRouter**, **Ollama** (local), and **Custom** OpenAI-compatible endpoints.
- **Receipt & Voice Input**: Attach and preview receipts with **ML Kit Text Recognition**, or log expenses hands-free with speech recognition.

### 📊 Analytics, Widgets & Export
- **Visual Insights**: Spending calendar heatmap, category donut chart, min/max spend cards, and wavy daily limit progress indicators.
- **CSV Export**: Export your budget period transactions to CSV via Apache Commons CSV.
- **4 Home Screen Widgets** (Jetpack Glance):
  - **Minimal Widget** — Clean remaining budget glance.
  - **Extended Widget** — Detailed daily budget and period progress.
  - **Daily Pulse Widget** — Quick pulse of today's spending pace.
  - **Smart Quick Spend Widget** — Rapid transaction entry overlay (`QuickSpendActivity`).

### 🎨 Personalization & Localization
- **Theme Modes**: System, Light, Dark, and **AMOLED (Pure Black)**.
- **Color & Shape**: Dynamic Material You wallpaper colors, 9 curated accent palettes (Terracotta,Crimson Veil, Obsidian, Lime zest, Ocean, Forest, Royal, Rose, Teal, etc.), and adjustable corner roundness (`Compact`, `Default`, `Rounded`).
- **Dynamic App Icons**: Switch launcher icon styles directly from the app.
- **25+ Languages**: Localized via `locales_config.xml` and Crowdin.

---

## 🛠 Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Language & Build** | Kotlin `2.2.0`, Java `17`, Gradle Kotlin DSL (`AGP 8.11.1`), KSP |
| **UI & Design** | Jetpack Compose, Material 3 (Expressive), Coil, Custom Canvas & Wavy Animations |
| **Architecture & DI** | MVVM (`ViewModel`, `LiveData`, `StateFlow`), Hilt / Dagger `2.57` |
| **Local Persistence** | Room `2.7.2` (with KSP schema export), Jetpack DataStore Preferences |
| **Cloud & Auth** | Firebase BoM `34.0.0` (Firebase Auth, Cloud Firestore), Google Credential Manager |
| **ML & Scanning** | Google ML Kit Text Recognition, Play Services Code Scanner, ZXing |
| **Home Widgets** | Jetpack Glance `1.1.1` (`glance-appwidget`) |
| **Code Quality & Testing** | Spotless (`ktfmt`, `ktlint`, `diktat`, `prettier`), JUnit 4, Kotlinx Coroutines Test, Espresso, Compose UI Test |

---

## 📁 Project Structure

```text
buckwheat-master/
├── .github/workflows/          # CI/CD workflows for release & preview APKs
├── app/
│   ├── build.gradle.kts        # App dependencies, build types, signing & SDK config
│   └── src/main/
│       ├── AndroidManifest.xml # Permissions, widgets, SMS receivers & deep links
│       ├── java/com/danilkinkin/buckwheat/
│       │   ├── analytics/      # Charts, calendar heatmap, group splits & insights
│       │   ├── data/           # Room entities, DAOs, ViewModels, SavingsJarStore
│       │   ├── di/             # Hilt modules & Firebase sync/group repositories
│       │   ├── editor/         # Keypad, tagging, date/time & RestBudgetPill
│       │   ├── history/        # Transaction list, swipe actions & day dividers
│       │   ├── home/           # MainScreen, ProfileDrawer & BottomSheets
│       │   ├── llm/            # Multi-provider LLM transaction parser & settings
│       │   ├── onboarding/     # First-run onboarding flow
│       │   ├── recalcBudget/   # End-of-day residue distribution actions
│       │   ├── settings/       # Appearance, updates, accounts, SMS & LLM settings
│       │   ├── sms/            # SMS receiver, parser & quick-add notifications
│       │   ├── ui/             # Material 3 themes, typography & dynamic app icons
│       │   ├── wallet/         # Budget constructor, Savings Jar & CSV export
│       │   └── widget/         # Glance widgets (Minimal, Extended, Pulse, Smart)
│       └── res/                # Drawables, adaptive icons, strings & locales
├── fastlane/                   # Store metadata & changelogs
├── screenshots/                # Curated app screenshots & brand assets
├── spotless/                   # Copyright header & formatting config
├── firebase.json               # Firebase configuration
├── firestore.rules             # Cloud Firestore security rules
├── firestore.indexes.json      # Cloud Firestore composite indexes
├── POLICY.md                   # App privacy policy
└── LICENSE                     # GNU General Public License v3.0
```

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** (Meerkat / Narwhal or newer)
- **JDK 17**
- **Android SDK 36** (`minSdk 29`, `targetSdk 36`)
- A **Firebase project** (only required if you want Google Sign-In and Cloud Firestore shared groups)

### 1. Clone the Repository

```bash
git clone https://github.com/h1r4Ik/buckwheat-master.git
cd buckwheat-master
```

### 2. Configure Firebase (for Auth & Shared Groups)

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android app with package name `com.example.expensebook`.
3. Enable **Google Sign-In** in **Authentication → Sign-in method** and create a **Cloud Firestore** database.
4. Download `google-services.json` and place it in `app/google-services.json` (or project root as configured).
5. Deploy `firestore.rules` and `firestore.indexes.json` using the Firebase CLI if hosting your own backend:

```bash
firebase deploy --only firestore
```

### 3. Optional Local Configuration (`local.properties`)

To enable authenticated GitHub release update checks without hitting unauthenticated rate limits, add a read-only token to `local.properties`:

```properties
github.token=YOUR_GITHUB_TOKEN
```

### 4. Build & Run

```bash
# Build debug APK
./gradlew :app:assembleDebug

# Build minified release APK (uses debug signing if release keystore env vars are not set)
./gradlew :app:assembleRelease

# Run unit tests
./gradlew :app:testDebugUnitTest

# Check formatting with Spotless
./gradlew spotlessCheck
```

For signed release builds, export the following environment variables before running `:app:assembleRelease`:

```bash
export ANDROID_KEYSTORE_PATH=/path/to/release.keystore
export ANDROID_KEYSTORE_PASSWORD=...
export ANDROID_KEY_ALIAS=...
export ANDROID_KEY_PASSWORD=...
```

---

## 🔄 CI/CD & Releases

This repository uses GitHub Actions for automated builds:

- **Stable Releases** ([`.github/workflows/release.yml`](.github/workflows/release.yml)): Triggered on `v*` tags (e.g., `v4.12.0`). Automatically derives `versionName` and `versionCode` from the tag, builds a signed release APK, and publishes `buckwheat.apk` to GitHub Releases.
- **Preview Builds** ([`.github/workflows/preview.yml`](.github/workflows/preview.yml)): Builds preview APKs for pre-release testing, selectable directly inside the app's **App updates** setting.

---

## 🔒 Privacy & Permissions

Buckwheat contains **no ads** and **no user tracking** (see [`POLICY.md`](POLICY.md)). Optional permissions are requested only when you enable the corresponding feature:

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` / `ACCESS_NETWORK_STATE` | Firebase sync for shared groups, optional LLM parsing, and GitHub update checks. |
| `RECEIVE_SMS` / `READ_SMS` | Optional automatic detection of bank/UPI transaction SMS messages. |
| `RECORD_AUDIO` | Optional voice input for hands-free expense entry. |
| `POST_NOTIFICATIONS` | Quick-add transaction notifications from SMS auto-detect and budget reminders. |
| `REQUEST_INSTALL_PACKAGES` | Installing downloaded APK updates via the built-in GitHub Release updater. |

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Follow the repository's formatting rules (`./gradlew spotlessApply`).
3. Ensure unit tests pass (`./gradlew :app:testDebugUnitTest`).
4. Open a Pull Request describing your changes clearly.

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [`LICENSE`](LICENSE) file for details.

Original Buckwheat concept and base architecture by [danilkinkin](https://github.com/danilkinkin/buckwheat).
