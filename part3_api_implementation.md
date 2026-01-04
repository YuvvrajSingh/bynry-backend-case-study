# Part 3: API Implementation - Low-Stock Alerts

## Endpoint Specification

```
GET /api/companies/{company_id}/alerts/low-stock
```

---

## Implementation (Python/Flask)

```python
from flask import Blueprint, request, jsonify
from sqlalchemy import func, and_, text
from datetime import datetime, timedelta
from decimal import Decimal
import logging

alerts_bp = Blueprint('alerts', __name__)
logger = logging.getLogger(__name__)

# Configuration
RECENT_ACTIVITY_DAYS = 30  # Products with sales in last 30 days


@alerts_bp.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
@require_auth  # Authentication decorator
def get_low_stock_alerts(company_id: int):
    """
    Returns low-stock alerts for products in a company's warehouses.
    
    Business Rules:
    - Low stock threshold varies by product type
    - Only alert for products with recent sales activity
    - Must handle multiple warehouses per company
    - Include supplier information for reordering
    
    Query Parameters:
    - warehouse_id (optional): Filter by specific warehouse
    - limit (optional): Max alerts to return (default: 50)
    - offset (optional): Pagination offset (default: 0)
    """
    
    # === Authorization Check ===
    # Verify user has access to this company
    if not current_user.can_access_company(company_id):
        logger.warning(f"Unauthorized access attempt to company {company_id} by user {current_user.id}")
        return jsonify({"error": "Access denied"}), 403
    
    # === Validate Company Exists ===
    company = Company.query.get(company_id)
    if not company:
        return jsonify({"error": "Company not found"}), 404
    
    if not company.is_active:
        return jsonify({"error": "Company is inactive"}), 410  # Gone
    
    # === Parse Query Parameters ===
    try:
        warehouse_filter = request.args.get('warehouse_id', type=int)
        limit = min(request.args.get('limit', 50, type=int), 100)  # Cap at 100
        offset = request.args.get('offset', 0, type=int)
        
        if limit < 1 or offset < 0:
            return jsonify({"error": "Invalid pagination parameters"}), 400
            
    except ValueError:
        return jsonify({"error": "Invalid query parameter types"}), 400
    
    # === Calculate Date Range for Recent Activity ===
    recent_date = datetime.utcnow() - timedelta(days=RECENT_ACTIVITY_DAYS)
    
    try:
        # === Build Query for Low-Stock Products ===
        # Subquery: Get products with recent sales activity
        recent_sales_subq = (
            db.session.query(SalesActivity.product_id)
            .filter(SalesActivity.sale_date >= recent_date)
            .distinct()
            .subquery()
        )
        
        # Subquery: Calculate average daily sales for stockout estimation
        avg_daily_sales_subq = (
            db.session.query(
                SalesActivity.product_id,
                SalesActivity.warehouse_id,
                (func.sum(SalesActivity.quantity_sold) / RECENT_ACTIVITY_DAYS).label('avg_daily_sales')
            )
            .filter(SalesActivity.sale_date >= recent_date)
            .group_by(SalesActivity.product_id, SalesActivity.warehouse_id)
            .subquery()
        )
        
        # Main query: Join inventory with products, warehouses, and suppliers
        query = (
            db.session.query(
                Product.id.label('product_id'),
                Product.name.label('product_name'),
                Product.sku,
                Product.low_stock_threshold,
                Warehouse.id.label('warehouse_id'),
                Warehouse.name.label('warehouse_name'),
                Inventory.quantity.label('current_stock'),
                avg_daily_sales_subq.c.avg_daily_sales,
                Supplier.id.label('supplier_id'),
                Supplier.name.label('supplier_name'),
                Supplier.contact_email
            )
            .join(Inventory, Product.id == Inventory.product_id)
            .join(Warehouse, Inventory.warehouse_id == Warehouse.id)
            .join(recent_sales_subq, Product.id == recent_sales_subq.c.product_id)
            .outerjoin(
                avg_daily_sales_subq,
                and_(
                    Product.id == avg_daily_sales_subq.c.product_id,
                    Inventory.warehouse_id == avg_daily_sales_subq.c.warehouse_id
                )
            )
            .outerjoin(ProductSupplier, and_(
                Product.id == ProductSupplier.product_id,
                ProductSupplier.is_primary == True
            ))
            .outerjoin(Supplier, ProductSupplier.supplier_id == Supplier.id)
            .filter(
                Warehouse.company_id == company_id,
                Product.is_active == True,
                Warehouse.is_active == True,
                Inventory.quantity < Product.low_stock_threshold  # Low stock condition
            )
        )
        
        # Apply optional warehouse filter
        if warehouse_filter:
            # Verify warehouse belongs to company
            warehouse = Warehouse.query.filter_by(
                id=warehouse_filter, 
                company_id=company_id
            ).first()
            if not warehouse:
                return jsonify({"error": "Warehouse not found or access denied"}), 404
            query = query.filter(Warehouse.id == warehouse_filter)
        
        # Get total count before pagination
        total_count = query.count()
        
        # Apply pagination and ordering
        results = (
            query
            .order_by(
                (Product.low_stock_threshold - Inventory.quantity).desc(),  # Most critical first
                Product.name
            )
            .offset(offset)
            .limit(limit)
            .all()
        )
        
        # === Format Response ===
        alerts = []
        for row in results:
            # Calculate days until stockout
            if row.avg_daily_sales and row.avg_daily_sales > 0:
                days_until_stockout = int(row.current_stock / row.avg_daily_sales)
            else:
                days_until_stockout = None  # No recent sales to estimate
            
            alert = {
                "product_id": row.product_id,
                "product_name": row.product_name,
                "sku": row.sku,
                "warehouse_id": row.warehouse_id,
                "warehouse_name": row.warehouse_name,
                "current_stock": row.current_stock,
                "threshold": row.low_stock_threshold,
                "days_until_stockout": days_until_stockout,
                "supplier": None
            }
            
            # Include supplier if available
            if row.supplier_id:
                alert["supplier"] = {
                    "id": row.supplier_id,
                    "name": row.supplier_name,
                    "contact_email": row.contact_email
                }
            
            alerts.append(alert)
        
        logger.info(f"Low-stock alerts retrieved for company {company_id}: {len(alerts)} alerts")
        
        return jsonify({
            "alerts": alerts,
            "total_alerts": total_count,
            "limit": limit,
            "offset": offset
        }), 200
        
    except Exception as e:
        logger.error(f"Error fetching low-stock alerts: {e}")
        return jsonify({"error": "Internal server error"}), 500
```

---

## Edge Cases Handled

| Edge Case | How It's Handled |
|-----------|------------------|
| **Company doesn't exist** | Returns 404 Not Found |
| **Company is inactive** | Returns 410 Gone |
| **User lacks access to company** | Returns 403 Forbidden |
| **Warehouse doesn't belong to company** | Returns 404 (prevents data leakage) |
| **No sales activity for product** | `days_until_stockout` returns `null` |
| **Zero daily sales** | Division by zero prevented, returns `null` |
| **No primary supplier** | `supplier` field returns `null` |
| **Invalid pagination params** | Returns 400 with error message |
| **Limit exceeds maximum** | Capped at 100 to prevent abuse |
| **Database connection failure** | Caught by exception handler, returns 500 |
| **Deactivated products/warehouses** | Filtered out from results |

---

## Assumptions Made

### Business Logic Assumptions

1. **"Recent activity" = 30 days** - This is configurable via `RECENT_ACTIVITY_DAYS`
2. **Low-stock threshold stored on Product** - Not per-warehouse or per-product-type
3. **Only primary supplier shown** - For simplicity; could extend to return all suppliers
4. **Days until stockout calculation** - Uses `current_stock / avg_daily_sales` over last 30 days

### Database Schema Assumptions

5. **Tables exist as designed in Part 2:**
   - `products` has `low_stock_threshold`, `is_active`
   - `inventory` tracks quantity per product-warehouse
   - `sales_activity` tracks daily sales per product-warehouse
   - `product_suppliers` has `is_primary` flag
   - `warehouses` has `company_id`

6. **SQLAlchemy ORM** with models: `Product`, `Inventory`, `Warehouse`, `Supplier`, `ProductSupplier`, `SalesActivity`, `Company`

### API Assumptions

7. **Authentication exists** - `current_user` object available via decorator
8. **Authorization method** - `current_user.can_access_company(id)` checks permissions
9. **Pagination defaults** - 50 items, max 100, offset-based

---

## Potential Enhancements

- **Caching** - Cache results for 5 minutes to reduce database load
- **Sorting options** - Allow sorting by different fields via query params
- **Severity levels** - Add "critical", "warning" based on days until stockout
- **Webhook notifications** - Trigger alerts to Slack/email when stockout < 7 days
- **Batch reorder** - Add endpoint to auto-generate purchase orders for low-stock items
