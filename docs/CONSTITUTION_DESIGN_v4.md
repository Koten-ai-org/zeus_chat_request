# Constitution v4

> **Doc status** · drafted **2026-12-09** · design page · the law of [`v2/base/base-10.0`](../v2/base/base-10.0/) · does not edit [CONSTITUTION_DESIGN_v3.md](CONSTITUTION_DESIGN_v3.md) · v3 stays the law of base-9.2, base-9.3, base-9.3-prototype-1, base-9.3-prototype-2, and base-9.4 · `query_plan` stays out of the prompt · `CURRENT.json` stays **base-1** · the served pin stays **base-9.2** · this page is not that pin · the model does not receive this page

A person reading `base-10.0` reads v3, then this page. This page replaces the search statement for that pack only. `find`, walk, probe, rails, and the v3 Amendment's four retired sentences stay. This page does not reopen them. The headings Prototype 2 through Prototype 5 in v3 are the base-9.1 walk cuts. They are not this search law.

The engine work is ZE-491. The local branch `5.5TH-ze-491-search-query` accepts `query` on strategy `fts` and `query` with `text` on strategy `hybrid`. It is not merged. The lab image `zeus:1.0.0-beta.3-ze491` was built from that worktree on 2026-12-09 and embeds `base-10.0`. The served pin stays base-9.2. Run the locked suite against that image. A pack that teaches `query` against an image that drops the key looks worse for a reason that is not the prompt.

## What changed

**Statement.** When the facets of the query are fields on one full-text index, and no rail is named, those facets are one `search`. `strategy` is `fts`. The predicate is `query`, the Couchbase Search query object. The leaves are a conjunction or a disjunction as that object says, before `LIMIT`. The next step is `project` on `@step.doc_keys`. One exact id stays `find`. One exact stored keyword, or one number equality, with no other fts clause, stays `find`. An `entity_fk` stays `find` or `walk_path`. A phrase with no indexed field stays hybrid. The hybrid predicate is `query` with `text` only. A node-vector search stays the other soft path. Two such phrases stay the hybrid pipeline example. `display` and `skip` are not on the index.

**Why.** v3 taught `matches`, `terms`, `ranges`, and `booleans` because the model could not name a field on `query_text`. `query_text` still ORs the same five names (`name`, `style`, `snippet`, `description`, `title`) so a bare phrase does not scan every mapped property. That list misses `city` on Hotel and searches `style` on an index that has no `style`. The object lets the model copy the field from MINI-SCHEMA and say AND or OR. The prompt is longer. That cost is accepted.

**Goal.** `base-10.0` teaches `query`. The local ZE-491 branch accepts it. The old call stays legal on the engine and is not the taught call.

## The eight keys

The [search request page](https://docs.couchbase.com/cloud/search/search-request-params.html) is a whole Couchbase request. The prompt teaches eight keys inside `query`. The rest stay off the tool. These keys change which documents match. MINI-SCHEMA already names the fields.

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

Leave the rest of that page unnamed, and the engine rejects it. `match_phrase`, `prefix`, `regexp`, `wildcard`, `fuzziness`, `analyzer`, and `boost` rewrite the token or the score. `match_all` is a full index scan. Geo, `cidr`, and date `start` / `end` are out. The date leaves wait on ZE-483. `knn`, `ctl`, `size`, `from`, `facets`, `sort`, `highlight`, and `explain` are request controls. Zeus already has `limit` and `timeout_ms` beside `query`. Couchbase `fields` is the hit payload, not the field to search, so the prompt does not say `fields`. Card fields stay on `project`.

Caps: 8 leaves, depth 4. `query` together with `query_text`, `matches`, `terms`, `ranges`, or `booleans` is a shape error. When `query` is set it is the whole predicate. The engine does not append the five names. When `query` is omitted, `query_text` keeps that disjunction. Do not teach SQL++ `SEARCH()` or the lucene query string. Do not teach the Zeus `{op, field, value}` wire.

## Pack text

One copy in all ten modes. Slot names only. No tenant, no city, no sample row.

Access-path bullet:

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

Pipeline KEY stays the v3 amendment wording (`abort_if_empty on a required step`). The fts skeleton becomes a `conjuncts` of two `match` leaves, then `project` on `@hits.doc_keys` with `fields: ["name"]`. The hybrid skeleton stays, and each hybrid step sends `query` with `text` only. The search tool keeps `matches`, `terms`, `ranges`, and `booleans` so an old call still validates, and says they are not sent with `query`.

## Review

Fail the pack when a line does any of these:

- Teaches `should`, `must`, or `min` on `disjuncts`.
- Teaches `match_phrase`, wildcard, fuzzy, regexp, or prefix.
- Teaches the Zeus `{op, field, value}` wire, the lucene string, or SQL++ `SEARCH()`.
- Teaches `knn`, `facets`, `sort`, or request `fields`.
- Teaches `query` before the binary accepts it.
- Puts more than 8 leaves in one object.
- Puts a tenant, a city, or a sample row in the pack.
- Calls `lower()` on a value, or puts `display` or `skip` on a leaf.
- Sends `find` for two indexed facets that share one full-text index.

`must_not` is allowed. `find` still owns an id and one exact stored keyword.

## Measured miss

The locked suite of base-9.4 against base-10.0 on 2026-12-09 scored better 0, worse 3, same 20. The report is `baseline/reports/2026-12-09-base-10/2026-12-09_base-9_4_vs_base-10_0.html`. The three worse rows are hybrid targets. base-10.0 sent `strategy` `fts` and a `conjuncts` of `description` matches for words the question did not tie to a field name.

`v2/base/base-10.1` keeps the base-10.0 query object and adds four sentences. A phrase the question does not tie to a field name is one phrase, not two facets. That phrase is not an indexed facet, and it is not split into `match` leaves. Two or more such phrases fill the hybrid pipeline, each phrase its own `query` `text`. A full-text question that names a field still uses `strategy` `fts` and a `query` object. base-10.0 stays the measured bytes.

`v2/base/base-10.2` is the numbered name of diet-017. It does not add a sentence to this page. The search law above stays. The hop is [base-10.1_to_base-10.2](migration/base-10.1_to_base-10.2/README.md).
