# Constitution v3

> **Doc status** · drafted **2026-12-04** · revised **2026-12-07** · design page, not a pack · supersedes the conjunct, the field-match sections, the boolean search path, and the numeric-range line of [CONSTITUION_DESIGN_v2.md](CONSTITUION_DESIGN_v2.md) · v2 is the law [base-9.1](../v2/base/base-9.1/) was cut from · do not edit v2 · this page does not restate the laws it does not change · `query_plan` stays out of the prompt · `CURRENT.json` stays **base-1** · the Zeus pin serves **base-9.1** and offers **base-6.1** and **base-9.1** · this page is not that pin · [base-9.2](../v2/base/base-9.2/) is the numbered folder of this page · the released catalog is [base-9.3](../v2/base/base-9.3/) (**2026-12-07**), a diet of that folder · base-9.3 is not embedded · the pin still serves **base-9.1**
>
> A person cutting the next chat_request reads v2, then this page. The sections below replace the vague chain, the field table, the search-example rule, and the review lines they touch, and only for the search this page adds. [Prototype 2](#prototype-2) replaces two walk clauses. [Prototype 3](#prototype-3) moves the seed choice into the relation sentence those clauses left in place, and it requires each rendered walk line to carry `from.entity_type` with its path. [Prototype 4](#prototype-4) replaces the list-routing clauses with one rule for every slot that takes `node_ids` or `doc_keys`. [Prototype 5](#prototype-5) adds two `walk_path` call examples on `traverse`. Search and pipeline keep the examples they already have. The other verbs do not gain one. Tightness, the probe, the rest of the walk guard, outcomes, rails, and the kind bridge stay on v2. They are not copied here. The model does not receive this page.

## What changed

**Statement.** When the facets of the query are fields on one full-text index, and no rail is named, those facets are one `search`. `strategy` is `fts`. A `zeus_text_lowercase` field goes in `matches`. A `keyword` field that is not an id path, not an `entity_fk`, and not a container goes in `terms`. A number or a date goes in `ranges`. A boolean goes in `booleans`. The lists are a conjunction before `LIMIT`. The next step is `project` on `@step.doc_keys`. Two or more match arms are that search even when each value is also an exact stored key. A `keyword` term, a range, or a boolean on that same search replaces find-then-hybrid. One exact id stays `find`. One exact stored keyword, or one number equality, with no other fts clause in the query, stays `find`. An `entity_fk` stays `find` or `walk_path`. `query_text` and `matches` are not both set. A phrase that is not one token, beside `terms`, `ranges`, or `booleans`, is `query_text` on that same search. A phrase with no indexed field clause is one hybrid or node-vector `search`. Two such phrases stay the hybrid pipeline example. `display` and `skip` are not on the index.

**Why.** The measured ask was "Where can I find coffee shop in Philadelphia?" The v2 chain did `find` Business where city = Philadelphia, then hybrid `narrow_to` those ids for "coffee shop". The city find was a few milliseconds. The hybrid pushed `p.nodes[0].id IN $node_ids` into `APPROX_VECTOR_DISTANCE` on `zeus_gsi_zeus_nodes_embedding_nomic_embed_text_v1`. That index is 51.7 GiB and the resident ratio was 0. The demo client timed out at 30s. Hub req `23350445-3ff1-4dfb-9144-64db4fa293ea`. The 8 ms plan queried the slot index `zeus_fts__yelp-demo___default___default__business` with two match clauses, city = philadelphia AND categories = coffee, and returned 898 businesses. That string is the slot name from the measurement. The stable query handle is the alias `zeus_fts_alias__yelp-demo___default___default__business`. The categories value was the token `coffee`. A call that sent `city` beside `strategy` `fts` dropped `city` and became a global name match for "coffee": 40 rows, 5 of them Philadelphia, about 10 ms. `categories` is a comma-separated string on the source document and a `zeus_text_lowercase` field on that index. It is not an entity-map row. `city` is shown as `[gsi]`.

**Goal.** The pack teaches each list after `search` accepts that list. Until then the pack does not say it. A phrase with no indexed field clause stays on v2.

## The match

`matches` is the parameter. It is a list of match arms. It is not the structured `fts` object. That object stays rejected. It is the tree that also carries `should` and `must_not`.

| Arm | Rule |
| --- | --- |
| `field` | A path the field table marks as an arm. A path the schema does not have is not an arm. |
| `op` | `"match"` only. Not wildcard, not fuzzy, not `prefix`, not `regexp`, not `match_phrase`. |
| `value` | One token of that facet, as the user wrote it. Not a second facet's word. The value does not contain `*` or `?`. |

`zeus_text_lowercase` is a unicode tokenizer plus `to_lower`. The analyzer folds case, so the caller does not `lower()` the value. cbft `match` conjuncts the tokens of the value, so two words in one arm miss a field whose tokens are single words. A `keyword` analyzer does not fold case.

On the measured index the two values were the tokens `philadelphia` and `coffee`.

## Terms, ranges, and booleans

These three lists sit on the same `strategy` `fts` search as `matches`, or beside `query_text`. They are not entries in `matches`. They are not the structured `fts` object. A field name used as its own parameter, such as `city` beside `strategy`, stays rejected.

`terms` is the keyword list. `op` is `"term"` only. The value is one token, case-significant, as the user wrote it. The caller does not `lower()` it. An id path and an `entity_fk` are keyword on the index, and their taught call stays the one in the field table.

`ranges` is the number and date list. `op` is `between`, `gte`, or `lte`. `between` carries `[lo, hi]`, inclusive. `gte` and `lte` carry one bound. A number bound is a JSON number. A date bound is an inclusive ISO date. A range on a text, keyword, boolean, or `display` field is a shape error. A range on an array field means some element is in range. An average, or a judgment word, stays `wish_i_knew` or a named rail.

`booleans` is the boolean list. The value is JSON `true` or `false`. The strings `"true"` and `"false"` are not the search API. This replaces `boolean_map` for search. The model cannot name the field until the row exists.

## The field table

This is the only field-op table. v2's treatment table still says what a row allows, except where this table names a list. `skip` is still absent. A closed `one_of` list is still the whole set for an `enum`. The Hub layer badges stay on the operator screen.

| Treatment | On the index | List | Row the model sees | When it is the only clause |
| --- | --- | --- | --- | --- |
| `skip` | no | | absent | |
| `searchable_text` | text, `zeus_text_lowercase` | `matches` | `text_fts` `[fts]` | A phrase is hybrid or `query_text`. One token may be one arm. |
| `entity`, not an id path | text, `zeus_text_lowercase` | `matches` | `scalar_ent` `[gsi]`. The analyzer is on the row. | `find`, when the value is the exact stored key. |
| `entity`, not an id path | text, `keyword` | `terms` | `scalar_ent` `[gsi]` | `find`, when the value is the exact stored key. |
| `entity`, an id path | text, `keyword` | | `scalar_ent` `[gsi]` | `find`. Case-significant. |
| `entity_fk` | text, `keyword` | | `entity_fk` `[gsi]` | Document key. `find` or `walk_path`. |
| `numeric_facet` | number | `ranges` | `number` `[gsi]` | `find` for one equality. A range is `ranges` even when it is the only clause. |
| `date` | datetime | `ranges` | `date` | The `ranges` list. Not `find`. The model cannot name it until this row exists. |
| `display` | no | | `display` `[none]` | A card may show it. Not a `where` key. |
| `entity_per_element` | text, `keyword` | | `array_of_ent` | Container. Not a term. |
| `entity_per_key` | text, `keyword` | | `map_of_ent` | Container. Not a term. |
| `boolean` | boolean | `booleans` | `boolean` | JSON `true` or `false`. The model cannot name it until this row exists. |
| `enum` | no | | `string` with `one_of` | `find`. Not an FTS field. |
| On the FTS index, not an entity-map row, published analyzer `zeus_text_lowercase` | text, that analyzer | `matches` | `text_fts` `[fts]` | Not a `find` row. The model cannot name the field until this row exists. |
| Same hole, published analyzer `keyword` | text, `keyword` | `terms` | the row shows `keyword` | `find`, when the value is the exact stored key. The model cannot name the field until this row exists. |

When the published index is readable, that analyzer is the one on the row, including a field that is already an entity row. `deriveField` supplies the analyzer only when that read fails. A failed read does not invent a field.

`display` is result-only. The builder drops it the same way it drops `skip`: no FTS property, and no `zeus_nodes` row or `zeus_edges` row from that path. Schema-on-read copies the value onto the card. Adding or removing it does not require a re-ingest. A published index that already contains a display field (`upc`) keeps that property until the next FTS publish. That property is not an arm.

An id path is the leaf `id`, a leaf that ends in `_id`, or a leaf that ends in `Id` or `ID`.

## The vague chain

v2's vague-chain statement stands for a phrase with no indexed field clause. v2's hybrid skeleton stays on the pipeline tool for two such phrases. The skeleton below is the chain the statement names for two match arms. `terms`, `ranges`, and `booleans` are further keys on that same `params` object when the ask has those facets. The measured skeleton does not invent them.

```json
{"as":"hits","verb":"search","params":{"strategy":"fts","entity_type":"<Type>","matches":[{"field":"<place field>","op":"match","value":"<place token>"},{"field":"<category field>","op":"match","value":"<category token>"}],"limit":40,"timeout_ms":5000},"abort_if_empty":true}
{"as":"cards","verb":"project","params":{"ids":"@hits.doc_keys","fields":["name"]}}
```

`fields: ["name"]` is the contract. `project` loads the host node. A source-only field is not on that node. `IncludeFields` on the search does not make `project` return it while the node exists.

`abort_if_empty` is still the required-lens stop. A typed list is not an empty result. That check is commit `2d92fc3` on `origin/5.5TH`. The prototype is measured on a binary at or after that commit. It is not measured by replaying the commit onto `5TH`.

## The schema is the parameter list

Search keeps the three single-call examples: full-text `query_text`, one hybrid facet, and spatial. Search gains one `matches` example, a single arm, with slot names. The taught call for one indexed word stays `query_text`. The single-arm example shows the parameter. It does not replace the statement's `find`.

```json
{"strategy":"fts","entity_type":"<Type>","matches":[{"field":"<field>","op":"match","value":"<token>"}],"limit":40,"timeout_ms":5000}
```

The two-arm skeleton in [The vague chain](#the-vague-chain) lives on the pipeline tool only. A bare `search` may carry one list. The taught multi-facet ask is that pipeline, so the `project` step is in the same call.

```json
{"field":"<keyword field>","op":"term","value":"<token>"}
{"field":"<number or date field>","op":"gte","value":"<bound>"}
{"field":"<boolean field>","value":true}
```

Those three objects are one entry of `terms`, `ranges`, and `booleans`. A `between` entry uses `"value": ["<lo>", "<hi>"]`.

The pack uses slot names. It does not paste a tenant, a city, or a sample row. This page may name the measured sample. The pack may not.

## Dropped

v2's dropped list still applies. It is not copied here. The sentences below are retired only for the ask the statement names. They stay in force for one exact id, one exact stored keyword or one number equality with no other fts clause, and for a phrase with no indexed field clause.

- "A stored equality is a `find`." "A known stored value stays `find`." "A stored spelling is `find`." Without the statement's exception, those three send two exact tokens, or a keyword beside a match arm, to `find`.
- "Do not put those facets in one search."
- "a second soft phrase (use pipeline)" read as a ban on one `fts` step that carries two match arms.
- "fts is for a question that asks for full-text or a single indexed word" read as the only `fts` use.
- "fts/hybrid need query_text."
- "A stored equality is a `find` step in front of the example, not a `where` on the first search." For the ask the statement names, that front `find` is the chain the statement replaces.
- "A range the row cannot store is `wish_i_knew`." Retired for a number or a date. An average or a judgment word stays `wish_i_knew` or a named rail.
- "A boolean is `find` on the strings true and false."
- "Run fts, then project, then filter the page on the client."

## Engine bounds

v2's engine bounds still apply. This cut adds these, and a later sentence does not repeat them.

- `matches`, `terms`, `ranges`, and `booleans` are each one to eight entries when present. An empty list is omitted. The FTS limit still clamps at 200. The compiler clause ceiling stays 128. That ceiling is not the model's cap.
- The lists are a boolean `must` inside the FTS query, before `LIMIT`. The rows returned are the rows that matched. The model does not raise `limit`, and does not repeat the search, to walk the rest of a larger hit set.
- Strategy `fts` accepts `query_text` or `matches`, not both. `terms`, `ranges`, and `booleans` may sit with either.
- Strategy `fts` rejects `where`, `narrow_to`, `seed_node_id`, and a field name used as its own parameter.

## Where a sentence goes

This page is for the person cutting the pack. The model does not receive it. The tables and the statement are the spec. The access-path string is the one pack copy of that spec. The plan string and the decisive-call string point at it. They keep the walk and probe sentences. The model also receives `matches`, `terms`, `ranges`, and `booleans` on the search tool, the search-tool sentences below, the single-arm example, the three list entries, and two skeletons on the pipeline tool. It fills the slots. `find` does not gain a copy of this law. Placement of a sentence that passes the review is still [PROMPT_RULE_PLACEMENT.md](PROMPT_RULE_PLACEMENT.md).

**No fight.** A new sentence that names a different verb, list, or parameter than the statement, the match table, or v2 does not go in. Edit that one place.

**No copy.** The plan string and the decisive-call string do not restate the analyzer, `lower()`, `display`, the lists, or `@step.doc_keys`. The pipeline KEY names which example to fill and stops. A second copy on another tool does not go in. The tool schema still lists its fields.

**Access-path bullet** (replaces base-9.1 text line 84 in all ten modes). This is the one pack copy of the statement.

```text
language / text_fts → `search`. One facet stays its own call. A phrase with no indexed field clause uses `strategy` `hybrid`, or a node-vector `search`. A full-text question or one indexed word uses `strategy` `fts` with `query_text`. A row whose analyzer is `zeus_text_lowercase` goes in `matches`. A `keyword` row that is not an id, not an `entity_fk`, and not a container goes in `terms`, not in `matches`. A number or a date goes in `ranges` with `between`, `gte`, or `lte`. A boolean goes in `booleans` with JSON true or false, not the strings true and false. `display` and `skip` are not on the index. When those clauses share one full-text index, and no named rail, they are one `search` with `strategy` `fts`, then `project` on `@step.doc_keys`, even when a match value is also an exact stored key. The clauses are inside the FTS query before `LIMIT`. Do not raise or repeat `limit` to walk the rest of the rows. `query_text` and `matches` are not both set. A phrase that is not one token, beside `terms`, `ranges`, or `booleans`, is `query_text` on that same search. `find` stays for an id, and for one exact stored keyword or one number equality when this query has no other fts clause. An `entity_fk` stays `find` or `walk_path`. A match value is one token of that facet. Do not `lower()` it. Do not put `*` or `?` in it. Do not put the whole question in one arm. Two phrases with no indexed field clause stay the hybrid pipeline example.
```

**Plan bullets** (replace text lines 74 and 75). The `@step.doc_keys` words that remain are the existing `walk_path` binding. The last clause points at the access-path line.

```text
         - Entry is the largest cut those definitions allow. The access-path line names the search. Pass that facet's words through. Do not fold two facets into one string. Do not put a strength number in the query.
         - Path goes from a big set to a smaller set. Each later step copies the list the next slot requires. `@step.node_ids` feeds get, hop, bfs, path, subgraph, narrow_to, and analyze. `@step.doc_keys` feeds walk_path src_keys when that list has keys. An empty list is not a selector. project, order, and enrich accept either list. FTS search leaves node_ids empty, so a node-id slot cannot follow it. Do not bind @step.ids; that name is node ids only. If the schema has no hierarchy, stay on the same entity. narrow_to takes node ids only, so it cannot follow an FTS step. A known stored value stays `find` when the access-path line leaves it on `find`, unless that value is the other end of a WALK_PATHS chain. Two or more facets, and no named rail, fill the pipeline example that line names.
```

**Decisive-call bullet** (replaces text line 105). The probe and walk sentences stay. The spelling sentence points at the access-path line.

```text
      - One decisive call (or parallel) per round. Copy the list the plan names. Do not repeat the exact same pipeline or search in later rounds. The planning call emits the tool or the pipeline skeleton and query_decomposition beside it. query_decomposition is how the submitted string was understood: intent, entity, shape, suggestion, and why. Fill attribute, geo, audience, theme, occasion, price, dates, availability, rating, relation, parts, and other when the string signals them. The access-path line names when a stored spelling is find and which search a phrase uses. A list of the child in each parent fills relation with that parent. It does not fill attribute. The back-walk under that parent is the chain. That relation is walk_path on the inverse. project of the field is the card, not the close. A null on that field in the first page does not replace the walk and does not become wish_i_knew. A parent find that returns nothing is not a seed. Its doc_keys stay off src_keys. An empty list is not a selector. from needs doc_key, a non-empty src_keys, or a where. That rejection stays on the call. It does not become wish_i_knew. The inverse hop starts on the parent. An empty parent has no key and no where, so that hop waits. A scalar_ent child with no spelling in the question is a find of the child. project of the parent field is the card. The parent walk waits until that parent find returns keys. shape is common, exact, or vague. It is not group_by. Best is order after the bag exists. Count is return count. display and skip are not a where. It names that reading and does not copy the tool JSON. The answer call fills summary, decomposition, and confidence from the rows. On a probe, write query_decomposition with the probe, and write summary, decomposition, and confidence after the probe returns, only to stop.
```

**Search tool, same cut.** Description:

```text
[exp] FTS/hybrid/vector recall. WHEN: one soft phrase, or one fts step that carries matches, terms, ranges, or booleans. WHEN NOT: an ask the access-path line sends to find or to the hybrid pipeline example. Two or more indexed facets are the pipeline fts skeleton, not a bare search. Do not filter a limit page in the client. KEY: strategy required; fts takes query_text or matches, not both; terms, ranges, and booleans may sit with either; entity_type exact MINI-SCHEMA name; never put text_fts paths in find where; entry limit may be up to 200; do not raise or repeat limit to walk the rest of the rows; timeout_ms 5000+ on large scopes (default often too short).
```

Strategy property: `Engine router. fts takes query_text or matches, not both. terms, ranges, and booleans may sit with either. hybrid needs query_text. spatial needs seed_node_id.`

`where` description: `Residual filter after the hybrid ANN. strategy fts does not accept where.`

**Pipeline KEY:** `[mod] The vague-question chain. One call, max 8 steps. WHEN: two or more facets and no named rail. WHEN NOT: one facet, or a rail the brief names. KEY: fill the example the access-path line names. abort_if_empty on a required lens. Put query_decomposition once beside the steps. Leave summary, decomposition, and confidence off this call.`

The hybrid skeleton stays. The fts skeleton is the JSON in [The vague chain](#the-vague-chain).

## Review a sentence against this page

v2's checklist still applies. A sentence of this cut also passes the lines below. A sentence that fails does not go into the prototype.

```text
Sentence:
Which shape does it serve?  common | exact | vague | all | none
Two match arms taught as one pipeline: search strategy fts with matches, then project on @step.doc_keys with fields ["name"]?  that is the conjunct
Sends two match arms, a keyword term, a range, or a boolean to find-then-hybrid?  yes → do not add it
Teaches a list before search accepts that list?  yes → do not add it
Teaches a field name as its own parameter on strategy fts?  yes → do not add it
Teaches the structured fts block, should, or must_not as this AND?  yes → do not add it
Puts more than one token in one arm, or the whole question in one arm?  yes → do not add it
Teaches wildcard, fuzzy, match_phrase, or lower()?  yes → do not add it
Teaches display, skip, a number, a date, an id, an entity_fk, a boolean, or any keyword field as a match arm?  yes → do not add it
Puts a range inside matches, or teaches a number or date range as wish_i_knew?  yes → do not add it
Teaches a boolean as the strings true and false?  yes → do not add it
Teaches raising or repeating limit to walk the rest of the hits?  yes → do not add it
Uses narrow_to after the fts search?  yes → do not add it
Marks every row text_fts and drops find?  yes → do not add it
Names a tenant, a city, or a sample row in the pack?  yes → do not add it
This page names the measured sample. The pack uses slot names.
Copies a sentence already on this page or on v2?  yes → do not add it
Fights the statement or the field table?  yes → edit that section, do not add a second sentence
```

## Next pack

`v2/base/base-9.1-prototype-1` is the cut. Parent is `v2/base/base-9.1`. Do not edit base-9.1. `CURRENT.json` stays base-1. The Zeus pin keeps serving base-9.1 and offering base-6.1 and base-9.1. This folder is not embedded until a plan test accepts it.

A list does not land until `search` accepts that list, on a binary that is `5.5TH` at or after `2d92fc3`. Scaffold with `new_base.py --base 9.1-prototype-1` and without `--prototype-pack`.

The model text is the three strings in [Where a sentence goes](#where-a-sentence-goes), the search-tool replacements there, the single-arm example, the three list entries, and the two pipeline skeletons. Slot names only. Line breaks stay. The hop note is `docs/migration/base-9.1_to_base-9.1-prototype-1/README.md`. It is not a release. No release checklist. No new contract hash.

The plan test is the measured ask, plus the v2 checks that must not move.

- The measured ask is one pipeline: `search` strategy `fts` with two `match` arms, then `project` on `@hits.doc_keys` with `fields` `["name"]`. The values are `<place token>` and `<category token>`. The index handle is the alias in [What changed](#what-changed).
- An exact id stays one `find`. One exact stored keyword, or one number equality, with no other fts clause, stays one `find`.
- A keyword field beside a match arm is a `terms` entry on that same search.
- A number or a date range is a `ranges` entry on that same search. A range inside `matches` is a miss. An average or a judgment word stays `wish_i_knew` or a named rail.
- A boolean is a `booleans` entry with JSON `true` or `false`. The strings `true` and `false` are a miss.
- A phrase with no indexed field clause stays hybrid, then `narrow_to`, then `project`. A phrase beside `terms`, `ranges`, or `booleans` is `query_text` on that fts search.
- Two tokens in one arm, including the measured phrase, or the whole question in one arm, is a recorded miss. It does not become find-then-hybrid, and it does not become one `query_text` of the whole question.
- Raising or repeating `limit` to walk the rest of a larger hit set is a miss.
- A type the mini-schema does not have stops on `wish_i_knew`.
- Record seconds for the planning call. The full-text shape stays near 8 ms on that index, not the 30s timeout. `abort_if_empty` on a non-empty typed list does not fire.

Wall clock is measured on this folder, against base-9.1, on the same questions, on a binary that already accepts the lists under test and is `5.5TH` at or after `2d92fc3`. A larger prompt is not the clock.

## Prototype 2

`v2/base/base-9.1-prototype-2` is the cut. Parent is `v2/base/base-9.1-prototype-1`. Do not edit prototype-1 or base-9.1. `CURRENT.json` stays base-1. The pin stays base-9.1. The lab image `zeus:1.0.0-beta.3-ze488-proto2` embeds this folder. A plan test has not accepted it.

**Statement.** `walk_path` is a JSON object `{from, path, return}`. A string whose text is that object is rejected. An inverse is legal only when `from.entity_type` is the parent on that chain. A seed whose `entity_type` is the child uses the forward field on that chain. That forward field is the other listed line. It is not a second spelling of the inverse. The server does not parse the string. The server does not rewrite the inverse into the forward field.

**Why.** Hub req `c87dda40-3644-434f-8394-4788da939ca9` asked "List the hotels in each country" on base-9.1. The schema already types `walk_path` as an object, and the prose already says the inverse starts on the parent. The first `traverse` sent `walk_path` as a string, with one extra `]` at the end. The second sent `{"inverse":"Hotel.country"}` with `from.entity_type` Hotel. The third sent the listed forward field as an object, and that call returned the rows. The pack never said a string of JSON counts. The pack never offered the forward field as another way to write that inverse.

**`walk_path` property.** Replace the first sentence of the prototype-1 description. The rest of that description stays.

```text
Required for shape:walk_path. The value is a JSON object {from, path, return}. A string whose text is that JSON is rejected.
```

**Decisive-call clauses.** Replace "The inverse hop starts on the parent. An empty parent has no key and no where, so that hop waits."

```text
The inverse hop starts on the parent. An inverse is legal only when from.entity_type is that parent. A seed whose entity_type is the child uses the forward field listed on that chain. That forward field is the other line of the chain. It is not a second spelling of the inverse. An empty parent has no key and no where, so that hop waits.
```

The model text is those two replacements. In that same decisive-call paragraph, drop `project of the parent field is the card. The parent walk waits until that parent find returns keys.` The card rule already stands earlier in the paragraph. The wait fights the child-seed line. The Layer A `relation` description does not restate the walk. It points at the decisive-call line. Slot names only. Line breaks stay. The hop note is `docs/migration/base-9.1-prototype-1_to_base-9.1-prototype-2/README.md`. It is not a release. No release checklist. No new contract hash.

```text
Teaches walk_path as a string, or a string whose text is the object?  yes → do not add it
Teaches an inverse when from.entity_type is the child?  yes → do not add it
Teaches the forward field as another spelling of the inverse?  yes → do not add it
Names a tenant, a city, or a sample row in the pack?  yes → do not add it
```

## Prototype 3

`v2/base/base-9.1-prototype-3` is the cut. Parent is `v2/base/base-9.1-prototype-2`. Do not edit prototype-2, prototype-1, or base-9.1. `CURRENT.json` stays base-1. The pin stays base-9.1. The hop note is `docs/migration/base-9.1-prototype-2_to_base-9.1-prototype-3/README.md`. The lab image `zeus:1.0.0-beta.3-ze488-proto3` embeds this folder. A plan test has not accepted it.

**Statement.** The relation sentence chooses the line. `That relation is walk_path on the inverse.` is replaced, and the prototype-2 restatement of the same choice is removed. The relation stays `walk_path`. The inverse is that walk only when `from.entity_type` is the parent. Keys already in hand whose `entity_type` is the child use the forward field on the other line of that chain. That field is the other listed line. It is not a second spelling of the inverse. The `walk_path` property keeps the prototype-2 object sentence. The server does not parse a string. The server does not rewrite the inverse into the forward field.

**Why.** The same question, "List the hotels in each country," on `base-9.1-prototype-2`. Hub req `c1f7fe0a-f1c6-4f1f-b1dc-ec1480b48ae2`, model mercury-3, followed `That relation is walk_path on the inverse.` The seed sentence was already later in that paragraph, once. The first `traverse` was an object with `from.entity_type` Hotel and `{"inverse":"Hotel.country"}`. Zeus rejected it. The retry sent the forward field `country` and returned the rows. Hub req `9da9e689-cf7a-4a26-91e9-5a684415f3e9`, model grok-4.7, same catalog, sent that forward field on the first `traverse`. No tool error. The walk line it copied is `Hotel → Country path=[country]`. The inverse line `Country → Hotel path=[{"inverse":"Hotel.country"}]` is the line mercury pasted onto the Hotel keys.

**Decisive-call sentence.** In the prototype-2 paragraph, replace `That relation is walk_path on the inverse.`

```text
That relation is walk_path. The inverse is that walk only when from.entity_type is the parent. Keys already in hand whose entity_type is the child use the forward field on the other line of that chain. That field is not a second spelling of the inverse.
```

Delete the prototype-2 restatement that begins `The inverse hop starts on the parent. An inverse is legal only when from.entity_type is that parent.` and ends `It is not a second spelling of the inverse.` Leave `An empty parent has no key and no where, so that hop waits.` The `walk_path` property sentence stays where prototype 2 put it. Do not copy either sentence onto the traverse KEY line. Slot names only. The pack does not name Hotel, country, or a sample row.

**Rendered walk line.** `WALK_PATHS` is not pack text. `renderWalkPaths` prints it. Each chain carries the only legal `from.entity_type` beside its path, so the copied unit is both. The header keeps `Copy inverse hops as JSON objects, not strings.` One added rule sits on that header: copy `from.entity_type` with that path. An inverse path on a different `entity_type` is the rejected call. The pack does not repeat this rule.

```text
from.entity_type=<parent>  path=[{"inverse":"<Child.field>"}]
from.entity_type=<child>   path=[<field>]
```

The model text is the one relation-sentence replacement, plus the deletion of the prototype-2 restatement. The rendered line is the Zeus change in `internal/tools/scope_brief_schema.go`. Editing this page does not change the running prompt. Slot names only. Line breaks stay. No release checklist. No new contract hash.

```text
Teaches walk_path as a string, or a string whose text is the object?  yes → do not add it
Teaches an inverse when from.entity_type is the child?  yes → do not add it
Teaches the forward field as another spelling of the inverse?  yes → do not add it
Restates the seed choice after the relation sentence?  yes → do not add it
Prints a walk path with no from.entity_type?  yes → do not add it
Names a tenant, a city, or a sample row in the pack?  yes → do not add it
```

## Prototype 4

`v2/base/base-9.1-prototype-4` is the cut. Parent is `v2/base/base-9.1-prototype-3`. Do not edit prototype-3, prototype-2, prototype-1, or base-9.1. `CURRENT.json` stays base-1. The pin stays base-9.1. The hop note is `docs/migration/base-9.1-prototype-3_to_base-9.1-prototype-4/README.md`. The lab image `zeus:1.0.0-beta.3-ze488-proto4` embeds this folder. A plan test has not accepted it.

**Statement.** Two lists. `node_ids` are the public ids. `doc_keys` are the source keys. The parameter name `ids` is not a third list. The verb names the list. Copy that list. A node id in a doc_key slot is rejected. A doc key in a node_id slot is rejected. The server does not rewrite one kind into the other.

The closed map, said once on the path line:

- `get`, `hop`, `bfs`, `path`, `subgraph`, and `narrow_to` take `node_ids`.
- `walk_path` `src_keys` takes `doc_keys` when that list has keys.
- `project`, `order`, and `enrich` take either list. The call names which one. One array is one kind.
- Do not bind `@step.ids`. That name means `node_ids` only and does not fall through to `doc_keys`.
- An FTS `search` leaves `node_ids` empty, so a node-id slot cannot follow it.
- `set` already names `id_kind` as `node_ids` or `doc_keys` and says one array is one kind. The path line does not repeat `set`.
- `analyze` has no id slot. The path line does not name it.

**Why.** Hub req `aa41da7f-4e24-47a2-aa84-0cfac47ff230` asked "List the hotels in each state" on `base-9.1-prototype-3`, model mercury-3. `search` returned both lists. On each hit, `id` was the node id and `doc_key` was the doc key. `traverse` put the doc keys in `src_keys` and returned the rows. The next `get` put four doc keys in `ids`. Zeus rejected the call: `ids` must be node ids. The retry put four node ids in `ids` and returned the rows. The path line already named which list feeds `get`. The `get` property only said "Public node ids." The pipeline example binds `ids` to `@hits.doc_keys` because `project` accepts either list. The same parameter name is what the model copies into a slot that accepts one list. The same miss is a doc key in any node-id slot, or a node id in any doc-key slot.

**Path line.** In the prototype-3 path bullet, replace the clauses that begin `` `@step.node_ids` feeds get `` and end `narrow_to takes node ids only, so it cannot follow an FTS step.`

```text
Two lists. node_ids are the public ids. doc_keys are the source keys. The parameter name ids is not a third list. The verb names the list. Copy that list. A node id in a doc_key slot is rejected. A doc_key in a node_id slot is rejected. get, hop, bfs, path, subgraph, and narrow_to take node_ids. walk_path src_keys takes doc_keys when that list has keys. project, order, and enrich take either list, and the call names which one. One array is one kind. An empty list is not a selector. Do not bind @step.ids. That name means node_ids only and does not fall through to doc_keys. FTS search leaves node_ids empty, so a node-id slot cannot follow it.
```

Leave the sentences after that replacement. They stay: the schema hierarchy, the stored value that stays `find`, and the pipeline example the access-path line names.

**Slot lines.** The path line owns the map. A property names its own slot and does not repeat the other verbs.

`get` `ids`, replace `Public node ids to fetch (1..50).`

```text
node_ids, 1..50. A doc_key is rejected.
```

On the `get` description, delete `FTS search leaves node_ids empty.` The path line keeps that sentence. Leave `WHEN: after a step published node ids.`

`project`, `order`, and `enrich` `ids`, replace `Id list from a prior step. Copy the list the plan names.` and `Id list from prior step.`

```text
The path line names the list for this verb.
```

The `walk_path` property keeps `from.src_keys is @step.doc_keys when that list has keys, never @step.node_ids.` Do not copy the map onto that property. The traverse `from` description keeps `Node ids for hop, bfs, path, and subgraph. walk_path uses nested walk_path.from.src_keys.` Do not add `get` or the other verbs to that line. The pipeline `as` field keeps `not @as.ids`, which is the same ban as the path line. `set` keeps its `id_kind` sentence. The pipeline examples stay: `ids: @closer.node_ids` and `ids: @hits.doc_keys` are `project`, and `project` takes either list. Slot names only. The pack does not name a tenant, a city, or a sample row.

The model text is the path-line replacement and those `ids` property lines. Editing this page does not change the running prompt. Line breaks stay. No release checklist. No new contract hash.

```text
Teaches ids as a third list, or as a list the verb did not name?  yes → do not add it
Teaches a doc_key in get, hop, bfs, path, subgraph, or narrow_to?  yes → do not add it
Teaches analyze as an id slot?  yes → do not add it
Binds @step.ids, or @as.ids?  yes → do not add it
Teaches a node id in walk_path src_keys?  yes → do not add it
Teaches a mix of node_ids and doc_keys in one array?  yes → do not add it
Restates the list map after the path line?  yes → do not add it
Names a tenant, a city, or a sample row in the pack?  yes → do not add it
```

## Prototype 5

`v2/base/base-9.1-prototype-5` is the cut. Parent is `v2/base/base-9.1-prototype-4`. Do not edit prototype-4, prototype-3, prototype-2, prototype-1, or base-9.1. `CURRENT.json` stays base-1. The pin stays base-9.1. The hop note is `docs/migration/base-9.1-prototype-4_to_base-9.1-prototype-5/README.md`. The lab image `zeus:1.0.0-beta.3-ze488-proto5` embeds this folder. [base-9.2](../v2/base/base-9.2/) is the numbered name of these bytes. That folder is not embedded. The pin still serves base-9.1.

**Which verbs carry examples.** An example is a JSON object on `parameters.examples`, or on the parameter the model fills. It is the call the model copies. A sentence in the description is not an example. This cut adds examples only where the prose and the rendered walk line already stated the shape and the first call still sent a different object.

| Verb | This cut |
| --- | --- |
| `search` | Keep the four call examples and the `matches`, `terms`, `ranges`, and `booleans` arm examples. Prototype 1 owns them. |
| `pipeline` | Keep the two skeletons. They already bind `project`. |
| `traverse` | Add the two calls below on `parameters.examples`. |
| `describe`, `get`, `find`, `analyze`, `set`, `order`, `enrich`, `project`, `rail`, `return` | No example. |

`get`, `project`, `order`, and `enrich` stay without an example because Prototype 4 owns the list. A sample `ids` array would be a second copy. The pipeline skeletons already show `@closer.node_ids` and `@hits.doc_keys` on `project`. `find` stays without an example because `where` is an equality on a schema field, and a sample value would name a row. `describe`, `analyze`, `set`, `rail`, and `return` stay without an example because their parameters are named scalars or an open object the brief fills. This cut has no measured shape miss on those verbs.

**Why `traverse`.** Hub req `764f6dc7-430f-4df4-96bf-e6b3527917f9` asked "Find beach destination hotels of type hotel, then walk those hotels to their country" on `base-9.1-prototype-4`, model mercury-3. `search` returned 50 doc keys. The first `traverse` used a Hotel seed and those doc keys, and set `path` to `[{"country": {}}]`. Zeus rejected it: `walk_path: unknown field "country"`. A hop object allows one key, `inverse`. A forward hop is a string. The retry sent `path: ["country"]` and returned the rows. `WALK_PATHS` already printed `Hotel → Country from.entity_type=Hotel path=[country]`, and the walk header already said a forward hop is the field name. `search` had object examples. `traverse` had none. The model copied the object habit into the hop.

**Examples.** Add them on the `traverse` parameters object, beside `required`. Do not add a second copy on the `walk_path` property. Do not add a sentence to the description, the KEY line, or the relation paragraph. The `walk_path` property sentence stays. The relation sentence stays. The search examples and the pipeline skeletons stay.

```json
[
  {
    "shape": "walk_path",
    "walk_path": {
      "from": {"entity_type": "<entity_type>", "src_keys": ["<doc_key>"]},
      "path": ["<field>"],
      "return": ["name"]
    }
  },
  {
    "shape": "walk_path",
    "walk_path": {
      "from": {"entity_type": "<parent entity_type>", "src_keys": ["<doc_key>"]},
      "path": [{"inverse": "<From.field>"}],
      "return": ["name"]
    }
  }
]
```

`<doc_key>` is one source key from the list already in hand. The property sentence still says that list is `@step.doc_keys`. The example does not wrap `@step.doc_keys` as one array element. `<field>` is the forward hop on the walk line whose `from.entity_type` matches the seed. `<From.field>` is the inverse on the line whose `from.entity_type` is the parent. `return` of `["name"]` is the same field token the pipeline project example already uses. `hop`, `bfs`, `path`, and `subgraph` stay on the description. These examples do not replace those shapes.

The model text is those two examples. Editing this page does not change the running prompt. Line breaks stay. No release checklist. No new contract hash.

```text
Teaches a hop object whose key is not inverse?  yes → do not add it
Teaches path as [{"<field>": {}}] or {"<field>": {}}?  yes → do not add it
Teaches walk_path as a string, or a hop as a string of JSON?  yes → do not add it
Puts the same example on the description and on examples?  yes → do not add it
Adds an example to a verb this section leaves alone?  yes → do not add it
Wraps @step.doc_keys as one element of src_keys?  yes → do not add it
Names a tenant, a city, or a sample row in the new example?  yes → do not add it
```
