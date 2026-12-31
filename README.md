# Infinity Verse
### Ramadan 2027 Edition 🌙

Flutter Android app starter. Current v1 is an offline UI preview:
- Emerald + champagne-gold Ramadan theme.
- Splash and permissive demo login (any input).
- Dashboard with Ramadan banner and liquid-glass bottom navigation.
- Banner supports a looping, muted MP4 through the `BANNER_VIDEO_URL` Dart define. If no URL is configured, a subtle animated star fallback is shown.
- Several placeholder pages to test Android back-stack navigation.
- GitHub Actions builds a release APK on pushes to `main`.

## MP4 banner
Set a publicly accessible MP4 URL in the workflow build command:
`flutter build apk --release --dart-define=BANNER_VIDEO_URL=https://your-host/banner.mp4`
The player automatically loops and stays muted. Use your own licensed MP4 URL.

## Build
`flutter pub get`
`flutter create . --platforms=android --project-name=infinity_verse`
`flutter build apk --release`

Backend, database and Telegram bot are intentionally not connected in this first UI version.
