# 01. Platform Vision — Transforming `UnoERP` into `MyDMC.ai`

## 1. Executive Vision
`UnoERP` proved out a comprehensive end-to-end operational, financial, and AI decision-intelligence suite for **Uno DMC Czechia** (5-tier DMC operations, Guide Mobile Excursion Portal, Multi-Currency Cash Flow & Treasury `R1–R8`, EU-Wide Soft-Booking Matrix with `DataForSEO` / `Master Data`, and offline Ollama Vision `qwen2.5vl:7b` AI Daily Plan Manager).

**MyDMC.ai** elevates that battle-tested engine into a **multi-tenant B2B SaaS platform** where new DMC companies can be added at any time—each operating under its own **branding, domain, currency, accounting/hotel adapters, role matrix, and feature-flag matrix** without code forks or separate deployments.

## 2. Core Design Tenets
1. **Zero Data Loss for `Uno DMC` (`Tenant #001`):** `Uno DMC` migrates seamlessly as Founding Tenant `#001` (`uno-dmc.mydmc.ai` / `uno-dmc.cz`) with 100% of its tours, financial ledgers, `R1–R8` cash-flow reports, and `575+` knowledge items intact.
2. **Add a New DMC Company in `< 60 Seconds`:** Provisioning a second or twentieth DMC (`Nordic Trails DMC`, `Iberia Sun DMC`, `Anatolia Heritage DMC`) is a pure metadata + 1-click provisioning saga in the `SuperAdmin` Control Plane (`admin.mydmc.ai`).
3. **Differential Capability Matrix per DMC:** Every DMC runs on the same binary release while unlocking a custom 2D matrix of features (`CashFlow P1` vs `P1–P4`, `MasterData Only` vs `DataForSEO` vs `RateHawk Hard-Booking`, `POHODA` vs `Xero` vs `Generic CSV`, `AI Itinerary` vs `Full FinOps AI`).
4. **Triple-Lock Mathematical Isolation:** Cross-tenant access is impossible at the Edge (`MyDmc.Gateway` JWT `tid` check), Application (`EF Core HasQueryFilter` + `SaveChangesInterceptor`), Database (`MSSQL Row-Level Security`), Storage (`MyDMCAI_Storage/{TenantSlug}/`), and AI Vector Index (`[ai].[fn_AiTenantReadPredicate]`).
