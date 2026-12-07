# base-9.1-prototype-5 overview

| | |
| --- | --- |
| **BASE id** | `base-9.1-prototype-5` |
| **Parent** | `base-9.1-prototype-4` |
| **Spec** | [CONSTITUTION_DESIGN_v3.md](../../../docs/CONSTITUTION_DESIGN_v3.md) § Prototype 5 |
| **JSON** | `min/chat_request_<mode>_base-9.1-prototype-5.json` |
| **Text** | `text/chat_request_<mode>_base-9.1-prototype-5.txt` |
| **Status** | Cut 2026-12-07. Lab image `zeus:1.0.0-beta.3-ze488-proto5` embeds it. `CURRENT.json` stays base-1. The Zeus pin keeps serving base-9.1. |

## What changed

The bytes are prototype-4 plus two `traverse` call examples.

- `search` keeps its four call examples and the `matches`, `terms`, `ranges`, and `booleans` arm examples.
- `pipeline` keeps its two skeletons.
- `traverse` `parameters.examples` gains the forward hop `["<field>"]` and the inverse hop `[{"inverse":"<From.field>"}]`.
- `describe`, `get`, `find`, `analyze`, `set`, `order`, `enrich`, `project`, `rail`, and `return` stay without an example.
- The `walk_path` property sentence, the relation sentence, and the path-line list rule stay where prototype 2, 3, and 4 put them.

## Unchanged

- The prototype-4 list rule and the prototype-3 walk seed sentence.
- 14 verbs, including `rail`.
- Required Layer A four: `summary`, `query_decomposition`, `decomposition`, `confidence`.
- Envelope `_format: "zeus.chat_request.v2"`.
- Contract hashes stay the stamps copied from the parent. They were not recomputed.
- `_base_meta.base_id` is still the inherited `base-6.1`.
- base-9.1, prototype-1, prototype-2, prototype-3, and prototype-4 were not edited.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.1-prototype-5/min --base 9.1-prototype-5 --out v2/base/base-9.1-prototype-5 --no-set-base-id
python3 scripts/new_base.py --refresh-manifest --base 9.1-prototype-5
python3 scripts/verify_base_pack.py --base 9.1-prototype-5
```
