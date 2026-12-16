# 09. Deployment Topology — Single Static SPA, MonsterASP Windows IIS & Cloud Scale

## 1. Unlimited White-Label Tenants from a Single Deployment Artifact
- **Single Next.js 16 Static Build (`output: 'export'`):** Hosted inside `MyDmc.Api/wwwroot` using `<StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>`, a single `BeforeBuild;ComputeFilesToPublish` MSBuild target guarded by `<SpaHasBuilt>true</SpaHasBuilt>`, and dynamic `<Content Include="wwwroot\**" CopyToPublishDirectory="PreserveNewest" />`.
- **Wildcard / Multi-Domain Binding:** `*.mydmc.ai` (plus verified partner CNAME domains) point to the same edge endpoint; `/api/tenant/bootstrap` transforms branding, currencies, and enabled modules dynamically at runtime.
- **WebDeploy Hardening:** Enforces `<AllowUntrustedCertificate>true</AllowUntrustedCertificate>` and exact IIS site-root `<DeployIisAppPath>` (never appending `/wwwroot`).
- **Zero-Daemon Infrastructure Compatibility:** Uses MSSQL `[dbo].[MyDmc_DistributedCache]`, MSSQL Transactional Outbox, and in-process `.NET 10` SIMD `fp16` `[ai].[AiVectorIndex]`, running natively on MonsterASP shared/semi-dedicated Windows IIS today and scaling seamlessly to Azure/AWS containers tomorrow.
