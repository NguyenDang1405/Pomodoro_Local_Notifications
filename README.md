# Pomodoro App (React + Vite + Capacitor)

A Pomodoro timer with 25/5 work/break cycles, background-accurate countdown, local notifications, and haptics. Android-ready via Capacitor.

## Features
- 25/5 Pomodoro cycles
- Accurate countdown even when app is backgrounded (uses target end timestamp)
- Local notifications on session end
- Haptics (vibration) on session end
- Session history in localStorage
- Optional custom notification sounds

## Requirements
- Node.js 18+ (tested on Node v22)
- npm 9+ (tested on npm 11)
- Android Studio (to run on Android)

## Install & Run (Web)
```bash
npm i
npm run dev
# open http://localhost:5173
```

## Build & Sync (Capacitor)
This project uses Capacitor v7 with `capacitor.config.ts` and `webDir: 'dist'`.

```bash
# Build web assets
npm run build

# Sync to native
npx cap sync

# Open Android project (requires Android Studio)
npx cap open android
```

If Android Studio isn’t detected:
```powershell
"C:\Path\To\Android Studio\bin\studio64.exe" D:\Project\pomodoro-app\android
# or
$env:CAPACITOR_ANDROID_STUDIO_PATH="C:\Path\To\Android Studio\bin\studio64.exe"
npx cap open android
```

CLI-only build/install (requires Android SDK + adb):
```powershell
cd android
./gradlew assembleDebug
adb install -r ./app/build/outputs/apk/debug/app-debug.apk
```

## Capacitor Plugins
- `@capacitor/local-notifications`
- `@capacitor/haptics`
- `@capacitor/dialog`

Install/sync (already in package.json):
```bash
npm i @capacitor/local-notifications @capacitor/haptics @capacitor/dialog
npx cap sync
```

## Custom Notification Sounds (optional)
- Android:
  - Put `your_sound.mp3` in `android/app/src/main/res/raw/`
  - Use a notification channel with `sound: 'your_sound'` (no extension)
  - If you change channel properties, uninstall the app to recreate the channel
- iOS:
  - Add `your_sound.caf` to the iOS target (via Xcode)
  - When scheduling, set `sound: 'your_sound.caf'`

## Scripts
```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
}
```

## Typical Workflow
```bash
# develop on web
npm run dev

# deliver to native
npm run build
npx cap sync
npx cap open android
```

## Troubleshooting
- "Could not find the web assets directory: .\\dist": run `npm run build` before `npx cap sync`.
- "Android Studio not found": open with full path to `studio64.exe` or set `CAPACITOR_ANDROID_STUDIO_PATH`.
- Run Capacitor commands inside this folder (contains `package.json` and `capacitor.config.ts`).

## Structure
- `src/` React app source
- `dist/` build output
- `android/` native Android project
- `capacitor.config.ts` Capacitor config

## License
MIT
