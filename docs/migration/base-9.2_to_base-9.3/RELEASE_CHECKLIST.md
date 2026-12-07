# RELEASE_CHECKLIST — base-9.2 → base-9.3

**Train:** grok-4.7 diet of constitution v3 · **Jira:** none · **Breaking wire:** No · **Date:** 2026-12-07

Parent: `base-9.3` ← `base-9.2-diet-014`. The bytes were first cut as the local diet `base-9.2-diet-014`. This hop gives that cut its numbered name. The previous released catalog is base-9.2.

## Pack

- [x] New folder `v2/base/base-9.3/` via `new_base.py --from` the local diet-014 pack `--base 9.3` (base-9.2 not edited)
- [x] All 10 modes · `_lineage.base_id` `base-9.3` · `parent_base_id` `base-9.2-diet-014` · `prototype` false · lineage `status` `numbered`
- [x] Model text matches `base-9.2-diet-014`. Contract hashes match `base-9.2`
- [x] Contract hash copied · not invented · analytics `md5:5aacbf1d7a4d9d5de9436cdffbce050f`
- [x] `verify_base_pack.py --base 9.3` OK
- [x] `diff_modes.py --base 9.3 --fail-if-clone` OK
- [x] `assemble_mode_prompts.py` not run
- [x] `scan_catalogs.py` count 310. Size page rewritten. v1 exam latest is base-9.3, open 1 (`search_examples`). That count is the gate, not accuracy, and it is not the v3 spec.

## Docs

- [x] Hop README + GUIDE + lessons
- [x] ROADMAP content train points at `v2/base/base-9.3/` as the released catalog (2026-12-07). `CURRENT.json` stays base-1.
- [x] COMPAT candidate row (lab image still serves base-9.1; base-9.3 is not embedded)
- [x] RELEASE_NOTES section `base-9.3 — 2026-12-07` (not an unreleased highlight)
- [x] Playbook jump row
- [x] Pack OVERVIEW / README

## Jira

- [x] No new ticket. The pin epic is not this pack.

## Residual

- [ ] One full page of base-9.2 versus base-9.3 (the kept pages are the diet steps, not that pair)
- [ ] Mercury-3 confirm of this stack (the mercury parent stays diet-006)
- [ ] Zeus embed. base-9.3 is not in the lab image. That image still serves **base-9.1**
- [ ] CURRENT pin (still base-1)
- [ ] Stamped `rail` run (inherited; Zeus does not execute `rail` yet)
