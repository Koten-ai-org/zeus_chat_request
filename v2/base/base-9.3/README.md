# base-9.3

Released catalog, 2026-12-07. Numbered name of the kept grok-4.7 diet `base-9.2-diet-014`. Parent numbered catalog is [`base-9.2`](../base-9.2/). Not embedded. The lab image still serves base-9.1. `CURRENT.json` stays base-1. The diet experiment folders stay local. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-9.3` |
| **JSON** | [`min/chat_request_<mode>_base-9.3.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-9.3.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Bytes from** | `base-9.2-diet-014` (local diet of `v2/base/base-9.2`) |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) |
| **Requirements (docs)** | [BIBLE.md](../../../docs/BIBLE.md) |
| **Roadmap** | [ROADMAP.md](../../../docs/ROADMAP.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Prompt assembly** | [PROMPT_ASSEMBLY.md](../../../docs/PROMPT_ASSEMBLY.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. The served Zeus pin stays **base-9.1**. |

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.3/min --base 9.3 --out v2/base/base-9.3 --no-set-base-id
python3 scripts/new_base.py --refresh-manifest --base 9.3
python3 scripts/scan_catalogs.py
```

After `--refresh-manifest --base 9.3`, set MANIFEST `status` back to `numbered`, `parent_source` back to `v2/base/base-9.2-diet-014`, and restore the note. The refresh rewrites all three. Do not pass `--prototype-pack`.

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-9.3 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
