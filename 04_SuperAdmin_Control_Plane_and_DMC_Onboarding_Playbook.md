# 04. SuperAdmin Control Plane & 60-Second New DMC Onboarding Playbook

- **GitHub Epic:** [EPIC-M2 (`#6`)](https://github.com/GErsenCelebi/MyDMCAI/issues/6) (`#7`, `#8`, `#9`, `#10`)
- **Lead Team:** `@NebukadnezzarTeam` (`ProductOwner`, `BusinessAnalyst`, `FSDeveloper`, `FrontendLeadDeveloper`, `FrontendDesigner`)

---

## 1. Onboarding a New DMC Company in 4 Steps (`< 60 Seconds`)
From **`admin.mydmc.ai` (`/platform/tenants` → `+ Provision New DMC Company`)**:
1. **Step 1 — Identity & Domain:** Enter `Company Name` (e.g. *Nordic & UK Trails DMC*), `TenantSlug` (`nordic-trails` → `nordic-trails.mydmc.ai`), and optional custom CNAME (`erp.nordictrails.co.uk`).
2. **Step 2 — Plan Tier & 2D Feature Matrix Overrides:** Select `Starter DMC`, `Growth DMC`, or `Enterprise AI DMC` and toggle any custom module overrides or quotas.
3. **Step 3 — Regional, Accounting & Hotel Adapters:** Select `BaseCurrency` (`EUR`, `GBP`, `CZK`, `TRY`, `USD`), `FX Source` (`ECB`, `CNB`, `BoE`, `TCMB`), `Tax Regime` (`EU TOMS`, `UK TOMS`, `CZ §89 ZDPH`, `Standard VAT`), `Accounting Plugin` (`Generic CSV`, `POHODA`, `Xero`, `DATEV`, `Logo`), and default `Hotel Soft-Booking Mode` (`MasterData Only` or `DataForSEO`).
4. **Step 4 — Initial `TenantAdmin` & Execute Saga:** `TenantOnboardingOrchestrator` atomically creates the tenant, seeds default statuses/categories/5-role permissions, initializes `MyDMCAI_Storage/{TenantSlug}/`, and issues the `TenantAdmin` activation credentials.

## 2. Audited Support Impersonation Guardrails
- Requires `p_role == "SuperAdmin"` + mandatory support ticket reference.
- Minting a support session generates a **30-minute time-boxed token**, renders a sticky red banner (`"SUPERADMIN SUPPORT MODE — ACTING IN TENANT: {Name}"`), and logs every read/write to `[platform].[PlatformAuditLogs]`.
