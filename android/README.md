# Our Little Space — Personal Android APK

This Android app is a lightweight native WebView shell for the live website:

https://thelittleletter.github.io/tomyfavoriteview/

The site remains hosted on GitHub Pages and continues using the existing Supabase backend. Website changes appear in the app when the live page is refreshed; no separate app content deployment is needed.

## Build

The GitHub Actions workflow **Build personal Android APK** runs when files under `android/` change, or can be started manually from the repository's Actions tab.

After a successful run, download the artifact named `our-little-space-personal-apk`. Extract the ZIP and install `app-debug.apk` on Android. This is a personal debug-signed build, not a Play Store release.

## Included Android integration

- Internet access and persistent web storage/cookies
- Camera and microphone permission prompts for website calls
- File picker for attachments
- Download manager for shared files
- Android back navigation
- External links open in their appropriate Android app/browser

The app requires an internet connection. The website and Supabase remain online services; this APK does not make the site available offline.
