# base-9.3-prototype-1 overview

Sentence pass on base-9.3, then a constitution pass on this folder. The sentence pass applied only the Add, Reword, and Shrink lines. The constitution pass is the section below. `CURRENT.json` stays base-1. The `_hash` stamp was not recomputed.

| | |
| --- | --- |
| **BASE id** | `base-9.3-prototype-1` |
| **Parent** | `base-9.3` |
| **JSON** | `min/chat_request_<mode>_base-9.3-prototype-1.json` |
| **Text** | `text/chat_request_<mode>_base-9.3-prototype-1.txt` |
| **Status** | prototype |

## What changed

Shared system text, all ten modes:

- The opening overlay sentence now says to use the entities in the message and not invent a value.
- "Largest cut" is now "the widest filter the schema still allows."
- "Pass that facet's words through" is now "Copy the user's word for that facet."
- The walk close no longer restates `@step.doc_keys`. It still says the walk happens even when the seed row shows the field.
- The budget line names `analyze`: "Do not call `analyze` on this turn."
- The search bullet gained a short arm sentence. The constitution pass below replaces that sentence.
- The rail router says the last data call, then `return`.
- A long message stays this mode and uses `decomposition.parts`.
- The `ai_process_result` line no longer says "analyze/narrate."
- Walk, count, probe, and `query_decomposition` sentences were reworded in place.
- The vague-answer heading is "Probe versus fast path."
- "Every lens" is now "emit the whole pipeline before any row returns."
- The `policy_action` inject line drops the client mapping clause.

Tools, all ten modes:

- `get` says "Load up to 50 nodes by public node id."
- Search examples 0 and 1 use `entity_type` `<Type>`.
- `analyze` WHEN is "Do not call. No budget on this turn."
- Pipeline says "required step."
- `rail` adds the error sentence into `wish_i_knew`.
- `rail` and `return` `query_decomposition` descriptions are the short copies.
- `data_gaps` description is "Gaps in schema, data, or index."
- `business_rules_triggers` is the short object sentence.

Mode blocks:

- `auto` example recommends a named mode from the brief. The "prefer describe" line is still there.
- `code` edge line uses `calls`, `imports`, `inherits`, or `tests` only when the brief shows that edge.
- `fraud` edge line uses `shares_device`, `shares_address`, or `shares_account` when the brief shows that edge.

## Constitution pass

Aligned to `docs/CONSTITUTION_DESIGN_v3.md` on this folder only. `base-9.3` is unchanged. `_hash` stamps stay the parent stamps.

- The access-path bullet is the v3 paragraph. It names `zeus_text_lowercase`, the keyword exceptions, `ranges`, `display` and `skip`, `project` on `@step.doc_keys`, and `find` for an id or one equality with no other fts clause.
- "That parent is the `walk_path` seed." is gone. The inverse and child-forward sentences stay. "that hop waits" stays.
- The extra `walk_path` sentence about wrapping `@step.doc_keys` is gone.
- Search WHEN/KEY is the v3 search description, including "entry limit may be up to 200."
- Strategy says `fts` takes `query_text` or `matches`, not both, and that `terms`, `ranges`, and `booleans` may sit with either.
- `where` is "Residual filter after the hybrid ANN. strategy fts does not accept where."
- `ranges` is back on `search`, the base-9.2 list (`between`, `gte`, `lte`). It is not in the two-arm pipeline skeleton.
- Search examples use `query_text` `<query>` and spatial `entity_type` `<Type>`. `seed_node_id` stays `n_abc123`.
- The code, fraud, research, and regulated fences nest arguments under `params`. Sample entity names in those fences are `<Type>`. The fences stay.

This is a catalog change. The local Zeus `v2_dispatch` fts path still requires `query_text` and does not read `matches`, `terms`, `ranges`, or `booleans`.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.3-prototype-1/min --base 9.3-prototype-1 --out v2/base/base-9.3-prototype-1 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.3-prototype-1
```
