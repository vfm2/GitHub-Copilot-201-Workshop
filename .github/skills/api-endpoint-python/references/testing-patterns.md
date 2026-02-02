# Testing Patterns for API Endpoints

This document provides comprehensive guidance for writing unit tests and integration tests for API endpoints in the OctoCAT Supply Chain application (Python/FastAPI).

## Overview

**Always create unit tests** for new endpoints in `api/tests/test_{entity_names}.py`.

All tests use pytest as the testing framework with the following key libraries:
- `pytest` - Test runner and assertion library
- `pytest-asyncio` - Async test support for FastAPI
- `httpx` - Async HTTP client for testing FastAPI apps
- `unittest.mock` - Mocking library (included in Python standard library)

## Critical: Route Dependency Injection Pattern

**For tests to work properly, routes MUST use the `Annotated` + `Depends` pattern.** This enables `app.dependency_overrides` to replace real repositories with mocks.

**Required route pattern:**
```python
from typing import Annotated
from fastapi import APIRouter, Depends, HTTPException, status
from src.repositories.entity_names_repo import (
    EntityNamesRepository,
    get_entity_names_repository,
)

router = APIRouter(prefix="/entity-names", tags=["entity-names"])

# Type alias - REQUIRED for dependency injection to work in tests
EntityNamesRepo = Annotated[EntityNamesRepository, Depends(get_entity_names_repository)]


@router.get("", response_model=list[EntityName])
def get_all_entity_names(repo: EntityNamesRepo) -> list[EntityName]:
    """Get all entity names."""
    return repo.find_all()
```

**Why this matters:**
- ✅ `Annotated[RepositoryClass, Depends(factory_function)]` - FastAPI recognizes this for dependency injection
- ✅ `app.dependency_overrides[get_entity_names_repository]` - Tests can override with mocks
- ❌ `repo = get_entity_names_repository()` - Direct calls bypass FastAPI DI, tests will fail

**Without this pattern, you'll see 500 errors in tests** because the route creates real repository instances instead of using mocks.

## Test File Structure

Create tests in `api/tests/test_{entity_names}.py`:

```python
import pytest
from unittest.mock import Mock

from src.main import app
from src.repositories.entity_names_repo import get_entity_names_repository
from src.utils.errors import NotFoundError, ConflictError


@pytest.fixture
def mock_entity_names_repo():
    """Create a mock repository for entity names."""
    return Mock()


@pytest.mark.asyncio
async def test_get_all_entity_names(client, mock_entity_names_repo):
    """Test getting all entity names."""
    # Arrange
    mock_entities = [
        {"entity_name_id": 1, "name": "Test 1", "active": True},
        {"entity_name_id": 2, "name": "Test 2", "active": False},
    ]
    mock_entity_names_repo.find_all.return_value = mock_entities

    # Override the dependency
    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        # Act
        response = await client.get("/api/entity-names")

        # Assert
        assert response.status_code == 200
        entities = response.json()
        assert len(entities) == 2
        mock_entity_names_repo.find_all.assert_called_once()
    finally:
        # Clean up
        app.dependency_overrides.clear()
```

## Test Configuration (conftest.py)

Set up shared fixtures in `api/tests/conftest.py`:

```python
import os
from unittest.mock import Mock

import pytest
from httpx import ASGITransport, AsyncClient

# Set environment variable to use in-memory database for tests
os.environ["DATABASE_PATH"] = ":memory:"


@pytest.fixture
async def client():
    """Create test client with in-memory database."""
    from src.main import app
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        yield ac


@pytest.fixture
def mock_products_repo():
    """Create a mock products repository."""
    return Mock()


@pytest.fixture
def mock_suppliers_repo():
    """Create a mock suppliers repository."""
    return Mock()


@pytest.fixture
def mock_entity_names_repo():
    """Create a mock entity names repository."""
    return Mock()
```

## Required Test Coverage

Test all CRUD operations with the following scenarios:

### GET All (find_all)

```python
@pytest.mark.asyncio
async def test_get_all_entities_returns_list(client, mock_entity_names_repo):
    """Test getting all entities returns a list."""
    mock_entities = [
        {"entity_name_id": 1, "name": "Test 1", "active": True},
        {"entity_name_id": 2, "name": "Test 2", "active": False},
    ]
    mock_entity_names_repo.find_all.return_value = mock_entities

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.get("/api/entity-names")

        assert response.status_code == 200
        entities = response.json()
        assert isinstance(entities, list)
        assert len(entities) == 2
        mock_entity_names_repo.find_all.assert_called_once()
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_get_all_entities_empty_list(client, mock_entity_names_repo):
    """Test getting all entities when none exist."""
    mock_entity_names_repo.find_all.return_value = []

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.get("/api/entity-names")

        assert response.status_code == 200
        entities = response.json()
        assert entities == []
    finally:
        app.dependency_overrides.clear()
```

### GET One (find_by_id)

```python
@pytest.mark.asyncio
async def test_get_entity_by_id_found(client, mock_entity_names_repo):
    """Test getting an entity by ID when it exists."""
    mock_entity = {"entity_name_id": 1, "name": "Test Entity", "active": True}
    mock_entity_names_repo.find_by_id.return_value = mock_entity

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.get("/api/entity-names/1")

        assert response.status_code == 200
        entity = response.json()
        assert entity["entityNameId"] == 1  # Note: camelCase in JSON response
        assert entity["name"] == "Test Entity"
        mock_entity_names_repo.find_by_id.assert_called_once_with(1)
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_get_entity_by_id_not_found(client, mock_entity_names_repo):
    """Test getting an entity by ID when it doesn't exist."""
    mock_entity_names_repo.find_by_id.return_value = None

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.get("/api/entity-names/999")

        assert response.status_code == 404
        assert "not found" in response.json()["detail"].lower()
    finally:
        app.dependency_overrides.clear()
```

### POST (create)

```python
@pytest.mark.asyncio
async def test_create_entity_success(client, mock_entity_names_repo):
    """Test creating a new entity successfully."""
    new_entity_data = {"name": "New Entity", "active": True}
    mock_created = {"entity_name_id": 5, "name": "New Entity", "active": True}
    mock_entity_names_repo.create.return_value = mock_created

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.post("/api/entity-names", json=new_entity_data)

        assert response.status_code == 201
        created = response.json()
        assert "entityNameId" in created
        assert created["name"] == "New Entity"
        mock_entity_names_repo.create.assert_called_once()
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_create_entity_conflict(client, mock_entity_names_repo):
    """Test creating an entity that already exists."""
    mock_entity_names_repo.create.side_effect = ConflictError("Entity already exists")

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.post("/api/entity-names", json={"name": "Duplicate"})

        assert response.status_code == 409
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_create_entity_validation_error(client, mock_entity_names_repo):
    """Test creating an entity with invalid data."""
    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        # Missing required field
        response = await client.post("/api/entity-names", json={})

        assert response.status_code == 422  # Pydantic validation error
    finally:
        app.dependency_overrides.clear()
```

### PUT (update)

```python
@pytest.mark.asyncio
async def test_update_entity_success(client, mock_entity_names_repo):
    """Test updating an entity successfully."""
    update_data = {"name": "Updated Name"}
    mock_updated = {"entity_name_id": 1, "name": "Updated Name", "active": True}
    mock_entity_names_repo.update.return_value = mock_updated

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.put("/api/entity-names/1", json=update_data)

        assert response.status_code == 200
        updated = response.json()
        assert updated["name"] == "Updated Name"
        mock_entity_names_repo.update.assert_called_once()
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_update_entity_not_found(client, mock_entity_names_repo):
    """Test updating an entity that doesn't exist."""
    mock_entity_names_repo.update.side_effect = NotFoundError("Entity with id 999 not found")

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.put("/api/entity-names/999", json={"name": "Test"})

        assert response.status_code == 404
    finally:
        app.dependency_overrides.clear()
```

### DELETE

```python
@pytest.mark.asyncio
async def test_delete_entity_success(client, mock_entity_names_repo):
    """Test deleting an entity successfully."""
    mock_entity_names_repo.delete.return_value = None

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.delete("/api/entity-names/1")

        assert response.status_code == 204
        mock_entity_names_repo.delete.assert_called_once_with(1)
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_delete_entity_not_found(client, mock_entity_names_repo):
    """Test deleting an entity that doesn't exist."""
    mock_entity_names_repo.delete.side_effect = NotFoundError("Entity with id 999 not found")

    app.dependency_overrides[get_entity_names_repository] = lambda: mock_entity_names_repo

    try:
        response = await client.delete("/api/entity-names/999")

        assert response.status_code == 404
    finally:
        app.dependency_overrides.clear()
```

## Test Coverage Requirements

Your endpoint tests must cover:

- ✅ **CRUD operations** - Test all create, read, update, delete endpoints
- ✅ **Success cases** - Verify correct behavior with valid data
- ✅ **Edge cases** - Empty results, null values, boundary conditions
- ✅ **Error cases** - 404 not found, 409 conflict, 422 validation errors
- ✅ **Mock verification** - Ensure repository methods are called correctly

## Repository Unit Tests (Optional)

For more thorough testing, you can also test repositories directly:

```python
import pytest
from unittest.mock import Mock, patch

from src.repositories.entity_names_repo import EntityNamesRepository
from src.utils.errors import NotFoundError


class TestEntityNamesRepository:
    """Unit tests for EntityNamesRepository."""

    @pytest.fixture
    def repository(self):
        """Create a repository instance."""
        return EntityNamesRepository()

    @patch("src.repositories.entity_names_repo.fetch_all")
    def test_find_all_returns_entities(self, mock_fetch_all, repository):
        """Test find_all returns all entities."""
        mock_fetch_all.return_value = [
            {"entity_name_id": 1, "name": "Test 1", "active": 1},
            {"entity_name_id": 2, "name": "Test 2", "active": 0},
        ]

        result = repository.find_all()

        assert len(result) == 2
        assert result[0]["active"] is True  # Converted from 1
        assert result[1]["active"] is False  # Converted from 0

    @patch("src.repositories.entity_names_repo.fetch_one")
    def test_find_by_id_returns_entity(self, mock_fetch_one, repository):
        """Test find_by_id returns entity when found."""
        mock_fetch_one.return_value = {"entity_name_id": 1, "name": "Test", "active": 1}

        result = repository.find_by_id(1)

        assert result is not None
        assert result["entity_name_id"] == 1
        mock_fetch_one.assert_called_once()

    @patch("src.repositories.entity_names_repo.fetch_one")
    def test_find_by_id_returns_none_when_not_found(self, mock_fetch_one, repository):
        """Test find_by_id returns None when not found."""
        mock_fetch_one.return_value = None

        result = repository.find_by_id(999)

        assert result is None

    @patch("src.repositories.entity_names_repo.fetch_one")
    def test_exists_returns_true_when_found(self, mock_fetch_one, repository):
        """Test exists returns True when entity exists."""
        mock_fetch_one.return_value = {"1": 1}

        result = repository.exists(1)

        assert result is True

    @patch("src.repositories.entity_names_repo.fetch_one")
    def test_exists_returns_false_when_not_found(self, mock_fetch_one, repository):
        """Test exists returns False when entity doesn't exist."""
        mock_fetch_one.return_value = None

        result = repository.exists(999)

        assert result is False
```

## Running Tests

### Command Line

```bash
# Run all tests
cd api && pytest

# Run specific test file
pytest tests/test_entity_names.py

# Run with verbose output
pytest -v

# Run with coverage
pytest --cov=src --cov-report=html

# Run tests matching a pattern
pytest -k "test_get_all"

# Run only async tests
pytest -m asyncio

# Run with print output visible
pytest -s
```

### Using Make

```bash
# From the root directory
make test-api

# Or from the api directory
cd api && make test
```

### Test Output

pytest provides clear, formatted output showing:
- Pass/fail status for each test
- Execution time
- Coverage percentages (when using `--cov`)
- Detailed error messages and stack traces for failures

## Best Practices

### Mocking

- Always mock at the repository level for route tests
- Use `app.dependency_overrides` for FastAPI dependency injection (requires route to use `Annotated` + `Depends`)
- Clear overrides in a `finally` block to avoid test pollution
- Use `side_effect` for simulating errors

```python
# Mock a successful response
mock_repo.find_all.return_value = [{"id": 1, "name": "Test"}]

# Mock an error
mock_repo.update.side_effect = NotFoundError("Not found")

# Mock based on input
def mock_find_by_id(entity_id):
    if entity_id == 1:
        return {"entity_id": 1, "name": "Test"}
    return None

mock_repo.find_by_id.side_effect = mock_find_by_id

# Override the dependency (requires route uses Annotated[Repo, Depends(factory)])
app.dependency_overrides[get_entity_names_repository] = lambda: mock_repo
```

### Test Organization

- Group related tests in the same file
- Use clear, descriptive test names with "test_" prefix
- Follow the Arrange-Act-Assert pattern
- One assertion focus per test (multiple assertions OK if related)

```python
@pytest.mark.asyncio
async def test_create_supplier_returns_201_with_created_entity(client, mock_suppliers_repo):
    """Test that creating a supplier returns 201 and the created entity."""
    # Arrange
    mock_created = {"supplier_id": 1, "name": "New Supplier"}
    mock_suppliers_repo.create.return_value = mock_created
    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        # Act
        response = await client.post("/api/suppliers", json={"name": "New Supplier"})

        # Assert
        assert response.status_code == 201
        assert response.json()["name"] == "New Supplier"
    finally:
        app.dependency_overrides.clear()
```

### Assertions

- Verify HTTP status codes first
- Check response body structure and values
- Verify mock calls with `assert_called_once()` or `assert_called_with()`
- Test error messages contain expected content

```python
# Status code
assert response.status_code == 200

# Response body
data = response.json()
assert "supplierId" in data
assert data["name"] == "Expected Name"

# Mock verification
mock_repo.find_by_id.assert_called_once_with(1)
mock_repo.create.assert_called_once()

# Error message content
assert "not found" in response.json()["detail"].lower()
```

### Edge Cases to Test

- Empty collections (GET all returns `[]`)
- Null/None values in optional fields
- Non-existent IDs (404 scenarios)
- Invalid input data (422 validation errors)
- Constraint violations (409 conflict)
- Boolean field handling (true/false conversion)
- camelCase ↔ snake_case field mapping

## Example: Complete Test File

```python
# api/tests/test_suppliers.py
import pytest

from src.main import app
from src.repositories.suppliers_repo import get_suppliers_repository
from src.utils.errors import NotFoundError, ConflictError


@pytest.fixture
def mock_suppliers_repo():
    """Create a mock suppliers repository."""
    from unittest.mock import Mock
    return Mock()


@pytest.mark.asyncio
async def test_get_all_suppliers(client, mock_suppliers_repo):
    """Test getting all suppliers."""
    mock_suppliers = [
        {"supplier_id": 1, "name": "Supplier 1", "active": True},
        {"supplier_id": 2, "name": "Supplier 2", "active": False},
    ]
    mock_suppliers_repo.find_all.return_value = mock_suppliers

    # Override dependency - works because route uses Annotated[Repo, Depends(factory)]
    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.get("/api/suppliers")
        
        assert response.status_code == 200
        suppliers = response.json()
        assert len(suppliers) == 2
        mock_suppliers_repo.find_all.assert_called_once()
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_get_supplier_by_id(client, mock_suppliers_repo):
    """Test getting a supplier by ID."""
    mock_supplier = {"supplier_id": 1, "name": "Test Supplier", "active": True}
    mock_suppliers_repo.find_by_id.return_value = mock_supplier

    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.get("/api/suppliers/1")
        
        assert response.status_code == 200
        supplier = response.json()
        assert supplier["supplierId"] == 1
        mock_suppliers_repo.find_by_id.assert_called_once_with(1)
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_get_supplier_not_found(client, mock_suppliers_repo):
    """Test getting a non-existent supplier returns 404."""
    mock_suppliers_repo.find_by_id.return_value = None

    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.get("/api/suppliers/999")
        
        assert response.status_code == 404
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_create_supplier(client, mock_suppliers_repo):
    """Test creating a new supplier."""
    new_supplier = {"name": "New Supplier", "active": True}
    mock_created = {"supplier_id": 3, **new_supplier}
    mock_suppliers_repo.create.return_value = mock_created

    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.post("/api/suppliers", json=new_supplier)
        
        assert response.status_code == 201
        created = response.json()
        assert created["name"] == "New Supplier"
        mock_suppliers_repo.create.assert_called_once()
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_update_supplier(client, mock_suppliers_repo):
    """Test updating a supplier."""
    updates = {"name": "Updated Supplier"}
    mock_updated = {"supplier_id": 1, "name": "Updated Supplier", "active": True}
    mock_suppliers_repo.update.return_value = mock_updated

    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.put("/api/suppliers/1", json=updates)
        
        assert response.status_code == 200
        updated = response.json()
        assert updated["name"] == "Updated Supplier"
    finally:
        app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_delete_supplier(client, mock_suppliers_repo):
    """Test deleting a supplier."""
    mock_suppliers_repo.delete.return_value = None

    app.dependency_overrides[get_suppliers_repository] = lambda: mock_suppliers_repo

    try:
        response = await client.delete("/api/suppliers/1")
        
        assert response.status_code == 204
        mock_suppliers_repo.delete.assert_called_once_with(1)
    finally:
        app.dependency_overrides.clear()
```

## Related Documentation

- See `error-handling.md` for testing error scenarios
- See `database-conventions.md` for SQLite-specific testing considerations
