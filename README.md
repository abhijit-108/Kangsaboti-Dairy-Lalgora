# Kangsabati Dairy (Lalgora Dairy)

A fast Android app (**White Mode** & **Dark Mode**) powered by **Appwrite Cloud** for daily milk collection, FAT/SNF rate calculation, billing, thermal receipts, and cloud backup.

Download the latest APK from [Releases](https://github.com/abhijit-108/Kangsaboti-Dairy-Lalgora/releases/latest).

## Highlights
- Quick **KG / FAT / SNF** entry with live rate calculation and **সকাল / দুপুর / সন্ধ্যা** shift tracking
- 2-column numbered member picker synced from [`names.md`](names.md) (cached for offline use)
- Daily table, **Shift Summary**, **All Members**, **Generate Bill**, **Fix Data**, **Old Bill Photos**, and **Thermal Printer**
- Built-in **App Update** checker inside the side menu

## Tech Stack
- **Backend Server — Appwrite Cloud:**
  - **Appwrite TablesDB** — stores all milk collection entries
  - **Appwrite Storage** — stores monthly bill photos (encrypted & antivirus-scanned)
  - **Appwrite Auth** — verifies Google Sign-In sessions & enforces `admin` permissions
- **Android UI & Language:** **Kotlin**, **Jetpack Compose**, **Material 3**, MVVM (`ViewModel`, Coroutines, `StateFlow`)
- **Sign-In:** **Android Credential Manager** + Google Identity (`googleid`)
- **Networking & Weather:** **OkHttp** + **OpenWeatherMap API**
- **Images & Offline Cache:** **Coil** + local JSON / `SharedPreferences`
- **Updates & Remote Config:** **GitHub Releases API** + `FileProvider` + remote [`names.md`](names.md)
- **Hardware:** **Bluetooth Thermal Printing**

## Security
- **Google-only sign-in:** No passwords stored and no public signup.
- **Server-side write lock:** Appwrite restricts creating, editing, deleting entries, and uploading bill photos to **`admin`** accounts only. Non-admin users are read-only **Guest**.
- **Safe photo uploads:** Image extensions only (max 15 MB) with encryption and antivirus scanning on Appwrite Storage.
- **Protected deletes & save flow:** Entry deletion is locked to **Fix Data** only, and totals appear only after saving.
- **No backend secrets or source exposed:** No Appwrite API keys or Firebase credentials in the APK. This repo hosts only releases, docs, and `names.md`.
