# OpenAPI Documentation Patterns

This document details how to write OpenAPI documentation for API endpoints in the OctoCAT Supply Chain application using FastAPI and Pydantic.

## Overview

FastAPI automatically generates OpenAPI 3.0 documentation from:

1. **Pydantic models** - Schema definitions for request/response bodies
2. **Route decorators** - Endpoint documentation via function parameters and docstrings
3. **FastAPI metadata** - App-level title, description, version

Documentation is automatically available at:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **OpenAPI JSON**: `http://localhost:8000/openapi.json`

## Schema Documentation (Pydantic Models)

Define schemas using Pydantic models with proper type hints and field metadata:

```python
# api/src/models/supplier.py
from pydantic import BaseModel, ConfigDict, Field


class SupplierBase(BaseModel):
    """Base supplier model with shared fields."""
    name: str = Field(..., description="The name of the supplier", min_length=1, max_length=100)
    description: str | None = Field(None, description="Optional description of the supplier")
    contact_person: str | None = Field(None, alias="contactPerson", description="Primary contact name")
    email: str | None = Field(None, description="Contact email for the supplier")
    phone: str | None = Field(None, description="Contact phone number")
    active: bool = Field(True, description="Whether the supplier is active")

    model_config = ConfigDict(populate_by_name=True)


class SupplierCreate(SupplierBase):
    """Model for creating a new supplier."""
    pass


class SupplierUpdate(BaseModel):
    """Model for updating an existing supplier. All fields optional."""
    name: str | None = Field(None, min_length=1, max_length=100)
    description: str | None = None
    contact_person: str | None = Field(None, alias="contactPerson")
    email: str | None = None
    phone: str | None = None
    active: bool | None = None

    model_config = ConfigDict(populate_by_name=True)


class Supplier(SupplierBase):
    """Complete supplier model with ID for responses."""
    supplier_id: int = Field(..., alias="supplierId", description="The unique identifier for the supplier")

    model_config = ConfigDict(from_attributes=True, populate_by_name=True)
```

### Field Types and Documentation

| Python Type | OpenAPI Type | Field Options |
|-------------|--------------|---------------|
| `int` | `integer` | `ge=`, `le=`, `gt=`, `lt=` |
| `float` | `number` | `ge=`, `le=` |
| `str` | `string` | `min_length=`, `max_length=`, `pattern=` |
| `str` (email) | `string` (format: email) | Use `EmailStr` from pydantic |
| `str` (datetime) | `string` (format: date-time) | Use `datetime` type |
| `bool` | `boolean` | - |
| `list[str]` | `array` (items: string) | `min_length=`, `max_length=` |
| `T \| None` | nullable type | Use `None` as default |

### Field Metadata

```python
from pydantic import Field

class Product(BaseModel):
    # Required field with description
    name: str = Field(..., description="Product name")
    
    # Optional field
    description: str | None = Field(None, description="Product description")
    
    # With validation
    price: float = Field(..., ge=0, description="Product price (must be >= 0)")
    
    # With alias for JSON serialization
    supplier_id: int = Field(..., alias="supplierId")
    
    # With example value
    sku: str = Field(..., description="Stock keeping unit", examples=["SKU-001"])
```

## Endpoint Documentation (Routes)

### Tags and Router Setup

Group related endpoints with tags in the router:

```python
from fastapi import APIRouter

router = APIRouter(
    prefix="/suppliers",
    tags=["suppliers"],  # Groups endpoints in Swagger UI
)
```

### GET All (List)

```python
@router.get("", response_model=list[Supplier])
def get_all_suppliers(repo: SuppliersRepo) -> list[Supplier]:
    """
    Retrieve all suppliers.
    
    Returns a list of all suppliers in the system, ordered by supplier ID.
    """
    return repo.find_all()
```

### GET One (By ID)

```python
@router.get(
    "/{supplier_id}",
    response_model=Supplier,
    responses={
        404: {"description": "Supplier not found"}
    }
)
def get_supplier(supplier_id: int, repo: SuppliersRepo) -> Supplier:
    """
    Get a supplier by ID.
    
    - **supplier_id**: The unique identifier of the supplier
    """
    supplier = repo.find_by_id(supplier_id)
    if not supplier:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Supplier with id {supplier_id} not found"
        )
    return supplier
```

### POST (Create)

```python
@router.post(
    "",
    response_model=Supplier,
    status_code=status.HTTP_201_CREATED,
    responses={
        409: {"description": "Supplier already exists"}
    }
)
def create_supplier(
    supplier_data: SupplierCreate,
    repo: SuppliersRepo
) -> Supplier:
    """
    Create a new supplier.
    
    Creates a supplier with the provided data and returns the created entity.
    """
    try:
        created = repo.create(supplier_data.model_dump(by_alias=False, exclude_unset=True))
        return created
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

### PUT (Update)

```python
@router.put(
    "/{supplier_id}",
    response_model=Supplier,
    responses={
        404: {"description": "Supplier not found"}
    }
)
def update_supplier(
    supplier_id: int,
    supplier_data: SupplierUpdate,
    repo: SuppliersRepo
) -> Supplier:
    """
    Update a supplier by ID.
    
    - **supplier_id**: The unique identifier of the supplier to update
    
    Only provided fields will be updated.
    """
    try:
        updated = repo.update(
            supplier_id,
            supplier_data.model_dump(by_alias=False, exclude_unset=True)
        )
        return updated
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

### DELETE

```python
@router.delete(
    "/{supplier_id}",
    status_code=status.HTTP_204_NO_CONTENT,
    responses={
        404: {"description": "Supplier not found"}
    }
)
def delete_supplier(supplier_id: int, repo: SuppliersRepo) -> None:
    """
    Delete a supplier by ID.
    
    - **supplier_id**: The unique identifier of the supplier to delete
    """
    try:
        repo.delete(supplier_id)
    except NotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=e.message) from e
    except DatabaseError as e:
        raise HTTPException(status_code=e.status_code, detail=e.message) from e
```

## Query Parameters

For filtering or pagination:

```python
from fastapi import Query


@router.get("", response_model=list[Product])
def get_products(
    repo: ProductsRepo,
    supplier_id: int | None = Query(None, description="Filter by supplier ID"),
    limit: int = Query(10, ge=1, le=100, description="Maximum results to return"),
    offset: int = Query(0, ge=0, description="Number of results to skip"),
) -> list[Product]:
    """
    Retrieve products with optional filtering and pagination.
    
    - **supplier_id**: Filter products by supplier
    - **limit**: Maximum number of products to return (1-100)
    - **offset**: Number of products to skip for pagination
    """
    return repo.find_all(supplier_id=supplier_id, limit=limit, offset=offset)
```

## Custom Response Models

For endpoints returning non-standard data:

```python
from pydantic import BaseModel


class SupplierStatus(BaseModel):
    """Response model for supplier status endpoint."""
    status: str = Field(..., description="Current status", examples=["APPROVED", "PENDING", "INACTIVE"])
    last_updated: str = Field(..., alias="lastUpdated", description="ISO 8601 timestamp of last update")


@router.get(
    "/{supplier_id}/status",
    response_model=SupplierStatus,
    responses={
        404: {"description": "Supplier not found"}
    }
)
def get_supplier_status(supplier_id: int, repo: SuppliersRepo) -> SupplierStatus:
    """
    Get the current status of a supplier.
    
    Returns the supplier's approval status and last update timestamp.
    """
    supplier = repo.find_by_id(supplier_id)
    if not supplier:
        raise HTTPException(status_code=404, detail="Supplier not found")
    return SupplierStatus(
        status=supplier.get("status", "UNKNOWN"),
        last_updated=supplier.get("updated_at", "")
    )
```

## Error Response Models

Define a consistent error schema:

```python
# api/src/models/error.py
from pydantic import BaseModel, Field


class ErrorResponse(BaseModel):
    """Standard error response format."""
    detail: str = Field(..., description="Error message describing what went wrong")


class ValidationErrorResponse(BaseModel):
    """Validation error response with field details."""
    detail: list[dict] = Field(..., description="List of validation errors")
```

Reference in route decorators:

```python
@router.post(
    "",
    response_model=Supplier,
    status_code=status.HTTP_201_CREATED,
    responses={
        400: {"model": ErrorResponse, "description": "Validation error"},
        409: {"model": ErrorResponse, "description": "Supplier already exists"},
    }
)
def create_supplier(supplier_data: SupplierCreate, repo: SuppliersRepo) -> Supplier:
    # ...
```

## App-Level Documentation

Configure app metadata in `main.py`:

```python
from fastapi import FastAPI

app = FastAPI(
    title="OctoCAT Supply Chain Management API",
    description="""
    Python/FastAPI implementation of the OctoCAT Supply Chain Management API.
    
    ## Features
    
    * Supplier management
    * Product catalog
    * Branch locations
    * Order processing
    
    ## Authentication
    
    Currently no authentication required for demo purposes.
    """,
    version="1.0.0",
    contact={
        "name": "API Support",
        "email": "support@octocat.com",
    },
    license_info={
        "name": "MIT",
    },
)
```

## Docstring Formatting

FastAPI supports Markdown in docstrings:

```python
@router.get("/{product_id}", response_model=Product)
def get_product(product_id: int, repo: ProductsRepo) -> Product:
    """
    Get a product by ID.
    
    ## Parameters
    
    - **product_id**: The unique identifier of the product (required)
    
    ## Returns
    
    The complete product details including:
    - Basic information (name, description, SKU)
    - Pricing data
    - Supplier reference
    
    ## Errors
    
    - **404**: Product not found
    """
    # implementation
```

## Best Practices

1. **Use descriptive docstrings** - First line becomes the summary in Swagger UI
2. **Document all parameters** - Use `Field()` descriptions and docstring bullets
3. **Define response models** - Always specify `response_model` for type safety
4. **Document error responses** - Use `responses={}` to show possible errors
5. **Use appropriate status codes** - 201 for create, 204 for delete
6. **Group with tags** - Organize endpoints logically in the router
7. **Add examples** - Use `examples=` in Field() for sample values
8. **Keep models focused** - Separate Create, Update, and Response models

## Model Configuration

```python
from pydantic import BaseModel, ConfigDict


class MyModel(BaseModel):
    model_config = ConfigDict(
        # Allow both snake_case and alias names in input
        populate_by_name=True,
        
        # Allow creating model from ORM objects
        from_attributes=True,
        
        # Generate JSON schema with examples
        json_schema_extra={
            "examples": [
                {
                    "name": "Example Supplier",
                    "email": "contact@example.com"
                }
            ]
        }
    )
```

## Accessing Documentation

The generated documentation is available at:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`
- **OpenAPI JSON spec**: `http://localhost:8000/openapi.json`

Configure the docs URLs in FastAPI:

```python
app = FastAPI(
    docs_url="/docs",      # Swagger UI
    redoc_url="/redoc",    # ReDoc
    openapi_url="/openapi.json",  # OpenAPI spec
)
```
