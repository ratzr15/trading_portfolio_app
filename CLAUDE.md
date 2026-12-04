# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Run Commands

This repo is a **Melos monorepo on Dart pub workspaces**. The root `pubspec.yaml` lists the
packages under `workspace:` and holds the Melos config under `melos:`. There is a single
`pubspec.lock` at the root, so every package resolves to the same dependency versions.

```bash
# One-time: install the Melos CLI
dart pub global activate melos

# Install dependencies for the app + all packages (run from project root)
melos bootstrap            # alias: melos bs

# Run the app
flutter run

# Run all tests in every package (app + packages/*)
melos run test

# Run tests with coverage in every package
melos run test:coverage

# Analyze / format-check every package
melos run analyze
melos run format

# Update golden files (design_system only)
melos run golden:update

# Run a command in a single package
melos exec --scope=api_client -- flutter test

# Run a single test file
flutter test test/src/presentation/portfolio_screen_widget_test.dart
```

Melos scripts and shared dependency versions (`command.bootstrap`) live in the root `pubspec.yaml`.
Each package's `pubspec.yaml` must keep `resolution: workspace`.

## Architecture

This is a Flutter trading portfolio app using **Clean Architecture** with a layered structure:

### Main App (`lib/src/`)
- **data/**: Data sources and repository implementations
  - `data_source/`: Remote data sources (portfolio instruments, live market prices)
  - `repository/`: Repository implementations
  - `mappers/`: Remote-to-domain model mappers
- **domain/**: Business logic layer
  - `models/`: Domain models (PortfolioModel, PositionModel, BalanceModel)
  - `repository/`: Repository interfaces
  - `usecase/`: Use cases (GetUserPortfolioUseCase, ObserveRealTimePriceUseCase)
- **presentation/**: UI layer with BLoC pattern
  - `bloc/`: BLoC classes for state management
  - `components/`: Reusable UI components (price widget with its own BLoC)
  - `mapper/`: Domain-to-display model mappers
  - `models/`: Display models for UI
- **di/**: Dependency injection using Provider (`PortfolioScreenProvider`)

### Local Packages (`packages/`)
- **core/api_client**: HTTP client wrapper using Dio with connectivity handling
- **core/utils**: Utility classes (JSON utils, string utils, etc.)
- **design/design_system**: Design tokens (Dimens) and reusable components (CustomAppBar)

### Key Patterns
- **Provider** for dependency injection following inherited widget hierarchy
- **BLoC** (flutter_bloc) for state management in presentation layer
- **Mocktail** for mocking in tests
- **golden_toolkit** for golden/snapshot tests in design_system package

## Code Quality

The project enforces strict Dart type safety:
```yaml
strict-casts: true
strict-inference: true
strict-raw-types: true
```

Use `prefer_single_quotes: true` for string literals.

## Environment

- Dart: >= 3.6 (required by pub workspaces), tested on Flutter 3.47.1 / Dart 3.13.1
- Melos: 8.x
