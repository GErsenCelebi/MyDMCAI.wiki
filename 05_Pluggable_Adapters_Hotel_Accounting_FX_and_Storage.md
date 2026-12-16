# 05. Pluggable Tenant Adapters — Hotel Sourcing, Accounting, FX & Storage

- **GitHub Epics:** [EPIC-M4 (`#15`)](https://github.com/GErsenCelebi/MyDMCAI/issues/15) (`#16–#19`) & [Story `#21`](https://github.com/GErsenCelebi/MyDMCAI/issues/21)
- **Lead Teams:** `@NebukadnezzarTeam` & `@Enterprise-DAI`

---

## 1. Zero Hard-Coupling Plugin Registry (`ITenantAdapterFactory`)

| Adapter Interface | Available Tenant Plugins | Isolation & Security Invariant |
| :--- | :--- | :--- |
| **`IHotelSourcingAdapter`** | • `MasterDataContractAdapter` (`0` external calls)<br>• `DataForSeoHotelAdapter` (`24h` cached Google Hotels)<br>• `SerpApiGoogleHotelsAdapter`<br>• `RateHawkEtgV3Adapter` (Soft + safety-locked Hard-Booking) | Credentials stored in AES-256-GCM `[platform].[TenantIntegrationSecrets]` (`••••last4` masked). Cache keys partitioned by `TenantId`. |
| **`IAccountingExportAdapter`** | • `GenericErpCsvXlsxAdapter` *(default)*<br>• `StormwarePohodaXmlAdapter` *(Czech §89 ZDPH, flag-isolated)*<br>• `XeroRestAdapter` *(UK/Global)*<br>• `DatevCsvAdapter` *(DACH)* · `LogoTigerXmlAdapter` *(TR)* | **0% POHODA coupling** in Cash-Flow or Treasury. Core emits neutral `AccountingJournalBatchDto`. |
| **`IFxRateProviderAdapter`** | • `EcbEuroFxAdapter` · `CnbCzAdapter`<br>• `BoeUkAdapter` · `TcmbTrAdapter` | Normalizes daily FX snapshots relative to each tenant's configured `BaseCurrency`. |
| **`ITenantStorageAdapter`** | • `LocalDiskTenantStorageAdapter`<br>• `GoogleDriveTenantAdapter`<br>• `S3CompatibleBlobTenantAdapter` *(S3 / R2 / Azure Blob)* | Strict chroot/prefix jail `MyDMCAI_Storage/{TenantSlug}/{Project}/{Tour}/` blocking `..` traversal. |
