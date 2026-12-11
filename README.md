# PDF Craft — Document Scanner, AI OCR & 16-in-1 PDF Toolkit

A next-generation, zero-lag AMOLED black PDF Scanner and Document Toolkit built with offline IndexedDB persistence, hybrid vector + Otsu-sharpened AI OCR, genuine structural PDF decryption, binary-safe 128-bit RC4 PDF encryption, and 16 everyday PDF tools.

## Folder Structure
- `www/index.html` — Complete self-contained PDF Craft application
- `www/manifest.json` — Progressive Web App (PWA) standalone manifest
- `www/sw.js` — Offline Service Worker cache
- `www/icon-192.png` & `www/icon-512.png` — PDF Craft app icons
- `package.json` & `capacitor.config.json` — Capacitor Android native wrapper config
- `.github/workflows/build-apk.yml` — Automated GitHub Actions Android APK builder

## How to Build the Android APK Automatically via GitHub Actions
1. Create a new repository on GitHub (e.g., `pdf-craft`).
2. Upload all files from this ZIP preserving the exact folder layout (`www/`, `.github/workflows/`, `package.json`, `capacitor.config.json`).
3. Push to the `main` branch (or open **Actions → Build PDF Craft Android APK → Run workflow**).
4. Once complete, open the workflow run and download **PDF-Craft-Android-APK** under **Artifacts**.
# PDF-Craft
