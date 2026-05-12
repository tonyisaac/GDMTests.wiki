# MennoniteDNA — Database Map

This page documents the database schema, stored procedures, and data access patterns used by MennoniteDNA.

---

## Data Access Strategy

MennoniteDNA uses a **two-library approach**:

| Library | Scope | Purpose |
|---|---|---|
| **Entity Framework Core 10** | ASP.NET Identity tables only | Schema migrations; Identity user/role management |
| **Dapper** | All application data | Lightweight ORM for stored procedure calls; returns `dynamic` result sets |

Application business data is **never accessed via EF Core** — all reads and writes go through SQL Server **stored procedures** called with Dapper.

The active database is selected by matching the `ASPNETCORE_ENVIRONMENT` value to a connection string name (e.g., environment `Production` → connection string key `Production`).

---

## ASP.NET Identity Tables

These tables are created and managed by EF Core migrations (`CreateIdentitySchema`).

### `AspNetUsers`
Stores registered user accounts.

| Column | Type | Notes |
|---|---|---|
| `Id` | nvarchar(450) PK | GUID string |
| `UserName` | nvarchar(256) | |
| `NormalizedUserName` | nvarchar(256) | Unique index |
| `Email` | nvarchar(256) | |
| `NormalizedEmail` | nvarchar(256) | Index |
| `EmailConfirmed` | bit | Must be true to log in |
| `PasswordHash` | nvarchar(max) | PBKDF2 (new) or Base64 SHA-1 (legacy migration) |
| `SecurityStamp` | nvarchar(max) | |
| `ConcurrencyStamp` | nvarchar(max) | |
| `PhoneNumber` | nvarchar(max) | |
| `PhoneNumberConfirmed` | bit | |
| `TwoFactorEnabled` | bit | |
| `LockoutEnd` | datetimeoffset | |
| `LockoutEnabled` | bit | |
| `AccessFailedCount` | int | Lockout after 20 failures in 5 minutes |

### `AspNetRoles`
Stores named roles.

| Column | Type | Notes |
|---|---|---|
| `Id` | nvarchar(450) PK | |
| `Name` | nvarchar(256) | |
| `NormalizedName` | nvarchar(256) | Unique index |
| `ConcurrencyStamp` | nvarchar(max) | |

### `AspNetUserRoles`
Maps users to roles (many-to-many).

| Column | Type | Notes |
|---|---|---|
| `UserId` | nvarchar(450) PK, FK→AspNetUsers | |
| `RoleId` | nvarchar(450) PK, FK→AspNetRoles | |

### `AspNetUserClaims`
Custom claims attached to a user.

| Column | Type | Notes |
|---|---|---|
| `Id` | int PK (identity) | |
| `UserId` | nvarchar(450) FK→AspNetUsers | |
| `ClaimType` | nvarchar(max) | |
| `ClaimValue` | nvarchar(max) | |

### `AspNetRoleClaims`
Custom claims attached to a role.

| Column | Type | Notes |
|---|---|---|
| `Id` | int PK (identity) | |
| `RoleId` | nvarchar(450) FK→AspNetRoles | |
| `ClaimType` | nvarchar(max) | |
| `ClaimValue` | nvarchar(max) | |

### `AspNetUserLogins`
External login providers (e.g., Google, Microsoft).

| Column | Type | Notes |
|---|---|---|
| `LoginProvider` | nvarchar(128) PK | Max 128 chars |
| `ProviderKey` | nvarchar(128) PK | Max 128 chars |
| `ProviderDisplayName` | nvarchar(max) | |
| `UserId` | nvarchar(450) FK→AspNetUsers | |

### `AspNetUserTokens`
Tokens issued to users (password reset, email confirmation, etc.).

| Column | Type | Notes |
|---|---|---|
| `UserId` | nvarchar(450) PK, FK→AspNetUsers | |
| `LoginProvider` | nvarchar(128) PK | |
| `Name` | nvarchar(128) PK | |
| `Value` | nvarchar(max) | |

---

## Application Stored Procedures

All application data is accessed through these stored procedures via Dapper. Return types are `dynamic` (or `IEnumerable<dynamic>`) unless noted.

### Kit Management

| Stored Procedure | Parameters | Returns | Called By |
|---|---|---|---|
| `GetMyKitGroups` | `@UserName` | Kit groups list | `KitListController` |
| `GetKitList` | `@KitGroupId`, `@ShowInactive`, `@UserName` | Kit list rows | `KitListController` |
| `GetKitDetails` | `@KitId`, `@UserName` | Single kit record | `KitDetailsController`, `MatchListChartController`, `MatchDetailsController` |
| `GetRawDataVersionsForKit` | `@KitId` | Upload version rows | `KitDetailsController`, `MatchListChartController` |
| `SetCurrentRawDataUpload` | `@KitId`, `@RawDataUploadsId`, `@UserName` | — | `KitDetailsController` (admin only) |

### Match Data

| Stored Procedure | Parameters | Returns | Called By |
|---|---|---|---|
| `GetMatchDetails` | `@KitId`, `@MatchKitId`, `@UserName` | Chromosome segment rows | `MatchListChartController`, `MatchDetailsController` |
| `GetMatchMatchDetails` | `@KitId`, `@MatchKitId`, `@UserName` | Match's own match list | `MatchListChartController` |
| `GetMatchList` | `@KitId`, `@UserName` | Match kit IDs | `Utilities.IsMyMatch` |

### GEDCOM / Genealogy

| Stored Procedure | Parameters | Returns | Called By |
|---|---|---|---|
| `CreateStagedFile` | `@UserName`, `@FileName`, … | Staged file ID | `ImportGedcomController` |
| `GetGedcomElement` | `@ElementId` | Element XML + referenced elements | `ElementController` |
| `GetGedcomHistoryByAuthor` | `@UserName` | Edit history rows | `HistoryController` |

### Permissions

| Stored Procedure | Parameters | Returns | Called By |
|---|---|---|---|
| `CanViewAllKits` | `@UserName` | bool | `Utilities.IsAdmin` |
| `CanImportGedcoms` | `@UserName` | bool | `Utilities`, `CanManageGedcomHandler` |
| `CanViewKit` | `@KitId`, `@UserName` | bool | `Utilities.CanViewKit` |

### Database Maintenance

| Stored Procedure | Parameters | Returns | Called By | Timeout |
|---|---|---|---|---|
| `DatabaseFragmentation` | — | Index fragmentation rows | `Utilities.GetFragmentedIndexes` | Default |
| `DatabaseStartReorg` | `@TableName`, `@IndexName`, `@FragmentationPct` | — | `Utilities.ReorgIndex` | 7,200 s |

---

## Data Access Patterns

### Dapper Stored Procedure Pattern
All application queries follow this pattern:

```csharp
using var connection = new SqlConnection(connectionString);
var results = await connection.QueryAsync<dynamic>("StoredProcedureName",
    new { Param1 = value1, Param2 = value2 },
    commandType: CommandType.StoredProcedure,
    commandTimeout: 300);
```

### Long-Running Queries
`GetMatchDetails` and `GetMatchMatchDetails` use a **300-second command timeout** due to the potential volume of segment data.

`DatabaseStartReorg` uses a **7,200-second timeout** (2 hours).

### GEDCOM Element Caching
`ElementController` caches loaded GEDCOM elements in `IMemoryCache` (keyed by element ID) to avoid repeated database round-trips when navigating the GEDCOM Manager.

### Raw Data Upload Import
On GEDCOM import, `ImportGedcomController`:
1. Calls `CreateStagedFile` to create a staging record
2. Bulk-loads element rows into the database (bypassing row-by-row Dapper calls)

### Download Streaming
`GedcomStream` reads export data directly from SQL Server in a forward-only stream:
- Reads header from `wwwroot/xml/Header.xml`
- Streams body rows from the database in batches of 1,000
- Reads footer from `wwwroot/xml/Footer.xml`
- Reports progress to `DownloadProgressService` every 1,000 records

---

## Database Configuration

| Setting | Value |
|---|---|
| ORM (Identity) | Entity Framework Core 10 with `UseSqlServer` |
| ORM (Application) | Dapper 2.1.66 |
| Connection string key | Value of `ASPNETCORE_ENVIRONMENT` (e.g., `Production`) |
| Max request body | 100 MB (for raw DNA file uploads) |
| Download page size (Production) | 1,000 records |
| Download page size (Development) | 10,000 records |
| Max Excel rows per file | 1,000,000 |

---

## Related Pages

- [Architecture](Architecture)
- [Business Entities](BusinessEntities)
- [Dependencies](Dependencies)
