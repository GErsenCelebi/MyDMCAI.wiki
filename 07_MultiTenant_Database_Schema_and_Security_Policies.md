# 07. Multi-Tenant Database Schema (`[platform]`, `[dbo]`, `[ai]`, `[sec]`)

```mermaid
erDiagram
    PLATFORM_TENANT ||--o{ PLATFORM_TENANT_DOMAIN : maps_hosts
    PLATFORM_SUBSCRIPTION_PLAN ||--o{ PLATFORM_TENANT : governs_tier
    PLATFORM_TENANT ||--o{ PLATFORM_TENANT_FEATURE_MATRIX : overrides_flags
    PLATFORM_TENANT ||--|| PLATFORM_TENANT_QUOTA : enforces_limits
    PLATFORM_TENANT ||--o{ PLATFORM_TENANT_ROLE_PERMISSION : custom_rbac
    PLATFORM_TENANT ||--o{ PLATFORM_TENANT_INTEGRATION_SECRET : aes256_vault

    PLATFORM_TENANT ||--o{ DBO_PROJECT : owns_rls
    DBO_PROJECT ||--o{ DBO_PROJECT_ITINERARY : softbooking_quotes
    DBO_PROJECT ||--o{ DBO_TOUR : operates_departures
    DBO_TOUR ||--o{ DBO_TOUR_DAILY_PLAN : parkur_schedule
    DBO_TOUR ||--o{ DBO_TOUR_SERVICE : supplier_bookings
    DBO_TOUR ||--|| DBO_TOUR_FINANCIAL_LEDGER : accrual_pnl
    PLATFORM_TENANT ||--o{ DBO_TREASURY_ACCOUNT : bank_and_safe
    PLATFORM_TENANT ||--o{ DBO_CASHFLOW_MILESTONE : ar_ap_forecast

    PLATFORM_TENANT ||--o{ AI_KNOWLEDGE_ITEM : tenant_private_kb
    AI_KNOWLEDGE_ITEM ||--o{ AI_VECTOR_INDEX : fp16_embeddings
    PLATFORM_TENANT ||--o{ AI_TENANT_USAGE_LEDGER : token_finops
```

## Mandatory Composite Index & RLS Standard
- All `[dbo].*` and `[ai].*` operational tables carry `TenantId UNIQUEIDENTIFIER NOT NULL` as the **leading key** of composite indexes (`(TenantId, Id)`, `(TenantId, TourCode)`, `(TenantId, ProjectCode)`) so SQL execution plans perform single-tenant index seeks with zero cross-tenant page scans.
- `[sec].[TenantIsolationPolicy]` binds `FILTER` and `BLOCK` predicates to `CAST(SESSION_CONTEXT(N'TenantId') AS uniqueidentifier)`.
