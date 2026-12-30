# base-10.1-diet-017

Ship pack for chat_request catalogs. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-10.1-diet-017` |
| **JSON** | [`min/chat_request_<mode>_base-10.1-diet-017.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-10.1-diet-017.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Parent** | `v2/base/base-10.1-diet-015` |
| **Requirements (docs)** | [BIBLE.md](../../../docs/BIBLE.md) |
| **Roadmap** | [ROADMAP.md](../../../docs/ROADMAP.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Prompt assembly** | [PROMPT_ASSEMBLY.md](../../../docs/PROMPT_ASSEMBLY.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. Numbered as [`base-10.2`](../base-10.2/). The lab basic build serves that folder. |

Keeps diet-015. After `then project on @step.doc_keys`, the full-text close says that bind is `doc_keys` and a hybrid search projects `@step.node_ids`. Not a release. Do not run `scan_catalogs`. Against its parent, the analytics file is 48,925 → 49,013 (+88) characters and the system message is 11,953 → 12,041 (+88). The system message grew, so this is not a size keep on the prompt. The 2026-12-30 fourteen-row keep spot opened both scopes. On that suffix, against the parent, beer is 19,770 → 19,858 and travel is 28,625 → 28,713. Against base-10.1 the spot is 14/14 both, rounds 36 → 34. Nothing that base-10.1 met went miss. The locked 29-question suite, three runs, scored 26/29 against 27/29, better:worse 1:0. This diet was accepted and numbered [`base-10.2`](../base-10.2/). diet-015 stays the parent of this folder.

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.1-diet-017/min --base 10.1-diet-017 --out v2/base/base-10.1-diet-017 --no-set-base-id
python3 scripts/verify_base_pack.py --base 10.1-diet-017
```

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-10.1-diet-017 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
