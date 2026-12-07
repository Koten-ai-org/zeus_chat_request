# GUIDE — base-9.1-prototype-5 → base-9.2

**Train:** constitution v3, numbered as base-9.2 · **Jira:** none · **Breaking wire:** No · **Date:** 2026-12-07

## What shipped

The working folder `v2/base/base-9.1-prototype-5` is now `v2/base/base-9.2`. The system text and the verb schemas are the same bytes as that prototype. The lineage id is `base-9.2`. The parent is `base-9.1-prototype-5`.

- Facets that share one full-text index and no named rail are one `search` with `strategy` `fts`, then `project` on `@step.doc_keys`.
- A `zeus_text_lowercase` field goes in `matches`. A keyword that is not an id, not an `entity_fk`, and not a container goes in `terms`. A number or a date goes in `ranges`. A boolean goes in `booleans`.
- A phrase with no indexed field clause stays hybrid, or a node-vector search. Two such phrases stay the hybrid pipeline example.
- `traverse` keeps the two `walk_path` examples. Search and pipeline keep the examples they already had.

Nothing was renamed on the wire. Each mode keeps the contract hash copied from base-9.1-prototype-5. `_base_meta.base_id` is still the inherited `base-6.1`. `contract.parent_base_id` is still the inherited `base-9.1-prototype-1` stamp. `contract.prototype` stays true.

## What did not ship

- `CURRENT.json` stays base-1.
- base-9.2 is not embedded. The lab image `zeus:1.0.0-beta.3-ze488-proto5` still serves base-9.1.
- Zeus still does not execute `rail`.
- The v1 exam open count of 1 is the old gate, not the v3 spec, and it is not accuracy.

The folder `base-9.1-prototype-5` stays so the cut can be compared with this folder.
