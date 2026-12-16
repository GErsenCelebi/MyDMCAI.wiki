# 🌐 MyDMC.ai — Multi-Tenant AI-Native DMC Platform Wiki

Welcome to the official product vision, multi-tenant SaaS re-architecture, capability matrix, and federated delivery wiki for **MyDMC.ai** — transforming single-company `UnoERP` into a multi-company B2B Destination Management Platform.

- **GitHub Backlog (`30` Epics & Stories across `Sprints M1–M6`):** [GErsenCelebi/MyDMCAI Issues](https://github.com/GErsenCelebi/MyDMCAI/issues)
- **GitHub Projects Board:** [GErsenCelebi/MyDMCAI Projects](https://github.com/GErsenCelebi/MyDMCAI/projects)
- **Federated Implementation Teams:** **`@NebukadnezzarTeam`** & **`@Enterprise-DAI` (`@01-AI_team`)**

![MyDMC.ai Multi-Tenant Platform Architecture](images/01_MyDMCAI_MultiTenant_Platform_Architecture.png)

---

## 📖 Complete Wiki Navigation

1. **[01. Platform Vision & `UnoERP` ➔ `MyDMC.ai` Transformation](01_Vision_and_UnoERP_to_MyDMCAI_Transformation)** — Why and how `UnoERP` becomes a multi-DMC platform (`Tenant #001 = Uno DMC Czechia` + `< 60s` onboarding of additional DMC companies).
2. **[02. Triple-Lock Multi-Tenant Core, YARP Gateway & MSSQL RLS](02_MultiTenant_Core_YARP_Gateway_and_MSSQL_RLS)** — Subdomain/CNAME/JWT `tid` anti-spoofing, `ITenantContext`, EF Core Global Query Filters, and MSSQL Row-Level Security (`CREATE SECURITY POLICY`).
3. **[03. 2D Tenant Capability Matrix & 3-Level Feature-Flag Hierarchy](03_2D_Tenant_Capability_Matrix_and_Feature_Flags)** — `Starter DMC` / `Growth DMC` / `Enterprise AI DMC` tiers, per-tenant feature overrides, hard quotas, and per-tenant 5-role RBAC.
4. **[04. SuperAdmin Control Plane & 60-Second DMC Onboarding Playbook](04_SuperAdmin_Control_Plane_and_DMC_Onboarding_Playbook)** — `admin.mydmc.ai`, `TenantOnboardingOrchestrator` 5-step saga, audited impersonation, and white-label DMC workspaces.
5. **[05. Pluggable Tenant Adapters: Hotel Sourcing, Accounting, FX & Storage](05_Pluggable_Adapters_Hotel_Accounting_FX_and_Storage)** — Zero-coupling plugins (`MasterData`/`DataForSEO`/`RateHawk`, `POHODA`/`Xero`/`DATEV`/`Logo`/`CSV`, `ECB`/`CNB`/`BoE`/`TCMB`, jailed `MyDMCAI_Storage/{TenantSlug}/`).
6. **[06. `@Enterprise-DAI` Zero-Leakage Multi-Tenant AI, `fp16` Vector RAG & FinOps](06_Enterprise_DAI_MultiTenant_AI_Vector_RAG_and_FinOps)** — Dual-scope `PlatformShared` + `TenantPrivate` `fp16` SQL Vector Index, 4 modular AI flags, `@TokenFinOpsEconomist` quota ledger, Tier-0 fallback, and BYOK.
7. **[07. Multi-Tenant Database Schema (`[platform]`, `[dbo]`, `[ai]`, `[sec]`)](07_MultiTenant_Database_Schema_and_Security_Policies)** — Complete ER diagram, composite indexing strategy, and SQL RLS predicates.
8. **[08. Federated Sprint Roadmap (`Sprints M1–M6`) & Agent Ownership Matrix](08_Federated_Sprint_Roadmap_M1_to_M6_and_Agent_Roster)** — All `6` Epics and `24` `[Backend]` / `[Frontend]` / `[QA]` stories (`190 SP`) mapped to `@NebukadnezzarTeam` and `@Enterprise-DAI` agents.
9. **[09. Deployment Architecture: Single Static SPA, MonsterASP IIS & Cloud](09_Deployment_IIS_MonsterASP_and_Cloud_Topology)** — Hosting unlimited white-label DMC tenants on a single Next.js 16 static build + `.NET 10` YARP/API topology.
