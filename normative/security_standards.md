
# Security Standards

> **Version**: 2.0.0
> **Context**: WordPress Plugin & Alexa Skill Security

Security is the foundation of the Antonella Framework. All development must adhere to these standards to prevent common vulnerabilities (OWASP Top 10) and WordPress-specific attacks.

## The `CH\Security` Facade

Antonella centralizes WordPress security functions into a single facade. **Never use raw superglobals (`$_POST`, `$_GET`, `$_REQUEST`) or native WP functions directly in Controllers.**

### Input Sanitization
All user input must be sanitized based on its expected type.

```php
use CH\Security;

// Recommended:
$email = Security::sanitize_input($_POST['user_email'], 'email');
$age   = Security::sanitize_input($_POST['user_age'], 'int');
$text  = Security::sanitize_input($_POST['comment'], 'text');
```

### Nonce Verification (CSRF)
Nonces (Numbers used ONCE) protect against Cross-Site Request Forgery.

**View:**
```blade
{!! Security::create_nonce_field('my_action') !!}
```

**Controller:**
```php
if (!Security::verify_nonce('_wpnonce', 'my_action')) {
    wp_die('Invalid nonce');
}
```

### Capability Checks
Administrative or sensitive actions must be gated by WordPress Capabilities.

```php
if (!Security::check_user_capability('manage_options')) {
    wp_die('Unauthorized');
}
```

### SQL Safety (SQL Injection)
When using Custom Models or `$wpdb`, always use prepared statements.

```php
// WRONG: $wpdb->query("SELECT * FROM table WHERE id = $id");
// RIGHT:
$results = $wpdb->get_results($wpdb->prepare(
    "SELECT * FROM {$wpdb->prefix}my_table WHERE id = %d",
    $id
));
```

### Output Escaping (XSS)
Always escape data before rendering in views.
- Use `{{ $var }}` for automatic escaping in Blade.
- Use `{!! $var !!}` **ONLY** for trusted HTML, and ensure it was sanitized first.
