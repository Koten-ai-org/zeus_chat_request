# base-10.0

Constitution v4 search cut of [`base-9.4`](../base-9.4/). Not a release. Embedded in lab image `zeus:1.0.0-beta.3-ze491`. The Zeus pin still serves base-9.2. `CURRENT.json` stays base-1. **Design docs** live under [`docs/`](../../../docs/) (not duplicated here).

| | |
| --- | --- |
| **BASE id** | `base-10.0` |
| **JSON** | [`min/chat_request_<mode>_base-10.0.json`](min/) |
| **Text** | [`text/chat_request_<mode>_base-10.0.txt`](text/) |
| **Layer A schema** | [`response_output_schema.json`](response_output_schema.json) |
| **Layer A example** | [`response_output_example.json`](response_output_example.json) |
| **Manifest** | [`MANIFEST.json`](MANIFEST.json) |
| **Bytes from** | `v2/base/base-9.4` |
| **Spec** | [CONSTITUTION_DESIGN_v4.md](../../../docs/CONSTITUTION_DESIGN_v4.md) |
| **Requirements (docs)** | [BIBLE.md](../../../docs/BIBLE.md) |
| **Roadmap** | [ROADMAP.md](../../../docs/ROADMAP.md) |
| **How this pack was created** | [CREATE_BASE.md](../../../docs/CREATE_BASE.md) |
| **Prompt assembly** | [PROMPT_ASSEMBLY.md](../../../docs/PROMPT_ASSEMBLY.md) |
| **Production pin** | Still **base-1** in `CURRENT.json`. The served Zeus pin stays **base-9.2**. |

`strategy` `fts` is taught `query`, the Couchbase Search query object. `strategy` `hybrid` is taught `query` with `text` only. `where` stays beside that object. `spatial` stays `seed_node_id`. The local branch `5.5TH-ze-491-search-query` accepts both. That branch is uncommitted. The lab image `zeus:1.0.0-beta.3-ze491` is that binary, and this folder is in it. The served pin stays base-9.2.

## Regenerate text from JSON

```bash
python3 scripts/export_base_text.py --from v2/base/base-10.0/min --base 10.0 --out v2/base/base-10.0 --no-set-base-id
python3 scripts/new_base.py --refresh-manifest --base 10.0
python3 scripts/verify_base_pack.py --base 10.0
```

After `--refresh-manifest --base 10.0`, set MANIFEST `status` back to `search_query`, `parent_source` back to `v2/base/base-9.4`, and restore the note. The refresh rewrites all three. Do not pass `--prototype-pack`. This cut did not run `scan_catalogs`.

## Scaffold next BASE

```bash
python3 scripts/new_base.py --from v2/base/base-10.0 --base <next-id>
# NEVER diet a train in place — always new folder base-<next-id>/
```
