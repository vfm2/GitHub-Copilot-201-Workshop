# Database Conventions Reference

This document details SQLite database conventions for the OctoCAT Supply Chain API (Python/FastAPI).

## File Locations

```
api/
├── data/
│   └── app.db              # SQLite database file (gitignored)
└── database/
    ├── migrations/         # Schema changes
    │   ├── 001_init.sql
    │   └── 002_add_supplier_status_fields.sql
    └── seed/               # Demo data
        ├── 001_suppliers.sql
        ├── 002_headquarters.sql
        ├── 003_branches.sql
        └── 004_products.sql
```

## Migration Files

### Naming Convention

```
{sequence}_{description}.sql
```

- **sequence**: 3-digit zero-padded number (001, 002, etc.)
- **description**: snake_case description of changes

### Migration Structure

```sql
-- 003_add_inventory_table.sql

-- Create the inventory table
CREATE TABLE IF NOT EXISTS inventory (
    inventory_id INTEGER PRIMARY KEY AUTOINCREMENT,
    product_id INTEGER NOT NULL,
    branch_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL DEFAULT 0,
    last_updated TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id)
);

-- Create indexes for common queries
CREATE INDEX IF NOT EXISTS idx_inventory_product ON inventory(product_id);
CREATE INDEX IF NOT EXISTS idx_inventory_branch ON inventory(branch_id);
```

### Key Conventions

1. **Always use IF NOT EXISTS** - Makes migrations idempotent
2. **INTEGER PRIMARY KEY AUTOINCREMENT** - Standard for auto-incrementing IDs
3. **Foreign keys** - Always define with REFERENCES clause
4. **Indexes** - Create for foreign keys and frequently queried columns
5. **Defaults** - Use SQLite functions like `datetime('now')` for timestamps

## Column Naming

| Python (Pydantic) | SQLite Column | Notes |
|-------------------|---------------|-------|
| `supplier_id` | `supplier_id` | Primary key |
| `product_name` | `product_name` | Regular field |
| `is_active` / `active` | `active` | Boolean (stored as INTEGER 0/1) |
| `created_at` | `created_at` | Timestamp (stored as TEXT ISO 8601) |

## Data Types

| Python | SQLite Type | Notes |
|--------|-------------|-------|
| `int` | `INTEGER` | All numeric values |
| `float` | `REAL` | Floating point |
| `str` | `TEXT` | Strings and dates |
| `bool` | `INTEGER` | 0 = false, 1 = true |
| `datetime` | `TEXT` | ISO 8601 format |

## Boolean Handling

SQLite doesn't have a native boolean type. Store as INTEGER (0/1) and convert in repository:

```python
def _row_to_dict(self, row: dict[str, Any]) -> dict[str, Any]:
    """Convert database row, handling boolean fields."""
    if not row:
        return row
    result = dict(row)
    if "active" in result:
        result["active"] = bool(result["active"])
    if "verified" in result:
        result["verified"] = bool(result["verified"])
    return result
```

When inserting/updating, convert booleans to integers:

```python
def create(self, data: dict[str, Any]) -> dict[str, Any]:
    data_copy = dict(data)
    if "active" in data_copy:
        data_copy["active"] = 1 if data_copy["active"] else 0
    # ... rest of create logic
```

## Seed Files

### Naming Convention

```
{sequence}_{table_name}.sql
```

Order matters! Tables with foreign keys must be seeded after their referenced tables.

### Seed Structure

```sql
-- 004_products.sql

INSERT INTO products (product_id, name, supplier_id, price, description)
VALUES 
  (1, 'Smart Cat Feeder', 1, 129.99, 'Automatic feeding system'),
  (2, 'GPS Cat Collar', 1, 79.99, 'Real-time tracking'),
  (3, 'Interactive Laser Toy', 2, 49.99, 'Automated play system');
```

### Key Conventions

1. **Explicit IDs** - Specify IDs for predictable references
2. **Match model fields** - Column names must match database schema
3. **Order by dependency** - Seed referenced tables first
4. **Boolean values** - Use `1` for true, `0` for false

## SQL Utilities

### build_insert_sql

Converts snake_case dict to INSERT statement:

```python
from src.utils.sql import build_insert_sql

data = {"name": "Acme", "contact_person": "John", "active": 1}
sql, values = build_insert_sql("suppliers", data)
# sql: "INSERT INTO suppliers (name, contact_person, active) VALUES (?, ?, ?)"
# values: ['Acme', 'John', 1]
```

### build_update_sql

Converts dict to UPDATE statement:

```python
from src.utils.sql import build_update_sql

data = {"contact_person": "Jane", "email": "jane@acme.com", "supplier_id": 1}
sql, values = build_update_sql("suppliers", data, "supplier_id")
# sql: "UPDATE suppliers SET contact_person = ?, email = ? WHERE supplier_id = ?"
# values: ['Jane', 'jane@acme.com', 1]
```

### Case Conversion

```python
from src.utils.sql import camel_to_snake, snake_to_camel, dict_keys_to_snake, dict_keys_to_camel

# String conversion
camel_to_snake("contactPerson")  # "contact_person"
snake_to_camel("contact_person")  # "contactPerson"

# Dictionary key conversion
api_data = {"contactPerson": "John", "supplierId": 1}
db_data = dict_keys_to_snake(api_data)
# {"contact_person": "John", "supplier_id": 1}

db_row = {"contact_person": "John", "supplier_id": 1}
api_response = dict_keys_to_camel(db_row)
# {"contactPerson": "John", "supplierId": 1}
```

## Database Connection

### Production

```python
from src.db.connection import execute, fetch_one, fetch_all

# Execute with commit (INSERT, UPDATE, DELETE)
cursor = execute("INSERT INTO suppliers (name) VALUES (?)", ("Acme",))
new_id = cursor.lastrowid

# Fetch single row
row = fetch_one("SELECT * FROM suppliers WHERE supplier_id = ?", (1,))

# Fetch all rows
rows = fetch_all("SELECT * FROM suppliers ORDER BY supplier_id")
```

Database file location configured via `DATABASE_PATH` environment variable (defaults to `api/data/app.db`).

### Testing (In-Memory)

```python
import os
os.environ["DATABASE_PATH"] = ":memory:"

# Or use the test mode in connection module
from src.db.connection import DatabaseConnection
DatabaseConnection.reset_for_tests()
```

Uses `:memory:` SQLite database for fast, isolated tests.

## Common Queries

### Select with Order

```python
rows = fetch_all(f"SELECT * FROM {self.table} ORDER BY {self.id_column}")
```

### Select with Parameter

```python
row = fetch_one(
    f"SELECT * FROM {self.table} WHERE {self.id_column} = ?",
    (id_value,)
)
```

### Insert with Return

```python
cursor = execute(sql, values)
new_id = cursor.lastrowid
```

### Update/Delete with Affected Rows

```python
cursor = execute(sql, values)
if cursor.rowcount == 0:
    raise NotFoundError(f"Entity with id {id_value} not found")
```

## Foreign Key Constraints

SQLite foreign keys are enabled in the connection setup (`PRAGMA foreign_keys = ON`). When violated:

```python
# Caught by handle_sqlite_error and converted to ValidationError
from src.utils.errors import handle_sqlite_error

try:
    # Insert with invalid foreign key
    execute("INSERT INTO products (supplier_id) VALUES (?)", (999,))
except Exception as e:
    raise handle_sqlite_error(e) from e
    # Raises ValidationError: "Foreign key constraint violation: ..."
```

## Adding a New Table

1. Create migration: `api/database/migrations/00X_add_table_name.sql`
2. Create seed (if needed): `api/database/seed/00X_table_name.sql`
3. Restart API to run migrations (handled in `lifespan` startup)
4. Create model, repository, and routes following skill patterns

## Database Initialization

The application automatically runs migrations and seeds on startup via FastAPI's lifespan context:

```python
# api/src/main.py
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: Run migrations and seed database
    migration_runner = MigrationRunner()
    applied_migrations = migration_runner.run_migrations()

    seeder = Seeder()
    seeded_tables = seeder.seed_database()

    yield
    # Shutdown: cleanup would go here if needed
```

## Best Practices

1. **Always use parameterized queries** - Prevent SQL injection with `?` placeholders
2. **Handle booleans explicitly** - Convert to/from integers at the repository layer
3. **Use transactions** - The `execute()` function commits automatically
4. **Check rowcount** - Verify updates/deletes affected expected rows
5. **Use proper error handling** - Wrap with `handle_sqlite_error()` for consistent errors
