# XPathAxisReceipt

[配布ZIPをダウンロード](./XPathAxisReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Preserve XML element identity across XPath 1.0 axis, predicate and namespace migrations.**

日本語（配布ZIP内: `README.ja.md`） · MIT · free offline Python 3.10+ with an installed `lxml` package. Verified with lxml 6.1.1.0 / libxml2 2.14.6. No network, arbitrary XML, external DTD/entity resolution, credentials or real document data. Optional JDK 21 cross-engine diagnostic is separate, not a supported runtime.

## Why

On a reverse axis, `preceding-sibling::item[1]` selects the closest qualifying sibling; `(preceding-sibling::item)[1]` selects the first in document order. `//item[1]` can select the first child for each parent, whereas `(//item)[1]` chooses a document-wide first match. Applying a kind filter before vs after the position changes relative rank. Default XML namespace declarations do not give unprefixed XPath names an implicit namespace. A data extractor can silently return an element with the same visible value but the wrong identity.

XPathAxisReceipt compares a bounded pipeline of old and candidate XPath steps across fixed synthetic XML trees. Every stage records ordered node IDs, values, expanded names, kinds, parent identity, count and first attribute values. Specify which old observations to restore and which candidate observations to preserve. Find the fewest authorized field edits satisfying the observations jointly, checked against actual libxml2.

## Quick start

```sh
python3 xpath_axis.py plan examples/01-reverse-axis-same-value-different-id.json --out receipt.json --export repaired
python3 xpath_axis.py check examples/01-reverse-axis-same-value-different-id.json receipt.json
python3 xpath_axis.py probe repaired/recipe.json --out replay.json
python3 repaired/replay.py repaired/recipe.json
```

Example 01 at context element `c` has preceding siblings `a` and `b`, both with string attribute `v="same"`. Old `./preceding-sibling::item[1]` yields ID `b`. Candidate `(./preceding-sibling::item)[1]` yields ID `a`, same visible value. Restore old ID while protecting candidate values: change `placement` from `set` to `axis`; score `[1,3]`. Actual receipt, generated XML/expressions and standalone native output are in `walkthrough/receipt.json`, `walkthrough/replay/`, `walkthrough/native.json`.

Example 02 compares `./descendant-or-self::node()/child::item[1]` vs `(./descendant-or-self::node()/child::item)[1]`: old IDs `[a,d,q,z,empty]` vs candidate `[a]`. Restore the old set and protect candidate first ID `a` with one placement edit, score `[1,6]`. Actual `walkthrough/each-parent-receipt.json`. Example 21 holds for contradictory fixtures, 22 holds for locked placement. All 34 examples and expected statuses/scores are indexed in `examples/index.json`.

## Contract JSON (version 1)

- `fixtures`: 1–4 named synthetic XML trees. Fixture/node IDs and local names match `[A-Za-z_][A-Za-z0-9_-]{0,23}`. Each fixture: `nodes` sequence of 1–40 rows `[id,parent,ns,local,kind,v]`; first row root has null parent, every other parent earlier in input, unique IDs. Sibling order is arrival order; document order is DFS (input may interleave subtrees). `ns`: `none`, `a`, `b` fixed URIs `urn:axis-receipt:a` / `urn:axis-receipt:b`; `kind`: null (attribute absent) or 0–16 ASCII letters/digits/underscore/hyphen (empty attribute allowed); `v`: required string up to 32 XML-legal Unicode scalar values. `context`: existing element id. `default_a`: boolean, true only when root is namespace a, generates default namespace declarations and resets `xmlns=""` for unnamespaced elements when needed. All documents are generated and escaped; no supplied XML text or external files are parsed by the planner.
- `steps`: 1–8 ordered stages, each `old` (complete step config) and `choices` (six arrays, each 1–8 distinct valid alternatives, candidate first, singleton locked). Fields:
  - `axis`: `self`, `parent`, `child`, `descendant`, `descendant-or-self`, `ancestor`, `ancestor-or-self`, `preceding-sibling`, `following-sibling`, `preceding`, `following`, or `deep_child` (abbreviation-equivalent `descendant-or-self::node()/child::` for each parent).
  - `test`: `*` (any element), `item` (any valid unprefixed local name in no namespace), `a:item`, `b:item`, `a:*`, `b:*`, `local:item` (local-name test ignoring namespace URI). The query prefixes map to fixed URIs regardless of document lexical prefixes or default namespace declarations.
  - `kind`: null means no kind predicate, or exact string `[@kind='...']` (same limits as node kind); empty is distinct from absent. `position`: null (no positional predicate), integer 1–8, or `last` (`[last()]`).
  - `placement`: `axis` places predicates directly on the axis step, using proximity order *per input context* (reverse axes reverse document order); `set` places predicates after parentheses around the cumulative path, using combined document order. For `deep_child` the axis-scoped positions are per child-list/parent. `filter_order`: `kind_first` or `position_first` determines order of kind/position predicates. The local-name test, if used, always belongs to the node test before either predicate.
- `targets`: 1–1000 distinct `(fixture,stage,metric)` observations. Example `{"fixture":"Main","stage":1,"metric":"ids","target":"old"}`. Stage 0 is initial context element, n is cumulative XPath after n steps. `old` requires old reading, `current` protects candidate baseline. Metrics: `ids`, `values` (`@v`), `qnames` (expanded tag name), `kinds` (null if absent), `parent_ids` (null for root), `count` (actual XPath count), `first_id`/`first_value` (actual XPath string of first matched element's attribute; empty string for empty selection). Node sets deduplicate by element identity and observed presentation is document order in tested libxml2. Empty value vs empty selection are distinct through IDs/count; equal values do not imply equal identities.

## Independent verification and exact search

The Python model constructs adjacency and DFS document ordering, then calculates each axis's eligible element sequence in proper proximity order. For axis placement, apply filters per context and union by ID in document order; set placement unions node-tested results first then filters in document order. Forward/preceding axes exclude descendant/ancestor nodes respectively. Native `lxml.etree` evaluates the generated cumulative XPath expressions against securely parsed synthetic XML and separately evaluates XPath count/first-attribute expressions. The independent exhaustive test oracle uses another XML construction with explicit QName prefixes and different equivalent syntax (`//`, `position()=...`, double-quoted predicates, independent first-string query) and direct actual XPath evaluation. Every explored distinct profile is checked against native libxml2; disagreement aborts without proposing a repair.

Search edited `(stage,field)` sites in increasing count. At first feasible depth, compare every candidate there and minimize changed `(fixture,stage,metric)` observations versus baseline; break ties lexicographically by choice indices in step order then axis/test/kind/position/placement/filter_order (fixed sites omitted). Targets hard; unrequested observations soft. At most 128 cached fixture/configuration traces. Optimality is bounded to explicit choices, fixtures and tested XPath subset/runtime.

Statuses: `match`, `repair`, `hold_infeasible`, `hold_cap`. Default max 20,000 evaluations including baseline; `--cap` may lower it. A hold never exports unproved settings. Normal holds exit 0 with JSON status; invalid/mismatch exits 2. JSON file/receipt limit 20,000,000 bytes; existing output files/dirs are not overwritten. `check` recomputes including lxml/libxml2 version and canonical contract SHA-256: reproducibility, not a signature.

Export creates `recipe.json`, `observations.json`, `expressions.json` (stage XPath strings and prefix mapping), generated `documents/<fixture>.xml`, and `replay.py`. The exported replay script runs native lxml alone with the recipe, independent of planner/model/original contract. The release test separately parses the actual exported XML bytes and executes its exact exported expressions (with explicit namespace mappings and secure parser). No original XML document or source code is modified. Use generated fixtures to review actual application query changes.

## Verification

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
```

- Actual libxml2 separate XPath/QName builder exhaustive oracle: 174 contracts, 3,120 combinations (2,561 feasible), 4,855 native profiles, 17,300 stages, 138,400 metric observations matched. 48 binary editable sites (`2^48` nominal), 49 evaluations prove one edit; cap 48 holds.
- Dense matrix: 11 tree/context fixtures, 51,888 real libxml2 profiles, 106,169 stages, 849,352 metric observations agreed three ways. All 12 selector types, both placements, predicate orders, explicit/local-name/namespace wildcard tests, missing and empty attributes, multiple contexts and reverse axes, Unicode/attribute escaping, multi-step cumulative expressions.
- CLI 34 examples: 30 repair, two match, two hold. 32 standalone native replays + 32 probes + 32 direct exported XML expression runs (32 documents, 68 stages, 544 metric observations). 43 malformed/tamper/overwrite negative checks, two cap holds. Measured JSON in `verification/`.

### Cross-engine diagnostic (not a compatibility claim)

An optional `python3 -B tests/java_delta.py` runs JDK 21's actual standard XPath engine on generated secure-parsed XML and normalizes returned node-set presentation to document order. Tested OpenJDK 21.0.13.1: 865 cases, 1,733 stages, 1,707 matched, **26 mismatches**, all recorded in `verification/java_delta.json`. Four metrics (selected IDs, count, first ID/value). In the minimal leaf fixture, `./descendant::a:item` and `./descendant::*` returned the context leaf itself in that JDK runtime, whereas libxml2 returned an empty selection; the same JDK's bare `descendant::a:item` returned empty. The XPath 1.0 descendant axis excludes self. This is a reproducible engine/expression-specific observation, not an assertion of the cause or behavior in every Java release. The minimal fixture, exact expressions and all mismatched results are retained. **This planner is validated for libxml2 only.** Do not transfer its certification to JDK XPath or other engines without rechecking; the diagnostic reports differences rather than hiding them.

## Primary sources / existing functions

- [W3C XPath 1.0 Recommendation](https://www.w3.org/TR/1999/REC-xpath-19991116/): node tests, axis and proximity order, predicate/filter expression distinction, `//` abbreviation, namespace-name tests. [lxml XPath documentation](https://lxml.de/xpathxslt.html) documents actual XPath evaluation and explicit query namespace mappings.
- [libxml2 xmllint](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html) evaluates given XPath expressions. This project does not replace XPath or XML parsing; it adds explicit node-identity and intermediate-stage migration contracts, minimum permitted field substitutions, model/native evidence, and reproducible generated XML/expression sets. Tool comparison based on official docs; xmllint standalone not executed, actual libxml2 exercised through installed lxml.

## Limits

Synthetic bounded ordered element trees with fixed attributes and two namespace URIs. Eleven actual element axes plus `deep_child`, structured fields only; no arbitrary XML/XPath injection, XPath 2/3, attribute/namespace/text/comment/document-node selection, unions or variable predicates, extension functions, arbitrary XSLT, real files, external entities, DTD, XInclude, network, schema validation, XML mutation, production-size trees or cross-engine equivalence. Selected IDs and attribute values only; `first_value` is `@v`, not arbitrary descendant text content. No claim for unseen documents/runtime versions, demand, revenue or production performance.
