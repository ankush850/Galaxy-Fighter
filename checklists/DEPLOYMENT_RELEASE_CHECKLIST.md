# 🚀 Production Deployment & Release Checklist

This checklist defines the release gates and verification steps for deploying **Galaxy Fighter** across Web, Node.js Server, Docker, Progressive Web App (PWA), and Native Android Studio APK.

---

## 🌐 1. Web & Local Node.js Server

- [x] **Node.js Production Server (`server.js`)**
  - [x] Zero-dependency HTTP static file server running cleanly
  - [x] Dynamic port fallback when port 3000 is occupied (`PORT++`)
  - [x] Audio streaming HTTP 206 partial content range support
  - [x] Strict path traversal security check (`filePath.startsWith(__dirname)`)
  - [x] Accurate MIME-type mappings for `.html`, `.css`, `.js`, `.json`, `.png`, `.jpg`, `.svg`, `.mp3`, `.wav`
- [x] **Static Host Compatibility**
  - [x] Compatible with GitHub Pages, Vercel, Netlify, Cloudflare Pages
  - [x] Relative asset paths (`recursos/...`) verified across all sub-paths
  - [x] Cross-Origin Resource Sharing (CORS) headers configured

---

## 📱 2. Progressive Web App (PWA) & Offline Mode

- [x] **Web App Manifest (`manifest.json`)**
  - [x] Display mode set to `standalone`
  - [x] Orientation locked to `landscape`
  - [x] Theme color `#0b0f19` and background color `#030712` defined
  - [x] High-resolution icons linked (192x192, 512x512)
- [x] **Service Worker (`sw.js`)**
  - [x] Cache-first caching strategy for static assets
  - [x] Pre-caching of all game assets, scripts, audio, and SVG sprites
  - [x] Graceful offline play verification (disconnect Wi-Fi, game boots and plays normally)
  - [x] Cache cleanup on service worker version bump

---

## 🤖 3. Native Android Studio APK Build

- [x] **Android Project Configuration (`android/`)**
  - [x] Gradle wrapper configured and operational (`./gradlew`)
  - [x] Target SDK set to Android 14 (API level 34)
  - [x] Java 17 compatibility verified
  - [x] Screen orientation fixed to `sensorLandscape` in `AndroidManifest.xml`
  - [x] Fullscreen immersive sticky mode enabled (`android:theme="@style/AppTheme.NoActionBar"`)
  - [x] Hardware accelerated WebView enabled (`android:hardwareAccelerated="true"`)
- [x] **Build Verification Commands**
  ```bash
  # 1. Clean and assemble debug APK
  cd android && ./gradlew assembleDebug

  # 2. Verify output APK binary exists
  android/app/build/outputs/apk/debug/app-debug.apk
  ```
- [x] **Device Installation Test**
  ```bash
  adb install -r android/app/build/outputs/apk/debug/app-debug.apk
  ```

---

## 🐳 4. Docker Containerization

- [x] **Dockerfile Verification**
  - [x] Lightweight `node:18-alpine` base image
  - [x] Work directory `/app` initialized
  - [x] Static files and server scripts copied
  - [x] Port 3000 exposed
  - [x] Entrypoint set to `node server.js`
- [x] **Docker Build & Run Commands**
  ```bash
  # Build Docker image
  docker build -t galaxy-fighter:latest .

  # Run container
  docker run -d -p 3000:3000 --name galaxy-fighter-app galaxy-fighter:latest
  ```

---

## 📦 5. Pre-Release Sanity Checks

- [x] Clean browser cache and test first-load time ($< 1.2\text{s}$)
- [x] Verify no 404 console errors on missing assets or audio files
- [x] Verify audio plays cleanly on Chrome, Firefox, Safari, Edge, Android Chrome, and iOS Safari
- [x] Verify MIT License and copyright attribution in [LICENSE](../LICENSE)
