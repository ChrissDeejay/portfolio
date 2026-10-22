# Portfolio – Cristian

A selection of recent personal projects. In my day-to-day engineering work I code mainly in **Python**, **MATLAB/Simulink** and **TPT**; the apps below are side projects for web and Android.

> The source code of these projects is kept in private repositories. Code walkthroughs or read-only access for a review can be arranged on request.

---

## Siloed: personal and shared finance (Android + Web)

A personal and shared finance product: expense tracking, category budgets, planned expenses / sinking funds, analytics, and shared "trackers" where several people collaborate on the same household budget. Offline-first Android app with optional cloud sync, plus a web companion.

**Live:** [siloed.app](https://siloed.app)

**Stack:** Flutter / Dart (Riverpod, Hive) · Next.js 15 / React 19 / TypeScript / Tailwind · Firebase (Auth, Firestore, Storage, Cloud Messaging, Cloud Functions) · Stripe and RevenueCat billing · Docker

**Highlights**

- One Firestore data model shared by the Android and web apps, with cross-platform business rules in a shared TypeScript package
- Offline-first on both platforms: Hive local storage on Android; IndexedDB persistence and an outbox that merges pending writes with live snapshots on the web
- Multi-user households / trackers with roles and memberships
- Configurable analytics dashboard (draggable grid, charts) and display-currency switching
- Premium entitlements across platforms: Stripe checkout and webhooks on the web, RevenueCat billing on Android
- Remote feature flags and runtime config; background cloud backups on Android
- Data contracts and audits documented for budgets, entitlements, data lifecycle and Firestore schema; Vitest test suite for the web app

---

## Scara: building expense management

A self-hosted, Romanian-language web app for managing the shared expenses of a residential building (six apartments).

**Stack:** Python · Django · PostgreSQL · Docker / Docker Compose (Synology NAS deployment)

**Highlights**

- Mobile-first, server-rendered UI with separate home screens for residents, collection managers and administrators; light/dark theme
- Role-based access with server-side permission checks on every financial route
- Expense drafts with several allocation methods (equal, quantity × unit price, weighted, exact amount) and a review step before publishing
- Separate collections (cleaning, electricity, other) with per-collection balances and credit; amounts stored as integers to avoid rounding errors, with largest-remainder rounding that preserves exact totals
- Recurring expense templates with catch-up generation and duplicate prevention
- Full audit trail: published records are never deleted, only cancelled and replaced
- Private receipt uploads, read-only family links (hashed tokens, optional PIN, expiry, revocation), CSV import/export with dry-run preview
- Automated test suite covering allocation, payments, access boundaries, CSRF, login throttling and imports
- Docker deployment bundle, backup and host-migration runbook

---

## Tonarc: Android remote for Pioneer AV receivers

An unofficial Android remote for Pioneer network AV receivers (built for and tested with the VSX-528), replacing the discontinued iControlAV app.

**Stack:** Kotlin · Jetpack Compose · Material 3 · Gradle

**Highlights**

- Controls the receiver over the local network using its network control protocol
- Modern Compose UI modelled on the original app's features
- Network and receiver probe tools used during development
- Scripted release builds (signed APK and AAB for Google Play)

---

## Contact

- GitHub: [@ChrissDeejay](https://github.com/ChrissDeejay)
