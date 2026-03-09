Here's the full detailed explanation of everything:

---

# Full-Text Search (FTS) Implementation — Complete Reference

## Part 1: The FTS Catalog and Indexes

### Full-Text Catalog

```sql
IF NOT EXISTS (
    SELECT 1
    FROM sys.fulltext_catalogs
    WHERE name = N'FTC_UnifiedSearch'
)
BEGIN
    CREATE FULLTEXT CATALOG FTC_UnifiedSearch AS DEFAULT;
END
```

A Full-Text Catalog is a logical container that groups all your full-text indexes together. `FTC_UnifiedSearch` is the name we chose. `AS DEFAULT` means any new full-text index created without specifying a catalog will automatically go into this one. The `IF NOT EXISTS` guard makes the script idempotent — safe to run multiple times.

### Full-Text Indexes

Each table that needs text search gets its own full-text index. A table can only have one full-text index, which is why we `DROP` any existing one before creating. Each index must reference a unique, non-nullable, single-column index on the table (the `KEY INDEX`).

**Language codes explained:**
- `LANGUAGE 1050` — Croatian. Used for columns containing Croatian text (names, surnames, descriptions). The FTS engine applies Croatian word-breaking, stemming, and stop-word rules. Searching "auto" would also match "automobil", "autom", etc.
- `LANGUAGE 1033` — English. Used for columns containing English text (NameForeign on Items). English stemming rules apply.
- `LANGUAGE 0` — Neutral. No language-specific word-breaking. Used for codes, emails, phone numbers — data that should be matched exactly as typed, not linguistically interpreted.

**`CHANGE_TRACKING AUTO`** means SQL Server automatically detects when rows are inserted, updated, or deleted in the base table and updates the full-text index in the background. No manual population commands are needed. When you first create the index, an initial full population starts automatically.

#### Partners Index

```sql
CREATE FULLTEXT INDEX ON dbo.Partners
(
    FullName LANGUAGE 1050,
    Mail LANGUAGE 0,
    Phone LANGUAGE 0,
    Code LANGUAGE 0
)
KEY INDEX PK_Partners
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Four columns indexed. `FullName` uses Croatian because partner names are in Croatian. `Mail`, `Phone`, and `Code` use neutral because they're structured data — an email like "ivan@firma.hr" shouldn't be stemmed.

#### Contacts Index

```sql
CREATE FULLTEXT INDEX ON dbo.Contacts
(
    FullName LANGUAGE 1050,
    Mail LANGUAGE 0,
    MobilePhone LANGUAGE 0,
    Phone LANGUAGE 0
)
KEY INDEX PK_Contacts
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Same pattern as Partners. Contact names are Croatian, communication data is neutral.

#### Items Index

```sql
CREATE FULLTEXT INDEX ON dbo.Items
(
    FullName LANGUAGE 1050,
    Code LANGUAGE 0,
    NameFriendly LANGUAGE 1050,
    NameForeign LANGUAGE 1033,
    SupplierItemCode LANGUAGE 0
)
KEY INDEX PK_Items
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

The most complex index — three different languages. `FullName` and `NameFriendly` are Croatian product names. `NameForeign` is the English product name (from foreign suppliers). `Code` and `SupplierItemCode` are alphanumeric identifiers — neutral.

#### ItemCategories Index

```sql
CREATE FULLTEXT INDEX ON dbo.ItemCategories
(
    Name LANGUAGE 1050,
    Code LANGUAGE 0
)
KEY INDEX PK_ItemCategories
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Category name is Croatian text, code is a structured identifier.

#### Resources Index

```sql
CREATE FULLTEXT INDEX ON dbo.Resources
(
    Name LANGUAGE 1050
)
KEY INDEX PK_Resources
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Single column — resource names in Croatian.

#### TenantOrganizationUnits Index

```sql
CREATE FULLTEXT INDEX ON dbo.TenantOrganizationUnits
(
    Name LANGUAGE 1050
)
KEY INDEX PK_TenantOrganizationUnits
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Organization unit names in Croatian. Note: the table is `TenantOrganizationUnits`, not `AbpOrganizationUnits` — this is a custom entity mapped in `BIDbContext`.

#### Persons Index

```sql
CREATE FULLTEXT INDEX ON dbo.Persons
(
    Name LANGUAGE 1050,
    Surname LANGUAGE 1050
)
KEY INDEX PK_Persons
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Both name and surname are Croatian. When searching "Ivan", FTS searches both columns independently, so it finds people where either the first name or surname matches.

#### Projects Index

```sql
CREATE FULLTEXT INDEX ON dbo.Projects
(
    Code LANGUAGE 0
)
KEY INDEX PK_Projects
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Projects are identified by a short code (e.g., "A12345"). Neutral language since it's an alphanumeric identifier.

#### AbpUsers Index

```sql
CREATE FULLTEXT INDEX ON dbo.AbpUsers
(
    UserFullName LANGUAGE 1050,
    EmailAddress LANGUAGE 0,
    PhoneNumber LANGUAGE 0,
    MobilePhoneNumber LANGUAGE 0,
    ShortPhoneNumber LANGUAGE 0
)
KEY INDEX PK_AbpUsers
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

User's full name is Croatian. All contact information (email, phones) is neutral. Five columns indexed — the most of any table except Items.

#### Documents Index

```sql
CREATE FULLTEXT INDEX ON dbo.Documents
(
    DocumentDisplayNumber LANGUAGE 0
)
KEY INDEX PK_Documents
ON FTC_UnifiedSearch
WITH CHANGE_TRACKING AUTO;
```

Document display numbers (e.g., "NAR-2024-001234") are structured identifiers — neutral language. This was the last index added. Without it, `EF.Functions.FreeText(d.DocumentDisplayNumber, ...)` in `DocumentSearchFilter` would throw a SQL error because FreeText requires a full-text index on the column.

---

## Part 2: The SearchFilter Classes (C# with EF.Functions.FreeText)

### How FreeText works in EF Core

`EF.Functions.FreeText(column, searchText)` translates to SQL Server's `FREETEXT(column, 'searchText')`. It's a boolean predicate — returns true if the column matches the search text using natural language matching. It requires a full-text index on the column.

**Before (Contains):**
```csharp
query = query.Where(x => x.FullName.Contains(textPart));
// SQL: WHERE FullName LIKE '%textPart%'  (full table scan)
```

**After (FreeText):**
```csharp
query = query.Where(x => EF.Functions.FreeText(x.FullName, trimmed));
// SQL: WHERE FREETEXT(FullName, 'trimmed')  (inverted index seek)
```

The `+` split pattern creates AND logic — each part adds another `.Where()`:
```csharp
// Search: "ivan+zagreb" → two Where clauses chained
// SQL: WHERE FREETEXT(FullName, 'ivan') AND FREETEXT(FullName, 'zagreb')
```

Nullable columns need a null guard: `(x.Mail != null && EF.Functions.FreeText(x.Mail, trimmed))`. While `FREETEXT(NULL, 'term')` returns false in SQL, the null check avoids potential EF Core translation issues.

### PartnerSearchFilter

```csharp
query = query.Where(p => EF.Functions.FreeText(p.FullName, trimmed)
    || (p.Mail != null && EF.Functions.FreeText(p.Mail, trimmed))
    || (p.Phone != null && EF.Functions.FreeText(p.Phone, trimmed))
    || EF.Functions.FreeText(p.Code, trimmed));
```

Searches four FTS-indexed columns. Previously only searched `FullName` with `Contains`. Now matches across name, email, phone, and code. The authorization filter (OrgUnit/Province/UserResponsible) is unchanged — it's not text search.

### ContactSearchFilter

```csharp
query = query.Where(c =>
    EF.Functions.FreeText(c.FullName, trimmed)
    || (c.Mail != null && EF.Functions.FreeText(c.Mail, trimmed))
    || (c.MobilePhone != null && EF.Functions.FreeText(c.MobilePhone, trimmed))
    || (c.Phone != null && EF.Functions.FreeText(c.Phone, trimmed)));
```

Searches four columns. Previously only `FullName`. The authorization filter works through the Partner navigation property — unchanged.

### ItemSearchFilter

```csharp
query = query.Where(i => EF.Functions.FreeText(i.FullName, trimmed)
    || (i.NameFriendly != null && EF.Functions.FreeText(i.NameFriendly, trimmed))
    || (i.NameForeign != null && EF.Functions.FreeText(i.NameForeign, trimmed))
    || (i.SupplierItemCode != null && EF.Functions.FreeText(i.SupplierItemCode, trimmed))
    || EF.Functions.FreeText(i.Code, trimmed));
```

The biggest improvement. Previously had a tenant-specific branch (`if TenantId == 2` searched extra columns, others only searched `FullName`). Now all tenants search all five indexed columns uniformly. The tenant-specific logic was removed.

### ItemCategorySearchFilter

```csharp
query = query.Where(x =>
    EF.Functions.FreeText(x.Name, trimmed)
    || EF.Functions.FreeText(x.Code, trimmed));
```

Previously searched `(x.Code + "-" + x.Name).Contains(textPart)` — a computed expression that couldn't use any index. Now searches each column independently with FTS. The display still shows `Code + "-" + Name` in the Select projection.

### OrganizationUnitSearchFilter

```csharp
query = query.Where(x => EF.Functions.FreeText(x.Name, trimmed));
```

Simple replacement — one column, `Name.Contains()` became `FreeText(Name)`.

### PersonSearchFilter

```csharp
query = query.Where(x =>
    EF.Functions.FreeText(x.Name, trimmed)
    || EF.Functions.FreeText(x.Surname, trimmed));
```

Previously searched `(x.Name + " " + x.Surname).Contains(textPart)` — a computed expression. Now searches each column independently. Searching "Ivan" matches both first names and surnames containing "Ivan".

### ProjectSearchFilter

```csharp
query = query.Where(p => EF.Functions.FreeText(p.Code, trimmed));
```

Simple replacement — `Code.Contains()` became `FreeText(Code)`. The OrgUnit authorization filter (WhereIf) is unchanged.

### ResourceSearchFilter

```csharp
query = query.Where(x => EF.Functions.FreeText(x.Name, trimmed));
```

Simple replacement — one column.

### UserSearchFilter

```csharp
query = query.Where(u => EF.Functions.FreeText(u.UserFullName, trimmed)
    || EF.Functions.FreeText(u.EmailAddress, trimmed)
    || (u.MobilePhoneNumber != null && EF.Functions.FreeText(u.MobilePhoneNumber, trimmed))
    || (u.PhoneNumber != null && EF.Functions.FreeText(u.PhoneNumber, trimmed))
    || (u.ShortPhoneNumber != null && EF.Functions.FreeText(u.ShortPhoneNumber, trimmed)));
```

The biggest cleanup. Previously had five chained `.Replace(" ", "").Replace("-", "").Replace("+", "").Replace("(", "").Replace(")", "").Contains(digits)` calls per phone column — 25 string operations translated to SQL. Now uses FreeText directly on all five columns. Phone number normalization is no longer needed because FTS word-breaking handles phone format variations.

### DocumentSearchFilter

```csharp
query = query.Where(d => EF.Functions.FreeText(d.DocumentDisplayNumber, trimmed));
```

Simple replacement — one column. The `ApplyPermissionCheck` method (DocumentType-based authorization) is unchanged.

### ReminderSearchFilter

Not converted to FreeText — reminders are not going to production. The class still uses `Contains` but it's excluded from certain tenants via `SearchFiltersFactory`.

---

## Part 3: The Stored Procedure (sp_UnifiedFullTextSearch)

The SP is a **separate search system** from the SearchFilter classes. It's used by `UnifiedSearchManager` via `FtsSearchRepository`, while the SearchFilter classes are used by `SearchFilterAppService`. Both use the same FTS catalog and indexes.

### Input Sanitization

```sql
SET @SearchText = LTRIM(RTRIM(ISNULL(@SearchText, N'')));
IF LEN(@SearchText) = 0 RETURN;
SET @SearchText = REPLACE(@SearchText, '"', '""');
```

Trims whitespace, handles null, escapes double quotes (which are special characters in FTS syntax).

### Prefix Query Construction

```sql
DECLARE @FtsPrefix NVARCHAR(512) = N'';
SELECT @FtsPrefix =
    STRING_AGG('"' + TRIM(value) + '*"', ' AND ')
FROM STRING_SPLIT(@SearchText, ' ')
WHERE TRIM(value) <> '';
```

Splits the search text by spaces and builds a CONTAINSTABLE prefix query. For input "ivan hor", this produces `"ivan*" AND "hor*"`. The `*` is a prefix wildcard — "hor*" matches "horvat", "horvatin", "horcicka", etc. The `AND` ensures all words must match.

### Why CONTAINSTABLE, not FREETEXT

The SP uses `CONTAINSTABLE` instead of `FREETEXT` because:
1. `CONTAINSTABLE` returns a `RANK` column — used for relevance ordering
2. `CONTAINSTABLE` supports prefix matching (`"ivan*"`)
3. `CONTAINSTABLE` allows per-query `LANGUAGE` specification
4. `FREETEXT` is a boolean predicate — no rank, no prefix control

### Multi-Language Branching Pattern

Tables with mixed-language columns are split into separate CONTAINSTABLE branches:

```sql
-- Croatian text
INNER JOIN CONTAINSTABLE(dbo.Partners, (FullName), @FtsPrefix, LANGUAGE 1050) AS ft

UNION ALL

-- Neutral/code fields
INNER JOIN CONTAINSTABLE(dbo.Partners, (Mail, Phone, Code), @FtsPrefix, LANGUAGE 0) AS ft
```

This is necessary because `CONTAINSTABLE` applies one language to all specified columns in a single call. Croatian word-breaking on an email column would produce wrong results, and neutral word-breaking on a Croatian name would miss stemming matches. The `UNION ALL` + `GROUP BY` + `MAX(SearchRank)` pattern merges results and keeps the highest rank per entity.

### Entity Blocks

Each entity type follows the same structure:
1. `SELECT TOP (@MaxResults)` limits results per entity type
2. Inner subquery has one branch per language group
3. `GROUP BY` all display columns with `MAX(SearchRank)` deduplicates entities found in multiple language branches
4. `UNION ALL` between entity blocks combines all entity types into one result set

### Temp Table and Final Output

```sql
CREATE TABLE #Results (...);
INSERT INTO #Results (...) SELECT ... UNION ALL ... ;
SELECT TOP (@MaxResults) ... FROM #Results ORDER BY IsActive DESC, SearchRank DESC, Name ASC;
DROP TABLE #Results;
```

Results go into a temp table, then the final SELECT applies cross-entity ordering: active entities first, then by FTS rank (higher = more relevant), then alphabetically.

---

## Part 4: Diagnostic and Utility Queries

### Check all FTS indexes and their status

```sql
SELECT t.name AS TableName, fi.has_crawl_completed, fi.crawl_type_desc,
       fi.change_tracking_state_desc, fi.crawl_end_date
FROM sys.fulltext_indexes fi
JOIN sys.tables t ON fi.object_id = t.object_id;
```

`has_crawl_completed = 1` means the index is fully populated and idle. `change_tracking_state_desc = 'AUTO'` means incremental updates are enabled.

### Check which columns are indexed

```sql
SELECT t.name AS TableName, col.name AS ColumnName, fic.language_id
FROM sys.fulltext_index_columns fic
JOIN sys.tables t ON fic.object_id = t.object_id
JOIN sys.columns col ON fic.object_id = col.object_id AND fic.column_id = col.column_id;
```

Shows every column in every FTS index with its language ID. Useful to verify the setup matches your C# code.

### Check the catalog

```sql
SELECT name, path, is_default, is_accent_sensitivity_on
FROM sys.fulltext_catalogs;
```

Shows `FTC_UnifiedSearch`, confirms it's the default catalog, and whether accent sensitivity is on.

### Stop/restart populations (emergency)

```sql
-- Switch to manual (stops auto-population)
ALTER FULLTEXT INDEX ON dbo.Partners SET CHANGE_TRACKING MANUAL;
-- Switch back to auto (resumes incremental updates, no full rebuild)
ALTER FULLTEXT INDEX ON dbo.Partners SET CHANGE_TRACKING AUTO;
```

Used when FTS population is consuming too many SQL Server resources. Switching to MANUAL kills the active crawl. Switching back to AUTO resumes incremental updates without triggering a full population.

### Nuclear option — drop everything

```sql
DROP FULLTEXT INDEX ON dbo.Partners;
-- ... (all tables)
DROP FULLTEXT CATALOG FTC_UnifiedSearch;
```

Removes all FTS indexes and the catalog. Only use this if you need to rebuild from scratch.

### Test the SP

```sql
EXEC dbo.sp_UnifiedFullTextSearch N'kutija', 1, 50;
EXEC dbo.sp_UnifiedFullTextSearch N'385', 1, 50;
```

Directly tests the SP with a search term, tenant ID 1, max 50 results. Useful for verifying the SP returns correct results before testing through the C# code.

---

## Part 5: How Everything Connects

```
User types in search bar
        │
        ▼
SearchController.QuickSearchAsync("ivan")
        │
        ▼
SearchFilterAppService.SearchAllAsync("ivan")
        │
        ▼
SearchFiltersFactory.GetAll() → loops through all SearchFilter classes
        │
        ├── PartnerSearchFilter.CreateFilteredQuery("ivan")
        │     → EF.Functions.FreeText(p.FullName, "ivan")   ← uses FTS index on Partners
        │
        ├── ContactSearchFilter.CreateFilteredQuery("ivan")
        │     → EF.Functions.FreeText(c.FullName, "ivan")   ← uses FTS index on Contacts
        │
        ├── ItemSearchFilter.CreateFilteredQuery("ivan")
        │     → EF.Functions.FreeText(i.FullName, "ivan")   ← uses FTS index on Items
        │
        ├── ... (all other entity types)
        │
        └── Each returns IQueryable<SearchFilterElement>
              → .OrderByDescending(IsActive).ThenBy(Name)
              → .Take(maxResultCount)
              → .ToListAsync()
                    ↓
              SQL: SELECT ... WHERE FREETEXT(FullName, 'ivan') ...
                    ↓ (uses FTS inverted index — O(log n), not full table scan)
              Results merged per category → returned to view
```

The SP (`sp_UnifiedFullTextSearch`) is a separate path used by `UnifiedSearchManager` — it's not wired to the search bar UI yet but uses the same FTS indexes. Both systems coexist and can be used independently.