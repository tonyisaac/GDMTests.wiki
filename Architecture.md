# MennoniteDNA — Application Architecture

## Overview

MennoniteDNA is a hybrid **ASP.NET Core** web application (MVC + Razor Pages) targeting **.NET 10**. It is a genealogy and DNA analysis platform built for Mennonite family research. Authenticated users can manage DNA kits (autosomal raw data files), view chromosome-level segment match data, manage GEDCOM genealogy files, and search a full-text Lucene-indexed genealogy database.

The application is hosted on **Azure App Service** and uses **Azure Key Vault** for secrets management.

---

## Feature Domains

The application has two distinct feature domains:

### 1. DNA Kit Management
- **Kit List** — view, filter, and download lists of DNA kits
- **Kit Details** — view and update kit metadata; manage raw data upload versions
- **Match List / Chart** — chromosome browser–style visualization of segment matches
- **Match Details** — side-by-side comparison of two kits' shared chromosome segments

### 2. Genealogy / GEDCOM Management
- **GEDCOM Import** — upload, parse, and stage GEDCOM files into the database
- **GEDCOM Export** — stream a GEDCOM export file asynchronously via a background service
- **GEDCOM Manager** — single-page Vue.js application for browsing, searching, and editing genealogy records
- **Full-Text Search** — Lucene-indexed search across individuals, families, sources, and repositories
- **Element History** — per-element version history tracking

---

## Application Layers

```
┌──────────────────────────────────────────────────────────────┐
│                        Browser Client                        │
│  MVC Razor Views  │  Vue.js SPA (GedcomManager)  │  jsGrid  │
└──────────┬──────────────────────────┬───────────────────────-┘
           │ HTTP/HTTPS               │ Axios (api/*)
┌──────────▼──────────────────────────▼───────────────────────┐
│                    ASP.NET Core Web Host                     │
│                                                              │
│  Middleware Pipeline:                                        │
│    RequestLoggerMiddleware → HTTPS Redirect → Static Files   │
│    → Routing → Authentication → Authorization → Endpoints   │
│                                                              │
│  ┌─────────────────────┐  ┌──────────────────────────────┐  │
│  │   MVC Controllers   │  │  API / Razor Page Controllers │  │
│  │  (HTML responses)   │  │  (JSON responses)             │  │
│  └──────────┬──────────┘  └──────────────┬───────────────┘  │
│             │                            │                   │
│  ┌──────────▼────────────────────────────▼───────────────┐  │
│  │                   Service Layer                        │  │
│  │  Utilities │ TemplateEmailSender │ GedcomDocument     │  │
│  │  GedcomSearch │ GedcomBuildIndex │ GedcomStream       │  │
│  │  StagedDownloadBackgroundService │ DownloadProgressSvc│  │
│  └──────────┬────────────────────────────────────────────┘  │
│             │                                                 │
│  ┌──────────▼────────────────────────────────────────────┐  │
│  │                   Data Access Layer                    │  │
│  │  EF Core (Identity tables only)                       │  │
│  │  Dapper + Stored Procedures (application data)        │  │
│  └──────────┬────────────────────────────────────────────┘  │
└─────────────┼────────────────────────────────────────────────┘
              │
┌─────────────▼────────────────────────────────────────────────┐
│                SQL Server Database                            │
│  ASP.NET Identity tables  │  Application tables & SPs        │
└──────────────────────────────────────────────────────────────┘
```

---

## Controllers

### MVC Controllers (HTML Views)

| Controller | Route Prefix | Auth Required | Description |
|---|---|---|---|
| `HomeController` | `/` | Partial | Landing page, static informational pages, database index maintenance |
| `KitListController` | `/KitList` | Yes | Kit group and kit listing; Excel export |
| `KitDetailsController` | `/KitDetails/{id}` | Yes | Kit metadata, raw data upload version management |
| `MatchListChartController` | `/MatchListChart/{kitId}` | Yes | Chromosome match chart; triangulation support |
| `MatchDetailsController` | `/MatchDetails/{kitId}/{matchKitId}` | Yes | Side-by-side chromosome segment comparison |
| `ImportGedcomController` | `/ImportGedcom` | Yes | GEDCOM file upload and staging |

### API Controllers (JSON)

| Controller | Route Prefix | Auth Required | Description |
|---|---|---|---|
| `DownloadsController` | `api/Downloads` | Yes | Async GEDCOM download queue, status polling, file serving |
| `LuceneSearchMcpController` | `mcp` | Partial* | MCP (Model Context Protocol) endpoint for AI agent genealogy search |
| `ElementController` | `api/GedcomElements` | Yes | GEDCOM element retrieval with reference resolution and memory caching |
| `SearchController` | `api/Search` | Yes | Lucene full-text search for individuals, families, sources |
| `HistoryController` | `api/History` | Yes | GEDCOM element edit history |

*`LuceneSearchMcpController` is `[AllowAnonymous]` at class level; authorization is enforced in code. In Development only, accepts `X-MCP-API-Key` header.

### Razor Pages

| Page | Auth Required | Description |
|---|---|---|
| `GedcomManager.cshtml` | Yes | Shell page hosting the Vue.js GEDCOM Manager SPA |

---

## Frontend Architecture

The DNA kit pages use server-rendered **Razor Views** with **jsGrid** for tabular data.

The GEDCOM Manager is a **Vue 3 single-page application** bundled by **Webpack 5** and embedded in a Razor Page shell.

| Technology | Version | Role |
|---|---|---|
| Vue 3 | 3.5.24 | Component framework |
| Webpack 5 | 5.102.1 | Module bundler |
| Axios | 1.15.2 | HTTP client for API calls |
| Babel | 7.28.5 | JavaScript transpilation |
| TypeScript / ts-loader | 9.5.4 | TypeScript support |
| jsGrid | — | DNA kit list grid (legacy pages) |

**Entry point:** `wwwroot/js/GedcomManager.js`  
**Output bundle:** `wwwroot/dist/bundle.js`

See [BusinessEntities](BusinessEntities) for the full list of Vue components.

---

## Authentication & Authorization

- **Identity provider:** ASP.NET Core Identity backed by SQL Server (`ApplicationDbContext`)
- **Password hashing:** Custom `PasswordHasherWithOldMembershipSupport` — supports legacy SHA-1 (ASP.NET Membership) hashes for migrated accounts; new accounts use PBKDF2
- **Email confirmation:** Required for new accounts
- **Lockout:** 20 failed attempts within 5 minutes
- **Password reset tokens:** Valid for 7 days
- **API paths** (`/api/*`, `/mcp/*`) return HTTP 401/403 instead of redirect-to-login

### Authorization Policies

| Policy | Handler | Mechanism |
|---|---|---|
| `"CanManageGedcom"` | `CanManageGedcomHandler` | Calls SP `CanImportGedcoms` |

### Permission Utilities (`IUtilities`)

| Method | Stored Procedure | Description |
|---|---|---|
| `IsAdmin(userName)` | `CanViewAllKits` | User can view all DNA kits |
| `CanImportGedcoms(userName)` | `CanImportGedcoms` | User can import GEDCOM files |
| `CanViewKit(kitId, userName)` | `CanViewKit` | User can access a specific kit |
| `IsMyMatch(kitId, matchKitId, userName)` | `GetMatchList` | Match kit appears in the user's match list |

---

## Background Services

### `StagedDownloadBackgroundService`
A hosted service (`IHostedService`) that manages one-at-a-time async file download jobs:
- Uses an unbounded `Channel<QueuedDownloadWorkItem>` as a work queue
- Only one download active at a time; subsequent requests are rejected until the queue is clear
- Supports cancellation via `DownloadsController`

### `DownloadProgressService`
An in-memory singleton tracking download progress per `downloadId`:
- Stores phase, record counts, completion status, error state, and the staged file path
- Polled by the frontend via `api/Downloads/DownloadGedcomStatus`

---

## Key External Integrations

| Integration | Purpose |
|---|---|
| **Azure Key Vault** | Secrets management (connection strings, SMTP credentials, API keys) |
| **Azure App Configuration** | Runtime configuration |
| **Azure App Service** | Application hosting |
| **SMTP** (port 587, SSL) | Transactional email via `TemplateEmailSender` |
| **Lucene.NET** | Full-text genealogy search index (stored in `LuceneFolder` directory) |
| **Model Context Protocol (MCP)** | Allows AI agents (e.g., GitHub Copilot) to query the genealogy search engine |

---

## Configuration

The active connection string key is determined by the environment name (`ASPNETCORE_ENVIRONMENT`). For example, in Production the connection string named `Production` is used.

| Configuration Key | Source | Purpose |
|---|---|---|
| `KeyVaultEndpoint` | `appsettings.json` | Azure Key Vault URI |
| `Development` / `Production` | Key Vault / appsettings | Database connection strings |
| `SMTPUserName`, `SMTPPassword`, `SMTPServer` | Key Vault | Email credentials |
| `LuceneFolder` | Key Vault / appsettings | Path to Lucene index directory |
| `McpAuth:ApiKey`, `McpAuth:HeaderName` | Key Vault | MCP API key (Development only) |
| `EPPlus.ExcelPackage.License` | `appsettings.json` | EPPlus non-commercial license declaration |

---

## Related Pages

- [Business Entities](BusinessEntities)
- [Database Map](DatabaseMap)
- [Dependencies](Dependencies)
