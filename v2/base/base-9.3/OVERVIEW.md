# base-9.3 overview

| | |
| --- | --- |
| **BASE id** | `base-9.3` |
| **Parent** | `base-9.2-diet-014` |
| **Bytes from** | the kept grok-4.7 diet of `base-9.2` |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) |
| **JSON** | `min/chat_request_<mode>_base-9.3.json` |
| **Text** | `text/chat_request_<mode>_base-9.3.txt` |
| **Status** | Released catalog, 2026-12-07. Numbered name of `base-9.2-diet-014`. Not embedded. `CURRENT.json` stays base-1. The lab image still serves base-9.1. The diet experiment folders stay local. |

## What changed

The model text is the kept diet of base-9.2. The constitution v3 spec is unchanged. The cuts that stayed:

- `search` no longer has a `ranges` property. `matches`, `terms`, and `booleans` stay. `search` WHEN defers to the access-path line: WHEN that line names search, WHEN NOT that line names find or walk_path, and KEY strategy is the one that line names.
- The `language / text_fts` bullet is shorter. One facet stays its own call. A phrase with no indexed field uses `strategy` `hybrid`. One quoted word uses `strategy` `fts` with `query_text`. Two phrases stay the hybrid pipeline example.
- The three closing bullets under a vague answer are gone. The probe essay stays.
- The two Soft path hints bullets that restated client `hints.*` are gone. The heading stays, and a multi-paragraph multi-ask still does not switch to `mode=open`.

## Unchanged

- 14 verbs, including `rail`. Zeus still does not execute `rail`.
- Required Layer A four: `summary`, `query_decomposition`, `decomposition`, `confidence`. `return` still has `data_gaps` and `wish_i_knew`.
- Envelope `_format: "zeus.chat_request.v2"`.
- Each mode keeps the contract hash copied from `base-9.2`. The hashes were not invented. Analytics stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.
- `contract.prototype` stays true. `contract.parent_base_id` stays the inherited `base-9.1-prototype-1` stamp.
- `_base_meta.base_id` is still the inherited `base-6.1`. `_lineage.parent_base_id` is `base-9.2-diet-014`. `_lineage.status` is `numbered`.
- base-9.2 was not edited.

Analytics file is 49,247 characters (12,332 tk, 49,326 bytes). System text is 12,379 characters. Versus base-9.2 the file is −3,048 characters and the system text is −1,603 characters. The diet file under the longer id `base-9.2-diet-014` was 49,280 characters. The numbered file is 33 characters shorter because the lineage id and the status word are shorter. That 33 is packaging, not another cut.

There is no single page of base-9.2 versus these bytes. The kept grok-4.7 reasoning-low pages are diet-010 versus base-9.2 (19/22 versus 20/22, net +1, rounds 58 versus 57), diet-012 versus diet-010 (21/22 versus 22/22, net +1, rounds 57 versus 55), and diet-014 versus diet-012 (21/22 versus 21/22, net 0, rounds 62 versus 62). Beer walks that the parent hit still walked on that last page, and quiet-weekend stayed off `rail`. Mercury-3 did not confirm this stack. This release does not switch the served pin.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.3/min --base 9.3 --out v2/base/base-9.3 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.3
```
