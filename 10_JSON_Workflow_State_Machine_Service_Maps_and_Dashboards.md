# 10. JSON E2E Workflows, Project/Tour Status Guards, Service Maps & Dynamic Dashboards

![JSON Workflows & 3-Layer Anti-Coupling](images/03_MyDMCAI_JSON_Workflow_AntiCoupling_and_MonsterASP.png)

## 1. JSON Project & Tour Status State Machine (`WorkflowStateMachineConfig`)
Managed per tenant in **`/settings/workflows`** and executed by `IWorkflowStateMachineEngine`, replacing all hardcoded C# `TourStatusId` / `ProjectStatusId` switches:
- **Configurable Status Nodes:** `code`, `numericAlias` (preserving `1..6` for UNO `#001`), localized `label`, `color`, `semanticStage` (`PRE_SALES | QUOTED | COMMITTED | OPERATING | CLOSED | CANCELLED`), `editable`, `locksFinancials`, `includeInArAp`, `includeInCalendar`.
- **Configurable Transition Pre-Condition Dependencies (`preConditionGuards[]`):**
  - `REQUIRED_FIELDS` (e.g., `Destination`, `ArrivalDate`, `ArrivalFlight` optional vs. mandatory per DMC)
  - `REQUIRED_SERVICE_TYPES` (e.g., `["ACCOMMODATION", "COACH_TRANSPORT", "GUIDE"]`)
  - `ITINERARY_APPROVED` & `MIN_PACKAGE_REVENUE`
  - `MIN_DEPOSIT_SETTLED_PCT` (integrated with Cash-Flow AR allocations)
  - `ALL_SUPPLIER_COSTS_RECONCILED` & `ACCOUNTING_CLOSED`
- **Post-Transition Outbox Events (`postTransitionEvents[]`):**
  - `AUTO_SPAWN_DEPARTURE_TOURS_FROM_PRIMARY_ITINERARY`, `LOCK_PROJECT_BASELINE_BUDGET`, `ENSURE_AR_AP_PAYMENT_MILESTONES`, `WRITE_AUDIT_TRAIL`.

## 2. Dynamic Status-Driven Dashboards (`DashboardConfigJson`)
Managed in **`/settings/dashboards`** and served by `/api/dashboard/dynamic`:
- Dynamically computes Executive & Operational KPIs, Status Funnels, Revenue/Expense Actualization, Blocked Transition Queues, Gantt Timelines, and SLA Departure Warnings from the tenant's JSON statuses and `semanticStage` tags.

## 3. Configurable Itinerary, Service Maps & Metadata Studios
- **`/settings/service-maps` (`ServiceMapConfig` & `ItineraryWorkflowConfig`):** Configures corridors, `DBL/TPL/SGL` room splits, pax vehicle brackets, margin floors, hotel provider priority, DMC service categories, pricing formulas, guide/driver room rules, VAT/TOMS codes, GL accounts, and voucher layouts.
- **`/settings/metadata` (`MetadataSchemaConfig`):** Adds `CustomFieldsJson` attributes, custom lookup catalogs (`[dbo].[TenantCatalogItems]`), dynamic `<DataTable>` columns, and Excel import header aliases without SQL DDL changes.
