# base-9.4

Numbered name of the sentence-review cut that was [`base-9.3-prototype-2`](../base-9.3-prototype-2/). Not a release. Not embedded. The Zeus pin still serves base-9.2. `CURRENT.json` stays base-1. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-9.4` |
| **JSON** | [`min/chat_request_<mode>_base-9.4.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-9.4.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Bytes from** | `v2/base/base-9.3-prototype-2` |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) |
| **Requirements (docs)** | [BIBLE.md](../../../docs/BIBLE.md) |
| **Roadmap** | [ROADMAP.md](../../../docs/ROADMAP.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Prompt assembly** | [PROMPT_ASSEMBLY.md](../../../docs/PROMPT_ASSEMBLY.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. The served Zeus pin stays **base-9.2**. |

The Couchbase Search `query` object is not this pack. That change waits on `docs/CONSTITUTION_DESIGN_v4.md` and a `base-10.*` folder. Neither is written yet.

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.4/min --base 9.4 --out v2/base/base-9.4 --no-set-base-id
python3 scripts/new_base.py --refresh-manifest --base 9.4
python3 scripts/scan_catalogs.py
```

After `--refresh-manifest --base 9.4`, set MANIFEST `status` back to `numbered`, `parent_source` back to `v2/base/base-9.3-prototype-2`, and restore the note. The refresh rewrites all three. Do not pass `--prototype-pack`.

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-9.4 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
