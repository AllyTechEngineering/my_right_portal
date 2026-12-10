# My Right To Stay: Lawyer Portal

A multi-user, multi-tenant subscription web app (PWA) where immigration lawyers sign up, manage their public listing, and pay for a directory subscription. Listings appear in the companion My Right To Stay mobile app.

Status: archived (no longer in service).

## Features

- Lawyer sign-up with email verification
- Access routing: login, email verification, subscription prompt, lawyer dashboard
- Per-lawyer profile management with validated fields and photo upload
- Monthly subscription through Stripe Checkout
- Self-service billing through the Stripe Billing Portal
- Subscription status kept in sync by Stripe webhooks
- English and Spanish, with a language toggle
- Terms of service, privacy, and cookie notice

## Architecture

```
Flutter web (PWA)  ──►  Firebase Auth / Firestore / Storage
        │
        └──►  Cloud Functions (Node.js)  ──►  Stripe
                       ▲                        │
                       └──── webhook events ◄───┘
```

- Front end: Flutter web, organized by feature (auth, profile, subscription, billing, data, home, terms)
- Back end: Firebase Cloud Functions v2 (Node.js)
  - `createCheckoutSession`: creates a subscription Checkout session, reusing the lawyer's existing Stripe customer
  - `createBillingPortalSession`: opens the Stripe Billing Portal
  - `handleStripeWebhook`: verifies the Stripe signature and updates Firestore on checkout completed, subscription updated and deleted, and invoice paid and failed
- Data: each lawyer's record and photos are stored under their user ID; Firestore rules allow public read of listings and write only by the owning lawyer
- Configuration: Stripe key, price ID, and success and cancel URLs are stored as Firebase secrets

## Tech stack

- Flutter / Dart (web)
- Firebase: Authentication, Cloud Firestore, Cloud Storage, Hosting, Cloud Functions v2
- Node.js with the Stripe SDK
- State management: `flutter_bloc` (Cubit) for language selection
- Other: `flutter_localizations`, `intl`, `file_picker`, `csv`, `flutter_libphonenumber`, `url_launcher`, `google_fonts`

## Getting started

### Prerequisites

- Flutter SDK
- Node.js and the Firebase CLI (`npm install -g firebase-tools`)
- A Firebase project and a Stripe account

### Install

```bash
git clone https://github.com/AllyTechEngineering/my_right_portal.git
cd my_right_portal
flutter pub get
cd functions && npm install && cd ..
```

### Configure secrets

```bash
firebase functions:secrets:set STRIPE_SECRET_KEY
firebase functions:secrets:set PRICE_ID
firebase functions:secrets:set SUCCESS_URL
firebase functions:secrets:set CANCEL_URL
```

### Run locally

```bash
firebase emulators:start
flutter run -d chrome
```

Debug builds call the local Functions emulator; release builds call the deployed functions.

### Deploy

```bash
flutter build web --release
firebase deploy
```

## Project structure

```
lib/
├── bloc/        # LanguageCubit (English/Spanish)
├── features/    # auth, profile, subscription, billing, data, home, tos
├── models/      # Form fields, invoices, navigation items
├── utils/       # Theme, decorations, constants, launch helpers
├── widgets/     # App bar, navigation, dialogs, loading button, cookie banner
└── l10n/        # ARB translation files (en, es)
functions/       # Cloud Functions: checkout, billing portal, Stripe webhook
docs/            # Changelog, Stripe and Firebase debugging, pricing research
firestore.rules  # Firestore security rules
storage.rules    # Storage security rules
```

## Versioning

Follows Semantic Versioning. See `docs/changelog.md`.

## License

Released under the [MIT License](LICENSE).

## Author

Bob Taylor · AllyTech Engineering
