# 06. `@Enterprise-DAI` Zero-Leakage Multi-Tenant AI, `fp16` Vector RAG & Token FinOps

- **GitHub Epic:** [EPIC-M5 (`#20`)](https://github.com/GErsenCelebi/MyDMCAI/issues/20) (`#21`, `#22`, `#23`, `#24`, `#25`)
- **Lead Team:** **`@Enterprise-DAI` (`@01-AI_team`)** (`Orchestrator`, `@ProductManager`, `@AIEngineer`, `@DataScientist`, `RAG_Implementation_agent`, `Vector_index_tuning_agent`, `@AIOps`, `@TokenFinOpsEconomist`, `frontend-design`, `Data_story_Telling_Agent`)

---

## 1. Dual-Scope `fp16` SQL Vector Index (`[ai].[AiVectorIndex]`)
- **Storage Efficiency:** `768-dim` multilingual vectors stored as IEEE-754 Half-Precision `fp16` (`VARBINARY(1536)` — `-50%` RAM & SQL I/O) scored via `.NET 10` SIMD `TensorPrimitives.CosineSimilarity` (`< 12 ms` per 10k vectors, zero external Docker container required on MonsterASP IIS).
- **Two Visibility Scopes Enforced by MSSQL RLS (`[ai].[fn_AiTenantReadPredicate]`):**
  1. **`PlatformShared` (`TenantId IS NULL`):** Read-only pan-European domain intelligence (`EuTourCorridorOntology.json` 22+ macro-regions / 350+ cities, `EC 561/2006` coach driving regulations, core MyDMC.ai SOPs) cached once across all tenants.
  2. **`TenantPrivate` (`TenantId = @SessionTenantId`):** Strictly isolated per DMC—private hotel contracts, agency pricing rules, uploaded SOP manuals, custom `ExcelFieldTags`, and learned `RoutePlanTemplates` / `ConfirmedRouteTemplates`.

## 2. 4 Modular Per-Tenant AI Flags & `@TokenFinOpsEconomist` Quota Governance
1. **`AI_ItineraryCopilot`** — EU-wide route ideation, multi-region composition (e.g. *Nordic & UK*), and `3 × (3★ & 4★)` Soft-Booking Matrix.
2. **`AI_RouteGuideVisionDailyPlans`** — Offline Ollama Vision (`qwen2.5vl:7b`) / Excel / PDF / DOCX Route-Guide ingestion & `TourDailyPlans` matcher (`0` `TourServices` mutations).
3. **`AI_CashFlowFinOpsCopilot`** — 4-language (`EN/TR/CS/DE`) SQL-grounded Treasury & Forecast Q&A + `R1–R8` `.xlsx` recommender with 5-role Payroll masking.
4. **`AI_DynamicExcelSchemaMapper`** — Tenant-isolated self-learning Excel header & value taxonomy.

### Graceful Zero-Downtime Quota Circuit Breaker (`ITenantLlmRouter`)
- **`80%` Monthly Token/Vision Budget:** Amber FinOps alert surfaced to `TenantAdmin` in `/settings/ai-workspace` and `AIChatDrawer`.
- **`100%` Budget Reached (without BYOK):** Automatically switches to **Tier-0 Deterministic C# Engines** (`EuTourCorridorSolver`, `DeterministicCashFlowNarrator`, `BM25+fp16 Local RAG`)—returning `HTTP 200` with **zero downtime** while Enterprise DMCs can connect **Tier-2 Encrypted BYOK** (`Azure OpenAI` / `Gemini` / `Anthropic`).
