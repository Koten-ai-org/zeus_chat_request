# base-10.1

Ship pack for chat_request catalogs. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-10.1` |
| **JSON** | [`min/chat_request_<mode>_base-10.1.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-10.1.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Parent** | `v2/base/base-10.0` |
| **Spec** | [CONSTITUTION_DESIGN_v4.md](../../../docs/CONSTITUTION_DESIGN_v4.md) |
| **Requirements (docs)** | [BIBLE.md](../../../docs/BIBLE.md) |
| **Roadmap** | [ROADMAP.md](../../../docs/ROADMAP.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Prompt assembly** | [PROMPT_ASSEMBLY.md](../../../docs/PROMPT_ASSEMBLY.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. The lab basic build later moved from this pack to [`base-10.2`](../base-10.2/). |

Hybrid-phrase repair of base-10.0. Not a release. Embedded in lab image `zeus:1.0.0-beta.3-ze491-b101`. A phrase the question does not tie to a field name stays `strategy` `hybrid` and `query` with `text`. Two or more such phrases stay the hybrid pipeline. A full-text question that names a field stays `strategy` `fts` and a `query` object. Do not run `scan_catalogs`. After `--refresh-manifest`, set MANIFEST `status` back to `hybrid_phrase` and `parent_source` back to `v2/base/base-10.0`.

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.1/min --base 10.1 --out v2/base/base-10.1 --no-set-base-id
python3 scripts/verify_base_pack.py --base 10.1
```

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-10.1 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
