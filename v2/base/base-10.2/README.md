# base-10.2

Ship pack for chat_request catalogs. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-10.2` |
| **JSON** | [`min/chat_request_<mode>_base-10.2.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-10.2.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Parent** | `v2/base/base-10.1-diet-017` |
| **Spec** | [CONSTITUTION_DESIGN_v4.md](../../../docs/CONSTITUTION_DESIGN_v4.md) |
| **Line delta** | [LINE_BY_LINE.md](../../../logic_review/LOGIC_BASE_10_1_diet-017/LINE_BY_LINE.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Hop** | [base-10.1 → base-10.2](../../../docs/migration/base-10.1_to_base-10.2/README.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. The lab basic build serves **base-10.2**. base-9.4 stays embedded beside it. |

Numbered name of diet-017. Not a release. No new sentence. Contract hash stays the copied stamp `md5:5aacbf1d7a4d9d5de9436cdffbce050f`. Do not run `scan_catalogs`. Do not recompute the hash.

The locked suite of base-10.1 against this pack, three runs, grok-4.7 reasoning low, scored better 1, worse 0, same 28. Report: `baseline/reports/2026-12-29-diet-017-full/2026-12-29_base-10_1_vs_base-10_1-diet-017.html`. base-10.1 met 26/29. This pack met 27/29. The better row is `travel-uk-beach-pipeline` on run 1.

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.2/min --base 10.2 --out v2/base/base-10.2 --no-set-base-id
python3 scripts/verify_base_pack.py --base 10.2
```

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-10.2 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
