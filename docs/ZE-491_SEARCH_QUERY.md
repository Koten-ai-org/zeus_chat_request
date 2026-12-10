# ZE-491 — Couchbase `query` on strategy fts

Implementation note for the next search cut. Ticket: [ZE-491](https://kotenai.atlassian.net/browse/ZE-491).

The parser is on local branch `5.5TH-ze-491-search-query` (worktree `Zeus-5.5TH-ze-491`), cut from `5.5TH` at `88c640d`. It is not committed and not merged. The lab image `zeus:1.0.0-beta.3-ze491` was built from that worktree on 2026-12-09. strategy `hybrid` accepts `query` as `{"text":"<phrase>"}` only. `where` stays beside it. `spatial` stays `seed_node_id`. The law page is [CONSTITUTION_DESIGN_v4.md](CONSTITUTION_DESIGN_v4.md). The pack is [`v2/base/base-10.0`](../v2/base/base-10.0/). That pack is embedded in the lab image. The served pin stays base-9.2. v3 and the base-9.4 bytes stay as they are.

The model already sees field names in MINI-SCHEMA. Today it cannot put those names on the query, and it cannot say AND or OR. The new call is the Couchbase Search query object. The prompt that teaches it is longer. The model then searches the fields and the boolean the question actually needs.

This page is the plan. The pack cut is `base-10.0`. v3 was not amended. The Zeus branch is still uncommitted.

`v2/base/base-9.4` is the numbered name of prototype-2. Those bytes are unchanged and do not teach `query`. The query object is the v4 law and `v2/base/base-10.0`. Do not amend v3 for this object. Do not cut `base-9.3-prototype-3`.

## Which tree this starts from

| Tree | Role for this cut |
| --- | --- |
| `v2/base/base-9.3` | Numbered diet pack. Search tool has `query_text`, `matches`, `terms`, `booleans`. It does not have `ranges`. Do not edit it. |
| `v2/base/base-9.3-prototype-1` | Add / Reword / Shrink on top of base-9.3. Search tool also has `ranges`. Do not edit it. |
| `v2/base/base-9.3-prototype-2` | Parent of `base-9.4`. Red Cuts applied to prototype-1. Search tool matches the constitution's search description and still teaches `matches`. Do not edit it. |
| `v2/base/base-9.4` | Numbered name of prototype-2. Bytes unchanged. Spec stays v3. Not a release. The lab image `zeus:1.0.0-beta.3-ze491` also contains these files. The pin stays base-9.2. `CURRENT.json` stays base-1. Does not teach `query`. |
| `docs/CONSTITUTION_DESIGN_v3.md` | Law of base-9.2, base-9.3, prototype-1, prototype-2, and base-9.4. The local file has the 2026-12-09 Amendment. `origin/base-9.3` does not. The search statement is still the `matches` / `terms` / `ranges` / `booleans` law. Do not add the query object here. |
| Next law and pack | `docs/CONSTITUTION_DESIGN_v4.md` and `v2/base/base-10.0`, cut 2026-12-09 from `base-9.4`. Embedded in `zeus:1.0.0-beta.3-ze491`. `CURRENT.json` stays base-1. The pin stays base-9.2. |

The constitution headings `Prototype 2` through `Prototype 5` are the base-9.1 walk cuts. They are not `base-9.3-prototype-2`. Do not put this search law in those sections.

`query_plan` stays out of the prompt. Do not teach SQL++ `SEARCH()` or the lucene query string (`description:beach AND city:miami`).

## Old call

`strategy: fts` takes `query_text` or `matches`, not both. `terms`, `ranges`, and `booleans` may sit with either. The lists are a conjunction (`must`) before `LIMIT`. One match arm is one token. Two tokens in one arm are a miss on the current page, because that page says a `match` ANDs its tokens.

```json
{
  "strategy": "fts",
  "entity_type": "<Type>",
  "matches": [
    {"field": "<place field>", "op": "match", "value": "<place token>"},
    {"field": "<category field>", "op": "match", "value": "<category token>"}
  ],
  "limit": 40,
  "timeout_ms": 5000
}
```

A phrase that is not one token, beside those lists, is `query_text` on the same search. A phrase with no indexed field is hybrid.

What the engine does with a bare `query_text` today, on the ZE-482 tree (lab image `zeus:1.0.0-beta.3-ze482-p2`):

- `mapSearchVerb` in `internal/api/v2_dispatch.go` forwards `query` (the string), `ranges`, `entity_type`, `limit`, and `timeout_ms` to `text_search`. It does not forward `matches`, `terms`, or `booleans`. A call that sends only `matches` fails with `strategy=fts requires query_text or ranges`.
- `textSearchIncludeFields` in `internal/tools/fts_search.go` ORs that string across `name`, `style`, `snippet`, `description`, and `title`. `entity_type` only picks the index. The model does not choose the fields.
- `nodeToQuery` in `internal/cbstore/fts.go` builds `NewMatchQuery` and sets no operator. Couchbase's match operator then defaults to `or`, so the words inside the phrase are OR'd. The constitution text says the opposite (a match conjuncts its tokens). The object below makes `operator` explicit so the page and the engine say the same thing.

Hub request `3ea04e28-990d-494a-bb0a-3c1a0dae1ff0` sent `query_text` `"beach destination"` on Hotel. The hotel index includes `city`, `country`, `address`, and `reviews`. That call does not search them.

The constitution rejects the structured FTS object on purpose. See `The match`: "`matches` is the parameter. It is not the structured `fts` object. That object stays rejected." The review line "Teaches the structured fts block, should, or must_not" is a fail. ZE-491 reverses that for one object: the Couchbase Search query object. It does not revive the Zeus closed-grammar wire `{op, field, value}` or `{must, should, must_not}` arrays of those nodes. Internal `fts_search` already documents that Zeus grammar. Public `search` does not accept it, and the model does not learn it.

## New call

`strategy: fts` accepts `query`, the Couchbase Search query object. `entity_type` still selects the index. `limit` and `timeout_ms` stay siblings. They are not `size` or `ctl.timeout`.

The same two facets, as AND of two field matches:

```json
{
  "strategy": "fts",
  "entity_type": "<Type>",
  "query": {
    "conjuncts": [
      {"field": "<place field>", "match": "<place token>"},
      {"field": "<category field>", "match": "<category token>"}
    ]
  },
  "limit": 40,
  "timeout_ms": 5000
}
```

A phrase that must hit in one of several fields, and a second phrase that must also hit:

```json
{
  "strategy": "fts",
  "entity_type": "Hotel",
  "query": {
    "conjuncts": [
      {
        "disjuncts": [
          {"field": "description", "match": "beach destination", "operator": "and"},
          {"field": "city", "match": "beach"}
        ]
      },
      {"field": "description", "match": "spa"}
    ]
  },
  "limit": 40,
  "timeout_ms": 5000
}
```

That sample uses real Hotel field names so the plan is readable. The pack uses slot names. It does not paste `Hotel`, `description`, or `beach`.

The [search request page](https://docs.couchbase.com/cloud/search/search-request-params.html) is a whole Couchbase request. The prompt should teach eight keys inside `query`, and the rest stay off the tool. Those eight keys change which documents match, and the mini-schema already names the fields.

### Show in the prompt

| Key | What the model is told |
| --- | --- |
| `conjuncts` | Every child must hit. Put it at the top of `query`. Do not wrap it in `must`. |
| `disjuncts` | Any child may hit. `min` stays 1. Do not send `min`. |
| `must_not` | A `disjuncts` of leaves to drop. This is the only NOT. |
| `field` | Copy the path from the mini-schema. |
| `match` | Analyzed text. Omit `operator` to allow any word. `operator` `and` requires every word. |
| `term` | One keyword token, case kept. One leaf, not a list. Several keywords are a `disjuncts` of `term` leaves. |
| `bool` | JSON true or false. |
| `min`, `max` | A number range. Bounds are inclusive. Do not send `inclusive_min` or `inclusive_max`. |

A required OR is a `disjuncts` inside `conjuncts`. Couchbase wraps that in `must`. The prompt does not. `conjuncts` at the top is the same AND, and it saves the `must` / `should` explanation. `should` beside `must` only raises the score, so a model that meant a filter would get a boost.

`conjuncts` beside `must_not`, with no other key on that object, is the boolean on the search request page. The parser compiles it to `must` of those conjunct children and `must_not` of the disjunct children. The prompt still does not say `must`. `disjuncts` beside `must_not`, and `conjuncts` beside `disjuncts`, stay two compound types. A leaf beside that pair stays a shape error.

The pack example:

```json
{
  "strategy": "fts",
  "entity_type": "<Type>",
  "query": {
    "conjuncts": [
      {
        "disjuncts": [
          {"field": "<text field>", "match": "<words>", "operator": "and"},
          {"field": "<other text field>", "match": "<word>"}
        ]
      },
      {"field": "<text field>", "match": "<other word>"}
    ]
  },
  "limit": 40,
  "timeout_ms": 5000
}
```

### Do not show

Leave the rest of that page unnamed, and reject it if the model sends it. `match_phrase`, `prefix`, `regexp`, `wildcard`, `fuzziness`, `analyzer`, and `boost` rewrite the token or the score. `match_all` is a full index scan. Geo, `cidr`, and date `start` / `end` are out, and the date leaves wait on ZE-483. `knn`, `ctl`, `size`, `from`, `facets`, `sort`, `highlight`, and `explain` are request controls. Zeus already has `limit` and `timeout_ms` beside `query`. Couchbase `fields` is the hit payload, not the field to search, so the prompt does not say `fields`. Card fields stay on `project`.

The engine rejects these on `query`. A model that invents one gets a shape error instead of a silent no-op. The error includes a Suggested example, the same way a bad `query_text` call does. The example reuses the caller's entity type, field, and leaf text, and the `query` value is one the parser accepts. A missing name is a placeholder, not a sample fixture.

| Key | Why it stays out |
| --- | --- |
| `must`, `should` | `conjuncts` is already the required AND. `should` beside `must` only boosts, so a model that meant a filter gets a score bump. |
| `min` on `disjuncts` | Default 1 is the OR we want. Any other `min` is a different query the prompt would have to explain. |
| `match_phrase` | Order is easy to over-require and return nothing. `operator` `and` is the taught form for several words. |
| `terms` (array) | Collides with the old `terms` list. Several keywords are `disjuncts` of `term`. |
| `start`, `end` | Date range. Reject until ZE-483. |
| `inclusive_min`, `inclusive_max`, `inclusive_start`, `inclusive_end` | Bounds are inclusive. An open bound is a second rule. |
| `analyzer`, `boost`, `fuzziness`, `prefix_length` | The analyzer is the index's. Boost does not decide membership. Fuzziness and prefix rewrite the token. |
| `prefix`, `regexp`, `wildcard`, `fuzzy` | Same ban the constitution already has. |
| `match_all`, `match_none` | `match_all` is the full index scan this work exists to avoid. |
| `cidr`, geo, `geometry` | Not a mini-schema row the model is choosing. |
| Query string | One line hides the field and the operator. |

Request keys on that page are not inside `query`, and they are not search-tool parameters. Zeus already has the two the model needs: `limit` (not `size` or `from`) and `timeout_ms` (not `ctl.timeout`). `fields` on a Couchbase request is the hit payload, not the match target, so the prompt does not say `fields`. Card fields stay on `project`. `sort` stays the later `order` step. `knn` stays `strategy` `hybrid`. `facets`, `highlight`, `explain`, `includeLocations`, `score`, `search_after`, `search_before`, and `collections` stay off the tool.

Caps: 8 leaves in the object, nesting depth 4 (`MaxBooleanDepth`). An unknown key, an empty compound, a leaf with two query types, or a missing `field` is a shape error.

When `query` is set, those leaves are the only match targets. Do not append the five names. Do not AND the object with a `query_text` fan-out. A call that sends `query` together with `query_text`, `matches`, `terms`, `ranges`, or `booleans` is a shape error.

When `query` is omitted, `query_text` keeps the five-name disjunction. `matches`, `terms`, `ranges`, and `booleans` stay legal on that old call. Existing packs keep working.

Do not check field names against the entity map. A name missing from the FTS mapping stays an empty clause. The model copies the path from MINI-SCHEMA.

Out of the object: `knn`, `ctl`, `facets`, `sort`, `highlight`, `explain`, `size`, `from`, `collections`, geo, regexp, wildcard, prefix, fuzzy, boost, and the lucene query string.

## Zeus API

Implement on the current train (`5.5TH` when the work starts). The lab image `zeus:1.0.0-beta.3-ze482-p2` is the behavior to replace. It is not the branch to edit in place if that worktree has moved on. No new HTTP route. The body is still `POST /v2/{bucket}/{scope}/{collection}/search`.

| Place | Change |
| --- | --- |
| `internal/api/v2_dispatch.go` `case "fts"` | Accept `query` as an object. Reject it when it is combined with `query_text`, `matches`, `terms`, `ranges`, or `booleans`. Reject `where`, `seed_node_id`, and a field name used as its own parameter, as today. Forward the parsed tree to `text_search`. A string `query` is not this object. |
| New parser, next to the FTS compiler | Couchbase object to `fts.QueryNode`. `conjuncts` becomes op `conjunct`. `disjuncts` becomes op `disjunct` with `min` 1. `must_not` becomes the boolean `must_not` arm and must hold a `disjuncts`. `match` becomes op `match` and carries `operator`. `term`, `bool`, and numeric `min`/`max` use the ops that already exist. `must`, `should`, `match_phrase`, and the other unnamed keys are shape errors. |
| `internal/cbstore/fts.go` `nodeToQuery` | `OpMatch` sets the Couchbase operator. `or` is the default. `and` requires every token in that field. |
| `internal/tools/fts_search.go` `buildAutoDiscoveredQuery` | When the call has the object, that tree is the query. Do not run `textSearchIncludeFields` over it. The five-name list runs only for a bare `query_text`. |
| `internal/tools/vector.go` `handleTextSearch` | Take the compiled tree. A `query` object with no `query_text` is a legal text search. |
| Shape errors | Reuse `metrics.ToolsAISearchShapeErrorsTotal`. Add a closed label such as `query_shape` if the existing labels cannot say why the object was rejected. Catalogue it in `docs/METRICS.md` in the same change. Log leaf count and the compound kind. Do not log the match text. |
| OpenAPI | If `docs/openapi.yaml` documents `search`, add `query` there in the same change. |
| Tests | One conjunct of two matches. One disjunct across two fields. `operator: and` on two tokens. `must_not` excludes. `should`, `must`, `match_phrase`, `fuzziness`, `match_all`, and a request `fields` key inside `query` each return a shape error. Unknown key, empty compound, 9th leaf, depth 5, and `query` plus `query_text` do too. A bare `query_text` still builds the five-name disjunction. A date `start`/`end` returns the ZE-483 error. |

Do not build an entity-map default-search role. Do not add a mini-schema marker. The `text_fts` rows are the field list. Do not change the host-label helpers or the missing field-policy doc.

Internal `fts_search` keeps its own `query` (string, or the Zeus `{must, should, must_not}` grammar). Public `search.params.query` is the Couchbase object. The parser translates. The model never sees `op` / `of` / `value`.

## Constitution

Write `docs/CONSTITUTION_DESIGN_v4.md`. Do not edit `docs/CONSTITUTION_DESIGN_v3.md` for this object. Do not add a section after the Amendment. The v3 statement, the field table, and the access-path paste stay the law of base-9.2, base-9.3, prototype-1, prototype-2, and base-9.4.

v4 replaces, for the base-10 pack only:

| Current v3 section | What base-10 is taught instead |
| --- | --- |
| Statement | Facets on one full-text index, and no named rail, are one `search` with `strategy` `fts` whose `query` is the Couchbase object. The leaves are a conjunction or a disjunction as the object says, before `LIMIT`. One exact id stays `find`. One exact stored keyword, or one number equality, with no other fts clause, stays `find`. An `entity_fk` stays `find` or `walk_path`. A phrase with no indexed field stays hybrid. The hybrid predicate is `query` with `text` only. `display` and `skip` are not on the index. |
| The match | A `text_fts` / `zeus_text_lowercase` field is a `match` leaf. `operator` defaults to `or`. `and` requires every token. `match_phrase` is not taught. One token is still the usual leaf. The whole question is still not one leaf. |
| Terms, ranges, and booleans | Same facts, Couchbase keys: `term`, `min`/`max`, `bool`. They are leaves inside `query`. They are not sibling lists when `query` is set. Date `start`/`end` is not taught until ZE-483. |
| Field table, List column | The list name becomes the leaf key: `match`, `term`, `min`/`max`, `bool`. The row the model sees does not change. |
| The vague chain | The pipeline skeleton is `conjuncts` of the two match leaves, then `project` on `@hits.doc_keys` with `fields: ["name"]`. |
| The schema is the parameter list | One `query` example on `search`. The single-arm `matches` example is no longer the taught parameter. The three list-entry examples become three leaves. |
| Dropped | Drop "fts takes query_text or matches, not both" for base-10. The Couchbase object is the taught predicate. Keep the ban on a field name as its own parameter. The old `matches` / `terms` / `ranges` / `booleans` call stays legal on the engine and is not the taught call. |
| Engine bounds | 8 leaves, depth 4. `should` and `must` are rejected. `must_not` is a `disjuncts` of leaves to exclude. `query` and `query_text` are not both set. |
| Review checklist | Keep the fail lines for wildcard, fuzzy, regexp, prefix, and `match_phrase`. Add fail lines: teaches `should` or `must`; teaches `min` on `disjuncts`; teaches the Zeus `{op, field, value}` wire; teaches the lucene string; teaches SQL++ `SEARCH()`; teaches `knn`, `facets`, `sort`, or request `fields`; teaches `query` before the binary accepts it; puts more than 8 leaves in one object. `must_not` is allowed. Keep: no tenant or city in the pack; no `lower()`; no display or skip as a leaf; `find` still owns an id and one exact stored keyword. |
| Goal line | Stands. The pack teaches `query` only after `search` accepts it. |

`find`, walk, probe, rails, and the Amendment's four retired sentences stay in v3. v4 is a search law. It does not reopen those sentences.

Access-path bullet for base-10, one copy in all ten modes. This is the text in `v2/base/base-10.0`:

```text
language / text_fts → `search`. One facet stays its own call. A phrase with no indexed field clause uses `strategy` `hybrid` and `query` with `text`, or a node-vector `search`. A full-text question uses `strategy` `fts` and a `query` object. Copy each `field` from MINI-SCHEMA. `conjuncts` means every child must hit. `disjuncts` means any child may hit. `must_not` is a `disjuncts` of leaves to drop. `match` is the analyzed text. `operator` `and` requires every word. Omit `operator` to allow any word. A `keyword` row that is not an id, not an `entity_fk`, and not a container is a `term` leaf. A number is `min` and `max`, inclusive. A boolean is `bool` with JSON true or false. `display` and `skip` are not on the index. When those leaves share one full-text index, and no named rail, they are one `search` with that `query`, then `project` on `@step.doc_keys`. The leaves sit inside the FTS query before `LIMIT`. Do not raise or repeat `limit`. Do not send `query_text` with `query`. `find` stays for an id, and for one exact stored keyword or one number equality when this query has no other fts clause. An `entity_fk` stays `find` or `walk_path`. Do not `lower()` a value. Do not put `*` or `?` in it. Do not put the whole question in one leaf. Two phrases with no indexed field clause stay the hybrid pipeline example.
```

Search tool description:

```text
[exp] FTS/hybrid/vector recall. WHEN: a query object on strategy fts, or one soft phrase as query text on strategy hybrid. WHEN NOT: an ask the access-path line sends to find or to the hybrid pipeline example. Two or more indexed facets are one query object inside the pipeline fts skeleton, not a bare search. Do not filter a limit page in the client. KEY: strategy required; query uses conjuncts (every child), disjuncts (any child), and must_not (a disjuncts to drop); leaf is field plus match, term, bool, or min/max; match operator and requires every word; omit operator to allow any word; copy field from MINI-SCHEMA; do not send query_text with query; entity_type exact MINI-SCHEMA name; never put text_fts paths in find where; limit up to 200; do not raise or repeat limit; timeout_ms 5000+ on large scopes.
```

Strategy property:

```text
Engine router. fts takes query, the Couchbase Search query object. hybrid takes query with text only, the phrase. where stays beside that query. query_text remains the fallback and is not sent with query. spatial needs seed_node_id.
```

`where` stays: `Residual filter after the hybrid ANN. strategy fts does not accept where.`

Pipeline KEY stays the amendment wording (`abort_if_empty on a required step`). The fts skeleton on the pipeline tool becomes the `conjuncts` example. The hybrid skeleton stays, and each hybrid step sends `query` with `text` only.

## chat_request pack

Cut on 2026-12-09. These steps are the record. Do not scaffold `base-10.0` again.

1. `python3 scripts/new_base.py --from v2/base/base-9.4 --base 10.0`
2. Apply the v4 access-path bullet, the search description, the strategy sentence, the `query` property, and the pipeline fts skeleton to all ten modes. Leave the prototype-2 sentence-review cuts in place except where those strings are the old search law.
3. Add `query` to the search tool. `type` object. Description is the Couchbase object in one or two sentences plus the leaf keys. One example uses slot names. Remove the requirement to teach `matches` as the way to name a field. Leave the `matches`, `terms`, `ranges`, and `booleans` properties on the tool so an old call still validates, and say they are not sent together with `query`.
4. `python3 scripts/export_base_text.py --from v2/base/base-10.0/min --base 10.0 --out v2/base/base-10.0 --no-set-base-id`
5. `python3 scripts/verify_base_pack.py --base 10.0`

That cut is `v2/base/base-10.0`, made on 2026-12-09. `v2/base/base-9.3`, `v2/base/base-9.4`, prototype-1, prototype-2, and `CURRENT.json` were not edited. Contract hashes were not recomputed. `scan_catalogs` was not run. The hop note is `docs/migration/base-9.4_to_base-10.0/README.md`. It is not a release. `base-9.3-prototype-3` was not used.

The prompt is longer by the `query` explanation. That cost is accepted. Measure base-10 against base-9.4 on the locked suite only after the binary accepts `query`. A pack that teaches `query` against an image that drops the key will look worse for a reason that is not the prompt.

## Order

1. Write `CONSTITUTION_DESIGN_v4.md`. Done 2026-12-09. v3 and base-9.4 stay.
2. Land the Zeus parser, operator, and tests on `5.5TH-ze-491-search-query`. Focused package tests passed. Full `make ci` has not been run. The branch is not committed.
3. Cut `base-10.0` from base-9.4. Done 2026-12-09. `verify_base_pack.py --base 10.0` passed.
4. Embed that pack on a lab image that contains the parser. Done 2026-12-09 as `zeus:1.0.0-beta.3-ze491`. Compose backup `docker-compose.frontend.yml.bak-ze491-20261209T224834Z`. The pin stays base-9.2. The locked suite is `baseline/reports/2026-12-09-base-10/2026-12-09_base-9_4_vs_base-10_0.html`. Provider xai, model grok-4.7, reasoning low. Zeus version `1.0.0-beta.3`. Score: better 0, worse 3, same 20. The harness does not justify switching. base-10.0 sent `query` on its search calls (fts `conjuncts`, `disjuncts`, or a `field`/`match` leaf, and hybrid `text`). base-9.4 sent `query_text`. The three worse rows are `beer-search-hybrid`, `beer-pipeline-cards`, and `travel-beach-pool-spa`. Each target is hybrid. base-10.0 sent `strategy` `fts` and a `conjuncts` of `description` matches instead. `travel-search-hybrid` stayed hybrid `query` `text` and was the same.
5. Cut `base-10.1` from base-10.0. A phrase the question does not tie to a field name stays one hybrid phrase. Two or more such phrases stay the hybrid pipeline. A full-text question that names a field stays `strategy` `fts`. base-10.0 bytes stay. Not a release. Embedded in lab image `zeus:1.0.0-beta.3-ze491-b101`. The pin stays base-9.2. Snapshot id `mode:v2:base-10.1:<mode>`. The five-question spot is `baseline/reports/2026-12-09-base-10-1-spot/2026-12-09_base-10_0_vs_base-10_1.html`. Better 2, worse 0, same 3. `beer-search-hybrid` sent hybrid `query` `text` `hoppy citrus`. `beer-pipeline-cards` sent hybrid `hoppy` then hybrid `citrus` with `narrow_to`. `beer-search-fts` stayed one `description` `match` of `lager`. `travel-search-hybrid` stayed hybrid. `travel-beach-pool-spa` was hybrid on both packs in this spot. The locked suite of base-9.4 against base-10.1 is `baseline/reports/2026-12-09-base-10-1/2026-12-09_base-9_4_vs_base-10_1.html`. Provider xai, model grok-4.7, reasoning low. Score: better 1, worse 0, same 22. The harness supports using base-10.1 on this suite. The one better row is `beer-traverse-brewery`: base-10.1 called `find` then `traverse`, and base-9.4 called `traverse` only. The three hybrid rows that base-10.0 missed are the same, and base-10.1 sent hybrid `query` `text`. `beer-search-fts` sent `query` `{"field":"description","match":"lager"}`.

## Acceptance

- The two-facet call is a `conjuncts` of two `match` leaves. The engine does not add `name`, `style`, `snippet`, `description`, or `title`.
- `operator: "and"` on `"beach destination"` requires both tokens in that field. Omitting `operator` allows either token.
- A `disjuncts` of two fields searches only those two fields.
- `must_not` drops a leaf. `should`, `must`, and `match_phrase` are shape errors.
- Nine leaves, depth 5, an unknown key, or `query` plus `query_text` is a shape error.
- A call with `query_text` and no `query` still matches the five names.
- Date `start` / `end` fails closed until ZE-483.
- The ten mode files of base-10 carry the new access-path bullet and the `query` property. base-9.4, prototype-1, prototype-2, and base-9.3 are unchanged.
