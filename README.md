# Cash Book Pro

Offline-first mobile **Cash Book** Android app built with HTML, CSS, vanilla JavaScript, and Capacitor (`com.sunny.cashbookpro`).

## Features
- **Clean Light-Mode Mobile UI** with touch-friendly controls, safe-area support, and fixed bottom `+ CASH IN` / `− CASH OUT` action bar.
- **Indian Currency Formatting (`₹`)** using `en-IN` lakh/crore grouping with accurate paise support.
- **Search & Date Filter** by party name, mobile number, note/detail, and `DD/MM/YYYY` date filter with quick **All Dates** reset.
- **Entries List** sorted latest-first with individual **WA**, **Edit**, and **Delete** buttons plus **Share This List** for the filtered view/date.
- **Party / Person Ledger** grouped by party with total Cash In, total Cash Out, Net Balance, entry count, **View Entries**, and **Share Ledger** via WhatsApp.
- **Post-Save WhatsApp Balance Popup (`Entry Save Ho Gayi!`)** with realistic WhatsApp preview bubble and fresh current party balance, opening `https://wa.me/91<number>?text=...` automatically when a 10-digit Indian mobile number is saved.
- **Offline Storage** persisted automatically in `localStorage`.
- **Android-Safe Backup, Restore & Export (`@capacitor/filesystem`)**:
  - Excel Export (`.csv`, UTF-8 with BOM) with columns: `Date, Type, Party/Person Name, Mobile, Detail, Cash In (Rs), Cash Out (Rs)`
  - JSON Backup (`CashBook_Backup_YYYY-MM-DD.json`) saved to `Documents/CashBookPro/` on Android (or downloaded in browsers)
  - JSON Restore via file picker with **Replace** or **Merge** confirmation
  - Complete Record WhatsApp Share

## Project Structure
```text
cash-book-pro/
├── www/
│   └── index.html                    # Self-contained offline web app (HTML + CSS + JS)
├── package.json                      # Capacitor 8 + @capacitor/filesystem
├── capacitor.config.json             # App ID: com.sunny.cashbookpro
├── .github/
│   └── workflows/
│       └── build-apk.yml             # Automated GitHub Actions APK builder
├── .gitignore
└── README.md
```

## Build APK Automatically via GitHub Actions
1. Push this repository to GitHub (on `main` or `master`).
2. Open the **Actions** tab on GitHub.
3. Wait for **Build Android APK** to finish (or trigger it manually via **Run workflow**).
4. Download the artifact **`Cash-Book-Pro-debug-apk`** (`Cash-Book-Pro-debug.apk`) and install it on your Android phone.

## Local Build (Optional)
Requires Node.js 22+, Java 21, and Android SDK:
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
The compiled APK will be at `android/app/build/outputs/apk/debug/app-debug.apk`.
