# Clause-to-phase map

RFC 8259, December 2017. The JavaScript Object Notation (JSON) Data Interchange Format. It obsoletes RFC 7159. No corrigendum is in force. The errata named in section 1.3 are already incorporated into this text.

The pinned copy is `references/rfc8259.txt`. The tracks URI is `https://www.rfc-editor.org/rfc/rfc8259`. `ontology/extracted-manifest.txt` is the gate's re-extraction. The extractor sees no ABNF productions, because the JSON grammar uses `=` rather than `::=`. Each production is still a leaf, addressed by an `abnf:Rule` individual.

ECMA-404 is not pinned. The RFC cites Standard ECMA-404 without a date, and the HTML landing page is not the standard.

The factory copyright switch is `w3c` because the text is free to copy and its conformance words are the RFC 2119 words. The publication is an IETF standard. It is not a W3C Recommendation. The ontology license is CC BY 4.0.

## How this ontology refers to others

The spine imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#` only. Those two imports are not rows below. The spine declares no domain class.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| BCP 14 | RFC 2119 (March 1997) and RFC 8174 (May 2017) | `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels` models that pair | T5, same construct. The language module imports it. Levels are not redeclared. The spine does not import it |
| RFC 5234 | January 2008, STD 68 | `https://hiltonroscoe.com/ns/gufo/abnf#language` models that edition | T5, same construct, for productions as `abnf:Rule`. `abnf:hasRule` has domain `abnf:AugmentedBnf`, which is false of this language, so the link is `json:hasGrammarRule`. The match is recorded |
| RFC 3629 | November 2003, STD 63 | `https://hiltonroscoe.com/ns/gufo/utf8#well-formedness` models that edition | T5, narrowing, for the octet encoding only. `json:JsonText` is not an octet sequence. `json:NetworkUtf8Text` subclasses `utf8:WellFormedUtf8Sequence` and is disjoint with `utf8:ByteOrderMark` |
| ECMA-404 | Standard ECMA-404, undated in the RFC | no ontology | T4. A second host publication defines the same language individual. Not the modeled edition |
| Unicode | the latest version, undated | none. `gufo-unicode-core` publishes no ontology | T4. No Unicode scalar class is declared |
| IEEE 754 | undated in the RFC | none | T4. `json:Number` is the lexical token, not a binary64 value |
| RFC 7159 | March 2014, obsoleted | none | T4. Not an `amends` link. This text already applies the differences |
| RFC 4627 | July 2006, obsoleted | none | T4 |
| ECMA-262 | Third Edition, December 1999 | none | T4. Informative. JSON is not a JavaScript program |

ISO 10646 is not a reference of this memo.

`markup:alignsWith` is not used. ECMA-404 defines the same language individual. The UTF-8 row is a narrowing, not a different identity.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class |
| P2 | `ontology/language.ttl` | Grammar, values, parsers, generators, the media type, and the examples |
| P3 | `ontology/encoding.ttl` | Character encoding |

## Leaves

A section with children is a leaf only when its opening states a norm. Sections 8 and 14 open on the next heading, so they are not leaves. Appendix A, the contributors, and the author's address are leaves even though the heading extractor does not number them.

| Clause | Status | What carries it |
|---|---|---|
| 1 Introduction | encoded | `json:Json` |
| 1.1 Conventions | encoded | `json:Bcp14Adoption`, using the imported levels |
| 1.2 Specifications of JSON | encoded | `json:rfc8259` and `json:ecma404` define one language |
| 1.3 This revision | recorded | The named errata are already incorporated and state no grammar rule |
| 2 JSON Grammar | encoded | `json:JsonText` |
| 2.match | recorded | The match is string induction. OWL 2 DL does not state it |
| 2.p.*, 3.p.*, 4.p.*, 5.p.*, 6.p.*, 7.p.* | encoded | One `abnf:Rule` individual per production |
| 3 Values | encoded | `json:JsonValue`, `json:LiteralName`, and the two must-level constraints |
| 4 Objects | encoded | `json:Object` and `json:Member` |
| 4.duplicate-names | recorded | Three receiver behaviors, and the memo chooses none |
| 5 Arrays | encoded | `json:Array` |
| 5.order | recorded | Unbounded order is not OWL, and a SHACL list would restate the induction |
| 6 Numbers | encoded | `json:Number` |
| 6.ieee | recorded | The binary64 window and the arithmetic bound are not OWL |
| 6.limits | recorded | The memo states no single numeric bound |
| 7 Strings | encoded | `json:EscapeConstraint` |
| 7.intervals | recorded | Code-point intervals are a calculation |
| 8.1 Character encoding | encoded | `json:Utf8InterchangeConstraint` and `json:NoAddedByteOrderMark` |
| 8.1.position | recorded | Sequence position is not OWL |
| 8.1.parser-bom | recorded | Ignore the mark, or reject it. The memo chooses neither |
| 8.2 Unicode characters | recorded | Unpaired-surrogate reception is unpredictable |
| 8.3 String comparison | recorded | Code-unit comparison is not required |
| 9 Parsers | encoded | `json:ParserAcceptsGrammar` and `eventb/parser-acceptance/` |
| 9.representation | recorded | The other representation is not a class |
| 9.extensions | recorded | Forms outside JSON are not listed |
| 9.limits | recorded | Size, depth, and length limits have no single bound |
| 10 Generators | encoded | `json:GeneratorConforms` and `eventb/generator-conformance/` |
| 11 IANA Considerations | encoded | `json:applicationJson` |
| 12 Security Considerations | recorded | JSON is not a JavaScript program. No JavaScript ontology |
| 13 Examples | encoded | `json:sampleObject` illustrates an object. It is not a copy of the RFC samples |
| 14.1 Normative references | recorded | The citation module and the three imports |
| 14.2 Informative references | recorded | ECMA-262, RFC 7159, and RFC 4627 |
| A Changes from RFC 7159 | recorded | Editorial differences already applied. No additional grammar rule |
| contributors | recorded | Names people. No grammar rule |
| author | recorded | Names a person and a contact. No grammar rule |

## Type / token

`json:jsonLanguage` is the one abstract individual of the language. `json:rfc8259` and `json:ecma404` define it and are not that individual. A production is an `abnf:Rule`, not a class declared in this namespace. A JSON text is a functional complex and is not the value it serializes. An object is a collection of relators. An array, a string, a number, and a literal are functional complexes. The three literal names are a closed enumeration.

## Event-B

Clause 9 and clause 10 each have one after-state, so each is a Camille development: one context, one abstract machine, and one refinement. The grammar is not computed in the machine. `conforming` is a constant subset, the way a UTF-8 development keeps `wellFormed`. Sentences with more than one unchosen after-state stay `recorded`. Classifications stay `left-in-owl`. The reasoned modules do not import the Event-B vocabulary. Rodin saves are generated and are not committed. The Rodin job is not a required check.
