# ImportGedcom GEDCOM Modification Outline

## 1. Import Pipeline (High-Level)
1. Load GEDCOM into XML.
2. Normalize raw input whitespace before parsing.
3. Build element/place indexes.
4. Import external place master data into the GEDCOM document.
5. Enhance each GEDCOM element (`INDI`, `FAM`, others).
6. Estimate missing birth dates.
7. Estimate missing marriage dates.

## 2. Pre-Parse Input Normalization
- Replaces tab characters with spaces.
- Collapses repeated consecutive spaces into a single space.

## 3. Place Master Data Injection
- Adds `_PLAC` elements from `GMPlace.txt`.
- Adds additional `_PLAC` elements from `BK Locations.txt` if not already present by place name.
- Assigns IDs as `P{number}`.
- Sets place `TYPE`:
  - `Ship` when name starts with `S. S.` or contains `arrived`.
  - otherwise `Location`.
- Adds `MAP/LATI/LONG` when coordinates exist (coordinates normalized to 4 decimal places).

## 4. Global Element Cleanup/Normalization
- Moves `PLAC/NOTE` children up to the parent event.
- Removes all `QUAY` descendants.
- Removes all `_ITALIC` and `_PAREN` descendants.
- Normalizes `DATE` values:
  - Month aliases: `SEPT -> SEP`, `APRI -> APR`, `NOVE -> NOV`.
  - Leading-comma day format: `DD, MMM YYYY -> DD MMM YYYY`.
  - Full dates with explicit day are reformatted to `dd MMM yyyy`.
  - Month/year-only dates are case-normalized (e.g., `october 1900 -> October 1900`, `oct 1900 -> Oct 1900`).

## 5. `INDI` Transformations
### 5.1 AFN extraction/removal behavior
- Scans `AFN` elements and harvests compact code-like values into an in-memory note map used during DB import.
- Ignores numeric-only AFN values.
- Removes an `AFN` element when all parsed values were accepted (with specific safeguards, e.g., keeps mixed numeric scenarios).

### 5.2 Tag normalization and cleanup
- Renames `_INTE` to `BURI`.
- Removes `_NMAR`.
- Removes empty `BIRT` elements (those with no child elements).

### 5.3 Adoption normalization
- Converts `_ADPM` and `_ADPF` event content into `ADOP`.
- Ensures `FAMC/ADOP` child markers exist (`WIFE` for `_ADPM`, `HUSB` for `_ADPF`).
- Merges duplicate `ADOP` events that share the same date:
  - keeps/merges `DATE` and `PLAC`,
  - de-duplicates `SOUR` by ID,
  - de-duplicates `FAMC` by reference,
  - removes merged duplicate events.

### 5.4 Reference and alias enrichment
- Inserts `REFN` with the numeric GEDCOM ID (ID minus first character) and `TYPE=GNUM`.
- If a `REFN` has value `000zz`, tries to parse `NOTE` text for `#<number>` and adds `ALIA idref="I<number>"` when target exists.
- For REFN values matching the code pattern `^(?:[A-Z0-9]{3}[A-Za-z]{2}|#{3}[A-Za-z]{2})$`, ensures `TYPE=GCOD`.

### 5.5 Place reference enrichment
- For each `PLAC` with a known place name:
  - ensures nested `_PLAC` exists,
  - sets `_PLAC/@idref` to canonical `P...` place ID.
- Removes `PLAC/MAP` from person events.
- Logs unresolved place names to `PlacesNotFound.txt`.

## 6. `FAM` Transformations
### 6.1 Marriage event canonicalization
- Treats these as marriage variants and converts them into `MARR` events:
  - `_COML` -> `TYPE=Common Law` (priority 400), may use attribute value as `PLAC`.
  - `_NMR`/`_NMAR` -> `TYPE=Never Married` (priority 300), may use attribute value as `PLAC`.
  - `_MSTAT` -> `TYPE=<status>` (`Partners` normalized to `Never Married`, priority 300).
  - `_MARRIED` `Y/N` -> `TYPE=Married/Never Married` (priority 200/300).
- For bare `MARR` with no `DATE`, `PLAC`, or `TYPE`, adds `TYPE=Unknown` (temporary priority marker used during merge).

### 6.2 Adjacent marriage block merge
- Merges adjacent marriage-like events with rules:
  - match by same `DATE` where present,
  - otherwise match by deep equivalence while ignoring metadata tags (`_EST`, `_DERIV`),
  - variant events without date can merge into most recent pending marriage.
- Merge behavior:
  - keeps preferred `TYPE` by highest priority,
  - keeps preferred `PLAC` by longest textual value,
  - de-duplicates `SOUR` using key: normalized source ID + PAGE set,
  - adds non-duplicate child nodes.
- Removes temporary merge metadata (`_variant`, `_priority`) before writing back.

### 6.3 Marriage status normalization
- Normalizes root-level `_MARRIED` and `_MSTAT` into the first `MARR/TYPE` when applicable.
- Removes `_MARRIED` and `_MSTAT` after normalization.

### 6.4 Marriage quality/pass ordering
- For each `MARR`, if effectively empty, adds `TYPE=Unknown`.
- De-duplicates `SOUR` entries again.
- Reorders child tags to: `DATE`, `PLAC`, `TYPE`, `SOUR`, then all others.
- Applies place reference enrichment (`PLAC/_PLAC@idref`, remove `MAP`, unresolved-place logging).

## 7. Estimated Date Augmentation
### 7.1 Birth estimate insertion (`INDI` without `BIRT/DATE`)
- Attempts estimation in this order:
  1. Younger sibling birth - 1 year.
  2. Older sibling birth + 1 year.
  3. Mother birth + 30 years.
  4. Father birth + 30 years.
  5. Spouse birth (+0 years).
  6. Child birth - 30 years.
  7. Individual death - 70 years.
- Unresolved records from pass 1 are retried in pass 2.
- If estimated:
  - creates `BIRT` if missing,
  - sets/updates `_EST value="dd MMM yyyy"`,
  - sets/updates sibling `_DERIV value="...rule..."`.
- Logs each outcome to `BirthDateEstimates.txt`.

### 7.2 Marriage estimate insertion (`FAM` without `MARR/DATE`)
- Attempts estimation in this order:
  1. Child birth minus index-based years (first child -1 year, second -2 years, etc.).
  2. Previous marriage context from either spouse:
	 - previous family divorce + 1 year, else
	 - previous spouse death + 1 year.
  3. Younger spouse birth + 25 years.
- If estimated:
  - creates `MARR` if missing,
  - sets/updates `_EST` and `_DERIV` as above.
- Logs each outcome to `MarriageDateEstimates.txt`.

## 8. Metadata Write Rules for Estimated Events
- `_EST` is created if missing and always updated.
- `_DERIV` is created/updated as a sibling element after `_EST`.

## 9. Non-GEDCOM Side Effects (for traceability)
- Writes logs to console.
- Writes estimate audit files and missing-place file.
- Optionally truncates/reloads database tables when run with `UpdateDatabase`.
