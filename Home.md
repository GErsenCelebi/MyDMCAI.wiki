# MyDMC.ai — Official Multi-Tenant DMC Platform Wiki

Welcome to the official engineering, architecture, deployment, and product governance Wiki for **MyDMC.ai** (`GErsenCelebi/MyDMCAI`), co-architected by **`@NebukadnezzarTeam`** and **`@Enterprise-DAI` (`@01-AI_team`)**.

![MonsterASP Single-Host Modular Monolith & 4-Ring Tenant Isolation](images/01_MyDMCAI_MultiTenant_Platform_Architecture.png)

## Core Architectural Pillars (Extended Revision v2.0)

1. **MonsterASP Single-Host Modular Monolith (Zero Deployment Friction):** Runs inside a single ASP.NET Core 10 IIS AppPool (`site84253` / `w3wp.exe`) bundling the static-exported Next.js 16 white-label SPA (`<StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>`) with **in-process `TenantResolutionMiddleware`** and **4-Ring Shared-MSSQL Tenant Isolation** (zero external YARP, Redis, or Qdrant daemons required).
2. **Seamless Day-1 Invisible Cutover for `Uno DMC Czechia` (`Tenant #001`):** `uno-dmc.cz` and `site84253.siteasp.net` auto-resolve to `Tenant #001`, seeded with `UnoClassicCompatibilityPreset.json` so current UNO operations, URLs, menus, data, POHODA XML exports, and files work identically on Day 1.
3. **3-Layer Anti-Coupling Hotfix Isolation:** Strictly decouples **Layer-1 Platform Core bugfixes** from **Layer-2 Versioned `RFC 7396 JSON Merge Patch` Tenant Overlays** (`< 30s` live tenant hotfix, 1-click rollback, zero redeploy) and **Layer-3 Keyed-DI Strategy Plugins** (`ZeroHardcodedTenantBranchArchTests`).
4. **100% JSON Configuration-Driven Workflows:** Project & Tour Status State Machines, Transition Pre-Condition Dependencies, Dynamic Status-Driven Dashboards, Itinerary Rules, Service Maps, and Dynamic Metadata Tables managed in 4 No-Code Tenant Admin Studios.
5. **Shared AI Skills over 6 Strictly Split Data Planes:** All **7 stateless `IPlatformAiSkill` capabilities** are available to every tenant via `TenantSchemaPromptHydrator`, while operational SQL, `VARBINARY(1536)` `fp16` vectors, cache keys, files, chat memory, and BYOK vaults remain 100% isolated per `TenantId`.

![3-Layer Hotfix Isolation, JSON Workflows & Shared AI Skills](images/03_MyDMCAI_JSON_Workflow_AntiCoupling_and_MonsterASP.png)

## Navigation Index
- **[01. Vision & Seamless UNO Invisible Cutover](01_Vision_and_UnoERP_to_MyDMCAI_Transformation)**
- **[02. Single-Host Tenant Resolver & 4-Ring Shared-MSSQL Isolation](02_MultiTenant_Core_YARP_Gateway_and_MSSQL_RLS)**
- **[03. 2D Tenant Capability Matrix & 3-Layer Feature Flags](03_2D_Tenant_Capability_Matrix_and_Feature_Flags)**
- **[04. SuperAdmin Control Plane & `<60s` DMC Onboarding](04_SuperAdmin_Control_Plane_and_DMC_Onboarding_Playbook)**
- **[05. Layer-3 Pluggable Adapters (POHODA/Xero/DATEV, Hotel Sourcing, FX, Storage)](05_Pluggable_Adapters_Hotel_Accounting_FX_and_Storage)**
- **[06. `@Enterprise-DAI` Shared AI Skills, Split Data Planes & Live Overlays](06_Enterprise_DAI_MultiTenant_AI_Vector_RAG_and_FinOps)**
- **[07. Portable Shared-MSSQL Schema (`[dbo].[Platform_*]`, `[dbo].[Ai_*]`)](07_MultiTenant_Database_Schema_and_Security_Policies)**
- **[08. Master 8-Sprint Roadmap (`Sprints M1–M8`, `49` Issues, `297 SP`)](08_Federated_Sprint_Roadmap_M1_to_M6_and_Agent_Roster)**
- **[09. MonsterASP Shared IIS Deployment & WebDeploy Runbook](09_Deployment_IIS_MonsterASP_and_Cloud_Topology)**
- **[10. JSON E2E Workflows, Project/Tour Status Guards, Service Maps & Dashboards](10_JSON_Workflow_State_Machine_Service_Maps_and_Dashboards)**
- **[11. 3-Layer Anti-Coupling Architecture: Tenant Hotfixes vs. Platform Fixes](11_AntiCoupling_3Layer_Tenant_Hotfix_vs_Platform_Architecture)**
