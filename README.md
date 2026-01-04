# StockFlow - Backend Engineering Case Study

## Bynry Inc. Backend Internship Assessment

**Candidate:** [Your Name]  
**Date:** January 2026

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| [Part 1: Code Review](part1_code_review.md) | Bug analysis of `create_product` API with fixes |
| [Part 2: Database Design](part2_database_design.md) | Schema design with ERD, SQL DDL, and gap analysis |
| [Part 3: API Implementation](part3_api_implementation.md) | Low-stock alerts endpoint implementation |

---

## Summary

### Part 1: Code Review & Debugging
Identified **8 issues** in the original code:
- No input validation, no SKU uniqueness check
- No transaction atomicity, no error handling
- Missing HTTP status codes
- Design flaw: Product tied to single warehouse
- No authentication or company association

### Part 2: Database Design
Designed **10 tables** with relationships:
- Core: `companies`, `warehouses`, `products`, `inventory`
- Audit: `inventory_history`, `sales_activity`
- Relationships: `suppliers`, `company_suppliers`, `product_suppliers`, `bundle_items`

### Part 3: API Implementation
Implemented `GET /api/companies/{company_id}/alerts/low-stock`:
- Filters products below threshold with recent sales activity
- Calculates days until stockout
- Handles 11 edge cases with proper error responses
- Includes supplier information for reordering

---

## Tech Stack Used
- **Language:** Python 3.x
- **Framework:** Flask
- **Database:** PostgreSQL (schema design)
- **ORM:** SQLAlchemy
