# gUFO-XML Entity Names

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xmlent#`. Turtle prefix `xmlent`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

Pinned edition: XML Entity Definitions for Characters (3rd Edition), W3C Recommendation 7 March 2023, in `references/REC-xml-entity-names-20230307.html`. The gate re-extracts that file and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. Incorporated documents and the edition test are in `docs/clause-map.md`. The spine imports gUFO and markup only.

`gufo-xml1.0` is pinned at `2ba8a023fdf5cc8d8190048aac59ad362116597b`, the head of its default branch `master`. The recommendation names no XML edition, and a character-entity binding is not an XML storage unit, so the spine does not import that ontology. `xmlent:CharacterEntityBinding` uses `markup:alignsWith` toward `xml1:Entity` and `sgml:Entity`.

One class covers every character-entity binding. The name table is the registry of entity files, not a class per character. `xmlent:EntitySet` is a `gufo:Type`. It is not a `gufo:AbstractIndividualType` and not a subclass of the binding. There is no document class.

## Event-B

This specification stays in OWL. No Event-B context, machine, or registry is added. The OWL modules are the whole formalization.

The closure document for a leaf that `cov:addressedBy` names is `https://hiltonroscoe.com/ns/gufo/xmlent#bindings`. Those leaves are 1, 2.1, A.3, and A.4. That document imports `https://hiltonroscoe.com/ns/gufo/xmlent#`, which imports gUFO and `https://hiltonroscoe.com/ns/gufo/markup#`. A carrier has to be a class in that closure. No reasoned class carries `cov:clauseNumber` for a leaf that has no `cov:addressedBy`, so that leaf has no closure document of its own. Those leaves restate the binding, a citation, or a non-normative table. `markup:alignsWith` does not import `https://hiltonroscoe.com/ns/gufo/xml#` or `https://hiltonroscoe.com/ns/gufo/sgml#`, so `xml1:Entity` and `sgml:Entity` are not carriers. Citation records do not import UAX #15, the character model, Unicode, MathML, HTML, or XHTML. This ontology declares no event type, no document class, and no normalization form. XML entity inclusion stays on `gufo-xml1.0`. A character-entity binding is not an XML storage unit.

`xmlent:entityName` and `xmlent:assignedCharacters` are functional values of one binding. `xmlent:publicIdentifier` is the literal on `xmlent:VerbatimPublicIdentifier`. Each value is part of that individual.

| Clause | Reading |
|---|---|
| 1 | `xmlent:EntityNamesLanguage` is a `markup:FormalLanguage`. `xmlent:CharacterEntityBinding` is one abstract individual for every name. Storing a character as Unicode data, as a numeric character reference, or as an entity reference leaves more than one after-state. Caching the name tables is encouraged and names no after-state. |
| 2.1 | `xmlent:EntitySet` is a `gufo:Type` that categorizes bindings. `xmlent:VerbatimPublicIdentifier` is a `markup:Constraint`. The document type that would incorporate the set is not a class in the closure. A local system identifier has no single after-state. Recommending the combined set for a new document type leaves the legacy sets defined. The HTML parser's optional trailing semicolon is HTML behavior, and HTML is a citation. The reverse-mapping stylesheet is the inverse of the functional assignment, defined when that assignment is one code point. |
| 2.2 | Each legacy set is rows of `xmlent:CharacterEntityBinding` in the name registry. There is no class per set. The reverse mapping is the same inverse as in clause 2.1. |
| 3 | Unicode block descriptions are non-normative. A block is not a subclass of the binding. |
| 4 | Mathematical alphanumeric tables are non-normative. An alphanumeric character is not a new class. |
| 5.1 | A negated name is one binding. The base character and the combining mark co-exist in `xmlent:assignedCharacters`. That order is a shape, not a phase. A MathML renderer that uses a precomposed glyph has no single after-state, and MathML is not imported. Using a single character instead of a decomposition is UAX #15. `https://hiltonroscoe.com/ns/gufo/uax15#` is not imported, and this ontology declares no normalization form. |
| 5.2 | A variant name is one binding. The variation selector applies to the combinations listed in the registry. A display may show the variant or the base character, so that display has no single after-state. |
| A.1 | The epsilon names are registry rows of the one binding class. The code point is `xmlent:assignedCharacters`. |
| A.2 | The phi names are the same kind of row. Fonts that still swap the old glyphs name no determined after-state. |
| A.3 | A replacement text of more than one character is still `xmlent:assignedCharacters`. Using an fj ligature when a font supplies one names no single after-state. ThickSpace, race, and acE are the chosen literals. |
| A.4 | A combining character is a code point in `xmlent:assignedCharacters`. Entity expansion and Unicode normalisation can yield different results, and the edition does not choose an order. Expansion belongs to XML processing and normalisation belongs to UAX #15. Neither ontology is imported. DownBreve, tdot, TripleDot, and DotDot are the combining character alone. |
| B | The change log. This edition leaves the normative definitions unchanged. A past edit of the table is not a law about a run. |
| C.1 | Differences from the XHTML 1.0 set are a citation. A differing code point is a registry row of the one binding class. |
| C.2 | Differences from MathML 2.0 are a citation. A differing code point is a registry row of the one binding class. |
| D | The source files are the name registry. There is no document class. A sample catalog's local path depends on the parser and has no single after-state. |
| E | Each incorporated document is a citation individual. An alignment is a link between co-existing classes. |

The two individuals in `ontology/bindings-abox.ttl` are examples. Disjointness of the binding, the set, the language, the public-identifier rule, and `gufo:Object` stays an OWL axiom.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `xmlent:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

```
references/                    pinned edition
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/bindings.ttl          The binding, the set type, and the public-identifier rule
ontology/alignment.ttl         markup:alignsWith. Not an import
ontology/references.ttl        Citation records. Not in the reasoned graph
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
docs/clause-map.md             clause to phase map, including the edition rows
```

The repository was generated from `gufo-spec-archetype` `3f6325ee` with prefix `xmlent` and namespace `https://hiltonroscoe.com/ns/gufo/xmlent#`. `gufo-harness` is pinned at `5dcc208cdd1a5a9a20d4139408342d7806c3acdc`.
