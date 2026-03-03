
# Deployment Standards

> **Version**: 2.0.0
> **Context**: Continuous Integration & Production Builds

The goal of deployment is to deliver a minimal, secure, and optimized version of the plugin to the production environment.

## The Production Artifact

A production-ready plugin must not contain development tools, tests, or sensitive environment configurations.

### The `makeup` Command
Antonella provides a specialized build engine. Always run:

```bash
php antonella makeup
```

**Automated Build Pipeline:**
1. **Dependency Optimization**: Runs `composer install --no-dev --optimize-autoloader`.
2. **Environment Sanitization**: Automatically excludes `.env`, `.git`, `.gitignore`, and `docker/`.
3. **Artifact Compression**: Packages the optimized code into a versioned `.zip` file.

## Environment Parity (Docker)

To avoid "it works on my machine" bugs, all development must happen within the standardized Antonella Docker container.

- **PHP Version**: Must match the target production server (default 8.2+).
- **Extensions**: Ensure `mysqli`, `mbstring`, `openssl`, and `gd` are enabled.
- **ARM64 Support**: The Docker images are multi-platform to support both Intel and Apple Silicon (M1/M2/M3).

## Pre-Flight Checklist

Before running `makeup` and shipping the ZIP:
- [ ] **Versioning**: Update version in `antonella-framework.php` and `readme.txt`.
- [ ] **Debug Mode**: Ensure `WP_DEBUG` logic is disabled or gated by IP in Controllers.
- [ ] **Assets**: Run your build tool (npm/vite) to generate minified CSS/JS if applicable.
- [ ] **Permissions**: Ensure file permissions follow WordPress best practices (755 for dirs, 644 for files).
