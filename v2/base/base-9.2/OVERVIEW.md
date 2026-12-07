# base-9.2 overview

| | |
| --- | --- |
| **BASE id** | `base-9.2` |
| **Parent** | `base-9.1-prototype-5` |
| **Bytes from** | `base-9.1-prototype-5` |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) |
| **JSON** | `min/chat_request_<mode>_base-9.2.json` |
| **Text** | `text/chat_request_<mode>_base-9.2.txt` |
| **Status** | Catalog release, 2026-12-07. The released catalog is now base-9.3. Numbered name of `base-9.1-prototype-5`. Not embedded. `CURRENT.json` stays base-1. The lab image still serves base-9.1. The earlier prototype folders stay. |

## What changed

The bytes are the constitution v3 cut that was `base-9.1-prototype-5`. This folder was the released catalog on 2026-12-07. The released catalog is now base-9.3. There is no new diet in this folder.

- One facet stays its own call. Facets that share one full-text index and no named rail are one `search` with `strategy` `fts`, then `project` on `@step.doc_keys`.
- A phrase with no indexed field clause stays hybrid, or a node-vector search. Two such phrases stay the hybrid pipeline example.
- `traverse` keeps the two `walk_path` examples: `path` `["<field>"]` and `path` `[{"inverse": "<From.field>"}]`.

## Unchanged

- 14 verbs, including `rail`. Zeus still does not execute `rail`.
- Required Layer A four: `summary`, `query_decomposition`, `decomposition`, `confidence`.
- Envelope `_format: "zeus.chat_request.v2"`.
- Each mode keeps the contract hash copied from `base-9.1-prototype-5`. The hashes were not invented. Analytics stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.
- `contract.prototype` stays true. `contract.parent_base_id` stays the inherited `base-9.1-prototype-1` stamp.
- `_base_meta.base_id` is still the inherited `base-6.1`. `_lineage.parent_base_id` is `base-9.1-prototype-5`.
- base-9.1, prototype-1, prototype-2, prototype-3, prototype-4, and prototype-5 were not edited.

The 2026-12-06 full suite measured these bytes as base-9.1-prototype-5 against base-9.1: 21/22 versus 22/22, better 0, worse 1, same 21, net −1. The miss was `travel-beach-itinerary`. That id is retired. The same-day one-question slice `travel-quiet-weekend` was a same: both packs hit. This release does not switch the served pin.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.2/min --base 9.2 --out v2/base/base-9.2 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.2
```
