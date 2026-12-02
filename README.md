# Finance App — Android App

Capacitor wrapper around the Finance App web app (a single self-contained
HTML page: login, Send Payment, Send Rupees to a Mobile Number with receipt,
Add Money, Request Money, Pay Bills, QR Pay, Savings Goals, Budgets, Rewards).

- App ID: `com.finance.app`
- Version: 1.0.0 (versionCode 1)
- Web files in `www/` are a copy of the Finance App page. The app is a
  session-only demo — no backend, no Firebase, no real money moves.

## Building the debug APK

Pushes to `main` (or a manual dispatch) run
`.github/workflows/build-apk.yml`, which builds a debug APK
(`app-debug.apk`) with GitHub Actions and uploads it as an artifact.
The debug build is signed with a fresh debug keystore generated in the
workflow run.
