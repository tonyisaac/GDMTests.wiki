# MennoniteDNA — Dependencies

This page documents the NuGet packages, local project references, and frontend npm packages used by MennoniteDNA.

---

## .NET / NuGet Packages

### Azure Integration

| Package | Version | Purpose |
|---|---|---|
| `Azure.Extensions.AspNetCore.Configuration.Secrets` | 1.4.0 | Loads Azure Key Vault secrets as ASP.NET Core configuration |
| `Azure.Identity` | 1.17.1 | `DefaultAzureCredential` for passwordless Azure authentication |
| `Azure.Security.KeyVault.Certificates` | 4.8.0 | Azure Key Vault certificate client |
| `Azure.Security.KeyVault.Secrets` | 4.8.0 | Azure Key Vault secrets client |
| `Microsoft.AspNetCore.AzureAppServices.HostingStartup` | 10.0.3 | Azure App Service hosting integration (logging, config) |
| `Microsoft.Extensions.Configuration.AzureAppConfiguration` | 8.5.0 | Azure App Configuration provider |

### ASP.NET Core & Entity Framework Core

| Package | Version | Purpose |
|---|---|---|
| `Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore` | 10.0.3 | Developer exception page for EF Core errors |
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | 10.0.3 | EF Core store for ASP.NET Identity |
| `Microsoft.AspNetCore.Identity.UI` | 10.0.3 | Pre-built Identity Razor UI pages |
| `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` | 10.0.3 | Hot-reload Razor view compilation (Development) |
| `Microsoft.EntityFrameworkCore` | 10.0.3 | ORM — used exclusively for Identity schema |
| `Microsoft.EntityFrameworkCore.SqlServer` | 10.0.3 | SQL Server EF Core provider |
| `Microsoft.EntityFrameworkCore.Tools` | 10.0.3 | EF Core CLI tooling (migrations, scaffolding) |

### Data Access

| Package | Version | Purpose |
|---|---|---|
| `Dapper` | 2.1.66 | Lightweight micro-ORM for stored procedure calls |

### Caching

| Package | Version | Purpose |
|---|---|---|
| `Microsoft.Extensions.Caching.Memory` | 10.0.3 | In-memory cache for GEDCOM element objects |

### Excel / Office

| Package | Version | Purpose |
|---|---|---|
| `EPPlus` | 8.4.2 | Generates `.xlsx` Excel workbooks (kit list download) |
| `DocumentFormat.OpenXml` | 3.4.1 | Open XML SDK (dependency of EPPlus) |

### Serialization

| Package | Version | Purpose |
|---|---|---|
| `Newtonsoft.Json` | 13.0.4 | JSON serialization (alongside System.Text.Json) |

### Compression / File Handling

| Package | Version | Purpose |
|---|---|---|
| `SharpZipLib` | 1.4.2 | Decompresses `.zip` and `.gz` raw DNA data files on upload |

### Networking

| Package | Version | Purpose |
|---|---|---|
| `System.Net.Http` | 4.3.4 | HTTP client (explicit reference) |

### Text Processing

| Package | Version | Purpose |
|---|---|---|
| `System.Text.RegularExpressions` | 4.3.1 | Regex (explicit reference) |

---

## Local Project References

These are sibling projects in the solution referenced directly by `MennoniteDNA.csproj`:

| Project | Path | Purpose |
|---|---|---|
| `DNACompare` | `DNAUtilities/DNACompare/DNACompare.csproj` | DNA kit comparison logic |
| `GedcomUtil` | `DNAUtilities/Gedcom/GedcomUtil.csproj` | GEDCOM file parsing; provides `GedcomDocument` singleton |
| `LuceneSearch` | `DNAUtilities/LuceneSearch/LuceneSearch.csproj` | Lucene.NET full-text search; provides `GedcomSearch` and `GedcomBuildIndex` singletons |
| `TriangulatedGroups` | `DNAUtilities/TriangulatedGroups/TriangulatedGrouops.csproj` | DNA triangulated group processing |

---

## Frontend (npm) Packages

Managed via `package.json`. The frontend toolchain builds the Vue.js GEDCOM Manager SPA.

### Runtime Dependencies

| Package | Version | Purpose |
|---|---|---|
| `vue` | 3.5.24 | Vue 3 component framework |
| `axios` | 1.15.2 | HTTP client for API calls from the SPA |

### Build / Dev Dependencies

| Package | Version | Purpose |
|---|---|---|
| `webpack` | 5.102.1 | Module bundler |
| `webpack-cli` | — | Webpack command-line interface |
| `vue-loader` | 17.4.2 | Webpack loader for `.vue` single-file components |
| `vue-style-loader` | — | Injects component CSS into the bundle |
| `css-loader` | — | Resolves CSS `@import` and `url()` statements |
| `@babel/core` | 7.28.5 | JavaScript transpiler core |
| `@babel/preset-env` | — | Babel preset for modern JS targets |
| `babel-loader` | — | Webpack loader for Babel |
| `ts-loader` | 9.5.4 | Webpack loader for TypeScript |

---

## Key Architectural Dependencies

The following diagram shows how the major dependencies relate to the application layers:

```
MennoniteDNA (web app)
├── Azure SDK (Azure.Identity, Key Vault, App Configuration)
│     └── Secrets, certificates, and config loaded at startup
├── ASP.NET Core Identity + EF Core → SQL Server
│     └── User account management only
├── Dapper → SQL Server
│     └── All application business data via stored procedures
├── DNACompare (local project)
│     └── Kit comparison algorithms
├── GedcomUtil (local project)
│     └── GEDCOM file parsing → GedcomDocument singleton
├── LuceneSearch (local project)
│     └── Full-text index → GedcomSearch + GedcomBuildIndex singletons
├── TriangulatedGroups (local project)
│     └── DNA triangulation logic
├── SharpZipLib
│     └── Raw DNA file decompression (.zip, .gz)
├── EPPlus
│     └── Excel export for kit lists
└── Frontend (Webpack build)
      ├── Vue 3 (GEDCOM Manager SPA)
      └── Axios (API calls to /api/* endpoints)
```

---

## Related Pages

- [Architecture](Architecture)
- [Business Entities](BusinessEntities)
- [Database Map](DatabaseMap)
