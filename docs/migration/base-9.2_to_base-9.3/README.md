# base-9.2 → base-9.3

| | |
| --- | --- |
| **From** | [`v2/base/base-9.2/`](../../../v2/base/base-9.2/) |
| **To** | [`v2/base/base-9.3/`](../../../v2/base/base-9.3/) |
| **Bytes** | the kept grok-4.7 diet `base-9.2-diet-014` (local; not in this release) |
| **Wire** | Additive. Not a wire break. |
| **Date** | 2026-12-07 |

base-9.3 is a new folder. It is the numbered name of the kept grok-4.7 diet of base-9.2. The catalog was released on 2026-12-07. That release is not the `CURRENT.json` pin and it is not a Zeus embed.

`CURRENT.json` stays **base-1**. The lab image `zeus:1.0.0-beta.3-ze488-proto5` still serves **base-9.1**. The previous released catalog is base-9.2. This pack still follows [CONSTITUTION_DESIGN_v3.md](../../CONSTITUTION_DESIGN_v3.md). The diet shortened catalog text. It did not open a new constitution.

## Regenerate

```bash
python3 scripts/export_base_text.py --from v2/base/base-9.3/min --base 9.3 --out v2/base/base-9.3 --no-set-base-id
python3 scripts/verify_base_pack.py --base 9.3
python3 scripts/diff_modes.py --base 9.3 --fail-if-clone
```

Do not run `assemble_mode_prompts.py`. Do not invent a contract hash. After `--refresh-manifest --base 9.3`, set MANIFEST `status` back to `numbered`, `parent_source` back to `v2/base/base-9.2-diet-014`, and restore the note.

## Related

| Doc | Role |
| --- | --- |
| [GUIDE.md](GUIDE.md) | What the cut changed |
| [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) | Gate for this hop |
| [lessons-learned.md](lessons-learned.md) | What this hop does not prove |
| [OVERVIEW.md](../../../v2/base/base-9.3/OVERVIEW.md) | Pack delta |

- The diet experiment folders stay local. This release ships the numbered result only.
- There is no single page of base-9.2 versus base-9.3. The kept grok-4.7 reasoning-low pages are diet-010 versus base-9.2 (19/22 versus 20/22, net +1, rounds 58 versus 57), diet-012 versus diet-010 (21/22 versus 22/22, net +1, rounds 57 versus 55), and diet-014 versus diet-012 (21/22 versus 21/22, net 0, rounds 62 versus 62).
- Mercury-3 did not confirm this stack. The mercury parent of the diet stays diet-006.
- A falling exam issue count is not accuracy. The v1 exam is open 1 on base-9.3 (`search_examples`), the same item as base-9.2. That page is not the v3 gate.
