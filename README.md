# Kangsabati Dairy (Lalgora Dairy)

A fast, purpose-built Android app for daily milk collection, FAT/SNF rate calculation, member billing, thermal receipt printing, and cloud backup — designed for smooth day-to-day dairy counter work.

> **Latest Release:** Download the newest APK directly from the [Releases](https://github.com/abhijit-108/Kangsaboti-Dairy-Lalgora/releases/latest) page.

---

## Why This App?

Paper registers and clunky spreadsheets slow down morning and evening milk collection. **Kangsabati Dairy** replaces them with a dark, distraction-free **Royal Indigo** mobile workflow built for speed, clarity, and accuracy:

- Instant **KG / FAT / SNF** entry with live per-kg rate calculation
- Shift-aware tracking for **সকাল (Morning)**, **দুপুর (Noon)**, and **সন্ধ্যা (Evening)**
- Automatic **Bengali weekday** display and live local weather card
- One-tap **2-column member picker** synced directly from [`names.md`](names.md)
- Color-coded daily records table and automatic **Shift Summary** totals
- **Bluetooth thermal receipt printing** right after saving
- Built-in **in-app updater** in the sidebar pulling from GitHub Releases

---

## How It Works

1. **Sign In with Google** — No passwords or signup forms. Admin accounts get full write access; anyone else automatically opens in read-only **Guest mode**.
2. **Pick a Member** — Member names load live from `names.md` in this repository (cached locally for offline use), so adding or renaming members never requires rebuilding the app.
3. **Enter Milk Details** — Type **KG**, **FAT**, and **SNF**. The live rate appears inside the **Save Entry** button. The final total stays hidden until saved so entries are always logged properly.
4. **Review, Summarize & Print** — Saved entries sync to **Appwrite Cloud**, appear in the color-coded table with Bengali shift tags, roll into the **Shift Summary**, and open a clean popup ready for receipt printing.
5. **Manage & Bill** — Use the sidebar for **All Members**, **Generate Bill**, **Fix Data**, **Old Bill Photos**, **Weather**, **Printer Settings**, and **App Update**.

---

## Tech Stack & Techniques

| Area | Technology / Approach |
| --- | --- |
| **UI & Language** | Native **Kotlin** + **Jetpack Compose** + **Material 3** (unified Royal Indigo dark theme) |
| **Architecture** | MVVM (`ViewModel`, Kotlin Coroutines & StateFlow) |
| **Backend & Cloud** | **Appwrite Cloud** (TablesDB for milk records, Storage for bill photos, Auth for sessions) |
| **Authentication** | Native Google Sign-In via **Android Credential Manager** + Google ID Tokens |
| **Networking** | **OkHttp** for lightweight REST API calls, weather, GitHub release checks, and `names.md` sync |
| **Remote Config** | Live `names.md` fetched with `Cache-Control: no-cache` and `SharedPreferences` offline fallback |
| **In-App Updates** | GitHub Releases API check + APK download + `FileProvider` package installer |
| **Media & Hardware** | **Coil** image loading & Bluetooth thermal receipt printing |
| **Counter UX** | Foreground screen-on lock (`FLAG_KEEP_SCREEN_ON`) and sound feedback while collecting |

---

## Security & Data Safety

- **Google-Only Sign-In** — No password storage and no public account registration.
- **Role-Based Write Protection** — Database writes and bill photo uploads are strictly restricted on Appwrite to accounts carrying the **`admin`** label. Non-admin users automatically run in **read-only Guest mode**.
- **Protected Deletes** — Entry deletion is locked strictly to the **Fix Data** screen so nothing is removed accidentally from the Home screen.
- **Verified Save Flow** — Totals are revealed only after an entry is saved, helping prevent unrecorded calculations.
- **Private Source Code** — This public repository hosts only releases, documentation, and the remote `names.md` member list — never app source code or credentials.

---

## Managing Members Without Rebuilding

Edit [`names.md`](names.md) directly on GitHub to add, update, or remove member names. The app fetches the latest list automatically and caches it for offline reliability.

---

## Updates

Open the sidebar menu inside the app and check the **App Update** card to download and install the latest release directly from GitHub.
