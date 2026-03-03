
# Database Standards

> **Version**: 2.0.0
> **Context**: WordPress Data Persistence & Custom Schema

Choosing the right storage engine is critical for WordPress performance. Antonella supports both native WP entities and custom SQL schemas.

## Persistence Strategy: Models vs. WP_Query

### 1. WP_Query (Native CPTs)
Use **ONLY** when the data:
- Requires a standard WP Admin editor.
- Needs native categorization (Categories/Tags).
- Is primarily editorial content (Posts, Pages, Portfolios).

### 2. Models (Custom Tables)
Use for **EVERYTHING ELSE**, specifically:
- High-volume transactional data (Logs, Orders, Alexa Session State).
- Data that requires complex relational queries (JOINs).
- Metadata that doesn't fit the "Post" mental model.

## Model Implementation (The Antonella Way)

Models must encapsulate `$wpdb`. Never leak global variables or raw SQL into the rest of the application.

```php
namespace [PluginNamespace]\\Models;

class UserLog {
    protected $table;

    public function __construct() {
        global $wpdb;
        // Use the [Prefix3] placeholder for table names
        $this->table = $wpdb->prefix . '[Prefix3]_user_logs';
    }

    public function create(array $data) {
        global $wpdb;
        return $wpdb->insert($this->table, $data);
    }

    public function findById(int $id) {
        global $wpdb;
        return $wpdb->get_row($wpdb->prepare(
            "SELECT * FROM {$this->table} WHERE id = %d",
            $id
        ));
    }
}
```

## Data Integrity Rules

1. **Prepared Statements**: Use `$wpdb->prepare()` for **ALL** queries containing variables. No exceptions.
2. **Prefixing**: Always use `$wpdb->prefix` followed by your 3-letter plugin code (`[Prefix3]`).
3. **Primary Keys**: Custom tables must always have an `id` BIGINT(20) NOT NULL AUTO_INCREMENT primary key.
4. **Indexes**: Add indexes to columns used in `WHERE`, `JOIN`, or `ORDER BY` clauses to maintain performance as data grows.
