# 01. Vision & Seamless `UNO_ERP` Invisible Cutover (`Tenant #001`)

## Strategic Vision
**MyDMC.ai** transforms the single-company `UnoERP` application into a commercial multi-tenant B2B DMC platform capable of hosting `Uno DMC Czechia` alongside dozens of independent DMCs (Nordic/UK, Iberia, Alpine, Mediterranean, MICE) from **one MonsterASP single-site deployment** and **one shared MSSQL database**.

## The "Invisible Cutover" Guarantee for `Uno DMC Czechia` (`Tenant #001`)
When `MyDMC.ai` replaces the single-tenant `UnoERP` binary on MonsterASP (`site84253` / `uno-dmc.cz`), **UNO operations continue without interruption or retraining**:

1. **Primary Domain Auto-Resolution:** `TenantResolutionMiddleware` maps `uno-dmc.cz`, `www.uno-dmc.cz`, and `site84253.siteasp.net` directly to `TenantId = 1` (`Slug = "uno-dmc"`, `IsPrimaryDefault = 1`). Users do not type a tenant code or visit a different login URL.
2. **100% Operational & Primary-Key Preservation:** Every existing row in `Projects`, `ProjectItineraries`, `Tours`, `TourDailyPlans`, `TourServices`, `Passengers`, `Invoices`, `InvoiceLines`, `TourFinancialLedgers`, `CashflowMilestones`, `PaymentPlanTemplates`, `TreasuryAccounts`, `Hotels`, `Guides`, `Drivers`, `TransportCompanies`, `Vendors`, `Users`, and `AuditLogs` retains its exact `Id` and receives `TenantId = 1`.
3. **Zero-Downtime Legacy File Reader:** `ITenantStorageAdapter` writes new uploads to `App_Data/Tenants/uno-dmc/{Project}/{Tour}` while reading seamlessly from legacy `wwwroot/Storage/{Project}/{Tour}` whenever a historical voucher, invoice, or rooming manifest is opened.
4. **`UnoClassicCompatibilityPreset.json` (`Published v1`):** Pre-seeds UNO's exact 6 Tour Statuses (`Draft`, `Proposal`, `Confirmed`, `In Progress`, `Completed`, `Cancelled`), Project Statuses, 10 Status Checkpoints, 11 Service Categories, `10%` Guide Excursion Commission rule, Central/EU Corridors, Executive & Gantt Dashboard KPIs, Stormware **POHODA XML** export flag, and `575+` UNO AI Knowledge Base vectors.
