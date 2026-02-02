# Error Handling Reference

This document details the error handling patterns used in the OctoCAT Supply Chain API (Python/FastAPI).

## Error Class Hierarchy

```
Exception
└── DatabaseError (base class)
    ├── NotFoundError (404)
    ├── ValidationError (400)
    └── ConflictError (409)
```

## Error Types

### DatabaseError (Base Class)

Generic database error with customizable status code.

```python
class DatabaseError(Exception):
    def __init__(self, message: str, status_code: int = 500):
        self.message = message
        self.status_code = status_code
        super().__init__(self.message)
```

### NotFoundError

Use when an entity is not found by ID.

```python
class NotFoundError(DatabaseError):
    def __init__(self, message: str = "Resource not found"):
        super().__init__(message, 404)
```

**Usage:**
```python
raise NotFoundError(f"Supplier with id {supplier_id} not found")
# → "Supplier with id 123 not found" (404)
```

### ValidationError

Use for invalid input or constraint violations.

```python
class ValidationError(DatabaseError):
    def __init__(self, message: str = "Validation failed"):
        super().__init__(message, 400)
```

**Usage:**
```python
raise ValidationError("Email format is invalid")
# → "Email format is invalid" (400)
```

### ConflictError

Use for duplicate/unique constraint violations.

```python
class ConflictError(DatabaseError):
    def __init__(self, message: str = "Resource conflict"):
        super().__init__(message, 409)
```

**Usage:**
```python
raise ConflictError("Supplier with this email already exists")
# → "Supplier with this email already exists" (409)
```

## handle_sqlite_error Function

Central error handler that converts SQLite-specific errors to appropriate types.

```python
def handle_sqlite_error(error: Exception) -> DatabaseError:
    error_str = str(error).lower()

    # SQLite constraint violations
    if "constraint" in error_str or "unique" in error_str:
        if "foreign key" in error_str:
            return ValidationError(f"Foreign key constraint violation: {error}")
        return ConflictError(f"Unique constraint violation: {error}")

    # SQLite busy/locked
    if "locked" in error_str or "busy" in error_str:
        return DatabaseError("Database is temporarily unavailable", 503)

    # Default
    return DatabaseError(f"Database error: {error}")
```

## Usage in Repository Methods

Always wrap database calls in try/except:

```python
def find_by_id(self, entity_id: int) -> dict[str, Any] | None:
    try:
        sql = f"SELECT * FROM {self.table} WHERE {self.id_column} = ?"
        row = fetch_one(sql, (entity_id,))
        return self._row_to_dict(row) if row else None
    except Exception as e:
        raise handle_sqlite_error(e) from e

def update(self, entity_id: int, data: dict[str, Any]) -> dict[str, Any]:
    try:
        existing = self.find_by_id(entity_id)
        if not existing:
            raise NotFoundError(f"Entity with id {entity_id} not found")
        
        # ... perform update
        
        if cursor.rowcount == 0:
            raise NotFoundError(f"No changes made to entity {entity_id}")
        
        # ... return updated entity
    except (NotFoundError, ConflictError):
        raise  # Re-raise our custom errors
    except Exception as e:
        raise handle_sqlite_error(e) from e
```

## Usage in Route Handlers

Check error types and respond with appropriate HTTP status codes:

```python
from fastapi import APIRouter, HTTPException, status
from src.utils.errors import DatabaseError, NotFoundError

router = APIRouter(prefix="/suppliers", tags=["suppliers"])


@router.put("/{supplier_id}", response_model=Supplier)
def update_supplier(
    supplier_id: int, supplier_data: SupplierUpdate, repo: SuppliersRepo
) -> Supplier:
    """Update a supplier by ID."""
    try:
        updated = repo.update(supplier_id, supplier_data.model_dump(
            by_alias=False, exclude_unset=True))
        return updated
    except NotFoundError as e:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND, 
            detail=e.message
        ) from e
    except DatabaseError as e:
        raise HTTPException(
            status_code=e.status_code, 
            detail=e.message
        ) from e
```

## Global Exception Handler

The global error handler in `main.py` catches unhandled `DatabaseError` exceptions:

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from src.utils.errors import DatabaseError

app = FastAPI()


@app.exception_handler(DatabaseError)
async def database_exception_handler(request: Request, exc: DatabaseError):
    return JSONResponse(
        status_code=exc.status_code,
        content={"message": exc.message},
    )


@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={"message": "An unexpected error occurred"},
    )
```

## JSON Error Response Format

All API errors return consistent JSON:

```json
{
  "message": "Supplier with id 123 not found"
}
```

For FastAPI's HTTPException (e.g., validation errors from Pydantic):

```json
{
  "detail": "Supplier with id 123 not found"
}
```

## Error Patterns by Operation

### GET (Single Item)
```python
@router.get("/{entity_id}", response_model=EntityName)
def get_entity(entity_id: int, repo: EntityRepo) -> EntityName:
    entity = repo.find_by_id(entity_id)
    
    if not entity:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Entity with id {entity_id} not found"
        )
    
    return entity
```

### POST (Create)
```python
@router.post("", response_model=EntityName, status_code=status.HTTP_201_CREATED)
def create_entity(entity_data: EntityCreate, repo: EntityRepo) -> EntityName:
    try:
        created = repo.create(entity_data.model_dump(by_alias=False, exclude_unset=True))
        return created
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

### PUT (Update)
```python
@router.put("/{entity_id}", response_model=EntityName)
def update_entity(entity_id: int, entity_data: EntityUpdate, repo: EntityRepo) -> EntityName:
    try:
        updated = repo.update(entity_id, entity_data.model_dump(by_alias=False, exclude_unset=True))
        return updated
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

### DELETE
```python
@router.delete("/{entity_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_entity(entity_id: int, repo: EntityRepo) -> None:
    try:
        repo.delete(entity_id)
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

## Best Practices

1. **Always use `handle_sqlite_error`** - Don't expose raw database errors from repositories
2. **Re-raise custom errors** - Use `except (NotFoundError, ConflictError): raise` to preserve custom errors before catching generic exceptions
3. **Use `from e`** - Chain exceptions properly with `raise ... from e` for better stack traces
4. **Provide meaningful messages** - Include entity name and ID in error messages
5. **Use appropriate error types**:
   - `NotFoundError` for missing entities
   - `ValidationError` for bad input or foreign key violations
   - `ConflictError` for unique constraint violations
6. **Handle at the route level** - Convert `DatabaseError` to `HTTPException` in route handlers

## HTTP Status Code Reference

| Error Type | Status Code | Use Case |
|------------|-------------|----------|
| `NotFoundError` | 404 | Entity not found by ID |
| `ValidationError` | 400 | Invalid input, foreign key violation |
| `ConflictError` | 409 | Unique constraint violation, duplicate |
| `DatabaseError` | 500 | Generic database error |
| `DatabaseError` (503) | 503 | Database temporarily unavailable |

## Testing Error Scenarios

```python
import pytest
from src.utils.errors import NotFoundError, ConflictError, ValidationError


@pytest.mark.asyncio
async def test_get_nonexistent_entity_returns_404(client, mock_repo):
    """Test that getting a non-existent entity returns 404."""
    mock_repo.find_by_id.return_value = None
    
    response = await client.get("/api/entities/999")
    
    assert response.status_code == 404
    assert "not found" in response.json()["detail"].lower()


@pytest.mark.asyncio
async def test_update_nonexistent_entity_returns_404(client, mock_repo):
    """Test that updating a non-existent entity returns 404."""
    mock_repo.update.side_effect = NotFoundError("Entity with id 999 not found")
    
    response = await client.put("/api/entities/999", json={"name": "Test"})
    
    assert response.status_code == 404


@pytest.mark.asyncio
async def test_create_duplicate_returns_409(client, mock_repo):
    """Test that creating a duplicate returns 409."""
    mock_repo.create.side_effect = ConflictError("Entity already exists")
    
    response = await client.post("/api/entities", json={"name": "Duplicate"})
    
    assert response.status_code == 409
```
