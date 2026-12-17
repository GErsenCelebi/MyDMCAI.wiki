# 09. MonsterASP Shared IIS Deployment & WebDeploy Runbook

## Proven MonsterASP Single-Site Architecture (`site84253`)
`MyDMC.ai` deploys cleanly to MonsterASP shared Windows IIS hosting as **one self-contained ASP.NET Core 10 + Next.js 16 static export WebDeploy payload**:

### Mandatory `.csproj` Invariants
```xml
<PropertyGroup>
  <StaticWebAssetsEnabled>false</StaticWebAssetsEnabled>
</PropertyGroup>

<Target Name="BuildUnoCrmTarget" BeforeTargets="BeforeBuild;ComputeFilesToPublish"
        Condition="('$(BuildUnoCrmOnBuild)' == 'true') and '$(UnoCrmHasBuilt)' != 'true'">
  <Exec WorkingDirectory="$(UnoCrmProjectDir)" Command="npm run build" />
  <!-- Sync exported SPA + KB assets to wwwroot once per MSBuild evaluation -->
  <PropertyGroup>
    <UnoCrmHasBuilt>true</UnoCrmHasBuilt>
  </PropertyGroup>
  <ItemGroup>
    <Content Remove="wwwroot\**" />
    <Content Remove="wwwroot\**\*" />
    <Content Include="wwwroot\**" CopyToPublishDirectory="PreserveNewest" />
  </ItemGroup>
</Target>
```

### Mandatory `.pubxml` Invariants (`MonsterASP_Modernized.pubxml`)
- `<AllowUntrustedCertificate>true</AllowUntrustedCertificate>` — prevents silent SSL certificate rotation failures on shared IIS hosts.
- `<DeployIisAppPath>site84253</DeployIisAppPath>` — deploys directly to the **exact IIS site root** (**never** `site84253/wwwroot`).
- `<EnableMsDeployAppOffline>true</EnableMsDeployAppOffline>` + `<TakeAppOffline>true</TakeAppOffline>` — safely releases `w3wp.exe` locks during binary update.
- `<ExcludeApp_Data>false</ExcludeApp_Data>` + `App_Data/Tenants/{Slug}/` — protects uploaded tenant files across SPA rebuilds.
