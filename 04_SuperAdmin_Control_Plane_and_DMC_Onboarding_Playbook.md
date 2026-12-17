# 04. SuperAdmin Control Plane & `< 60s` DMC Onboarding Playbook

## `/platform/tenants` — 4-Step DMC Provisioning Wizard
`TenantOnboardingOrchestrator` provisions a complete, isolated DMC workspace in **under 60 seconds** inside a single idempotent database transaction:
1. **Identity & Domain Binding:** Creates `[dbo].[Platform_Tenants]` + `[dbo].[Platform_TenantDomains]` (`{slug}.mydmc.ai` + optional custom CNAME).
2. **Subscription Plan & 2D Flag Seed:** Assigns `Starter`, `Growth`, or `Enterprise` plan, seeds `Platform_TenantFeatureMatrix`, `Platform_TenantQuotas`, and `Ai_TenantSkillBindings`.
3. **Workflow & Domain Template Preset:** Clones a chosen industry preset (`StandardEuCoachDmcPreset`, `NordicAirLandPreset`, `MiceEventDmcPreset`, or `UnoClassicCompatibilityPreset`) into `Platform_TenantConfigurations` (`Published v1` JSON for Workflows, Service Maps, Itinerary Rules, Metadata & Dashboards).
4. **Storage, Treasury & Founding Admin User:** Creates jailed `App_Data/Tenants/{slug}/` folders, base currency (`EUR`/`GBP`/`CHF`/`TRY`/`USD`) & FX provider binding, and founding `TenantAdmin` credentials.
