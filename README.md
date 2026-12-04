# Beauty E-Commerce App (Flutter)

A Flutter mobile app for a beauty e-commerce store, connected to a live CMS.

## What it does

- Browse products, categories and flash-sale countdowns
- Product details with image gallery, ratings and reviews
- Cart, checkout and order tracking (timeline view)
- Sign in with Google / Facebook, OTP-ready phone input
- Push notifications, in-app chat bubbles, webview pages
- Bangla + English (l10n)

## Tech stack

- **Flutter** (Dart), **Provider** for state management
- **Firebase Auth** + Facebook/Google sign-in
- REST API via `http` package, `cached_network_image`, `carousel_slider`
- `webview_flutter`, `google_maps_place_picker`, `flutter_rating_bar`

## Project structure

- `lib/screens/` — UI screens (home, product, cart, checkout, orders)
- `lib/providers/` — Provider state (cart, auth, products)
- `lib/repositories/` + `lib/services/` — API layer
- `lib/data_model/` — models, `lib/l10n/` — translations

## Getting started

```bash
flutter pub get
flutter run
```

> Note: `firebase_options.dart` is in the repo; add your own Firebase config
> before running against a different project.
