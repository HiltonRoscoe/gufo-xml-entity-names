# XML Entity Definitions for Characters (3rd Edition), 7 March 2023

Pinned copy: `references/REC-xml-entity-names-20230307.html`. W3C Recommendation. Namespace `https://hiltonroscoe.com/ns/gufo/xmlent#`. Prefix `xmlent`.

The errata page reports that none have been filed. It does not add a binding class.

One class, `xmlent:CharacterEntityBinding`, is a name assigned to a Unicode character or a sequence of characters. The name table is the registry of entity files named by the recommendation. This ontology does not declare a class per character. Two example individuals are in `ontology/bindings-abox.ttl`. The rest of the rows stay in the registry.

`xmlent:EntitySet` classifies those bindings. It is a `gufo:Type`. It is not a `gufo:AbstractIndividualType` and not a subclass of `xmlent:CharacterEntityBinding`. There is no document class.

## Incorporated documents

The edition test is T2 or T4 for every row. No row is an edition match. T3 does not apply. The spine imports gUFO and markup only.

`gufo-xml1.0` default branch is `master`. Its head is `2ba8a023fdf5cc8d8190048aac59ad362116597b`, pinned in `ci/upstream.lock`. The spine does not import that ontology.

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| XML | XML entity declarations and XML entity references; no edition is named | XML 1.0 (Fifth Edition, 26 November 2008) | T2. Citation in `ontology/references.ttl`. `markup:alignsWith` in `ontology/alignment.ttl`. Not an import. Not a subclass. This owner axiom is false: `xml1:Entity` is a storage unit of an XML document. |
| SGML | ISO/IEC 8879:1986 | ISO 8879:1986 (E), First edition, 1986-10-15, plus Technical Corrigendum 1:1996 and Technical Corrigendum 2:1999 | T2. Same treatment. This owner axiom is false: `sgml:Entity` is a named storage object. |
| UAX #15 | Unicode Standard Annex 15, Version 6.3.0, 2013-09-20 | UAX #15 revision 58, 2026-08-12, Unicode 18.0.0 | T2. Not an import. No normalization class is declared here. |
| Charmod Normalization | Working Draft 1 May 2012 | Character Model for the World Wide Web 1.0: Fundamentals, 15 February 2005 | T2. Not an import. The cited document is not the Fundamentals Recommendation. |
| ISO/IEC TR 9573-13:1991 | that report | none | T4. |
| Unicode 5.2.0, the Unicode 6.3 update, and Unicode 15 | as named in the references entry and the status | none | T4. Block descriptions are non-normative. Code charts are not copied. |
| UTR #25, MathML 2.0, MathML 3.0, HTML 4.01, HTML Living Standard 1 March 2023 | as named in appendix E | none | T4. |

## Modules

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. `alignsWith` stays declared there |
| XML 1.0 and SGML | Edition test failed | Citation and alignment. No import |
| Character-entity binding, entity set, public identifier | Domain classes | `ontology/bindings.ttl` |

Every class names the particular first, then the stereotype. The binding, the language, and the public-identifier rule are abstract individuals. The entity set is a `gufo:Type` and names no particular. No class is a `gufo:Kind` of `gufo:Object`. No class is a relator. No class is a quality. No class is a document.

| Phase | Module | What is in this revision |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class. |
| P2 | `ontology/bindings.ttl` | The language, the binding, the set type, and the public-identifier rule. |
| P2 | `ontology/alignment.ttl` | `markup:alignsWith` for the same idea. |
| P2 | `ontology/references.ttl` | Citation records. Not in the reasoned graph. |

## Leaves

| Number | Leaf | Addressed by |
|---|---|---|
| 1 | Introduction | `EntityNamesLanguage`, `CharacterEntityBinding` |
| 2.1 | The HTML MathML Entity Set | `EntitySet`, `VerbatimPublicIdentifier` |
| 2.2 | Legacy Entity Sets | Recorded. Rows of the one binding class, in the name registry |
| 3 | Unicode character ranges | Recorded. Non-normative block description |
| 4 | Mathematical alphanumeric characters | Recorded. Non-normative block description |
| 5.1 | Negated mathematical characters | Recorded. Same binding class. The rows are the registry |
| 5.2 | Variant mathematical characters | Recorded. Same binding class. The rows are the registry |
| A.1 | Epsilon | Recorded. A registry choice of code point, not a second class |
| A.2 | Phi | Recorded. A registry choice of code point, not a second class |
| A.3 | Multiple character entities | `assignedCharacters` |
| A.4 | Combining character | `assignedCharacters` |
| B | Changes | Recorded. The normative definitions are unchanged |
| C.1 | Differences from XHTML 1.0 | Recorded. Citation. Same binding class |
| C.2 | Differences from MathML 2.0 | Recorded. Citation. Same binding class |
| D | Source files | Recorded. The files are the name registry. No document class |
| E | References | Recorded as citation individuals |
