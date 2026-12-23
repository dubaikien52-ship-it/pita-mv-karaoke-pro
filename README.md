# PITA MV KARAOKE PRO — starter 0.1.0

This is a runnable cross-platform PWA starter built with React + Vite. It is designed to run on Android, desktop browsers, and other phones. It is not yet a finished native APK.

## Included in this first build
- Audio upload (browser-supported audio files)
- Lyrics import from TXT or timestamped LRC
- Manual line timing: edit start/end seconds or capture current playback time
- Live karaoke preview canvas
- One image or video background for a music video
- Browser recording export with MP4 when supported; otherwise attempts WebM-to-MP4 conversion using FFmpeg.wasm, with WebM fallback

## Requirements
- Node.js 20.19+ or 22.12+
- npm
- Chrome or another modern browser

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite. On Android, the phone and computer should be on the same Wi-Fi; open the computer's LAN URL on the phone.

## Build
```bash
npm run build
npm run preview
```
The production site is generated in `dist/`.

## Install on Android
Deploy the `dist/` folder to an HTTPS host (for example GitHub Pages, Netlify, or another static host). Open the HTTPS site in Chrome on Android, open the browser menu, and choose **Install app** or **Add to Home screen**. PWA installation is the first cross-platform milestone.

## Android APK
To create a distributable APK from this PWA, wrap the built web app with Capacitor in a later step:
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "PITA MV KARAOKE PRO" "com.pita.mvk karaoke"
```
Use a valid package ID without spaces, for example `com.pita.mvkpro.app`, then:
```bash
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Build the APK in Android Studio. Android Studio is normally easiest on a computer. For phone-only workflows, use a cloud build environment or GitHub Actions after the web build is verified.

## Important current limitations
- The first build synchronizes whole lyric lines, not word-by-word karaoke highlighting.
- One background image/video is supported; multi-track editing and transitions are not implemented yet.
- Audio effects, vocal/beat separation, advanced EQ, and AI lyric recognition are not implemented in this starter.
- Browser recording and MP4 codec support vary by device. The app attempts FFmpeg.wasm conversion when direct MP4 recording is unavailable. Long exports can use substantial memory; keep the tab open.
- This project processes media locally in the browser except when FFmpeg core assets are fetched from unpkg during MP4 conversion.

## Next milestones
1. Word-level timing editor and timeline zoom.
2. Multi-layer video/photo tracks, transitions, and color effects.
3. Audio EQ, reverb, echo, and lofi processing.
4. Vocal/beat separation using a separately integrated model.
5. Native Android packaging and device testing.
