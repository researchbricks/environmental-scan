# Cumulative source and observation inventories

The inventory is append-only, partitioned by UTC session so it remains usable as collection grows. Readable [notes](../rounds/ongoing/) and JSON records describe the same evidence. Original notes and earlier extension notes are retained in place; search them when deduplicating. Backfill can link to them without modifying them or counting them as new evidence.

## Session files

Save one UTF-8 JSON object at `sessions/YYYY-MM-DD/HHmmZ.json` per logged session. Use UTC for IDs and paths. Required top-level keys:

| Key | Contents |
|---|---|
| `schema_version` | `1` |
| `session_id` | `SYYYYMMDDTHHMMZ`; use scheduled slot, not save time |
| `scheduled_for`, `recorded_at` | ISO 8601 UTC timestamps |
| `note_path` | Repository-relative readable note |
| `status` | `evidence` or `searched_no_new_evidence`; do not log missed sessions as searched |
| `question`, `queries`, `screened` | Question; actual query strings; an array of objects with candidate/title, reason and URL when known |
| `sources` | Array of canonical source records newly registered in the current inventory |
| `observations` | Array of discrete, source-linked evidence records, including genuinely new observations on sources already registered |
| `next_gap` | One useful next search or coverage gap |

**Source record:** `id` (session ID + `-S01`), `key`, `url`, `title`, `type`, `reporter_role`, `published`, `accessed`, `scope_read`, `access_limit`, `evidence_chain`, `related_ids`. Prefer DOI, then stable platform IDs (e.g. GitHub issue, video ID), then canonical URL without tracking parameters and with a stable host. Do not remove query fields needed to identify the source. Store locators such as comment anchors, timestamps and page numbers separately. Compare titles and projects to find other versions. Use null/empty fields where appropriate, not guesses.

**Observation record:** `id` (session ID + `-O01`), `source_id`, `locator`, `evidence_kind`, `observation`, `interpretation`, `limits`, `context`, `regions`, `languages`, `research_types`, `activities`, `methods`, `frameworks_or_combinations`, `tools`, `signals`, `technology_maturity`, `assumption_relation`. Use arrays for plural dimensions, with short, reusable labels; `signals` can include need, concern, workaround, unmet need, abandonment, positive experience, or existing solution. Distinguish what the source reports from your explanation. Classify `assumption_relation` as supports, challenges, mixed, not-tested or not-applicable. Do not force a tag.

## Canonical registry

Maintain `source-keys/xx.json` as a map from canonical keys to `{id, path, chain}`; each record points to the inventory file that defines that ID. `xx` is the low byte, in two lowercase hex digits, of FNV-1a over the key's UTF-8 bytes: start at `0x811c9dc5`; for each byte use `h = Math.imul(h ^ byte, 0x01000193)`; end with `(h & 255).toString(16).padStart(2, "0")`. A connector without byte helpers can use a standard UTF-8 encoder. Reuse an existing ID on an exact match; alias keys may map to the same ID. Before adding an apparent new canonical key, look for the same DOI, title, underlying project and related historical URLs. A source may be unique but still part of an existing evidence chain. Registry shards do not replace the searchable source notes. Update affected shards with a non-forced fast-forward; refetch and merge on branch movement.

Weekly or thematic questions are filters on these records, not boundaries of the study. Coverage ledgers count verified records and separately identify missing slots, likely duplicates, unresolved aliases and thin combinations. Do not treat number of records as frequency of a practice in the world.

## Manual leads

- [Why do research findings go unused?](leads/ux-research-information-architecture.md) — LinkedIn discussion with competing explanations. Original post pending verification. Link to this note if encountered during a scheduled search to avoid double counting.
