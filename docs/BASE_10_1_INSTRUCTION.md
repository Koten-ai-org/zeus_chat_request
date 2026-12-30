# base-10.1 system instruction, line by line

> **Doc status** · 2026-12-23 · reading of the system message in [`v2/base/base-10.1`](../v2/base/base-10.1/) · engine check is `origin/main` `b03b65b` (merge of `5.6TH`, 2026-12-23) · not a law · the model does not receive this page · this page does not edit the pack

The text under review is the system message. The thirteen verb schemas are out of this pass. A verb is mentioned only when the system message names a call that disagrees with that schema, or with the brief Zeus appends after the message.

Source of the lines: [`v2/base/base-10.1/text/chat_request_analytics_base-10.1.txt`](../v2/base/base-10.1/text/chat_request_analytics_base-10.1.txt), the `messages[0].content` block. Line numbers below are that file. The same block is in all ten modes. The only shared difference is the mode name in "Current mode" and in "see Mode: … below". Each mode then has its own `## Mode:` block. Analytics is the copy quoted here.

Checked against [`CONSTITUTION_DESIGN_v4.md`](CONSTITUTION_DESIGN_v4.md), the brief renderer in Zeus `internal/tools/scope_brief_schema.go`, and the 2026-12-09 floor (`baseline/reports/2026-12-09-base-10-1/`). [CONTRIDICTION_FIGHTS.md](CONTRIDICTION_FIGHTS.md) is the base-7.4 snapshot. Two of its fights are closed in this pack. The rest of this page is the base-10.1 reading.

Marks: **faithful**, **duplicate**, **contradiction**, **wrong**, **gap**.

## What the instruction is trying to teach

An entity is a document type (`Beer`, `Brewery`, `Hotel`). An attribute is a field on that type. A relation to another entity is one of two stored shapes. The brief prints both. The system message names only the first one in the world map.

| Kind the brief prints | What the attribute stores | The call |
| --- | --- | --- |
| `entity_fk` | The other document's key. `Beer.brewery_id` stores `stone_brewing_co`. | Forward: `walk_path` with `path: ["brewery_id"]` from the child. Inverse: from the parent, `path: [{"inverse": "Beer.brewery_id"}]`. |
| `scalar_ent` | A spelling that points at another type, not a document key. `Brewery.country` stores `Belgium`. | `find` on the child, `where` that field equals the spelling. An empty parent type does not block that `where`. There is no key to copy until a parent document exists. |

The collection is not an attribute and not a tool argument. The session already bound bucket, scope, and collection. `entity_type` is the MINI-SCHEMA name.

A display name is not the document key. `ex:` is a sample of a stored spelling. The key `stone_brewing_co` is not the words "Stone Brewing".

## Findings

These are the lines that do not faithfully tell the model how to move from entity to attribute to entity.

| | Where | What is wrong |
| --- | --- | --- |
| Contradiction | 82 and 84 | An id is `get`, and an id is `find`. `get` loads public node ids that a previous step already published. A stored id equality is `find`. |
| Contradiction | 83 and 119 | "A related type's name is not a `find` value" is right for an `entity_fk`. It is wrong for a `scalar_ent`. `Belgium` is the `find` value on `Brewery.country`. The exception is only in the probe paragraph, much later. |
| Contradiction | 115 and 119 | A "how many" question is answered from the brief, and a count question is `find` with `return` `count`. The text never says which question is which. Census counts are the brief. A filtered count is `find`. |
| Contradiction | 74 and 119 | "Copy the user's word" and "an `ex:` row is not proof the value is stored." On `beer-walk-stone-beers` the model copied "Stone Brewing". The stored name is Stone Brewing Co. and the key is `stone_brewing_co`. |
| Wrong | 84 | "or a node-vector `search`." The live names are `vector` and `semantic`. `spatial` is a different call and is hidden unless `ZEUS_EXPERIMENTAL` is set. `knn` is not a key. |
| Wrong | 157 | "engine default ~3." `targets.MaxClosureHops` is 4. The brief already prints `max hops = 4`. |
| Wrong | 152 | "Prefer structural + semantic edges." There is no semantic-edge call. The real warning is the next "Don't" line: a shared attribute is not an identity. |
| Gap | 67–70 | The world map never says `scalar_ent`, never says an `entity_fk` value is a document key, and never says the collection is already chosen. |
| Gap | 74 | Never says the document key is not the display name. |
| Orphan | 76 | "That close does not end on 10 or 20 cards." No earlier line says any close does end on 10 or 20 cards. |

The brief Zeus appends after this message fights the pack on the same subject. That section is at the end. It is part of what the model reads. It is not part of the catalog file.

## Engine ground truth

Read from `origin/main` `b03b65b` on 2026-12-23. That commit is the merge of `5.6TH` (`c44fc5c`) into `main`, pull request 87, 2026-12-23 01:07 -0600. The verb and walk files match `c44fc5c`. Yesterday's walk commits on that train are the prepared key seek (`8a8edd9`) and dropping the default `ORDER BY` on a narrow forward walk (`c44fc5c`). Files: `internal/api/v2_dispatch.go`, `internal/api/named_query_public.go`, `internal/tools/walk_path.go`, `internal/tools/walk_path_compile.go`, `internal/tools/transforms.go`, `internal/tools/kv.go`, `internal/targets/fk_graph.go`, `docs/API/V2/named_query.md`, `docs/API/V2/rail.md`. The open checkout `5.5TH-ze-476-get-shape-route` is behind this merge: its `search` mapper still requires `query_text`.

`pipeline` is handled before the registry. `rail` is not in `v2Verbs`. `POST /v2/.../rail` is `unknown_verb`. The shipped executor is `POST /v1|v2/{bucket}/{scope}/named_queries/{name}/execute` (`publicNamedQueryInterceptor` in `internal/api/server.go`). It requires a real session and `public: true`. Hub authoring of those queries stays behind `?dev=true`. The shipped page `docs/API/V2/named_query.md` says the public execute route ships, and that the pipeline step, the `_vN` pin, the id rewrite, and the entity-map field gate are later work. That page says [ZE-448](https://kotenai.atlassian.net/browse/ZE-448) is not filed on `1.0.0-beta`. The system line that says `rail` is the last data call is teaching a verb name the public router does not register. The live HTTP call is the named-query execute route, and the model is not given that path.

| Catalog verb | What `main` (`b03b65b`) actually does |
| --- | --- |
| `describe` | Live. Scope stats, types, indexes. |
| `get` | Live. `ids` must be public node ids. A `doc_key` is a 400. `include` `embeddings` and `spatial` are rejected. |
| `find` | Live. `where` is equality. `return` `rows` or `ids` goes to `find_nodes` and publishes both `node_ids` and `doc_keys`. `return` `count` goes to `count_nodes`. Rejects `has_edge_to`, `has_edge_from`, and `named`. String equality is already case-insensitive. |
| `traverse` | `hop`, `bfs`, and `subgraph` are live and take node ids. `walk_path` is live. `path` is an unknown shape unless `ZEUS_EXPERIMENTAL` is set. |
| `search` | `fts` accepts a `query` object, or the older `query_text` / `matches` / `terms` / `ranges` / `booleans`. `query` is the whole predicate and is not combined with those keys. `fts` rejects `where`. `hybrid` accepts `query` `{"text":"..."}` or `query_text`, and `where` is equality only. `vector` and `semantic` are live and take `query_text` or `seed_node_id`. `spatial` is hidden unless `ZEUS_EXPERIMENTAL` is set, and it forwards `seed_node_id`, `model`, and `limit` only. `query_vector`, `rollup`, and a `must`/`should` block are rejected. |
| `analyze` | Hidden unless `ZEUS_EXPERIMENTAL` is set. Several jobs only read a cache. The system line that says not to call it on a chat turn matches a normal process. |
| `set` | Live. `id_kind` is required: `node_ids` or `doc_keys`. |
| `order` | Live. `by` is `id`, `created_at`, or `field:<name>`. `asc` is the boolean. `direction`, `pagerank`, and `spatial_distance` are rejected. |
| `enrich` | Live. `ids` plus `with`. |
| `project` | Live. No `limit`. A dotted `fields` entry is a one-hop card only when the prefix is an `entity_fk` (`brewery_id.name` loads that brewery's `name` onto the same rows). A `scalar_ent` prefix is omitted. `why_match_from` does nothing outside a pipeline. |
| `pipeline` | Live. It composes the other verbs. One HTTP call. |
| `rail` | Not in `v2Verbs`. `POST /v2/.../rail` is `unknown_verb`. The shipped call is `POST /v1\|v2/{bucket}/{scope}/named_queries/{name}/execute`, session required, `public: true`. |
| `return` | Live as the answer envelope. It does not read the store. |

`walk_path` joins on document keys, not on display names.

* Forward hop: the target row's `source_ref.key` equals the previous row's `metadata.<field>`. That is true when the field stores the other document's key. A spelling does not satisfy it unless some target document's key is that spelling.
* Inverse hop: the `tags[]` index is seeked with the parent's `source_ref.key`, the child field name, and the child type. The same fact as `find` on the child `where` that field equals the parent's document key.
* Cap: `targets.MaxClosureHops` is 4. A longer chain is `hop_cap_exceeded`.
* `array_of_entity` and `map_of_entity` still return `not_implemented` on this merge (`errContainerFKKind` in `internal/tools/walk_path.go`). The compiler emits a scalar equality. Yesterday's walk commits did not add the array or map join.
* A synthetic edge is still listed and is not walkable forward. `findEdge` skips `Synthetic`. The model gets `unknown_fk`.
* `from` is an object. A bare list is not rewritten into `src_keys`. An `n_` id in `doc_key` or `src_keys` is a 400.
* `project` of `brewery_id.name` is the card. It does not return the other type's rows. The inverse `walk_path` does. The pack line "the walk is still required" is the right rule when the question asks for the related entities. It is the wrong rule when the question only wants that one field on the rows already in hand.

A zero-row `find` on an `entity_fk` or `scalar_ent` field emits a hint that the stored value is verbatim and is not a document-key prefix. Do not split `steamworks-sour_cherry_ale` into `brewery_id = "steamworks"`. That hint still names `fts_search`, `hybrid_search`, `batch_get_nodes`, and `find_nodes`.

`edges_total: 0` in the brief says every `entity_fk` and `scalar_ent` is inert because `expand_from` would return no neighbors. `walk_path` and `find` do not read `zeus_edges`. They read the entity map, the GSI, and the tags index. The warning is about `hop` and `bfs`. It tells the model the foreign key itself is missing.

## Decisions this check supports

These are rules for every bucket and scope the public verbs serve. beer-sample is the scope the check read. Do not put its collection or field names into the pack.

* Change the brief, not the pack, first. The brief is the last text in the message, and it still names `find_nodes`, `fts_search`, `hybrid_search`, `expand_from`, and `get_by_keys`. [ZE-524](https://kotenai.atlassian.net/browse/ZE-524) renames those strings and stops the `edges_total: 0` warning from calling every foreign key inert. [ZE-525](https://kotenai.atlassian.net/browse/ZE-525) splits the inverse line: `entity_fk` matches the parent document key, `scalar_ent` matches the stored spelling. Adding a pack sentence while those lines remain puts a third instruction next to them.
* Keep [CR-62](https://kotenai.atlassian.net/browse/CR-62) waiting on [ZE-525](https://kotenai.atlassian.net/browse/ZE-525). The engine already says the stored value is not a document-key prefix. The miss on Stone Brewing is the display name, which is a different string, not a case fold. String `where` is already case-insensitive, so "do not `lower()`" is still right and is not the bug.
* Do not teach `vector` or `semantic` in the next pack cut. They are live, and the word in the message (`node-vector`) is the wrong name. Dropping that word is a one-line cut. Naming the real strategies is new teaching, and no spot has failed for lack of it.
* `rail` can stay in the tool list until someone decides the verb is registered. `POST /v2/.../rail` is `unknown_verb` on `main`. The shipped executor is the named-query execute route, which the catalog does not teach. Taking the "call `rail`" sentence out of the system message is a pack cut of its own, after the brief work.
* [CR-70](https://kotenai.atlassian.net/browse/CR-70) still stands. `main` accepts `matches`, `terms`, `ranges`, and `booleans`. Taking them off the tool the model sees does not take them off the engine. The diet is about what the model is offered.

## Duplicates

One statement is enough. These agree with each other and they are why the message is long.

| Law | Said in |
| --- | --- |
| A phrase with no field name is one hybrid `query` `text`, not `match` leaves | 74, 84, and the `search` tool |
| Copy `node_ids` or `doc_keys`. Do not bind `@step.ids`. FTS leaves `node_ids` empty | 75, 103, and the brief's WALK_PATHS rule |
| A related type on a WALK_PATHS chain still closes with `walk_path` | 76, 85, and the brief |
| Inverse only when `from.entity_type` is the parent. Child keys use `path: ["<field>"]` | 103, and the two `walk_path` examples on the tool |
| Empty list is not a selector. `from` needs a doc_key, a non-empty `src_keys`, or a `where` | 75, 103, 119 |
| `scalar_ent` child where versus `entity_fk` key | 103 and 119 |
| Fill Layer A from evidence. Do not invent | 65, 91, 92, 139 |
| At most 8 calls. One pipeline is one call | 78 and the `pipeline` tool |
| Do not write SQL | 79 and 87 |
| `display` and `skip` are not a filter | 84 and 103 |
| `query_decomposition` beside the plan. `summary` waits for the answer | 86, 103, 104, 138 |

## Line by line

### Opening

**61.** `Current mode: analytics.`

**Faithful.** Names the tone. The later line 130 says a mode does not pick the path.

**63.** `## How Zeus data works (read this once)`

The heading is the right promise. The same laws are then said again under Execution style and under Probe versus fast path.

**65.** `Use the entities, attributes, and relations in this message. Do not invent a value the tools did not return.`

**Faithful.** This is the entity-attribute-entity rule in one sentence: stay on the types, fields, and relations that are already in the message. The next three bullets never define the two relation kinds, so "relations" has no shape yet.

### World map

**67.** `1) World map (already in this message when present)`

**Faithful.** The brief is appended to this same message. "When present" is right: a missing brief is the only reason to call `describe`.

**68.** `SCOPE BRIEF = scale + vocabulary for this scope/mode`

**Faithful** as a label. Scale is the counts. Vocabulary is the type names. It is not the field list. That is the next bullet.

**69.** `MINI-SCHEMA = shape: legal where keys, index kind (gsi|fts|display), entity_fk / inverse_fks, samples (ex:). Absence ≠ invent. A one_of row is the whole set: copy one listed string and do not paraphrase.`

**Faithful** for what it lists, and **gap** for what it skips.

The brief's index column is wider than `gsi|fts|display`. A row is also `text_fts`, `number`, `boolean`, `scalar_ent`, `array_of_ent`, `map_of_ent`, or `[none]`. `display` is result-only. `text_fts` is the full-text row. Putting `fts` in the index-kind list is the brief's bracket, and it is easy to read as a third kind beside `gsi` and `display`.

`entity_fk` and `inverse_fks` are named. `scalar_ent` is not. That is the missing half of the relation rule.

`ex:` and `one_of` are faithful. `one_of` is a closed set. `ex:` is a sample, which line 119 then says is not proof the value is stored. Both can be true. The brief, appended later, tells the model to normalise the user's word to the `ex:` spelling (`UK` becomes `United Kingdom`). Line 74 tells the model to copy the user's word. Those two instructions meet in the same message.

**70.** `WALK_PATHS (if present) = pre-validated FK chains`

**Faithful.** The brief heading is "pre-validated FK chains". A chain that is not in that list is not a walk the model should invent. The line does not say how to tell a forward hop from an inverse. That arrives at line 103.

### Plan, then call

**73.** `Stay inside that set.`

**Faithful.** The set is the world map. A type the mini-schema does not have is a schema gap, which line 119 repeats as `wish_i_knew`.

**74.** `The first call is the widest filter the schema still allows. The access-path line names the search. Copy the user's word for that facet. A phrase the question does not tie to a field name is one phrase, not two facets. Do not fold two indexed facets into one string. Do not put a strength number in the query.`

Split:

* "Widest filter the schema still allows" is **faithful** to the v3 amendment. It replaced "largest cut".
* "The access-path line names the search" points at line 84. **Faithful** as a pointer. The search law is then written in full on line 84 anyway.
* "Copy the user's word" **contradicts** line 119. Line 119 says an `ex:` spelling is a sample, not proof the value is stored. The Stone Brewing turn followed this sentence: `find` `name = "Stone Brewing"`, then a hybrid of the same words, then the inverse from `stone_brewing_co`.
* "A phrase with no field name is one phrase, not two facets" is **faithful**. It is the base-10.1 repair. "hoppy citrus" stayed one hybrid `query.text` on the floor run. **Duplicate** of line 84.
* "Do not fold two indexed facets into one string" is **faithful** and is the other side of that repair. Two fields are two leaves, or the hybrid pipeline. They are not one blob.
* "Do not put a strength number in the query" is **faithful** as far as it goes. A number that is a filter is `min` and `max` on line 84, or a `find` equality when it is the only clause. This sentence does not say that. It only says not to bury the number inside the text.

**75.** The path line. One paragraph. The binds are **faithful**. The paragraph is the long copy of a rule the brief states again.

* Two lists. `node_ids` are the public ids. `doc_keys` are the source keys. The parameter name `ids` is not a third list. **Faithful.** The server does not rewrite one kind into the other.
* `get`, `hop`, `bfs`, `path`, `subgraph`, and `narrow_to` take `node_ids`. `walk_path` `src_keys` takes `doc_keys` when that list has keys. `project`, `order`, and `enrich` take either list and the call names which. **Faithful** to the tool schema.
* An empty list is not a selector. **Faithful.** **Duplicate** of lines 103 and 119.
* Do not bind `@step.ids`. That name is `node_ids` only and does not fall through to `doc_keys`. **Faithful.**
* FTS leaves `node_ids` empty, so a node-id slot cannot follow it. **Faithful.** Hybrid does publish `node_ids`. The sentence is easy to over-read as "no search publishes node ids." The hybrid pipeline example on the tool uses `@wide.node_ids`. This line does not say hybrid is the exception.
* "If the schema has no hierarchy, stay on the same entity." **Faithful** when no WALK_PATHS chain connects the two types. A `scalar_ent` field is a hierarchy of a sort, and the move is a `find` on that field, not a stay-here. The line does not say so.
* "Two or more facets, and no named rail, fill the pipeline example that line names." **Faithful.** Which example depends on line 84: fielded leaves fill the `fts` skeleton, unscoped phrases fill the hybrid skeleton.

**76.** `A related type on a WALK_PATHS chain still closes with walk_path, even when the seed row already shows that field. That close does not end on 10 or 20 cards.`

The first sentence is **faithful**. Showing `brewery_id` on the beer row is a card. The beers of that brewery are the inverse walk. **Duplicate** of line 103 ("a project that shows the parent field is a card. The walk is still required") and of the brief.

The second sentence is an **orphan**. Nothing in this message says a browse ends on 10 or 20 cards. The reader cannot tell what "that close does not" is contrasting with.

**77.** `When the brief names no rail, an average or a judgment word stays wish_i_knew. It is not a where.`

**Faithful.** "Best", "quiet", "nice" are not equalities. A named rail would be the other path, on line 87.

**78.** The budget paragraph.

* "At most 8 calls. One pipeline is one call." **Faithful.**
* "Two intents that share a world are two chains in that one pipeline." **Faithful** to the one-pipeline rule. The floor's `travel-quiet-weekend` did this: one pipeline, hotel search and landmark search.
* "A shared value is probed once. Zero rows of that value on the field that stores it stop every chain that needed it." **Faithful.** **Duplicate** of line 119.
* "The turn stops on the last set, on zero rows, or on a named gap." **Faithful.**
* "A wide first page is not the end state." **Faithful.** A `limit` page is not the answer. Line 84 then says do not raise `limit` to walk the rest of an FTS hit list. A wide page that is the wrong shape is repaired. A wide FTS page is not paged further. The two sentences can be read as opposites. They are about different mistakes.
* "Do not call `analyze` on this turn." **Faithful** as a restraint. `analyze` is one of the thirteen verbs. The message tells the model not to use it for a chat answer. The schema still offers it.
* "The rounds under the ceiling are repair around that pipeline, not one hop per call, and not a second look at a finished fast path." **Faithful**, and the floor still breaks it. `travel-walk-city-hotels` seeded The Bell Inn, then ran a pipeline, a `get`, and a `find` on city Redbrook.

**79.** `You do not write SQL++.`

**Faithful.** **Duplicate** of "no SQL" on line 87. Zeus runs the query. The model does not write it.

### Access path

**81.** `Access path → verb (the cheapest move that still follows the plan)`

**Faithful** as the heading. The block under it is where the id rule splits in two.

**82.** `id / exact key → get`

**Contradiction** with line 84 and with the `get` schema. `get.ids` is `node_ids`, 1..50, and a `doc_key` is rejected. `get` is the load after some step has published public node ids. It is not the lookup for a business key, a document key, or the word "id" in the question. A stored id equality is the `find` exception on line 84.

**83.** `equality / [gsi] → find (where equality only on the same entity: a name, or an id already in hand). A related type's name is not a find value`

The verb choice is **faithful**. `find.where` is equality only, on MINI-SCHEMA paths, same entity.

The parenthetical is too small. A boolean, a `one_of` spelling, a `scalar_ent` spelling, and a lone number equality are also `find`. "A name, or an id already in hand" sounds like `get` again.

"A related type's name is not a `find` value" is **faithful** for `entity_fk`: do not `find` Beer where `brewery_id` is "Stone Brewing". It is a **contradiction** of the `scalar_ent` rule on line 119: the spelling is the `where` on the child field that points at the parent. `find` Brewery where `country` is Belgium is that call. A reader who stops at line 83 will not make it.

**84.** The `search` paragraph. This is the constitution v4 statement, copied into the message. The law is **faithful**. Most of the paragraph is a **duplicate** of the `search` tool description and of the `query` property.

What the paragraph gets right, once:

* One facet, one call.
* No field name: `strategy` `hybrid`, `query` with `text` only. Do not split the phrase into `match` leaves. Two or more such phrases are the hybrid pipeline.
* A full-text question that names a field: `strategy` `fts` and a `query` object. Copy `field` from MINI-SCHEMA.
* `conjuncts` means every child. `disjuncts` means any child. `must_not` is the only NOT.
* `match` is analyzed text. `operator` `and` means every word. Omit `operator` to allow any word.
* A `keyword` that is not an id, not an `entity_fk`, and not a container is a `term` leaf.
* A number is `min` and `max`, inclusive. A boolean is JSON `true` or `false`.
* `display` and `skip` are not on the index.
* Those leaves, one index, no named rail: one `search`, then `project` on `@step.doc_keys`. Do not raise or repeat `limit`. Do not send `query_text` with `query`.
* `find` stays for an id, and for one exact stored keyword or one number equality when there is no other fts clause.
* An `entity_fk` stays `find` or `walk_path`.
* Do not `lower()` a value. Do not put `*` or `?` in it. Do not put the whole question in one leaf.

What is **wrong** in the same paragraph:

* "or a node-vector `search`." No taught strategy has that name. `spatial` takes `seed_node_id`. `knn` is not in the tool.

What is easy to misread:

* "`project` on `@step.doc_keys`" sits in the FTS clause. Hybrid steps in the pipeline example bind `@step.node_ids`. A model that takes the last bind it saw will project doc keys after a hybrid search.

**85.** `multi-hop / graph → traverse (walk_path when that related type is on a WALK_PATHS chain, as the plan states; respect mode hop caps)`

**Faithful.** `hop`, `bfs`, `path`, and `subgraph` are the other shapes, and they take node ids after seeds exist. The line does not say that. The tool description does. "Mode hop caps" points at line 157, which names the wrong number.

**86.** `multi-step → one pipeline (one call). That call is the skeleton plus query_decomposition once beside it. The answer call is return after the rows`

**Faithful.** **Duplicate** of lines 78, 103, and 104.

**87.** `hard fact + named rail → rail (the last data call, then return; name from SCOPE BRIEF; binds only; no SQL)`

**Faithful** to the pack's own rail rule. The brief has to name the rail. Line 77 sends an average or a judgment word to `wish_i_knew` when it does not. **Duplicate** of the SQL ban.

**88.** `fresher inventory → describe only if BRIEF/MINI-SCHEMA missing or user asks for live inventory/indexes (never a substitute for inject)`

**Faithful.** Matches the `describe` schema. Line 109 says the same thing as a ban on rediscovering stats.

### Evidence, hints, after the tool

**91.** `Layer A fields are an emit contract: fill from tool results / brief — not a form for inventing data.`

**Faithful.** **Duplicate** of lines 65, 92, and 139. The brief is a legal source for a count that the brief already printed. That is the census case. It is not a license to invent a row.

**92.** `Missing data → clarify, empty rows, or wish_i_knew / data_gaps — do not invent.`

**Faithful.** Three exits, and no fourth. **Duplicate** of the `return` properties.

**95.** `Several asks in one message stay this mode. Put each ask in decomposition.parts.`

**Faithful** that a second ask does not switch mode. The slot name is easy to confuse with `query_decomposition`. Line 141 says distinct sub-goals go in `parts[]` on the answer. Line 103 says fill `parts` on `query_decomposition` when the string signals them. Three "parts" and no sentence that says they are two objects.

**98.** `When ai_process_result is true, the tool JSON is already in the transcript. Write the answer from it. Do not re-run the same successful pipeline.`

**Faithful** when the flag is set. **Duplicate** of line 105. The message does not say what to do when the flag is absent. Line 105 covers that case without the flag: if the pipeline returned rows, do not retry it.

### Execution style

**102.** `Act, don't narrate. Emit tool call or ONE pipeline directly.`

**Faithful.** One of those, on the planning round.

**103.** The decisive-call paragraph. This is where the foreign-key rule finally gets a shape. It is also a second copy of the probe essay on line 119.

The foreign-key sentences, and they are **faithful**:

* A list of the child in each parent fills `relation`. It does not fill `attribute`. That relation is `walk_path`.
* The inverse is that walk only when `from.entity_type` is the parent.
* If the keys you hold are the child, `path` is the forward field, `["<field>"]`. Do not write the inverse name as a forward field.
* A `project` that shows the parent field is a card. The walk is still required.
* A null on that field in the first page does not replace the walk and does not become `wish_i_knew`.
* A parent `find` that returns nothing is not a seed. Its `doc_keys` stay off `src_keys`.
* `from` needs a doc_key, a non-empty `src_keys`, or a `where`. That rejection stays on the call. It does not become `wish_i_knew`.
* A `scalar_ent` child with no spelling in the question is a `find` of the child.

That last sentence is the first time `scalar_ent` appears. It arrives after the access path has already said a related type's name is not a `find` value. A reader who has not been told that `scalar_ent` stores a spelling will treat every relation as an `entity_fk`.

The rest of the paragraph:

* "One decisive call (or parallel) per round. Copy the list the plan names." **Faithful.** **Duplicate** of line 75.
* "Do not repeat the exact same pipeline or search." **Faithful.** **Duplicate** of line 105.
* `query_decomposition` names intent, entity, shape, suggestion, and why. **Faithful.** The facet list (`attribute`, `geo`, `audience`, `theme`, `occasion`, `price`, `dates`, `availability`, `rating`, `relation`, `parts`, `other`) is a reading of the question. The sentence does not say these are decomposition slots and not `where` keys. `audience` and `theme` are not MINI-SCHEMA paths.
* "shape is common, exact, or vague. It is not group_by." **Faithful.** `group_by` is not a `find` return and not a walk parameter.
* "A count question is `find` with `return` `count`." **Contradiction** with line 115, as filed above. A filtered count is this sentence. "How many breweries are there" is the brief's `entities_by_type`.
* "`display` and `skip` are not a where." **Faithful.** **Duplicate** of line 84.
* "`query_decomposition` names the reading. It does not copy the tool JSON." **Faithful.**
* Summary, decomposition, and confidence wait until the answer, and a probe writes them only when the turn stops on the probe. **Faithful.** **Duplicate** of lines 86, 104, and 138.

**104.** `The answer call ends with return (structured). Never plain text. On the planning call, put query_decomposition once beside the queries. Leave summary, decomposition, and confidence for the answer call.`

**Faithful.** **Duplicate** of 103.

**105.** `If the pipeline returned rows, do not retry it. The next round is the answer call.`

**Faithful.** **Duplicate** of 78 and 98.

### Efficiency

**109–116.** Do not rediscover stats.

**Faithful** that `nodes_total`, `entities_by_type`, and the numeric min/max in the brief are already the census. **Faithful** that `get_stats`, `count_nodes`, and `list_entity_types` are not verbs, and that a hand-written `COUNT(*)` is SQL.

**Contradiction** with line 103, already filed. "Use these values directly for counts, ranges, how many, or entity type lists" swallows filtered counts and filtered ranges. A range that ranks ("highest abv") is line 122, not the brief's min/max. The brief's min/max answers "what is the range of abv", not "top 10 by abv".

**119.** Probe versus fast path. One paragraph, two probes, and the relation rule again.

**Faithful** if the two probes stay apart:

* Every equality is a stored value: emit the whole pipeline before any row returns. That is the fast path.
* An equality that is only an `ex:` spelling: one probe. Zero rows of that spelling, on the field that stores it, stop. Some rows: the next round is the fast path.
* An empty parent type does not stop a `scalar_ent` child. The spelling is the `where` on the child field. Zero rows of that child `where` stop and name the gap. Some of those rows make the next step `walk_path`. `wish_i_knew` for the empty parent does not cancel that `where`.
* An `entity_fk` child stores a document key. An empty parent there is the gap, because there is no key to copy.
* A type the mini-schema does not have is `wish_i_knew` kind `schema`, not another search.

**Duplicate** of line 103 for the `scalar_ent` / `entity_fk` pair, the empty seed, and the stop-on-zero rule.

The two "some rows" outcomes sit in one paragraph. One of them means "now write the pipeline". The other means "now walk". The 2026-12-09 Belgian pair shows the cost. The same sentence "What beers come from Belgian breweries?" was a clean `find` Brewery `country = Belgium` plus the inverse on one row, and a `find` Country with no `where` on the other. An empty `where` is the call line 75 says is not a selector. This paragraph never says "do not call `find` with no `where`."

**122–126.** Top N.

**Faithful**, and this is one of the base-7.4 fights that is closed. The old prose told `project` to take `limit`. This text puts `limit: N` on `order` and says `project` has no `limit`. `by` is `field:<name>`. `asc: false` is highest. Never `direction` on `order`. `direction` on `traverse` is a different parameter (`in`, `out`, `both`). This message does not mention that one, so the ban is scoped correctly.

"Large `limit`" on the candidate `find` or `search` sits next to "do not raise or repeat `limit`" on line 84. The ban is about paging an FTS hit list. The top-N line is about feeding `order`. A short pointer from one to the other is missing, so they read as a pair of opposites.

### Mode boundary

**128.** `Scope is a hard boundary (see mode overlay for tenancy posture).`

**Faithful.** Another scope is not a `where`.

**130.** `A mode overlay may raise traversal hop expectations inside a walk (still respect engine caps). The call ceiling is the budget above. A mode sets tone. It does not pick the fast path or the probe.`

The last two sentences are **faithful**, and they are the rule that keeps the mode block from choosing `find` versus `search`.

The first sentence is in tension with the mode block under it. Analytics then sets a hop mood ("modest", "do not explode walks") which is a path choice. "Engine caps" are real. The number those caps are given on line 157 is not.

**132.** `confidence (STRING only: high | med | low — never object).`

**Faithful.** Matches the `return` schema.

**134.** `Follow the access path above under this mode's evidence rules.`

**Faithful** as a pointer back to line 81. The mode block that follows does not add an evidence rule. It adds a tone.

### Terminate

**138.** `On the answer call's return, emit summary, decomposition, and confidence. Copy the query_decomposition already written beside the queries.`

**Faithful.** **Duplicate.**

**139.** `Fill Layer A from evidence only — never invent summary facts, counts, or field values that tools did not return.`

**Faithful.** **Duplicate** of 65 and 91. "Counts" here includes the brief, because 91 says the brief is evidence. A count the brief did not print and a tool did not return is invented.

**141.** `Multi-part turns: shared fields top-level; distinct sub-goals in parts[].`

**Faithful** for the answer object. See line 95 for the name clash with `query_decomposition.parts`.

**144.** `output_request.app.fields: each { type, description }; model fills app_output values only`

**Faithful** when the client sent that inject. It is not an entity, an attribute, or a relation.

**145.** `policy_action is soft-required: answer, clarify, refuse, or error.`

**Faithful.** The missing-data line 92 uses `clarify` for a gap. This line is the same word as a control value. They match.

### Mode: analytics

**149.** `Safe default for internal BI and knowledge-graph help. Prefer real links, not noise. Cross-corpus exploration with degree-aware traversal and evidence before claims.`

Tone. "Real links" agrees with line 76: a WALK_PATHS chain is the link, a shared word is not. "Degree-aware" and "cross-corpus" are not calls. The scope boundary on line 128 already forbids leaving the scope.

**152.** `Prefer structural + semantic edges over pure topological coincidence.`

**Wrong** as an API instruction. The structural link is the `entity_fk` or the `scalar_ent` in the mini-schema, or a chain in WALK_PATHS. There is no tool argument for a semantic edge. "Topological coincidence" is the case the Don't line already covers.

**153.** `Super-nodes: cap fan-out; use filters before deep traverse.`

**Faithful** as advice that matches the engine. A walk from a parent that matches everything is the empty-`where` `find` line 119 is supposed to stop. The line does not say to put the filter in `find.where` before the walk. The Belgian miss is this line ignored.

**155.** `Core graph relations only unless brief shows more. Prefer high-selectivity joins.`

**Faithful** if "core graph relations" means WALK_PATHS and the `inverse_fks` block. The phrase "graph relations" also sounds like `zeus_edges` and `hop`. An `entity_fk` is often a GSI field, not an edge. The `traverse` tool says that. This line does not. A model that waits for an edge will skip a legal `walk_path`.

**157.** `Default max hops modest (engine default ~3). Do not explode walks for vague asks.`

"Do not explode walks" is **faithful**. "Engine default ~3" is **wrong** next to the brief, which says `max hops = 4` and that the cap is the closure document. A requested chain past that cap is `hop_cap_exceeded`.

**160.** `Don't: Treat every shared attribute as a hard identity link.`

**Faithful.** This is the entity-attribute-entity warning the world map should have carried. Two beers with the same `style` spelling are not the same beer. Two rows that share a city string are not a foreign key unless the mini-schema says `entity_fk` or `scalar_ent` and WALK_PATHS lists the chain. This is the one mode line that changes a call.

## What the brief adds after this message

The runner appends SCOPE BRIEF, MINI-SCHEMA, and WALK_PATHS to the same system message. On the 2026-12-09 floor the travel inject was 16,756 bytes, larger than this instruction. The last sentences the model reads about a foreign key are the brief's, not line 103.

The brief agrees with the pack on the binds that used to fight. `scope_brief_schema.go` now says: seed `src_keys` from `@step.doc_keys`, `@step.ids` is node ids only, FTS leaves `node_ids` empty, and do not put `find` or hybrid `node_ids` into `src_keys`. [CONTRIDICTION_FIGHTS.md](CONTRIDICTION_FIGHTS.md) recorded the opposite. That fight is closed in the current renderer.

These brief lines still pull the other way:

| Brief sentence | Pack sentence | Result |
| --- | --- | --- |
| `find_nodes`, `fts_search`, `hybrid_search`, `expand_from`, `get_by_keys` | The verbs are `find`, `search`, `traverse`, `get` | The model is offered tool names that are not in the thirteen. |
| Inverse line: `find_nodes(entity_type, where:{field: "<this.doc_key>"})` for every inverse, including `scalar_ent` | Line 103 and 119: inverse `walk_path` only from the parent; a `scalar_ent` value is a spelling, not a document key | A back-walk of `country` is taught as a key equality. The stored value is the spelling. |
| `entity_fk` trailer: `project` `fields:["brewery_id.<target field>"]` | Line 76 and 103: that project is a card, and the walk is still required | Both are on the wire. The brief presents the project as the forward call. |
| `ex:` rule: normalise the user's term to the sample (`UK` to `United Kingdom`) | Line 74 copies the user's word. Line 119 says `ex:` is not proof the value is stored | Three instructions for one equality. The floor followed "copy the user's word." |
| `text_fts` trailer: use `fts_search` / `hybrid_search` | Line 84: `search` with `strategy` and `query` | The old names again, on every full-text field. |
| `max hops = 4` | Line 157: engine default ~3 | The number in the mode block is not the cap the brief prints. |

The brief is also the only place that shows the shape of a row: `brewery_id  entity_fk  [gsi]  fk_to=Brewery` beside `style  scalar_ent  [gsi]  fk_to=Style`. The system message never puts those two rows next to each other. That is the gap on lines 67–70.

## Closed since the base-7.4 fight list

* `project` is no longer given a `limit`. Line 125 says `project` has no `limit`, and the cap sits on `order`.
* The brief no longer tells the model to keep `doc_keys` out of `src_keys`. It tells the model to seed `src_keys` from `doc_keys` and to keep `node_ids` out.

## Not this page

This reading does not delete a sentence and does not add one. A cut still goes through a new folder and the locked suite. The three cleanup cuts and the first-call questions are tracked on epic CR-60. The four routing sentences on line 84 stay until a spot fails because of them.
