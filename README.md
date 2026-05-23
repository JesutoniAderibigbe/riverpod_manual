# rp_manual

A Flutter starter template built with clean architecture, Riverpod state management, and a pre-configured networking layer — ready to scale into a production app.

## Features

- **Clean Architecture** — feature-based folder structure with separated data, domain, and presentation layers
- **Riverpod** — state management via `StateNotifierProvider`
- **Dio HTTP client** — pre-configured with auth and logger interceptors
- **Secure Storage** — encrypted key-value storage via `flutter_secure_storage`
- **Material 3 Theming** — light and dark themes with system-aware switching
- **Error Handling** — typed exceptions (`ServerException`, `CacheException`) and failure models

## Project Structure

```
lib/
├── core/
│   ├── errors/          # Exceptions and failure types
│   ├── network/         # Dio client + auth/logger interceptors
│   ├── storage/         # Secure storage service
│   └── theme/           # App colors and theme data
└── features/
    └── <feature>/
        ├── data/
        │   └── models/
        ├── domain/
        │   ├── entities/
        │   └── repositories/
        └── presentation/
            ├── pages/
            └── providers/
```

Each feature is self-contained. Add new features by duplicating the `sample` feature structure.

## Getting Started

### Prerequisites

- Flutter SDK `^3.10.8`
- Dart SDK `^3.10.8`

### Installation

```bash
flutter pub get
flutter run
```

## Dependencies

| Package | Purpose |
|---|---|
| `flutter_riverpod` | State management |
| `dio` | HTTP networking |
| `flutter_secure_storage` | Encrypted local storage |
| `cupertino_icons` | iOS-style icons |

## Adding a Feature

1. Create a folder under `lib/features/<feature_name>/`
2. Add `data/models/`, `domain/entities/`, `domain/repositories/`, `presentation/pages/`, and `presentation/providers/` subdirectories
3. Define your entity and repository interface in `domain/`
4. Implement the repository in `data/`
5. Create a `StateNotifier` + provider in `presentation/providers/`
6. Build your page in `presentation/pages/` using `ConsumerWidget`

## Networking

The `DioClient` in `lib/core/network/dio_client.dart` wraps Dio with:

- **`AuthInterceptor`** — attaches auth tokens to outgoing requests
- **`LoggerInterceptor`** — logs requests and responses in debug mode

Update the `baseUrl` in `DioClient` (or pass one at construction time) to point at your API.

## Theming

Light and dark themes are defined in `lib/core/theme/app_theme.dart` and use Material 3 with a seed color from `AppColors.primary`. Theme mode follows the system setting by default and can be changed via `MaterialApp.themeMode`.
