Please visit the GRANDMA Database Manager Testing page here: https://github.com/tonyisaac/GDMTests/wiki/GRANDMA-Database-Manager-Testing

---

## Architecture Documentation

The following pages document the architecture of the MennoniteDNA application.

### [Architecture](Architecture)
High-level overview of the application. Covers:
- Feature domains (DNA Kit Management, Genealogy/GEDCOM Management)
- Application layers (Web, Service, Data)
- Controllers and API endpoints
- Frontend architecture (Razor Views + Vue.js SPA)
- Authentication and authorization model
- Background services
- External integrations (Azure Key Vault, Lucene, SMTP, MCP)
- Configuration keys

### [Business Entities](BusinessEntities)
Data and UI entities used throughout the application. Covers:
- DNA domain models (Kit, Kit Group, Raw Data Upload, DNA Segment Match, SNP/RSID)
- Genealogy domain models (Individual, Family, Source, Repository, GEDCOM Element)
- Server-side C# view models (`KitListViewModel`, `KitDetailsViewModel`, `MatchDetailsViewModel`)
- Vue.js components organized by functional group (Search, Record Display, Fields, History, Downloads)

### [Database Map](DatabaseMap)
Database schema and data access patterns. Covers:
- Data access strategy (EF Core for Identity, Dapper for application data)
- ASP.NET Identity table schemas (`AspNetUsers`, `AspNetRoles`, etc.)
- All application stored procedures with parameters, return values, and callers
- Data access patterns and timeout configurations
- GEDCOM element caching strategy

### [Dependencies](Dependencies)
All external and local dependencies. Covers:
- NuGet packages (Azure SDK, ASP.NET Core, Dapper, EPPlus, SharpZipLib, etc.)
- Local sibling project references (DNACompare, GedcomUtil, LuceneSearch, TriangulatedGroups)
- Frontend npm packages (Vue 3, Webpack 5, Axios, Babel, TypeScript)
- Dependency relationship diagram

### [GEDCOM Import Modifications](Gedcom-Import-Modifications)
Outline of all transformations `ImportGedcom` applies while loading GEDCOM data. Covers:
- input normalization
- person/family event normalization
- place reference enrichment
- estimated birth/marriage metadata and logging
