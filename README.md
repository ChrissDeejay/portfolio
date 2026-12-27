# Portfolio – Cristian

A selection of recent personal projects. In my day-to-day engineering work I code mainly in **Python**, **MATLAB/Simulink** and **TPT**; the apps below are side projects for web and Android, plus an Android Automotive OS app built with a small team.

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

## Urmavo – GPS vehicle tracking and fleet management (Android + Web)

I started Urmavo to track my own car on a self-hosted Traccar server. The app is now in beta and lets users follow a whole fleet on a live map, replay individual trips and compare vehicle activity over time.

**Stack** — Flutter / Dart (Riverpod) · Traccar REST API and WebSockets · MapLibre · Google Maps · Docker Compose

**Highlights**

- Live positions stream over WebSockets, with automatic reconnection and a polling fallback when WebSockets are unavailable
- Motion detection uses GPS speed and distance to filter out drift and ignore false ignition signals while a parked plug-in hybrid charges
- Model-specific decoders translate CAN and FMS data from Teltonika FMC250 and FMC650 trackers into readings such as engine speed, fuel level and coolant temperature
- Fleet management uses Traccar groups and permissions. Vehicles inherit fleet speed limits and inactivity thresholds unless they have their own settings
- Configurable alerts for geofence entry and exit, speeding and tracker inactivity
- Trip, stop and speeding reports for individual vehicles or whole fleets, with Excel and PDF export
- Automated tests cover fleet permissions, inherited limits and multi-vehicle report exports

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

## Vehicle Dynamics: Android Automotive OS app

A driver-facing Android Automotive OS app for an EV's drive dynamics, built in a small team. It covers drive-mode and chassis controls with vehicle-confirmed state, Driving Insights with an efficiency Drive Score, EcoDrive trip-cost estimates, a predictive assistant, and a Sport-mode Track view that streams live telemetry to the instrument cluster.

**Live demo:** [aaos.oglice.cloud](https://aaos.oglice.cloud) (interactive concept, simulated data)

**Stack:** Kotlin · Jetpack Compose · MVVM / clean architecture · Hilt · Coroutines and Flow · DataStore · Gradle convention plugins · Android Automotive OS (API 35) · VHAL / KUKSA (planned integration)

**Highlights**

- Drive mode, steering, suspension, regeneration, one-pedal and traction controls. A request shows as pending until the vehicle confirms it, and a rejection rolls back with its reason.
- Instrument-cluster Track view in Sport mode, updated at 10 Hz: a g-meter with trail and peak, signed instant power (drive and regeneration), inverter, battery and brake temperatures, and state of charge, with amber/red thresholds. After one second without a frame, the cluster shows "Signal lost" instead of frozen values.
- "Missing is not zero": every signal carries its own availability, so missing data shows as a dash, never as a misleading zero.
- Two build variants share one domain layer: a synthetic build with scripted scenarios for demos, and a vehicle build ready for VHAL/KUKSA sources.
- Token-based design system with light/dark, glossy/flat and accent themes, and OEM rebranding through runtime resource overlays (RRO).
- 77 unit tests, a variant-isolation check and lint in a single CI gate; a Docker KUKSA drive simulator with an emulator speed bridge.

---

## Contact

- GitHub: [@ChrissDeejay](https://github.com/ChrissDeejay)
