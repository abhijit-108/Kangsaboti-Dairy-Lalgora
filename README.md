# Kangsabati Dairy (Lalgora Dairy)

A fast, dark-themed Android app for daily milk collection, FAT/SNF rate calculation, billing, thermal receipts, and cloud backup.

Download the latest APK from [Releases](https://github.com/abhijit-108/Kangsaboti-Dairy-Lalgora/releases/latest).

## Highlights
- Quick **KG / FAT / SNF** entry with live rate calculation and **সকাল / দুপুর / সন্ধ্যা** shift tracking
- 2-column member picker synced from [`names.md`](names.md) (cached for offline use)
- Daily table, **Shift Summary**, **All Members**, **Generate Bill**, **Fix Data**, **Old Bill Photos**, and **Thermal Printer**
- Built-in **App Update** checker inside the side menu

## Security
- **Google-only sign-in:** Uses Android Credential Manager with Google ID tokens — no passwords stored and no public signup.
- **Server-side write lock:** Appwrite strictly restricts adding, editing, deleting entries, and uploading bill photos to **`admin`** accounts only. Non-admin users are read-only **Guest**.
- **Safe photo uploads:** Bill photo bucket allows **image files only** (max 15 MB) with **encryption** and **antivirus scanning** enabled.
- **Protected deletes & save flow:** Entry deletion is locked to **Fix Data** only, and totals appear only after an entry is saved.
- **No secrets or source exposed:** No API keys or Firebase credentials in the APK. This repo hosts only releases, docs, and `names.md`.

## Tech Stack
Kotlin • Jetpack Compose • Appwrite Cloud • Credential Manager • OkHttp • Coil • Bluetooth Thermal Printing
