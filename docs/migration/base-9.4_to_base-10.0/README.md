# base-9.4 → base-10.0

**Train:** constitution v4 search law · **Breaking wire:** none on the old call · **Date:** 2026-12-09

Parent is `v2/base/base-9.4`. The folder is `v2/base/base-10.0`. Spec is [CONSTITUTION_DESIGN_v4.md](../../CONSTITUTION_DESIGN_v4.md).

This is not a release. No release checklist. `CURRENT.json` stays base-1. The Zeus pin keeps serving base-9.2. The lab image `zeus:1.0.0-beta.3-ze491` embeds this folder. Contract hashes stay the stamps copied from base-9.4. No new hash was computed. base-9.3, prototype-1, prototype-2, base-9.4, and v3 were not edited.

`_lineage.status` is `search_query`. `_lineage.prototype` is false. `_lineage.parent_base_id` is `base-9.4`. `_base_meta.base_id` stays the inherited `base-6.1`. `contract.prototype` stays true. `contract.parent_base_id` stays `base-9.1-prototype-1`. Analytics hash stays `md5:5aacbf1d7a4d9d5de9436cdffbce050f`.

The shared search law changed in all ten modes. A full-text question uses `strategy` `fts` and a `query` object. The taught keys inside that object are `conjuncts`, `disjuncts`, `must_not`, `field`, `match`, `operator`, `term`, `bool`, and numeric `min` / `max`. The pipeline fts skeleton is a `conjuncts` of two `match` leaves, then `project` on `@hits.doc_keys` with `fields: ["name"]`. The hybrid skeleton stays, and each hybrid step sends `query` with `text` only. `matches`, `terms`, `ranges`, and `booleans` remain on the tool and say they are not sent with `query`.

`strategy` `hybrid` takes `query` as `{"text":"<phrase>"}` only. `where` stays beside that object. `spatial` stays `seed_node_id`.

The engine that accepts `query` is the Zeus `5.5TH` commit ZE-491, cut from `88c640d`. The lab image `zeus:1.0.0-beta.3-ze491` is that binary. The locked suite on 2026-12-09, base-9.4 against base-10.0, grok-4.7 reasoning low, scored better 0, worse 3, same 20. Report: `baseline/reports/2026-12-09-base-10/2026-12-09_base-9_4_vs_base-10_0.html`. The worse rows are the hybrid targets `beer-search-hybrid`, `beer-pipeline-cards`, and `travel-beach-pool-spa`, where base-10.0 sent `strategy` `fts` and a `conjuncts` of `description` matches.

`verify_base_pack.py --base 10.0` is the check for this cut.
