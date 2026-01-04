# Part 1: Code Review & Debugging

## Original Code Under Review

```python
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json
    
    # Create new product
    product = Product(
        name=data['name'],
        sku=data['sku'],
        price=data['price'],
        warehouse_id=data['warehouse_id']
    )
    
    db.session.add(product)
    db.session.commit()
    
    # Update inventory count
    inventory = Inventory(
        product_id=product.id,
        warehouse_id=data['warehouse_id'],
        quantity=data['initial_quantity']
    )
    
    db.session.add(inventory)
    db.session.commit()
    
    return {"message": "Product created", "product_id": product.id}
```

---

## Issue 1: No Input Validation

### Problem
The code directly accesses `data['name']`, `data['sku']`, etc. without checking if these keys exist or contain valid values.

### Production Impact
- **KeyError crashes** if any required field is missing → API returns 500 Internal Server Error
- **Invalid data corruption** - empty strings, null values, or incorrect types can be stored
- **Security vulnerability** - no protection against malformed or malicious payloads
- **Negative prices** could be inserted, causing billing chaos

---

## Issue 2: No Uniqueness Check for SKU

### Problem
The context states "SKUs must be unique across the platform," but there's no validation or database constraint check before insertion.

### Production Impact
- **Duplicate SKUs** in the database → breaks inventory lookups, order processing
- **Data integrity violation** if there IS a unique constraint → unhandled exception crashes the API
- **Race conditions** - two concurrent requests could both pass a check and then one fails on commit

---

## Issue 3: No Transaction Atomicity

### Problem
Two separate `db.session.commit()` calls mean the Product and Inventory are not created atomically.

### Production Impact
- **Orphaned products** - if the second commit fails (e.g., database timeout, validation error), you have a Product record with no Inventory
- **Inconsistent state** - partial data makes debugging and recovery extremely difficult
- **Manual cleanup required** - support team must hunt down and fix orphaned records

---

## Issue 4: No Error Handling

### Problem
No `try/except` blocks to catch database errors, validation failures, or connection issues.

### Production Impact
- **Unhandled exceptions** expose stack traces to clients (security risk)
- **No graceful degradation** - users see cryptic 500 errors
- **No logging** - production issues are invisible to monitoring
- **Silent failures** - no way to know what went wrong

---

## Issue 5: Missing HTTP Status Codes

### Problem
Returns a plain dict without proper HTTP status code (201 Created for successful resource creation).

### Production Impact
- **API contract violation** - clients expecting RESTful responses get confused
- **Front-end bugs** - if client code checks status codes, it may not recognize success
- **Integration failures** - third-party systems may reject non-standard responses

---

## Issue 6: Product Has warehouse_id (Design Flaw)

### Problem
The Product model has `warehouse_id`, but the context says "Products can exist in multiple warehouses." Having `warehouse_id` on Product ties it to a single warehouse.

### Production Impact
- **Cannot store same product in multiple warehouses** - fundamental business logic failure
- **Database redesign needed** - the Product table shouldn't have warehouse_id; only Inventory should

---

## Issue 7: No Authentication/Authorization

### Problem
No check for who is making this request or whether they have permission.

### Production Impact
- **Any anonymous user** can create products → data pollution
- **Competitors** could flood the system with garbage data
- **No audit trail** - can't track who created what
- **Multi-tenant violation** - in B2B SaaS, one company could affect another's data

---

## Issue 8: No `company_id` Association

### Problem
In a B2B SaaS platform, products should belong to a company. There's no `company_id` in the Product creation.

### Production Impact
- **Products are orphaned** - no way to know which company owns them
- **Data leakage** - all companies might see each other's products
- **Billing impossible** - can't charge companies for their inventory

---

## Corrected Implementation

```python
from flask import request, jsonify
from sqlalchemy.exc import IntegrityError
import logging

logger = logging.getLogger(__name__)

@app.route('/api/products', methods=['POST'])
@require_auth  # Decorator for authentication
def create_product():
    """
    Create a new product with initial inventory.
    
    Expected payload:
    {
        "name": "Widget A",
        "sku": "WID-001",
        "price": 29.99,
        "warehouse_id": 123,
        "initial_quantity": 100,
        "company_id": 456  # Or extract from auth token
    }
    """
    data = request.json
    
    # === Input Validation ===
    required_fields = ['name', 'sku', 'price', 'warehouse_id', 'initial_quantity']
    missing_fields = [f for f in required_fields if f not in data or data[f] is None]
    
    if missing_fields:
        return jsonify({
            "error": "Missing required fields",
            "missing": missing_fields
        }), 400
    
    # Validate data types and business rules
    errors = []
    
    if not isinstance(data['name'], str) or len(data['name'].strip()) == 0:
        errors.append("name must be a non-empty string")
    
    if not isinstance(data['sku'], str) or len(data['sku'].strip()) == 0:
        errors.append("sku must be a non-empty string")
    
    try:
        price = float(data['price'])
        if price < 0:
            errors.append("price cannot be negative")
    except (ValueError, TypeError):
        errors.append("price must be a valid number")
    
    try:
        initial_quantity = int(data['initial_quantity'])
        if initial_quantity < 0:
            errors.append("initial_quantity cannot be negative")
    except (ValueError, TypeError):
        errors.append("initial_quantity must be a valid integer")
    
    if errors:
        return jsonify({"error": "Validation failed", "details": errors}), 400
    
    # === Check SKU uniqueness ===
    existing_product = Product.query.filter_by(sku=data['sku'].strip()).first()
    if existing_product:
        return jsonify({
            "error": "SKU already exists",
            "sku": data['sku']
        }), 409  # Conflict
    
    # === Verify warehouse exists and belongs to user's company ===
    warehouse = Warehouse.query.filter_by(
        id=data['warehouse_id'],
        company_id=current_user.company_id  # From auth context
    ).first()
    
    if not warehouse:
        return jsonify({"error": "Warehouse not found or access denied"}), 404
    
    # === Create Product and Inventory atomically ===
    try:
        # Product should NOT have warehouse_id - it's a many-to-many via Inventory
        product = Product(
            name=data['name'].strip(),
            sku=data['sku'].strip(),
            price=price,
            company_id=current_user.company_id  # Associate with company
        )
        
        db.session.add(product)
        db.session.flush()  # Get product.id without committing
        
        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=initial_quantity
        )
        
        db.session.add(inventory)
        db.session.commit()  # Single atomic commit
        
        logger.info(f"Product created: {product.id} by user {current_user.id}")
        
        return jsonify({
            "message": "Product created successfully",
            "product_id": product.id,
            "sku": product.sku
        }), 201  # Created
        
    except IntegrityError as e:
        db.session.rollback()
        logger.error(f"Database integrity error: {e}")
        return jsonify({"error": "Database constraint violation"}), 409
        
    except Exception as e:
        db.session.rollback()
        logger.error(f"Unexpected error creating product: {e}")
        return jsonify({"error": "Internal server error"}), 500
```

---

## Summary of Fixes

| Issue | Fix Applied |
|-------|-------------|
| No input validation | Added required field checks and type validation |
| No SKU uniqueness check | Query for existing SKU before insert |
| No transaction atomicity | Single `commit()` with `flush()` for ID retrieval |
| No error handling | `try/except` with `rollback()` on failure |
| Missing HTTP status codes | Proper 201, 400, 404, 409, 500 responses |
| Product tied to single warehouse | Removed `warehouse_id` from Product model |
| No authentication | Added `@require_auth` decorator |
| No company association | Added `company_id` to Product |

---

## Assumptions Made

1. **Authentication exists** - There's a `current_user` object from auth middleware
2. **Product model** should NOT have `warehouse_id` (many-to-many through Inventory)
3. **Warehouse model** has `company_id` to support multi-tenancy
4. **SQLAlchemy ORM** is being used (based on code style)
5. **initial_quantity is required** for creating inventory records
