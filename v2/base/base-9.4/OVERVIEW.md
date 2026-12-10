# base-9.4 overview

| | |
| --- | --- |
| **BASE id** | `base-9.4` |
| **Parent** | `base-9.3-prototype-2` |
| **Bytes from** | `base-9.3-prototype-2` |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) |
| **JSON** | `min/chat_request_<mode>_base-9.4.json` |
| **Text** | `text/chat_request_<mode>_base-9.4.txt` |
| **Status** | Numbered name of `base-9.3-prototype-2`. Not a release. Not embedded. `CURRENT.json` stays base-1. The Zeus pin stays base-9.2. The earlier prototype folders stay. |

## What changed

The bytes are the sentence-review cut that was `base-9.3-prototype-2`. This folder gives those bytes a numbered name. There is no new diet. System text matches the parent on all ten modes.

Search stays the constitution v3 law: `strategy` `fts` takes `query_text` or `matches`, not both, and `terms`, `ranges`, and `booleans` may sit with either. This folder does not teach a Couchbase Search `query` object. That object waits on `CONSTITUTION_DESIGN_v4.md` and `base-10.*`.

## Unchanged

- 13 verbs, including `rail`. Zeus still does not execute `rail`.
- Required Layer A four: `summary`, `query_decomposition`, `decomposition`, `confidence`.
- Envelope `_format: "zeus.chat_request.v2"`.
- Each mode keeps the contract hash copied from `base-9.3-prototype-2`. The hashes were not invented. Analytics stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.
- `contract.prototype` stays true. `contract.parent_base_id` stays the inherited `base-9.1-prototype-1` stamp.
- `_base_meta.base_id` is still the inherited `base-6.1`. `_lineage.parent_base_id` is `base-9.3-prototype-2`. `_lineage.prototype` is false. `_lineage.status` is `numbered`.
- base-9.3, prototype-1, and prototype-2 were not edited.

The 2026-12-09 full suite measured these bytes as base-9.3-prototype-2 against base-9.3: better 0, worse 3, same 20. The three worse rows were hybrid targets that called `fts`. The same-day spot of prototype-1 against prototype-2 was better 2, worse 0, same 10. Naming this folder does not switch the served pin.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.4/min --base 9.4 --out v2/base/base-9.4 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.4
```
