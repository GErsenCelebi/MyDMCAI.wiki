# 05. Layer-3 Pluggable Adapters: Accounting, Hotel Sourcing, FX & Storage

All external and statutory integrations implement clean C# interfaces resolved per tenant via `.NET 10` Keyed DI (`[dbo].[Platform_TenantStrategyBindings]`) and AES-256-GCM encrypted credentials (`[dbo].[Platform_TenantIntegrationSecrets]`):

1. **`IAccountingExportAdapter` (Zero Core POHODA Coupling):**
   - Core Cash-Flow and Invoicing emit a neutral `AccountingJournalBatchDto`.
   - Adapters: `GenericCsvJournalAdapter` (all tiers), `PohodaXmlAccountingAdapter` (enabled for `Uno DMC Czechia`), `XeroAccountingAdapter`, `DatevAccountingAdapter`, `LogoAccountingAdapter`.
2. **`IHotelSourcingAdapter`:**
   - Controlled per tenant & per quote: `MasterDataContractedAdapter` ("Existing Hotels Only"), `DataForSeoHotelAdapter` / `SerpApiHotelAdapter` (Soft-Booking budget & availability), and `RateHawkEtgV3Adapter` (Soft-Booking + separately gated Hard-Booking).
3. **`IFxRateProviderAdapter`:**
   - Daily automatic snapshots from `EcbFxAdapter`, `CnbCzFxAdapter` (UNO default), `BoeUkFxAdapter`, or `TcmbTrFxAdapter` + tenant configurable FX risk buffer %.
4. **`ITenantStorageAdapter`:**
   - Strictly path-jailed to `App_Data/Tenants/{TenantSlug}/` (`Path.GetFullPath` traversal firewall) with transparent read-only fallback to legacy `wwwroot/Storage/` for `Tenant #001 (Uno DMC)`.
