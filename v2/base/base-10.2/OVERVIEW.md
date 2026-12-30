# base-10.2 overview

Short pack changelog only. Full requirements: [docs/BIBLE.md](../../../docs/BIBLE.md).

| | |
| --- | --- |
| **BASE id** | `base-10.2` |
| **Parent** | `base-10.1-diet-017` |
| **Floor** | `base-10.1` |
| **Status** | Numbered name of diet-017. Not a release. `CURRENT.json` stays base-1. The lab basic build serves this pack. Contract hash stays the parent stamp. |

## What changed

Nothing in the system message or the tool text. The bytes are diet-017 with `_lineage.base_id` set to `base-10.2`. The diet line that produced those bytes is in [LINE_BY_LINE.md](../../../logic_review/LOGIC_BASE_10_1_diet-017/LINE_BY_LINE.md).

Analytics system message: 12,041 characters, the same as diet-017. Analytics hash stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.

## Score

The locked 29-question suite, three runs each, on 2026-12-30: base-10.1 met 26/29, this pack met 27/29, better:worse 1:0. Versus is run 1. The better row is `travel-uk-beach-pipeline`. `beer-search-lager` and `travel-search-beach` missed on both packs. Report: `baseline/reports/2026-12-29-diet-017-full/`.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.2/min --base 10.2 --out v2/base/base-10.2 --no-set-base-id
python3 scripts/verify_base_pack.py --base 10.2
```
