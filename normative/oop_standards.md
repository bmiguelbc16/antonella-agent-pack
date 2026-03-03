# OOP Standards

> **Version**: 1.0.0
> **Context**: PHP Object-Oriented Programming within the Antonella Framework

Enforce clean, encapsulated PHP classes in all plugins to prevent runtime errors and improve long-term maintainability.

---

## 1. Encapsulation: Never Access Private Properties Directly

All class properties should be declared `private` or `protected`. External classes must interact with them only through **public getter/setter methods**.

### ❌ Wrong
```php
// Accessing a private property from another class
$addFilter = $config->add_filter; // Fatal error or undefined behavior
```

### ✅ Correct — Using a Getter

```php
// config/Config.php
class Config {
    private $add_filter;

    public function __construct($add_filter) {
        $this->add_filter = $add_filter;
    }

    public function getAddFilter(): mixed {
        return $this->add_filter;
    }
}

// src/Hooks.php
class Hooks {
    private Config $config;

    public function __construct(Config $config) {
        $this->config = $config;
    }

    public function registerHooks(): void {
        $addFilter = $this->config->getAddFilter();
        if ($addFilter) {
            // Register hooks logic
        }
    }
}
```

---

## 2. Rules

1. **Never** access private or protected properties directly from outside the class.
2. **Implement** getter and setter methods for all private properties that need external access.
3. **Declare types** explicitly on getters/setters (PHP 8+).
4. **Review before Release**: before packaging, confirm zero direct property access violations exist.

---

## 3. Quality Gate

- ✅ No class accesses a private property of another class directly.
- ✅ All external interactions go through public methods.
- ✅ Verified before running **Skill 05 — Release**.
