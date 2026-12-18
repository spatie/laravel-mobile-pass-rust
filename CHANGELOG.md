# Changelog

All notable changes to `spatie-laravel-mobile-pass` will be documented in this file.

## 0.1.2 - 2026-12-18

- Require Package Tools 0.1.10 so nested providers retain Mobile Pass alongside other packages.
- `service_provider()` now returns `Package<Config>`; migration opt-outs remain available.

## 0.1.1 - 2026-12-16

- Support Laravel Rust 0.4. Laravel Rust 0.3 keeps working.
- Upgrade Package Tools, reqwest and ZIP, and refresh dependencies.
- Test Laravel Rust 0.3 and 0.4 explicitly.
- Thanks to Mohamed Elkmeshi (@MElkmeshi) for Laravel Rust 0.4 support.

## 0.1.0 - 2026-12-16

- Generate, sign, store, download, personalize, and update Apple Wallet passes.
- Create Google Wallet classes and objects, sign save links, and verify wallet callbacks.
- Integrate Laravel Rust 0.3 models, migrations, events, mail attachments, and queued updates with overridable persistence and actions.

Future releases increment the patch version only.
