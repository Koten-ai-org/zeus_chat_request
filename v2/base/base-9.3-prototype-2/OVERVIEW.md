# base-9.3-prototype-2 overview

Cut pass on base-9.3-prototype-1. This folder applies only the red Cut lines from the base-9.3 sentence review. Add, Reword, Shrink, Change, and Replace stay as they are in prototype-1. `CURRENT.json` stays base-1. Contract hashes stay the parent stamps.

| | |
| --- | --- |
| **BASE id** | `base-9.3-prototype-2` |
| **Parent** | `base-9.3-prototype-1` |
| **JSON** | `min/chat_request_<mode>_base-9.3-prototype-2.json` |
| **Text** | `text/chat_request_<mode>_base-9.3-prototype-2.txt` |
| **Status** | prototype |

## What changed

Shared system text, all ten modes:

- The opening drops the verb-list announcement and the V2-versus-V1 line. `Current mode` stays. The later ban on `get_stats`, `count_nodes`, and `list_entity_types` stays.
- Repeated copies go: the world-already sentence, the known-stored-value sentence, the Goal rail sentences, the short empty-parent sentence, and "the verbs and the id bags are the middle."
- The equality bullet drops the clause that points at the same line. The where-equality parenthesis stays.
- The shared router drops `real links > noise`. The analytics mission still says prefer real links.
- The decisive-call paragraph drops the third access-path pointer, the second "an empty list is not a selector," "that hop waits," and "best is order after the bag exists."
- "Prefer pipeline for multi-step/recall+shape," the 10–20 query motive, the stale-brief escape, and the planning-pipeline recap go.
- The empty "Verb Priority & Cost Model" heading goes. The follow-the-access-path sentence stays.
- Terminate drops the contract-miss line and the second "copy the list the plan names."
- Client inject drops `company_context`, `business_injection.rules`, and `business_rules_triggers`. `output_request.app.fields` and `policy_action` stay.

Tools, all ten modes:

- `find` drops the word "trailer." `entity_type` is "Exact MINI-SCHEMA entity type, not a human label."
- `explain` is removed.
- Pipeline `steps` drops "copy the list the plan names." The `set` inputs copy stays.
- `return` drops "return names the card step."
- "Used for evidence-loop / Helios" and "base-5 object-only" were already gone from the return tool in prototype-1. They remain in `response_output_schema.json`, which this pass does not edit.

Mode blocks:

- `analytics` drops the terminate-flavor line and two don'ts. "Treat every shared attribute as a hard identity link" stays.
- `auto` drops "prefer describe / limited find / sample search."
- `open` drops "find seed → hop → project."
- `private` drops "search → traverse → project."
- `code`, `fraud`, `research`, and `regulated` drop the fenced pipelines. The edge lines and "projected fields, not full bodies" stay.

Left in place on purpose: `matches`, `terms`, `ranges`, `booleans`, the pipeline FTS example, the forward `walk_path` example, `return.data_gaps`, and the Top N lines.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.3-prototype-2/min --base 9.3-prototype-2 --out v2/base/base-9.3-prototype-2 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.3-prototype-2
```
