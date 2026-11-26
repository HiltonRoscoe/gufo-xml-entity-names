# gUFO-XML Entity Names

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xmlent#`. Turtle prefix `xmlent`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

Pinned edition: XML Entity Definitions for Characters (3rd Edition), W3C Recommendation 7 March 2023, in `references/REC-xml-entity-names-20230307.html`. The gate re-extracts that file and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. Incorporated documents and the edition test are in `docs/clause-map.md`. The spine imports gUFO and markup only.

`gufo-xml1.0` is pinned at `2ba8a023fdf5cc8d8190048aac59ad362116597b`, the head of its default branch `master`. The recommendation names no XML edition, and a character-entity binding is not an XML storage unit, so the spine does not import that ontology. `xmlent:CharacterEntityBinding` uses `markup:alignsWith` toward `xml1:Entity` and `sgml:Entity`.

One class covers every character-entity binding. The name table is the registry of entity files, not a class per character. `xmlent:EntitySet` is a `gufo:Type`. It is not a `gufo:AbstractIndividualType` and not a subclass of the binding. There is no document class.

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
