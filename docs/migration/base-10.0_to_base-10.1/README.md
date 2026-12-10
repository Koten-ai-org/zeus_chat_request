# base-10.0 → base-10.1

**Train:** hybrid-phrase repair · **Breaking wire:** none · **Date:** 2026-12-09

Parent is `v2/base/base-10.0`. The folder is `v2/base/base-10.1`. Spec is [CONSTITUTION_DESIGN_v4.md](../../CONSTITUTION_DESIGN_v4.md), the measured-miss section.

This is not a release. No release checklist. `CURRENT.json` stays base-1. The Zeus pin keeps serving base-9.2. The lab image `zeus:1.0.0-beta.3-ze491-b101` embeds this folder. Compose backup `docker-compose.frontend.yml.bak-ze491-b101-20261209T234352Z`. Contract hashes stay the stamps copied from base-10.0. No new hash was computed. base-10.0, base-9.4, and v3 were not edited.

`_lineage.status` is `hybrid_phrase`. `_lineage.prototype` is false. `_lineage.parent_base_id` is `base-10.0`. Analytics hash stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.

The locked suite of base-9.4 against base-10.0 scored better 0, worse 3, same 20. The worse rows sent `strategy` `fts` and a `conjuncts` of `description` matches for words the question did not tie to a field name. base-10.1 adds four sentences. A phrase with no field name is one hybrid `query` `text`, not two facets and not `match` leaves. Two or more such phrases fill the hybrid pipeline. A full-text question that names a field still uses `strategy` `fts` and a `query` object.

`verify_base_pack.py --base 10.1` is the check for this cut.

The five-question spot on 2026-12-09, base-10.0 against base-10.1, grok-4.7 reasoning low, scored better 2, worse 0, same 3. Report: `baseline/reports/2026-12-09-base-10-1-spot/2026-12-09_base-10_0_vs_base-10_1.html`. `beer-search-hybrid` and `beer-pipeline-cards` moved to hybrid. `beer-search-fts` stayed a `description` match of `lager`. `travel-search-hybrid` stayed hybrid. `travel-beach-pool-spa` was hybrid on both packs in this spot.

The locked suite of base-9.4 against base-10.1 scored better 1, worse 0, same 22. Report: `baseline/reports/2026-12-09-base-10-1/2026-12-09_base-9_4_vs_base-10_1.html`. The harness supports using base-10.1 on this suite. The one better row is `beer-traverse-brewery`. The hybrid rows match base-9.4, and base-10.1 sends `query`.
