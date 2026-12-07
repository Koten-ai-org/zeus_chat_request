# base-9.1-prototype-5 → base-9.2

| | |
| --- | --- |
| **From** | [`v2/base/base-9.1-prototype-5/`](../../../v2/base/base-9.1-prototype-5/) |
| **To** | [`v2/base/base-9.2/`](../../../v2/base/base-9.2/) |
| **Bytes** | [`v2/base/base-9.1-prototype-5/`](../../../v2/base/base-9.1-prototype-5/) |
| **Wire** | Additive. Not a wire break. |
| **Date** | 2026-12-07 |

base-9.2 is a new folder. It is the numbered name of the constitution v3 cut that was `base-9.1-prototype-5`. The catalog was released on 2026-12-07. That release is not the `CURRENT.json` pin and it is not a Zeus embed.

`CURRENT.json` stays **base-1**. The lab image `zeus:1.0.0-beta.3-ze488-proto5` still serves **base-9.1**. The previous released catalog is base-9.0. This pack follows [CONSTITUTION_DESIGN_v3.md](../../CONSTITUTION_DESIGN_v3.md).

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.2/min --base 9.2 --out v2/base/base-9.2 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.2
python3 scripts/diff_modes.py --base 9.2 --fail-if-clone
```

Do not run `assemble_mode_prompts.py`. Do not invent a contract hash. After `--refresh-manifest --base 9.2`, set MANIFEST `status` back to `constitution`, `parent_source` back to `v2/base/base-9.1-prototype-5`, and restore the note.

## Related

| Doc | Role |
| --- | --- |
| [GUIDE.md](GUIDE.md) | What the cut changed |
| [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) | Gate for this hop |
| [lessons-learned.md](lessons-learned.md) | What this hop does not prove |
| [OVERVIEW.md](../../../v2/base/base-9.2/OVERVIEW.md) | Pack delta |

- The 2026-12-06 full suite measured these bytes as base-9.1-prototype-5 against base-9.1: 21/22 versus 22/22, better 0, worse 1, same 21, net −1. The miss was `travel-beach-itinerary`. The current lock replaces that row with `travel-quiet-weekend`. That one question was a same. The rest of the current lock has not been re-run.
- A falling exam issue count is not accuracy. The v1 exam is open 1 on base-9.2 (`search_examples`), the same item as prototype-5. That page is not the v3 gate.
