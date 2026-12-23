# Structable file format specification — 2.3.0

**Version 2.3.0.** This specification covers metrics stored in one `metrics.json` keyed by a stable metric ID, and the compatibility rules for documents saved in format 2.3. Verify the exact application or tool build before using these capabilities.


A Structable Document is a fusion of CSV and Markdown: a typed table in `data.csv`, Markdown rowdocs for every row, each its own file under `Rowdocs/`, and saved views and metrics, in one folder that Finder shows as one file. This specification sets out the package's files, their rules and how values are stored.

## Design principles

**Conflict-resistant and merge-friendly.** Format choices minimize Git merge conflicts when several people or agents edit a document at once. Prefer stable keys over positions, random IDs over time-ordered ones where entries are added in parallel, order stored as a field rather than array position, sorted and pretty-printed JSON with one setting per line, and no needless rewrites.

Format 2.3.0 applies it to metrics: one `metrics.json` keyed by a random metric ID, with order stored as a field and the file rewritten only when a metric changes.

## Document Structure

Each Structable Document is a macOS package:

```text
Project Tracker.structable/
├── README.md                   # optional document description
├── manifest.json
├── schema.json
├── data.csv
├── views.json                  # optional named filter/sort/group/visibility configurations
├── metrics.json                # optional; the metrics, keyed by metric ID
├── Rowdocs/                    # optional; one folder per rowdoc column
│   └── <column-name>/
│       └── <row-id>.md
└── AGENTS.md                   # optional generated package guide
```

`README.md`, `manifest.json`, `schema.json`, `data.csv`, `views.json`, `metrics.json` and `Rowdocs/*` are the native package files. `AGENTS.md` is generated helper guidance for external agents and does not mirror live document structure. When the Structable tool is available, prefer it for invariant-sensitive reads and writes because it preserves package rules and returns structured JSON for automation.

Writers end `data.csv` and managed JSON files (`manifest.json`, `schema.json`, `views.json` and `metrics.json`) with one LF. Managed JSON uses pretty printing, sorted keys, and literal slashes, for example `America/Halifax`. Readers still accept files without a final LF and JSON with escaped slashes. This is writer formatting, with no format-version change or eager migration: reads, no-op mutations, and clean package copies preserve existing bytes. Only an actual rewrite normalizes a member. A write leaves `manifest.json` untouched unless the manifest's own content changes: a time-context or row-label change, a format-version change, or a new `documentId`. A legacy CSV's first rewrite adds its final LF, so Git may show the last row changed as well as the edited row. Markdown descriptions, rowdoc bodies, and generated guidance retain their existing content rules.

**Preserved members are carried forward.** Structable determines ownership from each normalized package-relative path and member kind. Canonical files and reserved namespaces are Structable-managed; every member classified as preserved is carried through a save unchanged, including hidden members and the members of an earlier layout's `Metrics/` folder that Structable does not own. Three categories are deliberately discarded: the retired top-level `Skills` member or tree, regular `.DS_Store` files at any depth, and regular writer-scratch files matching `.<name>.<UUID>.tmp` at any depth. The two filename patterns apply only to regular files; a same-named directory is not discarded on that basis. Structable never interprets preserved members; it only refuses to destroy them.

### manifest.json

```json
{
  "version": "2.3.0",
  "createdAt": "2025-01-22T10:30:00Z",
  "documentId": "F81D4FAE-7DEC-11D0-A765-00A0C91E6BF6",
  "timeContext": {
    "timeZone": "America/Halifax",
    "calendar": "gregorian",
    "weekStartsOn": "monday",
    "minimumDaysInFirstWeek": 4
  },
  "rowArchetype": {
    "singular": "Task",
    "plural": "Tasks"
  }
}
```

`documentId` is required and must be a UUID; a package without a valid one does not open. It is the package's persisted logical identity, not a globally unique filesystem location. The app preserves it across in-place saves, renames, moves, ordinary opens, and external byte-copies (including Finder copies and Git checkouts). Opening two copies never rewrites their manifests merely to make their identities different. File > Duplicate, Save As or Save a Copy targeting a new location, and template instantiation create a fresh identity. Save As or Save a Copy issued while rows are still loading retains the original bytes and identity; regeneration applies once fully loaded.

App Intents entities use this identity, together with a remembered package URL where available. A remembered URL is a strict disambiguator, not a fallback hint: a changed or missing target never falls through to a different copy. An ID-only operation with multiple positively identified, distinct open/recent packages is ambiguous and cannot choose one arbitrarily. Ambiguous IDs are not advertised as uniquely resolvable entities. This local automation policy does not change package identity or the relative-path namespace used by Links. Symlink aliases to the same filesystem package are not separate copies.

`rowArchetype` is optional document configuration for what one table row represents. `rowArchetype.singular` stores the singular label; empty or absent values are treated as the default `Row`. The optional `rowArchetype.plural` stores an explicit plural label; when absent, the app and the Structable tool derive the plural from the singular at display time.

Writers no longer write `lastWriter`, `modifiedAt` or `appVersion`. Readers accept and ignore them, and they are not kept as unknown keys: the next rewrite of `manifest.json` drops them.

### Document time context (2.1)

Every newly created or successfully saved 2.1, 2.2 or 2.3 document has an explicit `timeContext` object. Its four required fields are `timeZone`, `calendar`, `weekStartsOn` and `minimumDaysInFirstWeek`; unknown keys refuse. `calendar` is `gregorian`; week start is one of the seven lowercase English weekday names; minimum days in the first week is 4. New documents default to Monday and capture the creating process's system time zone once. Locale does not identify a time zone, and opening the file on another host does not recapture it. Templates use explicit UTC for deterministic authoring; instantiation captures the new creator's zone.

The zone identifier is `UTC` or a slash-containing IANA time-zone identifier resolved by the runtime time-zone database, including supported aliases. Preserve the accepted spelling. Reject bare abbreviations, offset strings and unresolved zones; there is no silent UTC or host fallback. During system capture only, unambiguous zero-offset UTC/GMT names normalize to `UTC`. A nonzero fixed-offset system requires explicit named-zone selection. Rules come from the runtime's time-zone database; equal identifiers alone cannot guarantee equal results on stale runtimes.

An absent `timeContext` on a readable 2.0, 2.1, 2.2 or 2.3 package remains readable using explicitly labeled host-calendar fallback. `legacyHost` is a tool-output label for that fallback, never a value stored in `timeContext`. Reading does not dirty or upgrade the package. Writers require an explicit valid context before saving; ordinary mutations refuse until the context has been supplied. A present null, malformed or unsupported context refuses loading rather than becoming a default. No particular regional time zone is implied for legacy documents.

Date-only cells remain civil dates; timestamps remain instants. Document context governs calendar boundaries, timed display/input, filtering, metrics, resampling and derived cache identity. A change in context does not rewrite cells or row Updated timestamps. Locale/currency presentation remains separate. No per-view/widget zones or fiscal/holiday calendars are part of 2.1. New strictly validated context/period vocabulary or changed semantics requires a later minor version.

### README.md

`README.md` is the optional user-authored Document Description for the package. It can describe document purpose, context, and any user-authored workflow or handoff rules. It is stored as UTF-8 markdown at the package root, normalized to LF line endings on read/write, and omitted when blank. `AGENTS.md` always tells external agents to read `README.md` first when it exists; it never copies README contents and never requires the file to exist.

### views.json

`views.json` optionally stores the document's ordered saved views. A saved view is a named table-lens configuration only: it can contain structured filters, one column sort, one group-by column, and hidden column names. It never contains row data, search text, column order or widths, the currently active view, or any other window/session state. Selecting a view in the app is therefore a free, non-persistent action; creating, changing, moving, duplicating, or deleting one is an undoable document mutation.

```json
{
  "views": [
    {
      "id": "m1abc123",
      "name": "Open Issues",
      "rowFilterCombination": "and",
      "rowFilters": [
        {
          "id": "AF0D7C49-D77F-4EF8-82A1-D6E9C8A4F8A2",
          "columnId": "Status",
          "condition": {
            "type": "singleSelectEquals",
            "value": "Open"
          }
        }
      ],
      "sort": {
        "column": "Priority",
        "ascending": false
      },
      "groupByColumn": "Status",
      "icon": "flag"
    }
  ]
}
```

- `views` array order is display order. There is no separate sort-order field.
- `id` is any non-blank text, unique case-insensitively within the file, and stable across renames. Structable-created IDs are lowercase base-36 values; agents should round-trip IDs returned by `structable_describe` instead of deriving them from names.
- `name` is trimmed, non-empty, and unique case-insensitively within the file. View names are user content and are never localized.
- `rowFilterCombination` is `and` or `or`; when absent it defaults to `and`. `rowFilters` uses the same flat persisted shape and condition vocabulary as metric filters. Filter IDs should also be round-tripped to avoid unnecessary Git diffs. IDs must be unique within each view or metric, but can be reused across different views and metrics. CLI/MCP writes reject duplicate filter IDs before persisting any operation in the batch; omitted filter IDs derive deterministic RFC 4122 UUIDv5 values (from the owning view or metric ID, filter index, `columnId`, and canonical condition encoding, avoiding explicit IDs in the same array) and persist the next time the file that holds them (`views.json` or `metrics.json`) is rewritten. Every filter ID must be a UUID; a view or metric with any other filter ID is skipped when the package loads.
- `sort` is optional `{column, ascending}`. Its absence means Manual Order. `groupByColumn` is optional and may name a Single Select, Rating, Checkbox, or Link column. A view cannot sort and group by the same column; normalization keeps grouping and clears that sort.
- `hiddenColumns` is an optional array of schema column names, for example `["Internal Notes", "Cost"]`. Absent, `null`, or empty means all columns are visible; writers omit an empty array so existing files remain unchanged. This is additive view metadata and does not raise the package format version. Names are canonicalized case-insensitively, duplicates removed in first-occurrence order, and missing columns pruned during normalization with a configuration-repair issue. Renames rewrite the references; newly added columns are visible unless subsequently hidden. Identity repair and view duplication preserve the list. Older readers that preserve unknown view keys retain `hiddenColumns` opaquely but do not apply visibility or maintain those references during column edits.
- Hiding is presentation, not redaction or access control: hidden values remain in the package and remain usable by search, filters, sorting, grouping, and metrics. Detached query and CSV transfer retain their existing projection rules regardless of `hiddenColumns`; callers select output columns explicitly. The app's **Export Visible CSV** intentionally exports the displayed row scope and excludes hidden stored columns, while full-document CSV export is unchanged. Neither export changes package data.
- `icon` is optional and names one glyph from the curated saved-view icon vocabulary: `list`, `checklist`, `calendar`, `clock`, `flag`, `star`, `tag`, `person`, `people`, `folder`, `tray`, `archive`, `warning`, `bolt`, `flame`, `bookmark`, `envelope`, `cart`, `dollar`, `chart`, `target`, `lightbulb`, `book`, `document`, `map`, `house`, `heart`, or `sparkles`. It is display only and carries no color. The key is written only when an icon is set, so pre-icon files round-trip unchanged. A missing key and an explicit `null` both mean no icon, and neither is reported. Any other value the vocabulary does not contain — an unknown string, or a value written with a non-string type — is removed during load normalization with a non-fatal load issue, and the cleaned file persists on the next save.
- Column references use schema column names. A column rename rewrites saved-view references. Select-option renames through the app and the Structable tool also rewrite matching saved-view and metric filter operands before normalization. Missing or incompatible references and invalid filter operands are removed or cleared during load normalization, with a non-fatal load issue, and the repaired file is persisted on the next save. A stale saved view never blocks document open or a schema edit.
- Blank or later duplicate IDs and blank, untrimmed, or case-insensitively duplicate names are repaired deterministically in array order. The first valid occurrence is preserved. Root-level and per-view unknown fields survive repair.
- The whole file uses the Metrics JSON date-coding regime and pretty-printed, sorted keys. It is omitted when there are no views and no preserved root-level unknown keys.
- A regular root file named `views.json` is Structable-managed. A pre-existing directory with that name is preserved and ignored as foreign content; it has no views fingerprint. Structable refuses a write that would have to destroy such a collision.
- `structable_query` can apply a saved view by ID. Its filters are used instead of an inline filter, its sort is inherited only when the request omits `sort`, and its grouping is ignored because query output has no grouped presentation.

### schema.json

```json
{
  "columns": [
    {
      "name": "Task Name",
      "description": "Short title shown to users and agents.",
      "type": "text",
      "width": 200
    },
    {
      "name": "Priority",
      "type": "single_select",
      "width": 120,
      "options": [
        { "id": "Low" },
        { "id": "Medium" },
        { "id": "High" },
        { "id": "Critical", "color": "Red" }
      ]
    },
    {
      "name": "Status",
      "type": "single_select",
      "width": 120,
      "options": [
        { "id": "Open" },
        { "id": "Closed" }
      ]
    },
    {
      "name": "Due Date",
      "type": "date",
      "width": 120,
      "dateFormat": {
        "dateStyle": "medium",
        "timeStyle": "none",
        "includeTime": false
      }
    },
    {
      "name": "Budget",
      "type": "number",
      "width": 100,
      "numberFormat": {
        "style": "currency",
        "currencyCode": "USD",
        "decimals": 2,
        "groupingSeparator": true,
        "allowNegative": true
      }
    },
    {
      "name": "Created",
      "type": "created_timestamp",
      "width": 150
    },
    {
      "name": "Updated",
      "type": "updated_timestamp",
      "width": 150
    }
  ]
}
```

Canonical write-shape notes:

- `schema.json` stays flat; type-specific configuration lives directly on each column object.
- A supplied `numberFormat` is a complete definition: `style`, `decimals`, `groupingSeparator` and `allowNegative` are required; `currencyCode` is optional. To change one setting, copy the full saved definition and change that setting. Partial configuration updates are not supported.
- select options are canonically written as objects using `id` and optional `color`
- Structable still reads legacy string options, legacy `label` objects, and legacy `checkboxMode` for compatibility, but it does not write them back out in that shape

### data.csv

```csv
Task Name,Priority,Status,Due Date,Budget,Created,Updated,ID
Design mockups,High,Open,2025-02-01,500.00,2025-01-20T09:00:00Z,2025-01-22T14:30:00Z,mngfz756
Implement login,Critical,Closed,2025-01-25,1200.00,2025-01-21T10:15:00Z,2025-01-22T16:45:00Z,mngfz757
Write documentation,Low,Open,2025-02-15,200.00,2025-01-22T08:00:00Z,2025-01-22T12:00:00Z,mngfz758
```

When a column uses type `rowdoc`, the value persisted in `data.csv` is the package-relative path to its body file, for example `Rowdocs/Notes/mngfz756.md`. The markdown body itself lives in that `.md` file and is not inlined into the package CSV. The `Rowdocs/<Column>/` folder name is a storage-safe encoding of the column name, so rowdoc column names must remain unique after that normalization. Distinct names that collapse to the same folder are invalid.

An empty body file is a valid persisted state: the cell keeps its `.md` reference and the file is zero-length. It is distinct from an unpopulated cell, which stores no reference and has no file. Agent-surface set/write operations persist an empty body exactly as offered and never delete; only the explicit rowdoc-cell delete operations clear the reference and remove the file.

### metrics.json

Metrics are stored outside `schema.json` in one optional root file, `metrics.json`. It is absent when the document has no metrics and no preserved root members.

```json
{
  "96526D3F-C41D-4010-8A4E-D2DB2E9077FF" : {
    "colorTheme" : "Blue",
    "rowFilterCombination" : "and",
    "rowFilters" : [
      {
        "columnId" : "Due Date",
        "condition" : {
          "period" : {
            "count" : 30,
            "endOffset" : 0,
            "extent" : "complete",
            "kind" : "window",
            "unit" : "day"
          },
          "type" : "datePeriod"
        },
        "id" : "0D168A86-9EFE-45CF-B6DA-8A5BEC0D053A"
      }
    ],
    "sortOrder" : 1000000,
    "statConfig" : {
      "function" : "sum",
      "valueColumnId" : "Budget"
    },
    "title" : "Total Budget",
    "widgetType" : "stat"
  },
  "F200858A-343E-4D67-A0AE-5C7AEE11E11F" : {
    "colorTheme" : "Primary",
    "rowFilterCombination" : "and",
    "rowFilters" : [

    ],
    "sortOrder" : 2000000,
    "statConfig" : {
      "function" : "count"
    },
    "title" : "Tasks",
    "widgetType" : "stat"
  }
}
```

- The root is one JSON object. Each key is a metric's ID: a UUID, written in uppercase. The key is the ID, so an entry has no `id` field; an `id` found inside an entry is ignored and dropped at the next rewrite.
- A metric keeps its ID for life: a new title, filter, type or any other edit leaves it unchanged. Only deleting a metric and adding a new one gives a new ID. A new metric gets a new random UUID, so two people who each add a metric never write the same key.
- Each value is the metric's configuration. `title`, `widgetType`, `colorTheme` and `sortOrder` are required; `colorTheme` is one of the `ColorTheme` values, written exactly as listed under Checkbox, Progress, Rating, and Select Configuration. `rowFilterCombination` and `rowFilters` are optional. The block named by `widgetType` may be left out. When it is present, `statConfig` requires `function`, `trendConfig` requires `dateColumnId`, `function` and `resamplingPeriod`, and `breakdownConfig` requires `groupByColumnId` and `function`. An entry missing a required key, or with a value of the wrong type, is not shown and is preserved as described below.
- Titles are trimmed and may repeat. Two metrics with the same title are told apart by their IDs.
- `sortOrder` is an integer. Metrics are listed by ascending `sortOrder`, then by ID, so two metrics with the same value (for example after two people each add one on separate branches) keep one fixed order without either being renumbered. A new metric takes the last value plus 1,000,000. A move changes only the moved metric's `sortOrder` when its new neighbours leave a free value between them; otherwise it renumbers only the metrics it passes.
- Unknown keys inside an entry are preserved (see [Unknown-key preservation](#format-versioning--compatibility)). A unique root member that is not a readable metric has its JSON content preserved under its key through every rewrite and is not interpreted.

Reading `metrics.json`:

- A JSON parser keeps one of two members with the same key and says nothing, so the reader splits the root object into its members itself, in the file's byte order, and decodes each value on its own. UUID keys that differ only in letter case name the same metric.
- A repeated UUID key keeps every entry. The first member keeps the ID; each later member under the same UUID derives a deterministic RFC 4122 UUIDv5 from its key, LF-normalized JSON value bytes (each CRLF normalized to LF before hashing), and per-key repeat ordinal (independent of overall entry position in `metrics.json`, stepping aside from every literal UUID key in the file and earlier repair IDs), with a `metric_id_repeated` load warning, and the next metric save writes that ID.
- A unique key that is not a UUID and holds a metric derives a deterministic RFC 4122 UUIDv5 by the same position-free rule, with a `metric_id_repaired` warning, and the next metric save writes that ID. If any non-UUID root key repeats in `metrics.json`, the file fails closed (`metrics_file_unreadable`) naming the repeated key before value decoding: metric writes are refused and non-metric saves leave `metrics.json` untouched.
- An entry under a metric ID that cannot be decoded as a metric, or a unique non-UUID key whose value is valid JSON but not a metric, is not shown (reported as `metric_widget_config_decode` naming the metric ID and, when present, its trimmed title for UUID keys), and its JSON content is preserved under its key through every rewrite. If an entry's value cannot be decoded as JSON at all (for example an out-of-range number on a metric field), the whole file is treated as unreadable.
- When `metrics.json` contains Git conflict markers (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`, including runs of seven or more marker characters, in any Git conflict style and with LF or CRLF line endings) or bytes that are otherwise not one readable JSON object, it fails closed (reported as the load warning `metrics_file_unreadable`): package inspection reports the notice to resolve the conflict in Git (or fix the JSON), reads that request metrics, template export or creation from the package, metric writes, every column rename or delete, every select-option rename or removal, other column changes that could affect metrics, and any change to an existing document `timeContext` are refused with that notice until `metrics.json` is one valid JSON object, and non-metric-affecting saves leave `metrics.json` byte for byte as it is.
- A malformed `datePeriod` in a metric filter refuses the package load, as it does in `views.json`.

Writing `metrics.json`:

- The file is canonical managed JSON: pretty-printed, sorted keys, literal slashes, one final LF.
- A save rewrites the file only when metrics are dirtied — by adding, editing, moving, removing, or replacing metrics, or by renaming a column or select option referenced by a metric. Non-metric saves (row, rowdoc, view, description, and non-migrating column or option edits) never rewrite or settle `metrics.json`, even after a load-time key repair or stale-filter normalization. On a metric save (other than a full collection replacement), only the metrics touched since the last save are serialized from in-memory state; untouched metrics retain their on-disk configuration and unknown keys from the document's origin `metrics.json` with any updated `sortOrder` applied, and any pending load-time key repair is settled into canonical JSON. Otherwise the existing bytes stay as they are, whatever their styling. When existing `metrics.json` is unreadable or contains Git conflict markers, metric writes are refused and non-metric saves never replace it. A metric write that leaves no metrics and no preserved root members removes a readable `metrics.json`.
- Metric results are computed when read and never stored.

**Metric reference lookup:** The Structable tool resolves a metric by its UUID metric ID (matched case-insensitively) or, when no UUID matches, by its trimmed title (ignoring letter case); pre-2.3 slug identifiers are not resolved as aliases, and a title matched by more than one metric is refused as `ambiguous`, listing their UUIDs, and saves nothing. Shortcuts resolves metric parameters through `StructableMetricEntity` UUIDs: `StructableMetricEntityQuery` resolves unique trimmed titles to their entity, omits ambiguous duplicate titles so Shortcuts prompts the person to choose from disambiguated suggestions, and surfaces unreadable `metrics.json` errors directly.

#### Retired pre-2.3 `Metrics/` files

Formats before 2.3 stored metric configurations and cached results at `Metrics/<folder>/config.json` and `Metrics/<folder>/data.json`. Format 2.3 does not migrate pre-2.3 metrics: readers ignore `Metrics/<folder>/config.json` and `Metrics/<folder>/data.json` without loading them or emitting warnings. On any mutating save, writers delete only regular-file `Metrics/<folder>/config.json` and `Metrics/<folder>/data.json` leaves, then delete any `Metrics/<folder>/` directory left empty, and delete `Metrics/` itself only if it is then empty; every other file or directory under `Metrics/` stays untouched.

Widget configuration rules:

- `widgetType` determines which nested config object is populated: `statConfig`, `trendConfig`, or `breakdownConfig`
- widget column references such as `dateColumnId`, `valueColumnId`, `groupByColumnId`, and `rowFilters[].columnId` use schema column names
- `rowFilterCombination` controls whether widget row filters use `and` or `or`; older configs that omit it default to `and`
- widget row filters support Link identity equality and emptiness, Backlink numeric counts, checkbox, single-select, multi-select, rating, text, URL, email, phone, number, progress, date, `created_timestamp`, and `updated_timestamp` columns
- single-select filters use `singleSelectEquals`, `singleSelectNotEquals`, `singleSelectIn`, and `singleSelectNotIn`; negative conditions match only non-empty single-select cells, and continue matching newly added options unless those options are explicitly excluded
- text-like filters use `textContains`, `textDoesNotContain`, `textEquals`, `textNotEquals`, `textStartsWith`, `textEndsWith`, `textIsEmpty`, and `textIsNotEmpty`
- for a declared `text` column, `textIsEmpty` matches only an empty cell; a value containing only spaces, tabs or line breaks matches `textIsNotEmpty`. Other text-like column types retain their existing whitespace normalization, and this distinction does not change filter-operand normalization or text comparison rules
- Link filters use `textEquals` and `textNotEquals` with a nonempty string `value`, or `textIsEmpty` and `textIsNotEmpty` without an operand. Equality compares the stored row ID exactly, including case and whitespace; it does not use labels or ordinary text comparison rules. Normalization preserves the operand verbatim without resolving the target. `textNotEquals` excludes empty links. Only an unset cell or an empty string is empty; a whitespace-only stored ID remains an unresolved, nonempty link. These predicates work even when the related document or target row is unavailable.
- number, progress and Backlink count filters use `numberEquals`, `numberNotEquals`, `numberGreaterThan`, `numberGreaterThanOrEqual`, `numberLessThan`, `numberLessThanOrEqual`, `numberBetween`, `numberIsEmpty`, and `numberIsNotEmpty`
- multi-select filters use `multiSelectContainsAny`, `multiSelectContainsAll`, `multiSelectContainsNone`, `multiSelectIsEmpty`, and `multiSelectIsNotEmpty`
- date filter `value`, `start`, and `end` accept both cell encodings on read: a calendar date such as `2026-07-04` or a full ISO 8601 instant. Metrics writers emit the same canonical UTC instant string, preserving milliseconds, across directory saves, file-wrapper saves, fingerprints, and the Structable tool's metric/filter surfaces; surrounding JSON formatting is not part of that value-level guarantee
- `dateOn` matches the selected calendar day for date-only columns and the selected minute for date-time and timestamp columns
- Format 2.1 adds canonical `datePeriod` conditions described below. Legacy relative presets and the earlier `dateNextDays`, `dateLastDays`, `dateOnOrAfterToday` and `dateBeforeToday` encodings remain readable. New or explicitly supplied/edited temporal conditions canonicalize to periods; unrelated saves need not rewrite untouched legacy conditions.
- Legacy conditions `{"type":"dateNextDays","days":7}` and `{"type":"dateLastDays","days":7}` require an integer `days` from 1 through 365 and include today. They map to complete day windows with `count = days` and `endOffset = days - 1` or `0`, respectively. `{"type":"dateOnOrAfterToday"}` and `{"type":"dateBeforeToday"}` take no operand and map to day boundaries at offset 0, with relation `onOrAfter` or `before`.
- invalid widget row filters are normalized in memory on load: missing columns, incompatible condition types, empty text operands, stale select options, empty select lists after cleanup, and out-of-range rating or progress values are removed, while reversed number/date `between` bounds are reordered. That normalization does not mark the document edited or rewrite `metrics.json` on non-metric saves; it persists only for metrics touched by a metric edit or a column/select-option migration, while untouched metrics retain their on-disk filters across other metric edits and moves. A filter in `metrics.json` or `views.json` that omits `id` derives a deterministic RFC 4122 UUIDv5 from its owner ID, filter index, `columnId`, and canonical condition encoding (avoiding explicit IDs in the same array) so filter identity remains stable across reads. Derived IDs are written the next time the file that holds them is rewritten.
- metric results are computed when read and never stored. Retired pre-2.3 `Metrics/<folder>/config.json` and `Metrics/<folder>/data.json` files are ignored on read and removed on save along with any `Metrics/<folder>/` or `Metrics/` directory left empty. Trend points and breakdown segments do not have persisted item IDs. Breakdown results are display-ready and collapse more than 8 groups into the top 7 groups plus an `Other`. Other applies the selected function to the overflow categories' underlying values. Count counts category memberships; numeric functions ignore empty values.
- when a document window scopes inspector metrics to its applied table filter/search result, those values are a transient in-memory presentation overlay. They never enter the canonical metrics cache, dirty state, save snapshots, or the Structable tool's output

### CSV Encoding Rules

- UTF-8 encoding always; invalid byte sequences are rejected with record and field diagnostics instead of replacement characters
- readers tolerate a single leading UTF-8 byte order mark; writers never emit one
- first row is the header, required even for an empty table; a zero-byte or BOM-only file is invalid
- records wider than the schema columns plus `ID` are rejected before rows become live; shorter records retain empty trailing values and deterministically repair an omitted ID
- CSV row order is the canonical manual order
- stable row identity is persisted through a trailing `ID` column in `data.csv`. An ID is lowercase letters and digits only, unique in the document, such as `mngfz756` or `task001`. Structable makes new IDs from the current time in milliseconds, written in base 36. Capitals are lowercased on load, but a document does not open if a row with capitals has a rowdoc; an ID with any other character is replaced by a new one (note 9)
- headers in `data.csv` must follow the stored columns in `schema.json` order (excluding `backlink`), then `ID`, and match column names case-insensitively
- the row-number column is UI-only, always shown at visual column 0, and is never persisted to `data.csv`
- optional `manifest.json.rowArchetype.singular` stores the singular row label, such as `Contact`; blank or absent means `Row`; optional `rowArchetype.plural` overrides the derived plural
- `ID` is a reserved public system field, not a schema column
- declared `text` columns preserve leading/trailing spaces, tabs and line breaks in supplied or decoded CSV values, including whitespace-only values. A zero-length value is an empty cell; whitespace-only text is not. Native input, imports mapped to Text, package reopen and subsequent saves use this same distinction. Other column types keep their existing parsing and normalization, including invalid typed values retained as text
- date columns whose format omits time store calendar dates as date-only ISO 8601 (`YYYY-MM-DD`); Structable supports Gregorian years `1583...9999`, beginning with the first full year after the native system calendar's historical cutover so package validation, rendering, editing, filtering, and metrics share one calendar interpretation. ISO-looking values outside that range remain text after normal surrounding-space trimming on package load and are rejected by strict agent writes. A supported calendar date is timezone-independent and canonically the UTC midnight of its day, so the same file names the same day on every machine
- date columns whose format includes time, and timestamp columns, canonically write UTC-normalizable ISO 8601 instants in the form `YYYY-MM-DDTHH:MM:SS[.fraction](Z|z|signHH|signHH:MM|signHHMM)`, where `sign` is `+` or `-`; strict agent writes reject date-only input for these columns, while native package reads accept legacy `YYYY-MM-DD` values as UTC midnight and canonicalize them to a full instant on the next write. Both the written civil year and normalized UTC year must remain in `1583...9999`
- instant fractions are persisted canonically at millisecond precision: one or more fractional digits are accepted, digits beyond the first three are intentionally truncated on intake, trailing zeroes are omitted on write, and integral-second values retain the `...:SSZ` form
- migration is lenient-read plus canonicalize-on-write: an exact UTC-midnight value in a day-granularity date column remains that canonical day; a full instant with an explicit numeric UTC offset preserves the `YYYY-MM-DD` day written in that offset; other legacy full instants (notably historical picker values serialized with `Z`) use the migration process's current timezone when the instant is local midnight there, otherwise they fall back to the nearest UTC day. The value is rewritten date-only on the next save. This recovers local-midnight picker writes across fractional offsets, DST, and UTC+14 in the writer's timezone while preserving the established result for most packages moved between timezones. A non-midnight `Z` instant carries no writer-timezone metadata, so moved legacy values beyond UTC+12 remain inherently ambiguous until canonicalized.
- toggling a date column's include-time setting from `true` to `false` snaps every existing row instant and every absolute `on` / `before` / `after` / `between` operand in metric row filters that reference the column to the nearest UTC calendar day under the established rounding policy; relative and empty-state filter modes do not carry absolute operands and remain unchanged. All row and metric-filter snaps are preflighted before changing the schema; if any resulting day would fall outside `1583...9999`, the entire edit is rejected without changing schema, rows, metrics, or package bytes. Toggling from `false` to `true` keeps the canonical midnight values and re-encodes them as full UTC instants on the next write
- booleans are stored as `true` / `false`
- numbers are stored as plain decimals, without grouping separators, currency symbols, or percent signs
- progress values are stored as raw decimals in `0...1`
- progress persistence/import parsing is locale-neutral and never strips commas; an ambiguous value such as `0,1` stays text instead of becoming `1`. Human-facing filter input separately accepts the current locale's decimal separator and percent symbol.
- native `data.csv` date parsing is locale-neutral: non-ISO localized text stays text instead of changing meaning between machines. The explicit user-facing foreign CSV import flow may additionally interpret dates using the current locale, but localized results must remain within both UTC persistence bounds and the displayed civil-year bounds. Human-facing instant pickers use the same intersection so extreme offsets cannot display year 1582 or 10000. Day-only pickers instead bind directly to canonical UTC-midnight dates across the full `1583-01-01...9999-12-31` range, including civil days skipped by a local timezone.
- rowdoc columns store package-relative `.md` paths such as `Rowdocs/Notes/<row-id>.md`; the file name must be the row's `ID` exactly
- multi-select values are option IDs joined by `|`. Inside an ID, a literal `\` is written `\\` and a literal `|` is written `\|`; these are the only escapes. A `\` before any other character, or at the end of the value, is a literal `\`. IDs are stored in the order they were added to the cell. That order carries no meaning for filters, metrics or change detection. A cell does not repeat an ID; a reader drops a repeat and keeps the first.
- standard CSV escaping rules apply: quote fields containing commas, quotes, or line breaks, and double embedded quotes

### Algorithmic date periods (2.1)

A filter condition keeps its normal column/ID wrapper and uses `{"type":"datePeriod","period":{...}}`. The closed inner object is either:

- Window: `{"kind":"window","unit":"day","count":7,"endOffset":-7,"extent":"complete"}`.
- Boundary: `{"kind":"boundary","unit":"day","offset":0,"relation":"onOrAfter"}`.

Units are day, week, month, quarter and year. Count is an integer 1–10000; offsets are integers −10000–10000, additionally constrained by checked arithmetic in the supported Gregorian 1583–9999 domain. Reject missing, extra, mixed, noninteger or out-of-range operands. A complete window is `[P + (endOffset-count+1) units, P + (endOffset+1) units)`, where P is the current unit's start in document context. Day/count7/end0 includes today and six prior days; end−1 means seven completed days; end−7 selects the immediately preceding seven-day window. Day/count30/end29 includes today and the next 29 days. Month/count1/end0 means the whole current month, including future dates.

`extent:"throughCorrespondingDay"` requires count 1, unit week/month/quarter/year and endOffset ≤0. It ends after the corresponding civil day: weekday position, day of month, month-in-quarter/day, or month/day. Clamp only nonexistent target days, without sticky month-end: May31→February28/29, April30→March30; Nov4 in Q4 maps to Aug4 in Q3. It includes the whole target day, not merely elapsed time up to now. Future to-date and multi-period matched-progress windows are unsupported.

Boundary relations are `before` (`<` start of the offset unit) and `onOrAfter` (`>=`). Bounds are open on the other side. Missing date values do not match; use empty conditions explicitly. Resolve one captured now and context per logical operation, including continuation pages. Date-only comparisons use UTC civil carriers; timed columns project civil bounds to instants with start-inclusive/end-exclusive semantics. The earliest valid occurrence starts a civil day; midnight gaps use its first valid instant, repeated boundaries use their earlier occurrence, and a wholly skipped civil day produces equal instant endpoints. Date-only values remain valid independently of such skipped local days.

Unknown condition discriminators or malformed persisted new periods refuse package loading before lossy saved-view recovery or undecodable-metric preservation can hide them. Preserve original bytes and report the file/filter path. A valid but runtime-unresolvable period is a results error, never a successful empty table, zero KPI or removed filter. Existing recognized out-of-bounds absolute-date salvage applies only to `views.json`; in `metrics.json`, an entry with an out-of-bounds absolute date is preserved undecoded under its key. New absolute date-only operands are canonical civil carriers; legacy noncanonical operands can require manual correction when assigning document context.

### Important Notes

1. **Row numbers are generated** - they are derived from physical CSV row order and are not stored in the package; stable row identity is instead persisted via the trailing `ID` column.
2. **Column names are identifiers** - Structable treats column names as stable schema identifiers, requires case-insensitive uniqueness, and for `rowdoc` columns also requires uniqueness after the storage-folder normalization used for `Rowdocs/<Column>/...`. Readers enforce these identity invariants at load: a package whose `schema.json` contains case-insensitive duplicate names, an empty name, a column claiming the reserved `ID` name, or colliding rowdoc storage folders is rejected with a teaching error identifying the offending column; unlike the value-level leniency in note 10, identity corruption is never repaired silently.
3. **Schema stays flat** - type-specific configuration stays in dedicated fields such as `numberFormat`, `dateFormat`, `options`, `checkboxIcon`, `checkboxColor`, `progressColor`, and `ratingColor`.
4. **Column descriptions are optional** - they power header help and can help external agents, but are not required.
5. **Generated guidance stays static** - `AGENTS.md` points external agents to native files and global rules, but it does not duplicate the current schema or widget list. The app's own saves do not rewrite it; they carry the existing file forward like any other member they did not author.
6. **Row archetypes are manifest-backed** - `manifest.json.rowArchetype.singular` optionally stores the singular row label; absent or blank falls back to `Row`; `rowArchetype.plural` optionally overrides the derived plural.
7. **Document descriptions are README-backed** - the optional root `README.md` stores user-authored package purpose/context and is removed when blank.
8. **Rowdoc bodies are file-backed** - populated `rowdoc` cells keep their markdown bodies in `Rowdocs/<Column>/<RowID>.md`, while `data.csv` stores only the relative reference path. A zero-length body file with a live reference is a valid state, distinct from an unpopulated cell.
9. **Row IDs and their rowdoc references are repaired within the native format** - if the `ID` column is present but a row ID is omitted, blank, duplicated, invalid, or requires normalization, Structable repairs it on load. Each repaired row's populated `rowdoc` cells with unambiguous package-path spelling are canonicalized to `Rowdocs/<Column>/<RowID>.md`; references in rows whose IDs did not change are left alone. The next write persists the row repair and copies the exact referenced source bytes to each canonical target, including when multiple repaired cells shared one source. Migration planning retains every raw Unicode spelling through collision validation and rejects a missing or invalid source, an already occupied target (including one owned by an unchanged row), or case- or Unicode-equivalent source, target, or final reference components with different spellings before persistence mutation, leaving package bytes unchanged for manual correction.
10. **Agent-surface writes validate strictly** - imports into an existing schema reject unknown headers, duplicate case-insensitive destinations (including `ID`), and surplus unmapped fields before mutation. Row-write objects reject duplicate case-insensitive keys. The Structable tool's row writes and delimited imports reject values that do not match the column's stated encoding (teaching errors instead of coercion), match select values case-insensitively against option IDs, and persist the canonical ID. JSON row writes (create, add, update and upsert) reject unknown select options before saving; the error names every refused value in the call, lists the valid options of each column involved, and may suggest a close match without applying it. To create an option intentionally, add it to the column first with the `add_option` column action. Delimited imports create unknown options with assigned colors and report them in `createdOptions`. Day-granularity date columns accept only calendar dates like `2026-07-04`; a time-bearing ISO 8601 value is rejected with a teaching error naming the calendar-date encoding, while date columns that include time and timestamp writes accept the strict instant grammar above. Load-time parsing of hand-edited files is locale-neutral: invalid or non-ISO date/timestamp values remain text after normal surrounding-space trimming instead of being coerced, and unknown select options in `data.csv` are cleared when the package loads, so direct file edits must add options to `schema.json` first. Number and progress cells read leniently but full-string: US-grouped (`1,234.56`), currency-prefixed, exponent, and percent forms are accepted whole — a percent string like `50%` reads as its semantic value `0.5` — and an unparseable value remains text after the same normalization instead of being truncated or dropped.

JSON row inputs also accept native numbers for number, progress and rating columns, and native booleans for checkbox columns. Native numbers must have at most 15 significant decimal digits, magnitude at most 9007199254740991, and an exact decimal round trip through the transport and decimal storage; scientific notation is normalized to plain decimal text. Values outside that policy must use quoted plain decimal strings. Column ranges still apply; numbers and booleans are not coerced into text, select or date columns. JSON row inputs also accept a list of option IDs for a multi-select column, such as `["Planning","Finance"]`. List items are literal option IDs, with no delimiter and no escapes, and each must be a string; blank items are dropped. An empty list writes an empty cell. On an update of existing rows, a multi-select cell also accepts `{"add":[...],"remove":[...]}`, which removes and then adds the named options and keeps the rest; other row writes refuse it. A multi-select write sets which options the cell holds: options already in the cell keep their position, new options are appended in the order given, and a write that names the same options in another order is not a change and does not move the row's Updated time. A write that changes nothing saves nothing. A single-select column accepts a list of exactly one item. In a `|`-joined string input, a `\` that is not part of `\\` or `\|` is rejected. The Structable tool returns multi-select cells as lists of option IDs in machine query results. Strings follow the encoding rules above, null writes an empty cell, and `data.csv` stores the same text whichever form a value arrives in.

### Links and Backlinks (2.2)

A Link is a to-one reference to a row in another document. Its column stores the target location, expected document identity and scalar display choice; each CSV cell stores only the target row ID. Backlinks are explicitly configured inverse columns, not a scan of all documents or a relational join engine.

```json
{"name":"Release","type":"link","width":160,"linkTarget":{"path":"Releases.structable","documentId":"234e4567-e89b-12d3-a456-426614174000","labelColumn":"Version","contextColumn":"Date"}}
```

```json
{"name":"Issues","type":"backlink","width":110,"backlinkSource":{"path":"Issues.structable","documentId":"345e4567-e89b-12d3-a456-426614174000","column":"Release","labelColumn":"Title","contextColumn":"Status"}}
```

A bound `linkTarget` object requires `path` and `documentId`, and optionally accepts `labelColumn` and `contextColumn`. A bound `backlinkSource` object requires `path`, `documentId` and `column`, and optionally accepts `labelColumn` and `contextColumn`. `documentId` must be a UUID. A legacy draft or hand-authored configuration without it remains readable and unchanged, but is unbound: related values and writes are unavailable until an explicit Choose or relocate command binds the intended document. Merely opening, querying, or editing an unrelated setting never captures the current file as a trusted target. The `column` names the forward Link column in the source document; both display-column names refer to that related document's schema. Missing or null configuration objects remain readable as unconfigured columns, but do not provide usable related values; a supplied object must have its required fields with the stated types.

Paths are non-empty relative package paths: they must not begin with `/` or `~`, contain NUL, or omit the `.structable` extension (matched case-insensitively). They resolve against the folder containing the referring package, use POSIX separators, and may contain `..`: a document in the same folder is just its file name, such as `Releases.structable`, and `../` reaches the folder above. Access permissions remain local runtime state, never schema content. `documentId` binds a configuration to the related package's manifest UUID: the relative path locates a package, and the UUID verifies it. ID equality never searches for or substitutes a package at another location. A different document at the same path is unresolved even if it contains matching row IDs. Backlinks verify their source identity and the source Link's expectation of the receiving document. Row IDs are document-local; a Backlink source column must resolve its forward target to the receiving document before its counts are usable. A path resolving to the same document, including a symlink or matching filesystem identity, is an invalid related source rather than a recursive read. Self-links and automatic cascades are not supported by this extension.

`labelColumn` and `contextColumn` are optional scalar columns. A rowdoc, multi-select, Link or Backlink is not an eligible label/context source. Invalid choices produce a warning. An absent or invalid label choice falls back to the first eligible non-timestamp column in schema order; an absent or blank resulting label falls back to the row ID. An invalid context choice is omitted. Related reads open only `manifest.json`, `schema.json` and `data.csv`; they do not read rowdoc bodies, project rowdoc columns, or recursively follow related columns. Display labels do not replace stored IDs. Duplicate labels remain distinct by row ID.

A Backlink exists in `schema.json` but has **no header or cell in `data.csv`**. CSV header order is all stored schema columns followed by `ID`. Counts, source-row lists and labels are memory-only. Related updates do not dirty the receiving document or change CSV bytes. Like every metric result, a full-document result that depends on Backlinks, including through filters, is computed when read and never persisted. A metric is Backlink-dependent when a Backlink column appears in `rowFilters[].columnId`, `statConfig.valueColumnId`, `trendConfig.dateColumnId`, `trendConfig.valueColumnId`, `breakdownConfig.groupByColumnId` or `breakdownConfig.valueColumnId`.

An unreachable document and a missing row are different states. When the target document is unavailable, existing Link values are retained and changes to those fields are refused; unrelated row edits/additions remain allowed. Omitted fields and unchanged values do not mutate links. Whole-row duplication and undo/redo retain their existing semantics. When the target is reachable but a row is missing, that unresolved Link can be cleared or replaced. Loading does not clear unknown or malformed Link IDs. Relocation is explicit; no cascade, automatic repair or guessed substitute target is performed. Relocating a bound reference preserves its expected identity. An explicit replacement/rebind changes that expectation while retaining stored row IDs, so existing row references must still resolve in the chosen document. Copying a whole folder with the same relative layout preserves its internal references and identities. Single-document instantiation creates a fresh identity. UUID alone is insufficient when legitimate copies share an identity.

Native table grouping by a Link uses the exact stored row ID as the group key. Labels decorate headers without changing membership; duplicate labels remain separate groups, with row IDs appended when visible groups share the same label. Groups sort by their undecorated label using natural localized order, with exact row ID as the stable tie-break and empty links last. Missing target rows and unavailable documents retain their nonempty groups with readable row-ID headers. Label refreshes can change headers and section order, never stored IDs or saved predicates. Saved views persist only the grouping column and filter operands, not labels or related snapshots. Detached queries apply saved Link filters but continue to ignore grouping because their output has no grouped presentation.

Backlink counts support numeric filters, sorting and metric arithmetic. Unknown counts are not zero. An unresolved count filter/sort blocks the projection rather than claiming no matches; a dependent metric is unavailable rather than a numeric result. Updating snapshots must be visibly distinguished from current results. Backlink grouping, Link metric breakdowns, label-based ordinary table search and general joins are outside this extension.

Tool discovery reads stored definitions without following related paths. Describe opens related documents only for bound Link columns with at least one non-empty cell, reading their row IDs, to report cells whose target row no longer exists. Related query work is scoped to explicitly selected/filter/sort/view/metric dependencies, with source paths reported; default row projections omit Backlinks. Related reads respect existing local access permissions and do not silently obtain additional access. Repair tools inspect, remap or relocate only explicitly requested links. App Intents do not create or write these new types in this extension.


### Format Versioning & Compatibility

`manifest.json.version` carries the package format version as semantic versioning. The current writable format is **2.3.0**: every save stamps `2.3.0`, whatever the document contains, so older builds refuse a 2.3 package rather than opening it without its metrics or re-deriving metric IDs from titles.

Readable band:

- Structable reads packages whose version has major `2` and minor `0`, `1`, `2` or `3`; the patch component is ignored, so the readable band is `2.0.x`, `2.1.x`, `2.2.x` and `2.3.x`
- packages outside the band are rejected at the read boundary with a teaching error naming the supported formats
- reading an older `2.0`, `2.1` or `2.2` package does not modify it. Its next save upgrades the manifest to `2.3.0`; there is no write-compatibility mode for earlier minor versions. Formats before `2.0` are outside this readable band; format `2.0` changed the stored column type to `rowdoc` and the body folder to `Rowdocs/`
- a declared `2.0` or `2.1` package containing a `link` or `backlink` column is malformed and is refused without rewriting its bytes; readers never silently restamp an under-versioned schema
- readers that only support formats through `2.2` refuse `2.3.0` before opening or writing. Update every collaborator's app and tool before saving shared documents in format `2.3`. No downgrade command is specified

Versions apply per package: a related target can remain in any readable `2.0`–`2.3` format until it is saved itself; merely being referenced does not upgrade it. The current writer normalizes the patch component to zero on save, writing `2.3.0`.

A saved manifest uses `"version": "2.3.0"` with the required time-context shape, for example:

```json
{"version":"2.3.0","timeContext":{"timeZone":"UTC","calendar":"gregorian","weekStartsOn":"monday","minimumDaysInFirstWeek":4}}
```

This fragment illustrates version and context only; the other manifest fields retain their existing requirements.

Version-bump rules:

- Optional presentation metadata at preserved levels can be added without changing the format version when ignoring it leaves existing data semantics intact, as with `hiddenColumns`. Patch bumps are not mandatory for such metadata.
- **patch bumps** (`2.0.0` → `2.0.1`) may introduce additive fields at the preserved levels below; readers in the band do not understand those fields but tolerate and preserve them through the unknown-key guarantee, so no reader update is required
- **minor bumps** (`2.0.x` → `2.1.0`) signal changes a reader must understand to interpret the package correctly; an updated reader widens its readable band only after it handles those changes. Format 2.1 adds explicit document time context and algorithmic date periods, including rolling windows and open-ended relative comparisons; older 2.0 readers do not understand these semantics
- Format 2.2 adds `link` and schema-only `backlink` columns; readers must understand their distinct CSV storage rules before accepting this minor version.
- Format 2.3 moves metrics into a single root `metrics.json` keyed by stable UUID metric IDs and allows duplicate metric titles; every save stamps `2.3.0` so pre-2.3 readers refuse 2.3 packages instead of ignoring `metrics.json` or re-deriving metric IDs from titles.
- **major bumps** (`1.x` → `2.0`) signal breaking changes; older readers must refuse the package
- precedent: the calendar-date encoding for day-granularity date columns (date-only `YYYY-MM-DD` cell values) shipped with no bump — every reader in the band already parsed date-only ISO 8601 date values, so canonicalizing the writer onto an already-readable shape introduces nothing a reader must newly understand
- `views.json` was an additive `1.2.x` member adoption. Older readers classify the then-unknown member as preserved and carry it byte-for-byte; saved-views-aware readers manage a regular file at that path while continuing to preserve a wrong-kind collision.

Unknown-key preservation:

- unknown keys at the **top level** of `manifest.json`, `schema.json`, `views.json`, `metrics.json` (non-metric root entries and undecodable UUID-keyed entries), each `schema.json` column entry, each `views.json.views[]` entry, and each metric entry in `metrics.json` are preserved verbatim across saves from the app, CLI, and MCP server — including through document edits, `documentId` regeneration, and save-time version normalization
- preserved means preserved, **not understood**: Structable never validates, interprets, or migrates unknown keys; they are carried as opaque JSON
- keys inside Structable's reserved vocabulary (the current coding keys of each file, including legacy compatibility keys such as `checkboxMode`) are Structable-owned: they may be normalized, rewritten, or dropped on save exactly as before
- if a future format version adopts a previously unknown key into its reserved vocabulary, that version's readers own the key from then on — a preserved third-party key that collides with a later official key is read (and may be rewritten) under the official semantics, so third parties should namespace custom keys (for example an `x-`/vendor prefix)
- unknown keys **nested inside known sub-objects** (for example inside `rowFilters` entries, select option objects, or `statConfig`) are **not** preserved; additive fields relying on opaque preservation must be introduced at the preserved levels. Strict `timeContext` and `datePeriod` objects are exceptions to permissive nested decoding: unknown keys are rejected, not silently dropped
- template instantiation is app-authoring, not copying: unknown keys preserved in a template package do not follow instantiated documents
- unknown numeric values round-trip through a double-precision representation: integers beyond 2^53 (and other pathological numbers) may lose precision or re-serialize in a different textual form
- an unknown key whose value cannot be represented at all (for example a number beyond double range such as `1e999`) never fails the read: the key is dropped on load — reported as a non-fatal load issue where the read path surfaces one — and does not survive the next save

---

## Column Types

| Type | Storage Format |
|------|----------------|
| `text` | Plain string |
| `rowdoc` | Relative `.md` path in `data.csv`; body in `Rowdocs/<Column>/<RowID>.md` |
| `number` | Decimal string |
| `progress` | Decimal string in `0...1` |
| `date` | Date-only ISO 8601 calendar date (`YYYY-MM-DD`); full ISO 8601 instant when the format includes time |
| `checkbox` | `true` / `false` |
| `link` | Target row ID; empty means no link |
| `backlink` | Derived column, omitted from CSV |
| `single_select` | Option string |
| `multi_select` | Pipe-delimited string |
| `rating` | Integer string |
| `url` | URL string |
| `email` | Email string |
| `phone` | Phone string |
| `created_timestamp` | ISO 8601 string |
| `updated_timestamp` | ISO 8601 string |

### Timestamp Rules

- only one `created_timestamp` column and one `updated_timestamp` column are allowed
- readers tolerate legacy or hand-made duplicates of a timestamp role; automatic bumps target the first column of that role in schema order, so any additional column of the role drifts stale but round-trips losslessly
- timestamp columns are read-only in direct cell editing
- timestamp columns cannot be renamed
- timestamp columns cannot be converted to or from non-timestamp types
- undo restores the previous `updated_timestamp` value when applicable

### Column Editing Rules

- users choose a column type when creating a new column
- existing columns keep their type after creation; changing type requires creating a new column instead

### Number Formatting

Number styling is display-only. CSV storage remains plain decimal text even when the user sees:

- decimal formatting
- currency formatting
- percent formatting
- scientific formatting
- measurement units

### Checkbox, Progress, Rating, and Select Configuration

- checkbox columns always persist `true` / `false` regardless of presentation
- progress columns persist raw decimal values and use `ColorTheme` only for display color
- select-option colors and rating/checkbox icon colors use shared `ColorTheme` vocabulary
- current `ColorTheme` values are `Indigo`, `Blue`, `Green`, `Red`, `Orange`, `Purple`, `Pink`, `Teal`, `Cyan`, `Mint`, `Brown`, `Violet`, `Plum`, `Primary`, and `Gray`
- icon values persist Structable icon tokens rather than SF Symbol names
- canonical enum-like values are the raw strings written in `schema.json` and `metrics.json`
- legacy read compatibility still accepts older option encodings and checkbox presentation fields, but Structable writes only the current canonical shape

### Widget Configuration

- `metrics.json` is the sole persisted root metrics file, keyed by stable UUID metric IDs; retired pre-2.3 `Metrics/<folder>/config.json` and `Metrics/<folder>/data.json` files are ignored on read and deleted on save along with any emptied folders
- `widgetType` uses `stat`, `trend`, or `breakdown`
- `sortOrder` is an integer; metrics are listed in ascending `sortOrder`, with ties ordered by metric ID
- `colorTheme`, `statConfig.function`, `trendConfig.function`, `trendConfig.resamplingPeriod`, `breakdownConfig.function`, `rowFilterCombination`, `rowFilters[].condition.type`, and `rowFilters[].condition.range` all persist app-defined raw enum strings
- widget configs stay document-specific, but they do not alter the `schema.json` contract

---

- **Format version:** 2.3.0
- **Date:** December 23, 2026
