---
name: api-endpoint
description: Generate REST API endpoints for the OctoCAT Supply Chain application following established patterns. Use this skill when creating new CRUD endpoints, adding routes, implementing repository classes, or defining Pydantic models with OpenAPI documentation. Triggers on requests to add API features, create endpoints, implement data access layers, or extend the FastAPI backend.
---

# API Endpoint Development

This skill guides the creation of REST API endpoints following the OctoCAT Supply Chain application's established patterns.

## Architecture Overview

The API follows a layered architecture:
```
Routes (FastAPI) → Repository (Data Access) → SQLite Database
     ↓                      ↓
   Models (Pydantic)    SQL Utilities
```

## When to Use This Skill

- Creating new CRUD endpoints for entities
- Adding a new model/entity to the system
- Implementing repository classes for data access
- Writing OpenAPI documentation (via Pydantic models)
- Extending existing routes with new operations

## Workflow

### Step 1: Define the Model

Create Pydantic models in `api/src/models/{entity}.py` with proper field definitions and aliases.

**Pattern:**
```python
from pydantic import BaseModel, ConfigDict, Field


class EntityNameBase(BaseModel):
    """Base model with shared fields."""
    name: str
    description: str | None = None
    active: bool = True

    model_config = ConfigDict(populate_by_name=True)


class EntityNameCreate(EntityNameBase):
    """Model for creating new entities."""
    pass


class EntityNameUpdate(BaseModel):
    """Model for partial updates (all fields optional)."""
    name: str | None = None
    description: str | None = None
    active: bool | None = None

    model_config = ConfigDict(populate_by_name=True)


class EntityName(EntityNameBase):
    """Full model with ID for responses."""
    entity_name_id: int = Field(..., alias="entityNameId")

    model_config = ConfigDict(from_attributes=True, populate_by_name=True)
```

**Key conventions:**
- Primary key: `{entity_name}_id` (snake_case) with alias `{entityName}Id` (camelCase)
- Use `bool` for flags, `str` for dates (ISO format)
- Use `Field(alias="...")` for camelCase JSON serialization
- Define separate Base, Create, Update, and Response models

### Step 2: Create the Repository

Create `api/src/repositories/{entity_names}_repo.py` following the repository pattern.

**Required imports:**
```python
from typing import Any

from src.db.connection import execute, fetch_all, fetch_one
from src.utils.errors import ConflictError, NotFoundError, handle_sqlite_error
from src.utils.sql import build_insert_sql, build_update_sql
```

**Repository class structure:**
```python
class EntityNamesRepository:
    def __init__(self):
        self.table = "entity_names"
        self.id_column = "entity_name_id"

    def _row_to_dict(self, row: dict[str, Any]) -> dict[str, Any]:
        """Convert database row, handling boolean fields."""
        if not row:
            return row
        result = dict(row)
        if "active" in result:
            result["active"] = bool(result["active"])
        return result

    def find_all(self) -> list[dict[str, Any]]:
        try:
            sql = f"SELECT * FROM {self.table} ORDER BY {self.id_column}"
            rows = fetch_all(sql)
            return [self._row_to_dict(row) for row in rows]
        except Exception as e:
            raise handle_sqlite_error(e) from e

    def find_by_id(self, entity_id: int) -> dict[str, Any] | None:
        try:
            sql = f"SELECT * FROM {self.table} WHERE {self.id_column} = ?"
            row = fetch_one(sql, (entity_id,))
            return self._row_to_dict(row) if row else None
        except Exception as e:
            raise handle_sqlite_error(e) from e

    def create(self, data: dict[str, Any]) -> dict[str, Any]:
        try:
            data_copy = dict(data)
            # Convert booleans to integers for SQLite
            if "active" in data_copy:
                data_copy["active"] = 1 if data_copy["active"] else 0

            sql, values = build_insert_sql(self.table, data_copy)
            cursor = execute(sql, values)

            created_id = cursor.lastrowid
            created = self.find_by_id(created_id)

            if not created:
                raise ConflictError("Failed to create entity")

            return created
        except Exception as e:
            raise handle_sqlite_error(e) from e

    def update(self, entity_id: int, data: dict[str, Any]) -> dict[str, Any]:
        try:
            existing = self.find_by_id(entity_id)
            if not existing:
                raise NotFoundError(f"EntityName with id {entity_id} not found")

            data_copy = dict(data)
            data_copy[self.id_column] = entity_id

            # Convert booleans to integers for SQLite
            if "active" in data_copy:
                data_copy["active"] = 1 if data_copy["active"] else 0

            sql, values = build_update_sql(self.table, data_copy, self.id_column)
            cursor = execute(sql, values)

            if cursor.rowcount == 0:
                raise NotFoundError(f"No changes made to entity {entity_id}")

            updated = self.find_by_id(entity_id)
            if not updated:
                raise ConflictError("Failed to retrieve updated entity")

            return updated
        except (NotFoundError, ConflictError):
            raise
        except Exception as e:
            raise handle_sqlite_error(e) from e

    def delete(self, entity_id: int) -> None:
        try:
            existing = self.find_by_id(entity_id)
            if not existing:
                raise NotFoundError(f"EntityName with id {entity_id} not found")

            sql = f"DELETE FROM {self.table} WHERE {self.id_column} = ?"
            execute(sql, (entity_id,))
        except NotFoundError:
            raise
        except Exception as e:
            raise handle_sqlite_error(e) from e

    def exists(self, entity_id: int) -> bool:
        sql = f"SELECT 1 FROM {self.table} WHERE {self.id_column} = ?"
        result = fetch_one(sql, (entity_id,))
        return result is not None


def get_entity_names_repository() -> EntityNamesRepository:
    """Factory function for dependency injection."""
    return EntityNamesRepository()
```

### Step 3: Create the Route

Create `api/src/routes/{entity_name}.py` with FastAPI router and OpenAPI documentation.

**Route file pattern:**
```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status

from src.models.entity_name import EntityName, EntityNameCreate, EntityNameUpdate
from src.repositories.entity_names_repo import (
    EntityNamesRepository,
    get_entity_names_repository,
)
from src.utils.errors import DatabaseError, NotFoundError

router = APIRouter(prefix="/entity-names", tags=["entity-names"])

# Dependency type alias for cleaner code - REQUIRED for proper dependency injection
EntityNamesRepo = Annotated[EntityNamesRepository, Depends(get_entity_names_repository)]


@router.get("", response_model=list[EntityName])
def get_all_entity_names(repo: EntityNamesRepo) -> list[EntityName]:
    """Get all entity names."""
    return repo.find_all()


@router.get("/{entity_id}", response_model=EntityName)
def get_entity_name(entity_id: int, repo: EntityNamesRepo) -> EntityName:
    """Get an entity name by ID."""
    entity = repo.find_by_id(entity_id)

    if not entity:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"EntityName with id {entity_id} not found"
        )

    return entity


@router.post("", response_model=EntityName, status_code=status.HTTP_201_CREATED)
def create_entity_name(entity_data: EntityNameCreate, repo: EntityNamesRepo) -> EntityName:
    """Create a new entity name."""
    try:
        return repo.create(entity_data.model_dump(by_alias=False, exclude_unset=True))
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e


@router.put("/{entity_id}", response_model=EntityName)
def update_entity_name(
    entity_id: int, entity_data: EntityNameUpdate, repo: EntityNamesRepo
) -> EntityName:
    """Update an entity name by ID."""
    try:
        return repo.update(entity_id, entity_data.model_dump(by_alias=False, exclude_unset=True))
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e


@router.delete("/{entity_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_entity_name(entity_id: int, repo: EntityNamesRepo) -> None:
    """Delete an entity name by ID."""
    try:
        repo.delete(entity_id)
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

**Key conventions for routes:**
- **CRITICAL: ALWAYS use `Annotated` and `Depends` for dependency injection**
  - Import: `from typing import Annotated` and `from fastapi import Depends`
  - Define type alias: `EntityNamesRepo = Annotated[EntityNamesRepository, Depends(get_entity_names_repository)]`
  - Use in route functions: `def get_all(repo: EntityNamesRepo) -> list[EntityName]:`
- **This pattern is REQUIRED for tests to work** - enables `app.dependency_overrides` for mocking
- Never call `get_repository_function()` directly inside route functions
- All route parameters use the type alias (e.g., `repo: EntityNamesRepo`)
- Import the repository class AND factory function from the repo module

### Step 4: Register the Route

In `api/src/main.py`, add:
```python
from src.routes import entity_name
# ...
app.include_router(entity_name.router, prefix="/api")
```

### Step 5: Create Database Migration

See `references/database-conventions.md` for migration file conventions.

### Step 6: Create Seed Data

**Always create seed data** for new entities in `api/database/seed/{NNN}_{entity_names}.sql`.

**Seed file naming convention:**
- Use the next sequential number (e.g., `005_categories.sql`)
- Use snake_case plural entity name
- Place in `api/database/seed/` directory

**Seed data best practices:**
```sql
-- 005_entity_names.sql
-- Seed data for entity_names table
-- Provides realistic test data for development and demo purposes

INSERT INTO entity_names (entity_name_id, name, description, active, created_at) VALUES
  (1, 'Example Entity 1', 'First example for testing', 1, '2024-01-15T10:00:00.000Z'),
  (2, 'Example Entity 2', 'Second example for testing', 1, '2024-01-16T11:30:00.000Z'),
  (3, 'Example Entity 3', 'Third example with different status', 0, '2024-01-17T09:15:00.000Z'),
  (4, 'Example Entity 4', 'Fourth example for edge cases', 1, '2024-01-18T14:45:00.000Z');
```

**Guidelines for seed data:**
- Provide 3-5 realistic examples per entity
- Use explicit IDs for referential integrity with related entities
- Include variety: different statuses, dates, edge cases
- Use ISO 8601 format for dates (`YYYY-MM-DDTHH:mm:ss.sssZ`)
- Add comments explaining the purpose
- Include data that tests boundaries (empty strings, nulls where allowed, max lengths)
- For foreign keys, reference existing seed data from other tables
- Use `1` and `0` for boolean values (SQLite convention)

**Example with relationships:**
```sql
-- Reference existing suppliers (from 001_suppliers.sql)
INSERT INTO entity_names (entity_name_id, name, supplier_id, stock_quantity) VALUES
  (1, 'Widget A', 1, 100),  -- References supplier_id = 1
  (2, 'Widget B', 1, 50),   -- Same supplier
  (3, 'Widget C', 2, 200);  -- Different supplier
```

### Step 7: Create Unit Tests

**Always create unit tests** for new endpoints in `api/tests/test_{entity_names}.py`.

See `references/testing-patterns.md` for:
- Complete test file structure and patterns
- Required test coverage for all CRUD operations
- Mock setup using pytest fixtures and FastAPI dependency overrides
- Commands for running tests

**Test coverage requirements:**
- ✅ All CRUD operations (create, read, update, delete, exists)
- ✅ Success cases with valid data
- ✅ Edge cases (empty results, null values, boundary conditions)
- ✅ Error cases (database failures, not found scenarios, constraint violations)
- ✅ Mock verification (correct repository method calls)

## Naming Conventions

| Context | Convention | Example |
|---------|------------|---------|
| Pydantic model | PascalCase | `Supplier` |
| Model property | snake_case | `supplier_id` |
| JSON field (alias) | camelCase | `supplierId` |
| Database table | snake_case, plural | `suppliers` |
| Database column | snake_case | `supplier_id` |
| Route path | kebab-case, plural | `/api/suppliers` |
| Repository class | PascalCase + Repository | `SuppliersRepository` |
| Repository file | snake_case + _repo.py | `suppliers_repo.py` |
| Route file | snake_case.py | `supplier.py` |
| Test file | test_ + snake_case.py | `test_suppliers.py` |

## Error Handling

Use custom error types from `src/utils/errors.py`:
- `NotFoundError(message)` - 404 responses
- `ValidationError(message)` - 400 responses
- `ConflictError(message)` - 409 responses
- `DatabaseError(message, status_code)` - Generic DB errors

Always wrap repository calls in try/except and use `handle_sqlite_error()` for consistent error conversion.

## SQL Utilities

Available helpers from `src/utils/sql.py`:
- `build_insert_sql(table, data)` - Generate INSERT with placeholders
- `build_update_sql(table, data, id_column)` - Generate UPDATE with placeholders
- `camel_to_snake(str)` / `snake_to_camel(str)` - String conversion
- `dict_keys_to_snake(dict)` / `dict_keys_to_camel(dict)` - Dictionary key conversion

## File Locations

```
api/
├── src/
│   ├── models/{entity}.py          # Pydantic models
│   ├── repositories/{entity}s_repo.py  # Data access layer
│   ├── routes/{entity}.py          # FastAPI routes
│   ├── utils/
│   │   ├── errors.py              # Custom error types
│   │   └── sql.py                 # SQL helper utilities
│   └── main.py                    # Route registration
├── database/
│   ├── migrations/                # Schema changes
│   └── seed/                      # Demo data
└── tests/
    ├── conftest.py                # Test fixtures
    └── test_{entity}s.py          # Unit tests
```

## Quick Reference: Complete Checklist

When creating a new API endpoint, ensure you complete ALL steps:

- [ ] **Model** (`api/src/models/{entity}.py`) - Pydantic models (Base, Create, Update, Response)
- [ ] **Repository** (`api/src/repositories/{entity}s_repo.py`) - Data access with all CRUD methods
- [ ] **Route** (`api/src/routes/{entity}.py`) - FastAPI router with all endpoints
- [ ] **Register** (`api/src/main.py`) - Add router to FastAPI app
- [ ] **Migration** (`api/database/migrations/{NNN}_{description}.sql`) - CREATE TABLE statement
- [ ] **Seed Data** (`api/database/seed/{NNN}_{entity_names}.sql`) - 3-5 realistic examples
- [ ] **Unit Tests** (`api/tests/test_{entity}s.py`) - All CRUD operations, edge cases, errors

**Do not skip seed data or unit tests** - they are required for all new endpoints.

## Additional Resources

- See `references/testing-patterns.md` for comprehensive testing guidance
- See `references/error-handling.md` for detailed error patterns
- See `references/database-conventions.md` for SQLite specifics
- See `references/swagger-patterns.md` for OpenAPI documentation
