# ScrollTracker

A privacy-first Android usage dashboard for TikTok, Instagram and YouTube.

## Features
- Daily foreground-use time from Android UsageStatsManager.
- Approximate feed scroll-event counters through an optional AccessibilityService.
- Local-only counters; no server, account, analytics SDK or data upload.
- Android permission controls can be disabled at any time.

## Important limitations
- Scroll events are **not** an exact count of Reels, Shorts or TikTok videos. Apps differ in how they expose scroll events; a swipe may produce zero, one or multiple events.
- Usage time is based on Android usage statistics and may vary by device/OS.
- The accessibility service does not retrieve window content. It only counts `TYPE_VIEW_SCROLLED` events from the three listed package names.

## Build the APK
1. Open this folder in Android Studio (Ladybug or newer).
2. Let Gradle sync and install Android SDK Platform 35 if prompted.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`.

A GitHub Actions workflow is included to build the APK in the cloud.

## Publish
Deploy `website/` to Cloudflare Pages, Netlify or GitHub Pages. For public distribution, upload the built APK to a release page you control and link it from the website. Review Google Play's Accessibility API policy and complete all required disclosures before Play Store submission.
