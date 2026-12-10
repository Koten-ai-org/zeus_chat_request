# base-10.1 overview

Short pack changelog only. Full requirements: [docs/BIBLE.md](../../../docs/BIBLE.md).

| | |
| --- | --- |
| **BASE id** | `base-10.1` |
| **Parent** | `base-10.0` |
| **JSON** | `min/chat_request_<mode>_base-10.1.json` |
| **Text** | `text/chat_request_<mode>_base-10.1.txt` |
| **Status** | Hybrid-phrase repair. Not a release. Embedded in lab image `zeus:1.0.0-beta.3-ze491-b101`. `CURRENT.json` stays base-1. The pin stays base-9.2. |

## What changed

The base-10.0 query object stays. Four sentences were added in all ten modes.

- A phrase the question does not tie to a field name is one phrase, not two facets.
- That phrase is not an indexed facet. Do not split it into `match` leaves. Two or more such phrases are the hybrid pipeline, each phrase its own `query` `text`.
- A phrase with no field name is hybrid query text, not a `conjuncts` of `match` leaves.
- Phrases with no field name fill the hybrid pipeline example. A full-text question that names a field still fills the fts example.

## Unchanged until you edit

- 13 verbs (unless this BASE deliberately changes them)
- Required Layer A four: summary, query_decomposition, decomposition, confidence
- Envelope `_format: "zeus.chat_request.v2"`

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.1/min --base 10.1 --out v2/base/base-10.1 --no-set-base-id
python3 scripts/new_base.py --refresh-manifest --base 10.1
```
