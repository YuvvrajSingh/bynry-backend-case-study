# Part 2: Database Design

## Entity Relationship Diagram

```mermaid
erDiagram
    COMPANIES ||--o{ WAREHOUSES : owns
    COMPANIES ||--o{ PRODUCTS : owns
    COMPANIES ||--o{ COMPANY_SUPPLIERS : has
    SUPPLIERS ||--o{ COMPANY_SUPPLIERS : serves
    
    PRODUCTS ||--o{ INVENTORY : stored_in
    WAREHOUSES ||--o{ INVENTORY : contains
    
    PRODUCTS ||--o{ BUNDLE_ITEMS : contains
    PRODUCTS ||--o{ BUNDLE_ITEMS : is_component_of
    
    PRODUCTS ||--o{ PRODUCT_SUPPLIERS : supplied_by
    SUPPLIERS ||--o{ PRODUCT_SUPPLIERS : provides
    
    INVENTORY ||--o{ INVENTORY_HISTORY : tracks
    PRODUCTS ||--o{ SALES_ACTIVITY : generates
```

---

## Schema Definition (SQL DDL)

### Companies Table
```sql
CREATE TABLE companies (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    email           VARCHAR(255) UNIQUE NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active       BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_companies_email ON companies(email);
```

---

### Warehouses Table
```sql
CREATE TABLE warehouses (
    id              BIGSERIAL PRIMARY KEY,
    company_id      BIGINT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    address         TEXT,
    city            VARCHAR(100),
    country         VARCHAR(100),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT unique_warehouse_name_per_company UNIQUE (company_id, name)
);

CREATE INDEX idx_warehouses_company ON warehouses(company_id);
```

---

### Products Table
```sql
CREATE TABLE products (
    id              BIGSERIAL PRIMARY KEY,
    company_id      BIGINT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    sku             VARCHAR(100) NOT NULL UNIQUE,  -- Platform-wide unique
    description     TEXT,
    price           DECIMAL(12, 2) NOT NULL CHECK (price >= 0),
    product_type    VARCHAR(50) DEFAULT 'standard', -- 'standard', 'bundle', 'perishable'
    low_stock_threshold INT DEFAULT 10,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_company ON products(company_id);
CREATE INDEX idx_products_sku ON products(sku);
CREATE INDEX idx_products_type ON products(product_type);
```

---

### Inventory Table (Many-to-Many: Products ↔ Warehouses)
```sql
CREATE TABLE inventory (
    id              BIGSERIAL PRIMARY KEY,
    product_id      BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    warehouse_id    BIGINT NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,
    quantity        INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    reserved_qty    INT DEFAULT 0 CHECK (reserved_qty >= 0),  -- For pending orders
    last_updated    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT unique_product_warehouse UNIQUE (product_id, warehouse_id)
);

CREATE INDEX idx_inventory_product ON inventory(product_id);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id);
CREATE INDEX idx_inventory_low_stock ON inventory(quantity);  -- For alert queries
```

---

### Inventory History Table (Audit Trail)
```sql
CREATE TABLE inventory_history (
    id              BIGSERIAL PRIMARY KEY,
    inventory_id    BIGINT NOT NULL REFERENCES inventory(id) ON DELETE CASCADE,
    product_id      BIGINT NOT NULL,
    warehouse_id    BIGINT NOT NULL,
    previous_qty    INT NOT NULL,
    new_qty         INT NOT NULL,
    change_type     VARCHAR(50) NOT NULL,  -- 'sale', 'restock', 'adjustment', 'transfer'
    change_reason   TEXT,
    changed_by      BIGINT,  -- User ID who made the change
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_inventory_history_inventory ON inventory_history(inventory_id);
CREATE INDEX idx_inventory_history_date ON inventory_history(created_at);
CREATE INDEX idx_inventory_history_product ON inventory_history(product_id);
```

---

### Suppliers Table
```sql
CREATE TABLE suppliers (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    contact_email   VARCHAR(255),
    contact_phone   VARCHAR(50),
    address         TEXT,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### Company-Suppliers Junction Table
```sql
CREATE TABLE company_suppliers (
    id              BIGSERIAL PRIMARY KEY,
    company_id      BIGINT NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    supplier_id     BIGINT NOT NULL REFERENCES suppliers(id) ON DELETE CASCADE,
    contract_start  DATE,
    contract_end    DATE,
    is_preferred    BOOLEAN DEFAULT FALSE,
    
    CONSTRAINT unique_company_supplier UNIQUE (company_id, supplier_id)
);

CREATE INDEX idx_company_suppliers_company ON company_suppliers(company_id);
```

---

### Product-Suppliers Junction Table
```sql
CREATE TABLE product_suppliers (
    id              BIGSERIAL PRIMARY KEY,
    product_id      BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    supplier_id     BIGINT NOT NULL REFERENCES suppliers(id) ON DELETE CASCADE,
    unit_cost       DECIMAL(12, 2),
    lead_time_days  INT,  -- Days to receive order
    is_primary      BOOLEAN DEFAULT FALSE,
    
    CONSTRAINT unique_product_supplier UNIQUE (product_id, supplier_id)
);

CREATE INDEX idx_product_suppliers_product ON product_suppliers(product_id);
```

---

### Bundle Items Table (Self-Referencing Products)
```sql
CREATE TABLE bundle_items (
    id              BIGSERIAL PRIMARY KEY,
    bundle_id       BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    component_id    BIGINT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
    quantity        INT NOT NULL CHECK (quantity > 0),
    
    CONSTRAINT unique_bundle_component UNIQUE (bundle_id, component_id),
    CONSTRAINT no_self_reference CHECK (bundle_id != component_id)
);

CREATE INDEX idx_bundle_items_bundle ON bundle_items(bundle_id);
CREATE INDEX idx_bundle_items_component ON bundle_items(component_id);
```

---

### Sales Activity Table (For Alert Calculations)
```sql
CREATE TABLE sales_activity (
    id              BIGSERIAL PRIMARY KEY,
    product_id      BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    warehouse_id    BIGINT NOT NULL REFERENCES warehouses(id) ON DELETE CASCADE,
    quantity_sold   INT NOT NULL,
    sale_date       DATE NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sales_product ON sales_activity(product_id);
CREATE INDEX idx_sales_date ON sales_activity(sale_date);
CREATE INDEX idx_sales_warehouse ON sales_activity(warehouse_id);
```

---

## Questions for the Product Team (Identified Gaps)

### Business Logic Gaps

1. **Multi-currency support?**
   - Do different companies use different currencies for pricing?
   - Should we store currency codes per product or per company?

2. **Bundle inventory handling?**
   - When a bundle sells, do we automatically decrement component inventory?
   - Can bundles be nested (bundle of bundles)?

3. **Low-stock threshold granularity?**
   - Is threshold per product, per product-warehouse combo, or per product type?
   - Should threshold differ by season or demand patterns?

4. **Inventory transfer between warehouses?**
   - Should we track in-transit inventory during transfers?
   - What's the workflow for inter-warehouse transfers?

5. **Supplier relationship scope?**
   - Are suppliers global (shared across companies) or company-specific?
   - Can one product have multiple suppliers? (I assumed yes)

6. **What defines "recent sales activity"?**
   - Last 7 days? 30 days? 90 days?
   - Should this be configurable per company?

### Data & Audit Requirements

7. **Soft delete vs hard delete?**
   - When products/warehouses are deactivated, do we keep historical data?
   - Current design uses `is_active` flags for soft delete

8. **Who can modify inventory?**
   - Do we need role-based access control?
   - Should certain changes require approval?

9. **Units of measurement?**
   - Are all quantities in the same unit (pieces)?
   - Do we need unit conversions (boxes → pieces)?

---

## Design Decision Justifications

| Decision | Rationale |
|----------|-----------|
| **BIGSERIAL for IDs** | Supports billions of records; avoids integer overflow in B2B scale |
| **DECIMAL(12,2) for money** | Prevents floating-point precision errors; 12 digits handles large values |
| **Composite unique constraints** | Prevents duplicate inventory records, duplicate bundles |
| **ON DELETE CASCADE** | Cleaning up child records when parent is deleted |
| **ON DELETE RESTRICT for bundle components** | Prevents deleting products that are part of bundles |
| **Separate inventory_history table** | Audit trail without bloating main inventory table |
| **Indexes on foreign keys** | Essential for JOIN performance in multi-warehouse queries |
| **Index on quantity** | Optimizes low-stock alert queries |
| **separate company_suppliers table** | Allows supplier sharing across platform while tracking per-company relationships |
| **product_type column** | Enables different handling for bundles, perishables, etc. |
| **reserved_qty in inventory** | Tracks pending orders to avoid overselling |

---

## Assumptions Made

1. **PostgreSQL** as the database (syntax is Postgres-specific)
2. **SKU uniqueness is platform-wide**, not per-company
3. **Suppliers can be shared** across companies (marketplace model)
4. **Quantity is always integers** (no fractional units)
5. **Timestamps are UTC** - application handles timezone conversion
6. **Soft deletes preferred** for maintaining historical data integrity
