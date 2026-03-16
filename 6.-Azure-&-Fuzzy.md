# Search Filters and Azure AI Architecture

## Purpose

This document explains the current search architecture in the project, with emphasis on:

- search filter entry points
- application-layer orchestration
- exact SQL full-text search
- Azure AI Search and Azure OpenAI typo/vector search
- `Items` and `Partners` fallback logic
- helper classes introduced during the refactor
- `appsettings.json` configuration that controls the behavior

The goal is to make the whole search flow understandable from the UI entry point down to SQL Server and Azure AI Search.

## Main File Map

### Web entry points

- `src/Proceptio.BI.Web.Mvc/Controllers/SearchController.cs`
- `src/Proceptio.BI.Web.Mvc/Startup/Startup.cs`
- `src/Proceptio.BI.Web.Mvc/appsettings.json`

### Application-layer orchestration

- `src/Proceptio.BI.Application/SearchFilters/ISearchFilterAppService.cs`
- `src/Proceptio.BI.Application/SearchFilters/SearchFilterAppService.cs`
- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupCombiner.cs`
- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupRanker.cs`
- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupTrimmer.cs`
- `src/Proceptio.BI.Application/AI/AIAppService.cs`
- `src/Proceptio.BI.Application/AI/IAIAppService.cs`

### Core search abstractions

- `src/Proceptio.BI.Core/SearchFilters/SearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/SearchFiltersFactory.cs`
- `src/Proceptio.BI.Core/SearchFilters/ISearchFiltersFactory.cs`
- `src/Proceptio.BI.Core/SearchFilters/ISearchFallbackPolicy.cs`
- `src/Proceptio.BI.Core/SearchFilters/SearchFilterCategory.cs`
- `src/Proceptio.BI.Core/SearchFilters/SearchConsts.cs`
- `src/Proceptio.BI.Core/SearchFilters/GroupedSearchFilterModel.cs`
- `src/Proceptio.BI.Core/SearchFilters/SearchFilterElement.cs`
- `src/Proceptio.BI.Core/SearchFilters/SearchFilterQueryResult.cs`
- `src/Proceptio.BI.Core/SearchFilters/VisitedSearchItem.cs`

### Entity filters

- `src/Proceptio.BI.Core/SearchFilters/Entities/PartnerSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ItemSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ContactSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/DocumentSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ItemCategorySearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/UserSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ResourceSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ReminderSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/ProjectSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/PersonSearchFilter.cs`
- `src/Proceptio.BI.Core/SearchFilters/Entities/OrganizationUnitSearchFilter.cs`

### SQL full-text search

- `src/Proceptio.BI.Core/SearchFilters/MainSearch/IContainsTableSearchService.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/ContainsTableQueryBuilder.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/ContainsTableColumnGroup.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/SearchQueryTokenizer.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/FullTextMatches.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/ContainsTableSearchService.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/FullTextCatalogInit.sql`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/HelperForFTS.sql`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/FullTextSearchScriptsExplanation.md`

### Azure AI and vector search

- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/AzureVectorSearchOptions.cs`
- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/IVectorSimilarSearchService.cs`
- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/VectorSearchIndex.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureVectorSimilarSearchService.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureVectorSearchHttpClient.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/CatalogTokenCorrectionProvider.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/VectorSearchTokenUtilities.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureSearchExecutionResult.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureSearchQueryResponse.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/CatalogTokenSource.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/TokenSuggestionCandidate.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/RankedTokenCandidate.cs`

## High-Level Search Flow

The current search flow is:

1. The user types into the quick-search box or navigates to the full search page.
2. `SearchController` forwards the text and category preferences into `ISearchFilterAppService`.
3. `SearchFilterAppService` resolves the active filter classes and runs the search flow.
4. Each concrete `SearchFilter` decides how exact and fallback search should work for its entity.
5. Exact search is usually done through SQL Server full-text search with `CONTAINSTABLE`.
6. Fallback search is done through Azure AI Search and Azure OpenAI for `Items` and `Partners`, with local catalog typo correction as a backup.
7. Results are grouped and returned to the UI as `GroupedSearchFilterModel`.

This means search is layered:

- web layer for HTTP and views
- application layer for orchestration
- core layer for filter contracts and search models
- infrastructure layer for SQL and Azure implementations

## SearchController

File:

- `src/Proceptio.BI.Web.Mvc/Controllers/SearchController.cs`

Responsibilities:

- `IndexAsync(string q)` loads the full search page.
- `QuickSearchAsync(string query)` loads the quick-search dropdown.
- `ShowLastVisitedSearchItems()` loads recent items shown when the search box gains focus.
- `LoadNextPageForGroup(SearchItemsForCategoryInput model)` loads more items inside a category.
- `RedirectToEntity(RedirectToEntityViewModel input)` logs the clicked item and redirects to the actual entity page.

This controller does not perform search logic itself. It delegates almost everything to `ISearchFilterAppService`.

## ISearchFilterAppService and SearchFilterAppService

Files:

- `src/Proceptio.BI.Application/SearchFilters/ISearchFilterAppService.cs`
- `src/Proceptio.BI.Application/SearchFilters/SearchFilterAppService.cs`

### What the interface exposes

`ISearchFilterAppService` defines the public API used by the controller:

- `SearchAllAsync(...)`
- `SearchForAllCategoriesAsync(...)`
- `SearchItemsForCategoryAsync(...)`
- `SaveVisitedSearchItem(...)`
- `GetLastVisitedSearchitemsAsync(...)`

### What the implementation does

`SearchFilterAppService` is now an orchestrator instead of a god class.

Main responsibilities:

- resolve which search filters should participate
- run the combined search flow for each filter
- aggregate and trim grouped results for the quick-search dropdown
- return full per-category groups for the full search page
- save and load visited search items

### Search methods

`SearchAllAsync(...)`

- used by quick search
- resolves the active filters
- calls `SearchCombinedGroupsAsync(...)`
- sorts groups by how many items are being shown
- trims exact and similar results using `SearchFilterGroupTrimmer`

`SearchForAllCategoriesAsync(...)`

- used by the full search page
- calls `FilterAsync(...)` on every active filter
- returns one group per category
- does not do the same combined quick-search shaping

`SearchItemsForCategoryAsync(...)`

- used to load more items for a single category
- finds the matching filter by category
- delegates to that filter

### Recent item methods

`SaveVisitedSearchItem(...)`

- maps the DTO to `VisitedSearchItem`
- inserts it into the repository

`GetLastVisitedSearchitemsAsync(...)`

- loads the most recent records for the current user
- de-duplicates by name and entity id
- returns the most recent unique entries

## The SearchFilterAppService Refactor

Before the refactor, `SearchFilterAppService` contained:

- orchestration
- exact/similar group merging
- ranking heuristics
- trimming logic

That made the file harder to read and harder to change safely.

Now those responsibilities are split into helper classes.

### SearchFilterGroupCombiner

File:

- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupCombiner.cs`

Responsibilities:

- combine exact and fallback groups into one `GroupedSearchFilterModel`
- move fallback hits into `SimilarElements`
- preserve `CorrectedSearchText`
- preserve `SimilarMatchCount`
- preserve `HasLimitedSimilarMatches`
- remove empty groups
- calculate displayed item counts

Key idea:

- `Elements` means exact or primary results
- `SimilarElements` means typo, fuzzy, or fallback results

### SearchFilterGroupRanker

File:

- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupRanker.cs`

Responsibilities:

- compute how well item names cover the query tokens
- support application-level ordering for fallback groups
- perform token coverage checks independently of SQL full-text rank

This helper is conceptually separate from Azure ranking and separate from SQL `CONTAINSTABLE` ranking. It is a local application-side ordering heuristic.

### SearchFilterGroupTrimmer

File:

- `src/Proceptio.BI.Application/SearchFilters/SearchFilterGroupTrimmer.cs`

Responsibilities:

- cap the total amount of exact items
- cap the total amount of similar items
- preserve the distinction between exact and fallback results
- set `HasLimitedSimilarMatches` correctly when some similar hits are not shown

This helper exists so the app service does not mix transport/orchestration concerns with display-limit logic.

## SearchFilter Base Class

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchFilter.cs`

This is the base abstraction used by all entity search filters.

### Core contract

Each filter must define:

- `PermissionName`
- `Category`
- `CreateFilteredQuery(string text)`
- `DefineDefaultGroupProperties()`

Optional fallback customization points:

- `CreateFallbackFilteredQuery(string text)`
- `CreateFallbackQueryResultAsync(string text, int skipCount, int maxResultCount)`

### Main execution methods

- `FilterExactAsync(...)`
- `FilterFallbackAsync(...)`
- `FilterAsync(...)`

These all call a shared private flow in `FilterInternalAsync(...)`.

### How FilterInternalAsync works

1. Check permission and validate the search text.
2. Build the exact query using `CreateFilteredQuery`.
3. If fallback search is enabled, optionally execute fallback behavior.
4. If `FilterAsync` is being used, fallback only runs when there are no exact matches.
5. If `FilterFallbackAsync` is being used, fallback is used directly.
6. Materialize results as `SearchFilterElement`.
7. Wrap them into `GroupedSearchFilterModel`.

### Fallback policy

File:

- `src/Proceptio.BI.Core/SearchFilters/ISearchFallbackPolicy.cs`

`SearchFilter` checks `ISearchFallbackPolicy` through the IoC container. This is the feature gate for typo/similar search by category.

## SearchFiltersFactory

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchFiltersFactory.cs`

Responsibilities:

- expose all available `SearchFilter` implementations
- remove document search for users who should not see that category

This is the category source used by the app service when it resolves the active filters.

## Search Models

### SearchFilterCategory

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchFilterCategory.cs`

Current categories:

- Partners
- Contacts
- Items
- Documents
- Resources
- Users
- OrganizationUnits
- ItemCategories
- Persons
- Projects
- Reminders

### SearchConsts

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchConsts.cs`

Important constants:

- `MaxItemsPerCategory = 15`
- `MaxItemsForVisitedSearchItems = 5`

### GroupedSearchFilterModel

File:

- `src/Proceptio.BI.Core/SearchFilters/GroupedSearchFilterModel.cs`

Meaning of properties:

- `ControllerName`: where the UI should navigate
- `ActionName`: action used for routing
- `Category`: logical search category
- `DisplayTitle`: optional custom title
- `Elements`: primary results
- `SimilarElements`: typo/fallback results
- `SimilarMatchCount`: how many similar results exist
- `CorrectedSearchText`: suggested or internally used corrected query
- `HasLimitedSimilarMatches`: more similar results exist than are currently shown

### SearchFilterElement

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchFilterElement.cs`

Represents one row shown in search results:

- display name
- optional details
- icon class or image path
- entity id
- activity flag
- controller
- numeric rank

### SearchFilterQueryResult

File:

- `src/Proceptio.BI.Core/SearchFilters/SearchFilterQueryResult.cs`

This is the fallback-search return model from a `SearchFilter`.

It contains:

- `Query`
- `SimilarMatchCount`
- `CorrectedSearchText`
- `HasLimitedSimilarMatches`

## Entity Filters

All entity filters live in:

- `src/Proceptio.BI.Core/SearchFilters/Entities`

Each filter is responsible for one category and typically builds an `IQueryable<SearchFilterElement>` from repository data joined with SQL or Azure match keys.

### ItemSearchFilter

File:

- `src/Proceptio.BI.Core/SearchFilters/Entities/ItemSearchFilter.cs`

Responsibilities:

- exact search for items through SQL full-text
- fallback search through Azure vector/typo service
- fallback SQL token-coverage search
- corrected-text retry if typo correction found a better query

Important column groups:

- `FullName`, `NameFriendly`
- `NameForeign`
- `SupplierItemCode`, `Code`

Search order:

1. Exact SQL full-text search.
2. Azure Search / vector fallback if enabled and configured.
3. SQL token-coverage fallback.
4. Corrected-text exact SQL retry.
5. Corrected-text token-coverage retry.

### PartnerSearchFilter

File:

- `src/Proceptio.BI.Core/SearchFilters/Entities/PartnerSearchFilter.cs`

Responsibilities:

- exact partner search through SQL full-text
- fallback Azure/local typo search
- permission-based visibility restrictions
- corrected-text retry flow similar to items

Important column groups:

- `FullName`
- `Mail`, `Phone`, `Code`

It also restricts the query by organization units, provinces, and responsible user when the user lacks `Partners_All`.

### Other filters

The remaining filters follow the same architectural pattern even if they do not currently use Azure vector fallback:

- `ContactSearchFilter`
- `DocumentSearchFilter`
- `ItemCategorySearchFilter`
- `UserSearchFilter`
- `ResourceSearchFilter`
- `ReminderSearchFilter`
- `ProjectSearchFilter`
- `PersonSearchFilter`
- `OrganizationUnitSearchFilter`

In practice, the project now has two special filters with advanced typo-aware behavior:

- `ItemSearchFilter`
- `PartnerSearchFilter`

The others are still primarily exact-search filters.

## SQL Full-Text Search Layer

### Core files

- `src/Proceptio.BI.Core/SearchFilters/MainSearch/IContainsTableSearchService.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/ContainsTableQueryBuilder.cs`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/SearchQueryTokenizer.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/ContainsTableSearchService.cs`

### ContainsTableSearchService

File:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/ContainsTableSearchService.cs`

Responsibilities:

- build SQL full-text search queries for tables and columns
- support grouped column ranking
- support fallback token-coverage ranking
- return match keys and ranks as queryable objects

Supported key types:

- `Guid`
- `int`
- `long`

### Grouped column search

`SearchGuidKeysGrouped(...)`, `SearchIntKeysGrouped(...)`, and `SearchLongKeysGrouped(...)` build grouped `CONTAINSTABLE` queries.

Grouped search matters because fields are not equally important. For example:

- item names and item codes should not be treated the same
- partner full name should rank differently than partner phone or email

The service builds one `CONTAINSTABLE` query per group and unions them, then sums ranks by entity key.

### Token-coverage fallback

`SearchGuidKeysGroupedByTokenCoverage(...)` and its `int` and `long` counterparts build a weaker but more forgiving match query.

Purpose:

- recover partial matches when exact full-text does not return enough
- reward entities that match more tokens
- still preserve some ranking strength using `RANK`

The token-coverage rank is intentionally inflated by token count so wider token coverage wins before raw full-text rank.

### SearchQueryTokenizer

File:

- `src/Proceptio.BI.Core/SearchFilters/MainSearch/SearchQueryTokenizer.cs`

Responsibilities:

- normalize user input
- remove accent-related variability
- split search text into comparable tokens

This tokenizer is used both in classic full-text search and in typo/vector-related utilities.

### ContainsTableQueryBuilder

File:

- `src/Proceptio.BI.Core/SearchFilters/MainSearch/ContainsTableQueryBuilder.cs`

Responsibilities:

- build the SQL full-text search expression
- build fallback token expressions
- decide when prefix matching should be used

This is the text-preparation layer before SQL full-text search is executed.

### SQL helper scripts

Files:

- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/FullTextCatalogInit.sql`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/HelperForFTS.sql`
- `src/Proceptio.BI.Core/SearchFilters/MainSearch/HelperSQL/FullTextSearchScriptsExplanation.md`

These files are the database-side documentation and setup helpers for SQL full-text indexing.

## Azure Vector Search Configuration

### Main configuration file

- `src/Proceptio.BI.Web.Mvc/appsettings.json`

### Relevant section

The search feature uses the `AzureVectorSearch` section.

Main properties:

- `Enabled`
- `AzureOpenAIEndpoint`
- `AzureOpenAIApiKey`
- `EmbeddingsDeployment`
- `EmbeddingsApiVersion`
- `AzureSearchEndpoint`
- `AzureSearchApiKey`
- `SearchApiVersion`
- `PreviewSearchApiVersion`
- `Exhaustive`

Per-index configuration currently exists for:

- `Items`
- `Partners`

Per-index properties:

- `Enabled`
- `EnableAzureTextSearch`
- `EnableAutocompleteCorrection`
- `EnableFuzzyTextSearch`
- `EnableSemanticRanking`
- `SemanticConfigurationName`
- `EnableSpeller`
- `Speller`
- `QueryLanguage`
- `IndexName`
- `KeyFieldName`
- `VectorFieldName`
- `SearchFieldNames`
- `SuggesterName`
- `SuggestionCount`
- `CandidateCount`
- `CatalogCandidateLimit`
- `CatalogLengthDelta`
- `PreferredFuzzyEditDistance`
- `BroaderFuzzyEditDistance`
- `MinimumFuzzyTokenLength`
- `MaxSimilarMatches`

### What these settings mean

`EnableAzureTextSearch`

- allows Azure AI Search text or hybrid retrieval

`EnableAutocompleteCorrection`

- allows Azure suggester/autocomplete to propose typo corrections

`EnableFuzzyTextSearch`

- allows Lucene-style fuzzy search queries in Azure AI Search

`EnableSemanticRanking`

- enables semantic ranking when the index supports it

`EnableSpeller`

- enables Azure speller support on supported preview API versions

`CandidateCount`

- how many candidates to request from Azure/local sources before shaping final results

`CatalogCandidateLimit`

- how many raw SQL token candidates to inspect locally for typo correction

`PreferredFuzzyEditDistance` and `BroaderFuzzyEditDistance`

- how aggressive the fuzzy search should be

`MinimumFuzzyTokenLength`

- prevents very short tokens from being over-corrected

### Important operational note

Azure vector and hybrid search are not active unless these values are valid:

- `AzureOpenAIEndpoint`
- `AzureOpenAIApiKey`
- `EmbeddingsDeployment`
- `AzureSearchEndpoint`
- `AzureSearchApiKey`

Azure text search can still work without embeddings if Azure Search itself is configured correctly, but vector-only and hybrid search need both Azure Search and Azure OpenAI embedding configuration.

## AzureVectorSearchOptions

File:

- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/AzureVectorSearchOptions.cs`

Responsibilities:

- bind `AzureVectorSearch` from configuration
- expose per-index options
- validate whether Azure Search and vector configuration are present

Important methods:

- `GetIndex(VectorSearchIndex index)`
- `HasRequiredConfiguration()`
- `HasVectorConfiguration()`
- `HasAzureSearchConfiguration()`

`VectorSearchIndexOptions` defines the index-specific configuration contract.

## Vector Search Contract

Files:

- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/IVectorSimilarSearchService.cs`
- `src/Proceptio.BI.Core/SearchFilters/VectorSearch/VectorSearchIndex.cs`

`IVectorSimilarSearchService` exposes:

- `IsEnabled(...)`
- `TryCorrectSearchTextAsync(...)`
- `SearchGuidKeysAsync(...)`

`VectorSearchIndex` currently supports:

- `Items`
- `Partners`

`VectorSearchQueryResult` contains:

- `Query`
- `ReturnedMatchCount`
- `TotalMatchCount`
- `CorrectedSearchText`
- `HasMoreMatches`

## AzureVectorSimilarSearchService

File:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureVectorSimilarSearchService.cs`

This is the main fallback-search orchestrator for Azure typo/vector search.

### Current responsibility

It does not perform raw HTTP request construction or direct SQL candidate harvesting anymore. Those concerns were extracted into helper classes.

Now it mainly:

- loads `AzureVectorSearchOptions`
- checks whether Azure text search and vector search are usable
- calculates corrected search text
- executes Azure search stages in order
- turns remote matches into inline EF queryable match rows

### Main public methods

`IsEnabled(VectorSearchIndex index)`

- returns whether a given index can use Azure text search or vector search

`TryCorrectSearchTextAsync(VectorSearchIndex index, string searchText)`

- attempts typo correction only
- returns a corrected query string or `null`

`SearchGuidKeysAsync(VectorSearchIndex index, string searchText, int skipCount, int maxResultCount)`

- runs the Azure search pipeline
- returns ranked `Guid` matches and metadata

### Search stage order

Current stage order is:

1. preferred Azure text or hybrid search on the original query
2. preferred Azure text or hybrid search on the corrected query
3. fallback Azure fuzzy search on the original query
4. fallback Azure fuzzy search on the corrected query
5. optional speller-based text search
6. vector-only fallback

This order is intentional.

Typos and misspellings are usually a text retrieval problem first. Vector search helps with semantic similarity, but fuzzy text and suggester behavior are usually better for wrong spellings of names, codes, and short business terms.

### Typo correction behavior

`TryCorrectSearchTextInternalAsync(...)`:

- tokenizes the input
- skips numeric-only tokens
- skips tokens shorter than the minimum fuzzy length
- requests correction candidates
- replaces tokens that have a better candidate
- returns a corrected sentence if any token changed

`TryGetBestCorrectionAsync(...)`:

- gets Azure autocomplete suggestions
- gets local catalog token suggestions
- ranks all candidates together
- chooses the best candidate

This is why the service can still recover many typos even when the vector path is not fully configured.

## AzureVectorSearchHttpClient

File:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureVectorSearchHttpClient.cs`

This helper owns all remote Azure HTTP interactions.

### Responsibilities

- call Azure OpenAI embeddings API
- call Azure AI Search autocomplete API
- call Azure AI Search document search API
- normalize Azure scores into integer ranks

### Main methods

`CreateEmbeddingAsync(string searchText)`

- calls Azure OpenAI embeddings
- returns a float vector

`TryGetAutocompleteCorrectionsAsync(VectorSearchIndexOptions indexOptions, string token)`

- calls Azure AI Search autocomplete
- requests fuzzy suggestions
- returns normalized `TokenSuggestionCandidate` values

`SearchIndexAsync(...)`

- builds Azure AI Search requests
- supports plain text search
- supports full Lucene fuzzy queries
- supports semantic ranking
- supports speller mode
- supports vector queries
- supports hybrid text-plus-vector queries

### Why this helper exists

Without it, `AzureVectorSimilarSearchService` would have become both an orchestration service and an HTTP client. The split makes the code easier to read, test, and replace later.

## CatalogTokenCorrectionProvider

File:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/CatalogTokenCorrectionProvider.cs`

This helper is the local typo-correction fallback.

### Responsibilities

- read candidate tokens from SQL tables
- select the relevant source columns for each vector-search index
- create inline EF queries for match rows
- return local typo suggestions when Azure suggestions are unavailable or insufficient

### Catalog sources

Current sources:

- `Items` table using `FullName`, `NameFriendly`, `NameForeign`, `SupplierItemCode`, `Code`
- `Partners` table using `FullName`, `Mail`, `Phone`, `Code`

### Candidate ordering strategy

The SQL query prioritizes candidates by:

- matching first three comparable characters
- matching first two comparable characters
- matching last three comparable characters
- matching last two comparable characters
- matching first character
- smaller length delta
- alphabetical order

This is not meant to replace Azure fuzzy search. It is a practical local candidate preselection strategy for typo correction.

### Why it is still useful

- it works even when Azure endpoints are unavailable
- it uses local domain data directly
- it is often strong for business-specific terms that generic models do not know

## VectorSearchTokenUtilities

File:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/VectorSearchTokenUtilities.cs`

This helper contains pure token and ranking logic.

### Responsibilities

- tokenize search text
- build Lucene fuzzy queries
- normalize tokens for comparison
- compute Damerau-Levenshtein distance
- compute bigram overlap
- compute common prefix length
- rank candidate corrections

### Why this helper matters

This is the algorithm bucket. It is intentionally separated from:

- SQL access
- HTTP calls
- high-level orchestration

That separation makes the main service easier to follow.

## Small Vector Helper Models

Files:

- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureSearchExecutionResult.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/AzureSearchQueryResponse.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/CatalogTokenSource.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/TokenSuggestionCandidate.cs`
- `src/Proceptio.BI.EntityFrameworkCore/EntityFrameworkCore/SearchFilters/VectorSearch/RankedTokenCandidate.cs`

These are small supporting models:

- `AzureSearchExecutionResult` carries the effective query text plus the Azure response
- `AzureSearchQueryResponse` carries total count plus match rows
- `CatalogTokenSource` defines which table and columns should be mined for tokens
- `TokenSuggestionCandidate` carries a raw candidate plus source priority
- `RankedTokenCandidate` carries the scored candidate information used for final ranking

## Azure AI App Service

Files:

- `src/Proceptio.BI.Application/AI/AIAppService.cs`
- `src/Proceptio.BI.Application/AI/IAIAppService.cs`

This is separate from the search-filter system. It is not the same thing as vector typo search.

### What it does

`AIAppService` is an application service for conversational Azure OpenAI-backed behavior.

Responsibilities:

- authorize AI usage through `PermissionNames.AI`
- accept an `AskRequestDto`
- enforce a simple history length limit
- resolve tenant-specific context
- call `_aiService.AskAsync(...)`
- store the response and token usage in `AISessionInteraction`
- store or resolve the current `AISession`

### Important distinction

There are two different Azure AI areas in this project:

1. `AIAppService`
   - conversational AI or assistant-style behavior
   - uses the `AzureOpenAI` configuration section
2. `AzureVectorSimilarSearchService`
   - typo correction, vector search, and Azure AI Search integration for `Items` and `Partners`
   - uses the `AzureVectorSearch` configuration section

They both use Azure-related services, but they solve different problems.

## Startup Registration

File:

- `src/Proceptio.BI.Web.Mvc/Startup/Startup.cs`

Relevant behavior:

- `services.AddAIServices();` registers the conversational AI dependencies used by `AIAppService`
- `options.RegisterBiDependencies();` is where the application's dependency registrations are pulled into the web layer

This file is important because it is where the web app wires the search and AI-related services into the running application.

## Result Semantics

Across quick search and category search, the meaning of the result model is:

- `Elements` = exact or primary results
- `SimilarElements` = typo or fallback results
- `SimilarMatchCount` = count of similar matches if known
- `CorrectedSearchText` = corrected query text if the system found a better version
- `HasLimitedSimilarMatches` = there are more similar results than are currently displayed

For example:

- user types `guneni`
- system may internally correct it to `gumeni`
- exact matches might still be empty for `guneni`
- similar results can be returned under `SimilarElements`
- `CorrectedSearchText` can tell the UI what was corrected

## Performance and Accuracy Notes

### Exact search

Exact SQL full-text search is still the best first step for:

- correctly spelled names
- exact codes
- short identifiers
- fast local retrieval

### Azure fuzzy text search

Azure fuzzy text search is better than embeddings alone for:

- misspellings
- transpositions
- small typing mistakes
- query-time typo recovery

### Vector search

Vector search is stronger for:

- semantic similarity
- conceptually related phrases
- broader meaning-based recall

Vector search is usually weaker than fuzzy text search for short misspelled business tokens unless it is combined in a hybrid search path.

### Local catalog correction

The local catalog correction layer is useful because:

- it does not depend on Azure availability
- it uses your actual domain vocabulary
- it is fast enough for fallback candidate generation

### Current design choice

The architecture intentionally prefers:

1. exact SQL
2. Azure text or hybrid search
3. Azure fuzzy fallback
4. optional speller
5. vector-only fallback
6. local correction backup

That gives a better balance of:

- speed
- accuracy
- typo tolerance
- maintainability

## Security and Configuration Note

The current `appsettings.json` contains sensitive-looking values. In production, secrets should be rotated and moved to secure secret storage such as:

- Azure Key Vault
- environment variables
- user secrets for local development

Do not treat committed secrets in `appsettings.json` as safe long-term configuration.

## Current Practical Summary

The search architecture now has a clearer separation of responsibilities:

- `SearchController` handles UI requests
- `SearchFilterAppService` orchestrates search
- `SearchFilter` defines the category contract
- entity filters define entity-specific query rules
- `ContainsTableSearchService` performs SQL full-text work
- `AzureVectorSimilarSearchService` coordinates Azure or local typo-aware fallback
- `AzureVectorSearchHttpClient` handles Azure HTTP requests
- `CatalogTokenCorrectionProvider` handles SQL token-based correction candidates
- `VectorSearchTokenUtilities` handles token math and candidate ranking
- helper classes in the application layer handle combine, rank, and trim responsibilities

From an architectural point of view, the most advanced search categories are currently:

- `Items`
- `Partners`

Those are the categories where exact search, fuzzy search, typo correction, and Azure-aware behavior are most developed.
