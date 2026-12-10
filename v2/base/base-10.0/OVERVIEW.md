# base-10.0 overview

| | |
| --- | --- |
| **BASE id** | `base-10.0` |
| **Parent** | `base-9.4` |
| **Bytes from** | `base-9.4` |
| **Spec** | [CONSTITUTION_DESIGN_v4.md](../../../docs/CONSTITUTION_DESIGN_v4.md) |
| **JSON** | `min/chat_request_<mode>_base-10.0.json` |
| **Text** | `text/chat_request_<mode>_base-10.0.txt` |
| **Status** | Search-law cut. Not a release. Embedded in lab image `zeus:1.0.0-beta.3-ze491` on 2026-12-09. `CURRENT.json` stays base-1. The Zeus pin stays base-9.2. base-9.4 stays the v3 bytes. |

## What changed

The shared system text and the `search` tool now teach `query` on `strategy` `fts`. One copy in all ten modes. Slot names only.

- The access-path bullet sends a full-text question to a `query` object. `conjuncts` means every child must hit. `disjuncts` means any child may hit. `must_not` is a `disjuncts` of leaves to drop. `match` takes optional `operator` `and`. Omit `operator` to allow any word. A keyword is `term`. A number is `min` and `max`, inclusive. A boolean is `bool`.
- The search description and the `strategy` sentence name that object. `strategy` `hybrid` takes `query` with `text` only, the phrase. `where` stays beside that object. `query_text` stays the fallback and is not sent with `query`. `spatial` stays `seed_node_id`.
- The search tool gains a `query` property. One example is a `conjuncts` of two `match` leaves. The single-arm `matches` call example is gone.
- `matches`, `terms`, `ranges`, and `booleans` stay on the tool so an old call still validates. Each description says it is not sent with `query`. Their `{field, op, value}` examples are gone.
- The pipeline fts skeleton is a `conjuncts` of two `match` leaves, then `project` on `@hits.doc_keys` with `fields: ["name"]`. The hybrid skeleton stays, and each hybrid step sends `query` with `text` only. The pipeline KEY still says `abort_if_empty on a required step`.
- `where` stays: residual filter after the hybrid ANN. `strategy` `fts` does not accept `where`.

## Unchanged

- 13 verbs, including `rail`. Zeus still does not execute `rail`.
- Required Layer A four: `summary`, `query_decomposition`, `decomposition`, `confidence`.
- Envelope `_format: "zeus.chat_request.v2"`.
- Each mode keeps the contract hash copied from `base-9.4`. The hashes were not invented. Analytics stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.
- `contract.prototype` stays true. `contract.parent_base_id` stays the inherited `base-9.1-prototype-1` stamp.
- `_base_meta.base_id` is still the inherited `base-6.1`. `_lineage.parent_base_id` is `base-9.4`. `_lineage.prototype` is false. `_lineage.status` is `search_query`.
- Mode blocks, the four retired sentences, and `order.by` stay as they were in base-9.4.
- base-9.3, prototype-1, prototype-2, base-9.4, v3, and `CURRENT.json` were not edited.

The accepting binary is local branch `5.5TH-ze-491-search-query` in worktree `Zeus-5.5TH-ze-491`, cut from `5.5TH` at `88c640d`. It is not committed. The lab image `zeus:1.0.0-beta.3-ze491` was built from that worktree. This folder does not switch the pin.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.0/min --base 10.0 --out v2/base/base-10.0 --no-set-base-id
python3 scripts/verify_base_pack.py --base 10.0
```
