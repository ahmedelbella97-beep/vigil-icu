# Vigil ICU v11.0 — Android APK & iOS PWA Deployment Guide

Built with the exact same architecture as **Vigil Anesthesia (`com.vigilanesthesia.cds`)** and connected directly to your **Vigil License Control** Google Sheet (`https://vigil-ai-phi-orpin.vercel.app/api/license`).

## 1. Android APK (Automatic via GitHub Actions)
1. Create a new GitHub repository (e.g., `vigil-icu`) and upload all files from this ZIP.
2. Open the **Actions** tab → **Build Vigil ICU Android APK** runs automatically (or click **Run workflow**).
3. Download **`Vigil-ICU-v11-Android-APK`** → install `app-debug.apk` directly on any Android phone (includes your real Vigil ICU launcher icon + PRO License Gate).

## 2. iOS App (Installable PWA via Vercel)
1. Import your `vigil-icu` GitHub repository in **Vercel** (`Root Directory`: `.`, `Output Directory`: `www` — auto-detected from `vercel.json`).
2. Click **Deploy** → open the live URL in **iPhone Safari**.
3. Tap **Share → Add to Home Screen** → installs full-screen with your real Vigil ICU icon and offline Service Worker!

## 3. PRO & Trial Codes (Zero Extra Setup)
- Already connected to `https://vigil-ai-phi-orpin.vercel.app/api/license` (your existing **Vigil License Control** Google Sheet).
- Add/enable/disable codes in the `Licenses` tab (`Code, Active, Type, Hours, Note`) — works for both PRO (unlimited offline) and Trial (1-trial-per-device lock).
