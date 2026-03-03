# Architecture Standards

> **Version**: 2.0.0
> **Context**: Global WordPress Plugin Architecture (MVC & PSR-4)

The Antonella Framework enforces a professional architecture used in modern PHP development to ensure that any WordPress project—regardless of size—remains maintainable and scalable.

## 1. Directory Structure (The Global Standard)

All projects must follow this layout to ensure compatibility with modern tools and automated audits.

```text
/
├── src/
│   ├── Controllers/   # Request orchestration (Web, API, CLI).
│   ├── Models/        # Data persistence (Custom Tables abstraction).
│   ├── Services/      # Reusable business logic (The "Core" of your app).
│   ├── Middleware/    # Request filtering (Permissions, Logging).
│   └── Helpers/       # Utility functions and stateless logic.
├── config/
│   └── Config.php     # Centralized Registry (Hooks, Routes, CPTs).
├── resources/
│   └── views/         # UI Templates (Blade or PHP).
├── assets/            # Public-facing assets (JS, CSS, Images).
└── index.php          # Plugin Bootstrap.
```

## 2. Standards & Compliance

- **Autoloading**: PSR-4 compliant (via Composer). No manual `include` for classes.
- **Coding Style**: PSR-12 (Extended Coding Style).
- **Namespacing**: Mandatory. Prevents collisions with other plugins or WP Core.

## 3. Separation of Concerns (SoC)

- **Thin Controllers**: Controllers only handle the "Delivery Mechanism" (HTTP, CLI).
- **Service Layer**: All business rules (calculating prices, sending emails, processing requests) live in Services.
- **Model Layer**: Models are the only ones allowed to talk to the Database.
